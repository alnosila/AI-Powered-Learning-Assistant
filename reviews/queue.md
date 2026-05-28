# Review Queue

Date format: YYYY-MM-DD

## Overdue

- (empty)

## Due today

- (empty)

## Upcoming

- (empty)

## Queue item format

- `topic_id | subject | next_review_date | stage | status`
- Example:
  - `python:2026-05-28:variables-basics | python | 2026-05-29 | R1 | due`
- You can have many items on the same date, including different subjects.

## Scheduling policy

- New topic created today:
  - R0: today
  - R1: +1 day
  - R2: +3 days
  - R3: +7 days
  - R4: +14 days
  - R5: +30 days
- If result is `hard`: repeat in 1 day
- If result is `again`: repeat same day

## Multi-topic daily policy

- Treat each topic as an independent review track.
- If several topics are due the same day, process in this order:
  1) overdue, 2) due today, 3) new topics (R0).
- Inside the same priority group, rotate by subject to reduce fatigue.
