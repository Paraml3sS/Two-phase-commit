# Two-phase commit across microservices (.NET + PostgreSQL)

A small study project that books a trip atomically across three independent services, each with its own PostgreSQL database. Either the payment, the hotel booking and the flight booking all commit, or none of them does.

It implements the classic two-phase commit (2PC) protocol by hand, on top of PostgreSQL prepared transactions, to show what the protocol guarantees and where it breaks.

## How it works

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Aggregator (coordinator)
    participant P as Account service
    participant H as Hotel service
    participant F as Flight service

    C->>A: POST /api/booking
    par Phase 1 - prepare
        A->>P: POST /api/payment
        A->>H: POST /api/booking
        A->>F: POST /api/booking
    end
    Note over P,F: each runs BEGIN, its change, PREPARE TRANSACTION
    alt every participant prepared
        A->>P: POST /api/payment/commit
        A->>H: POST /api/booking/commit
        A->>F: POST /api/booking/commit
        A-->>C: 201 Created
    else any participant failed
        A->>P: POST /api/payment/rollback
        A->>H: POST /api/booking/rollback
        A->>F: POST /api/booking/rollback
        A-->>C: 503 Service Unavailable
    end
```

- **Coordinator.** `AggregatorCompany.Api` receives the booking, fans it out to the three participants in parallel (`TransactionManager`), and then sends either commit or rollback to all of them.
- **Participants.** `AccountCompany`, `HotelCompany` and `FlyCompany` each wrap their change in `BEGIN; ...; PREPARE TRANSACTION '<transaction id>'` (`DistributedTransactionHandler`). The change is then durable but not visible, and it holds its locks until the coordinator decides.
- **Decision.** Phase two maps directly to `COMMIT PREPARED '<transaction id>'` or `ROLLBACK PREPARED '<transaction id>'`.
- **Shared id.** All three participants prepare under the same transaction id (a GUID generated with the request), so the coordinator needs no per-participant state.

The account table has a `CHECK (Amount >= 0)` constraint, which is what makes the failure path easy to trigger: a withdrawal that would overdraw the account fails in phase one and the other two services roll back.

## Services

| Service | Role | API port | Database port |
| --- | --- | --- | --- |
| `aggregator-company-api` | Coordinator | 5000 | none |
| `account-company-api` | Withdraws the trip cost | 5001 | 5401 |
| `fly-company-api` | Books the flight | 5002 | 5403 |
| `hotel-company-api` | Books the hotel | 5003 | 5402 |

Each PostgreSQL instance starts with `max_prepared_transactions=5`. Prepared transactions are disabled by default in PostgreSQL, so this setting is required.

## Run it

Requires Docker with Compose.

```bash
docker-compose up --build
```

The databases are created and seeded from the `*.DbScripts` folders. Seeded accounts: Alice (balance 0), Bob (1000), Carol (99999999).

### A booking that commits

```bash
curl -i -X POST http://localhost:5000/api/booking \
  -H "Content-Type: application/json" \
  -d '{
        "clientName": "Bob",
        "amount": 300,
        "flyNumber": "BA2490",
        "from": "Warsaw",
        "to": "Osaka",
        "date": "2021-03-01T10:00:00",
        "hotelName": "Amparo",
        "arrival": "2021-03-01T18:00:00",
        "departure": "2021-03-08T10:00:00"
      }'
```

Expected: `201 Created`, Bob's balance drops to 700, and one new row appears in both the hotel and the flight database.

### A booking that rolls back

Send the same request with `"clientName": "Alice"`. Her balance is 0, so the withdrawal violates the check constraint, the prepare phase fails, and the coordinator rolls the other two back.

Expected: `503 Service Unavailable`, and no new hotel or flight rows.

### Inspecting prepared transactions

```bash
docker-compose exec postgresql-hotel psql -U user -d postgresdb -c "SELECT gid, prepared FROM pg_prepared_xacts;"
```

The list should be empty after every request. A row that stays there is an in-doubt transaction.

## Known limitations

These are deliberate simplifications. They are also the reasons 2PC is hard to run in production.

- **No coordinator log.** If the aggregator crashes between the two phases, the participants are left with prepared transactions that hold locks until someone resolves them by hand.
- **No retries in phase two.** If one participant commits and another is unreachable, the system stays inconsistent until the missing commit is replayed manually.
- **An unreachable participant is not handled.** A connection failure during prepare surfaces as an error from the coordinator instead of triggering a rollback.
- **No timeouts.** Participants wait for the decision indefinitely.

A saga with compensating actions trades the atomicity shown here for availability, and avoids holding locks across services.

## Tech

ASP.NET Core 3.1, Dapper, Npgsql, AutoMapper, PostgreSQL 13, Docker Compose. Written in 2021; .NET Core 3.1 is now out of support, so treat this as a protocol demonstration, not a template.

## License

MIT
