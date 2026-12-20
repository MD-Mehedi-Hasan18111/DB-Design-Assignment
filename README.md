# EventHive Event Booking Server

## Project Overview
EventHive is a PostgreSQL database project for an event management and ticket booking platform.  
It stores users (attendees and organizers), events, and bookings, and answers practical questions such as booking history, events with no bookings, available upcoming tech events, and ticket sales and revenue for popular events.

The project demonstrates relational database design (primary keys, foreign keys, and check constraints) together with four core SQL query patterns: joins, existence checks, filtering, and grouping.

---

## Design Considerations
- The database has three tables: `users`, `events`, and `bookings`.
- One organizer can create many events, one attendee can make many bookings (including multiple bookings for the same event), and one event can be booked by many attendees.
- User roles and booking statuses use `CHECK` constraints instead of `ENUM` types, making the allowed values easy to update later.
- A booking stores `total_price` as it was at the time of booking. A later change to an event's ticket `price` does not alter past bookings.
- The number of `available_seats` for an event always stays between `0` and `total_seats`, and `total_seats` must be greater than `0`.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` (`TIMESTAMPTZ`) timestamps that populate automatically with `NOW()`.
- Every table uses a short alias (`u`, `e`, `b`) in `queries.sql` to keep the queries concise and readable.

---

## Database Tables

### Users Table (`users`)
Stores the people who use the platform as attendees or organizers.

Attributes:
- `id` (Primary Key, `INT`)
- `name` (`VARCHAR(255)`, required)
- `email` (`VARCHAR(255)`, Unique, required)
- `password` (`VARCHAR(255)`, required, hashed)
- `role` (`VARCHAR(20)`, `'attendee'` or `'organizer'`, default `'attendee'`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, default `NOW()`)

---

### Events Table (`events`)
Stores the events created by organizers.

Attributes:
- `id` (Primary Key, `INT`)
- `title` (`VARCHAR(255)`, required)
- `description` (`TEXT`, optional)
- `category` (`VARCHAR(100)`, required)
- `date` (`TIMESTAMP`, required)
- `location` (`VARCHAR(255)`, required)
- `total_seats` (`INT`, required, greater than `0`)
- `available_seats` (`INT`, required, between `0` and `total_seats`)
- `price` (`NUMERIC(10, 2)`, required, `0` or more)
- `organizer_id` (`INT`, Foreign Key referencing `users(id)`, required)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, default `NOW()`)

---

### Bookings Table (`bookings`)
Stores every ticket booking made by an attendee for an event. It links `users` and `events`.

Attributes:
- `id` (Primary Key, `INT`)
- `event_id` (`INT`, Foreign Key referencing `events(id)`, required)
- `attendee_id` (`INT`, Foreign Key referencing `users(id)`, required)
- `tickets_booked` (`INT`, required, greater than `0`)
- `total_price` (`NUMERIC(10, 2)`, required, `0` or more, fixed at booking time)
- `status` (`VARCHAR(20)`, `'confirmed'` or `'cancelled'`, default `'confirmed'`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, default `NOW()`)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| Organizer (User) → Events | 1:N | N:1 | A user (organizer) can organize zero or more events. Each event belongs to one organizer. |
| Attendee (User) → Bookings | 1:N | N:1 | A user (attendee) can have zero or more bookings. Each booking belongs to one attendee. |
| Event → Bookings | 1:N | N:1 | An event can appear in zero or more bookings. Each booking is for one event. |
| Attendees ↔ Events | M:N | M:N | An attendee can book many events and an event can be booked by many attendees. The `bookings` table sits in the middle and holds extra data such as ticket quantity, total price, and status. |

---

## ERD
[EventHive Event Booking ERD](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&link-icons=1&tooltip-icons=1&nav=1&title=event_booking_erd.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1G5yh5_iDdycZljpyqZtWGKYD31ib-Gt2%26export%3Ddownload)

---

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment.

---

### Query 1: INNER JOIN — Booking History
Requirement:  
Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking. Include cancelled bookings and order by booking ID from lowest to highest.

Explanation:  
The `bookings` table (`b`) is joined to `users` (`u`) through `b.attendee_id = u.id` and to `events` (`e`) through `b.event_id = e.id`, both using `INNER JOIN`.  
Every booking has a valid attendee and a valid event because of the foreign key constraints, so no booking is excluded.  
Both `confirmed` and `cancelled` bookings are included, and `ORDER BY booking_id ASC` sorts the results from lowest to highest booking ID.

---

### Query 2: NOT EXISTS — Events with no Booking History
Requirement:  
Find events that have never received a booking. An event with only cancelled bookings still has booking history. Return the event ID, title, and category in ascending event ID order.

Explanation:  
For each row in `events` (`e`), the inner `SELECT` checks `bookings` (`b`) for any row where `b.event_id = e.id`.  
`NOT EXISTS` keeps an event only when that subquery finds no matching rows.  
Because the subquery does not filter by `status`, an event whose bookings were all cancelled still has booking history and is not returned.  
The result is sorted with `ORDER BY event_id ASC`.

---

### Query 3: WHERE & ORDER BY — Available Tech Events
Requirement:  
Find events in the `tech` category that have at least one available seat and start on or after 1 February 2027 at 09:00 in Dhaka (`2027-02-01 09:00:00+06`). Use this fixed cutoff even if you run the query on another day. Return the event ID, title, available seats, and price. Sort by start time, then event ID, both ascending.

Explanation:  
Three conditions are combined with `AND` in the `WHERE` clause: `e.category = 'tech'`, `e.available_seats > 0`, and `e.date >= '2027-02-01 09:00:00+06'`.  
Using a fixed timestamp literal ensures the cutoff stays consistent regardless of when the query is executed, while sold-out or earlier events are filtered out.  
The result is sorted by `e.date ASC`, then `e.id ASC`.

---

### Query 4: WHERE, COUNT, SUM, GROUP BY and HAVING — Ticket Sales and Revenue
Requirement:  
Report only events with more than two confirmed bookings. For each qualifying event, show its ID, title, number of confirmed bookings, total tickets sold, and revenue from confirmed bookings. Keep events with the same title separate. Show the highest revenue first. If two events have the same revenue, show the smaller event ID first.

Explanation:  
`events` (`e`) is joined to `bookings` (`b`) on `b.event_id = e.id`, and `WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping occurs.  
`GROUP BY e.id, e.title` groups rows per event ID, which keeps separate events that share the same title distinct.  
`HAVING COUNT(b.id) > 2` then removes any event group with two or fewer confirmed bookings after `COUNT` and `SUM` are computed.  
The result is ordered by `revenue DESC`, then `e.id ASC` to break ties by smaller event ID.

---

## Key Features
- Clean three-table relational design (`users`, `events`, `bookings`) with primary keys, foreign keys, and check constraints
- Price snapshot (`total_price`) stored on each booking at booking time
- Seat capacity integrity enforced via `CHECK (available_seats >= 0 AND available_seats <= total_seats)`
- Practical reporting queries using `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`

---

## Viva Video
1. **Primary keys.** What is a primary key? What properties must it have, and why do they matter when identifying a row?  
   [Video Link](https://drive.google.com/file/d/1kld0zTgSyt9lAQ-tunrnqCsrGBGPir9I/view?usp=drive_link)
2. **Foreign keys.** What is a foreign key? How does it help maintain valid relationships between tables?  
   [Video Link](https://drive.google.com/file/d/1LfS12qzHwptElgZoi-usisLh3hLitMeA/view?usp=drive_link)
3. **Filtering.** How do `WHERE` and `HAVING` differ? Explain what each clause filters and when it applies in a grouped query.  
   [Video Link](https://drive.google.com/file/d/1MiGtX4L5-96N9IsMraRsFhM2fx5TP0-g/view?usp=drive_link)
4. **Joins.** How do `INNER JOIN` and `LEFT JOIN` differ? Explain what each returns when a row in the left table has no match in the right table.  
   [Video Link](https://drive.google.com/file/d/1tRDuwK_ZulPsfWMw2oKZeWNkKJaBX8Wr/view?usp=drive_link)

---

## Conclusion
EventHive demonstrates how an event management and ticket booking system can be modelled with three related PostgreSQL tables and queried using joins, existence checks, filters, and grouped aggregations.
