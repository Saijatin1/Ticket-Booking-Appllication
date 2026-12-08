# Railway Ticket Booking Portal — ER Diagram

```mermaid
erDiagram

    USERS ||--o{ BOOKINGS : places

    TRAINS ||--o{ TRAIN_ROUTES : follows
    STATIONS ||--o{ TRAIN_ROUTES : included_in

    TRAINS ||--o{ TRAIN_CLASSES : offers
    TRAIN_CLASSES ||--o{ SEAT_INVENTORY : has
    TRAIN_CLASSES ||--o{ BOOKINGS : booked_in

    TRAINS ||--o{ BOOKINGS : booked_for
    STATIONS ||--o{ BOOKINGS : origin
    STATIONS ||--o{ BOOKINGS : destination

    BOOKINGS ||--|{ PASSENGERS : contains
    SEAT_INVENTORY ||--o{ PASSENGERS : allocated_to

    BOOKINGS ||--o{ PAYMENTS : has


    USERS {
        BIGINT user_id PK
        VARCHAR full_name
        VARCHAR email UK
        VARCHAR password_hash
        VARCHAR role
        DATETIME created_at
    }

    STATIONS {
        BIGINT station_id PK
        VARCHAR station_code UK
        VARCHAR station_name
        VARCHAR city
        VARCHAR state
    }

    TRAINS {
        BIGINT train_id PK
        VARCHAR train_number UK
        VARCHAR train_name
        BOOLEAN active
    }

    TRAIN_ROUTES {
        BIGINT route_id PK
        BIGINT train_id FK
        BIGINT station_id FK
        INT stop_sequence
        TIME arrival_time
        TIME departure_time
        INT day_offset
    }

    TRAIN_CLASSES {
        BIGINT train_class_id PK
        BIGINT train_id FK
        VARCHAR class_code
        DECIMAL base_fare
    }

    SEAT_INVENTORY {
        BIGINT seat_id PK
        BIGINT train_class_id FK
        DATE journey_date
        VARCHAR coach_number
        INT seat_number
        VARCHAR berth_type
        VARCHAR status
        BIGINT version
    }

    BOOKINGS {
        BIGINT booking_id PK
        VARCHAR pnr UK
        BIGINT user_id FK
        BIGINT train_id FK
        BIGINT train_class_id FK
        DATE journey_date
        BIGINT from_station_id FK
        BIGINT to_station_id FK
        INT from_sequence
        INT to_sequence
        VARCHAR status
        DECIMAL total_fare
        DATETIME created_at
        DATETIME expires_at
    }

    PAYMENTS {
        BIGINT payment_id PK
        BIGINT booking_id FK
        DECIMAL amount
        VARCHAR payment_method
        VARCHAR payment_status
        VARCHAR transaction_reference UK
        VARCHAR idempotency_key UK
        DATETIME created_at
        DATETIME paid_at
    }

    PASSENGERS {
        BIGINT passenger_id PK
        BIGINT booking_id FK
        BIGINT seat_id FK
        VARCHAR full_name
        INT age
        VARCHAR gender
    }
```

## Composite Unique Constraints & Enums (for Day 3 JPA Entities)

- **`TRAIN_ROUTES`**: Unique on `(train_id, station_id)` and `(train_id, stop_sequence)`.
- **`TRAIN_CLASSES`**: Unique on `(train_id, class_code)`. Class codes: `SL`, `3A`, `2A`, `1A`.
- **`SEAT_INVENTORY`**: Unique on `(train_class_id, journey_date, coach_number, seat_number)`.
  - `status`: `AVAILABLE`, `BOOKED`
  - `berth_type`: `LB`, `MB`, `UB`, `SL`, `SU`
  - `version`: `@Version` column for optimistic locking (or pair with `PESSIMISTIC_WRITE` on Day 10).
- **`USERS.role`**: `USER`, `ADMIN`
- **`BOOKINGS.status`**: `PAYMENT_PENDING`, `CONFIRMED`, `CANCELLED`, `EXPIRED`
- **`PAYMENTS.payment_status`**: `PENDING`, `SUCCESS`, `FAILED`
