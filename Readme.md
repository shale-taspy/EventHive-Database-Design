# EventHive · PostgreSQL Database & Queries

[Sample data and expected results](QUERY.md) · [SQL queries](queries.sql)

## Overview

EventHive is an event management and ticket booking database built with **PostgreSQL**. This repository contains the SQL queries required to analyze booking history, event availability, ticket sales, and revenue across three core tables: `users`, `events`, and `bookings`.

---

## Database Design and Business Rules

All three tables use a primary key named `id` and automatically populated `created_at` and `updated_at` timestamps (with `updated_at` refreshed whenever a row changes). All listed fields are required.

### Users
- Fields: `id`, `name`, `email` (unique), `password` (hashed), `role` (`attendee` default, or `organizer`).
- Both roles can book tickets, though an organizer can only book tickets for events run by someone else.

### Events
- Fields: `id`, `title`, `description`, `category`, `date` (date and time with timezone), `location`, `total_seats`, `available_seats`, `price`, `organizer_id`.
- Capacity (`total_seats`) must be positive, and `available_seats` stays between `0` and `total_seats`, inclusive.
- `price` can be `0.00` (free) but cannot be negative. Monetary amounts are stored with two decimal places.
- Different events can share the same title.

### Bookings
- Fields: `id`, `event_id`, `attendee_id`, `tickets_booked`, `total_price`, `status` (`confirmed` or `cancelled`).
- Each booking reserves at least one ticket for one user at one event. A user can book the same event more than once.
- Confirmed bookings reduce `available_seats`; cancelled bookings restore seats and remain in booking history (excluded from ticket sales and revenue).
- `total_price` reflects the ticket price **at the time of booking** and remains unchanged after future event price updates.

---

## Included Queries (`queries.sql`)

| Query | Description | Key SQL Concepts |
| --- | --- | --- |
| **Query 1** | Booking history for all bookings (including cancelled), sorted by booking ID. | `INNER JOIN` across all three tables, `ORDER BY` |
| **Query 2** | Events with no booking history at all (even cancelled bookings count as history). | `NOT EXISTS`, correlated subquery, `ORDER BY` |
| **Query 3** | Available `tech` events starting on or after `2027-02-01 09:00:00+06`. | `WHERE`, `AND`, `ORDER BY` |
| **Query 4** | Ticket sales and revenue for events with more than two confirmed bookings. | `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM` |

---

## How to Run Locally

1. Create a PostgreSQL database and ensure the `users`, `events`, and `bookings` tables exist.
2. Load the sample dataset from the optional SQL block in [`QUERY.md`](QUERY.md) to verify your output.
3. Run [`queries.sql`](queries.sql) using `psql`, Beekeeper Studio, or pgAdmin:

```bash
psql -d your_database_name -f queries.sql
```