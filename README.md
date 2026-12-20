# EventHive · B8A3 Assignment 3 (PostgreSQL)

Database design (ERD) and SQL report queries for **EventHive** (Batch 8 · Assignment 3). No backend or deployment is required.

## Database Overview

- **Database:** PostgreSQL (`eventhive_db`)
- **Tables:** `users`, `events`, `bookings`
- **Key Rules Enforced:**
  - Primary key `id` (`INTEGER GENERATED ALWAYS AS IDENTITY`) on all three tables, plus `created_at` and `updated_at` timestamps (`updated_at` refreshed on row updates via trigger).
  - `users.email` is unique and required; `users.role` defaults to `attendee` and is restricted to `attendee` or `organizer`.
  - `events` includes `location` and required fields (`NOT NULL`), with `total_seats > 0`, `0 <= available_seats <= total_seats`, and `price >= 0` (`NUMERIC(10, 2)`), linked to one organizer (`organizer_id`).
  - `bookings` links to one event (`event_id`) and one attendee (`attendee_id`), with `tickets_booked >= 1`, `status` restricted to `confirmed` (default) or `cancelled`, and `total_price = tickets_booked × ticket price at booking time`.
  - Business & relationship rules: `1:N` / `N:1` for organizer → events, user → bookings, and event → bookings; attendance is `M:N` through `bookings` (separate from organizer). Organizers cannot book their own events; confirmed bookings decrement `available_seats`; cancellations restore `available_seats` while keeping booking history.

## Repository Contents

- `eventhive-erd.drawio` — Editable ERD showing `users`, `events`, and `bookings` with PostgreSQL types, PK/FK, constraints, and cardinalities (`1:N`, `N:1`, and `M:N` attendance via `bookings`).
- `queries.sql` — Four PostgreSQL report queries (`Query 1` to `Query 4`).
- `docs.txt` — Assignment specification, sample data, expected results, and submission guide.

## Queries (`queries.sql`)

1. **Booking history (`INNER JOIN`):** Returns all bookings (including cancelled) with attendee name and event title, ordered by `booking_id ASC`.
2. **Events with no booking history (`NOT EXISTS`):** Returns events with zero rows in `bookings`, ordered by `event_id ASC`.
3. **Available tech events (`WHERE`, `AND`, `ORDER BY`):** Returns `tech` events with `available_seats >= 1` starting on or after `2027-02-01 09:00:00+06`, ordered by `date ASC, event_id ASC`.
4. **Ticket sales and revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`):** Excludes `cancelled` bookings, groups by `event_id` and `title`, filters to `COUNT(b.id) > 2`, and orders by `revenue DESC, event_id ASC`.

## How to Run

1. Create and connect to a PostgreSQL database (e.g., `eventhive_db`).
2. Create the `users`, `events`, and `bookings` tables (plus the `updated_at` trigger) according to the ERD and assignment rules.
3. Load the assignment sample data from `docs.txt`.
4. Execute `queries.sql` and verify column names, row order, and values against the expected results.