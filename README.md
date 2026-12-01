# Smart Campus Room Availability Checker
Code-based baseline for Software Engineering Practice #13.

## Description
Checks whether a campus room is available for a chosen start time and duration.  
No booking is created or modified.

## Tech Stack

- React + TypeScript
- Vite
- Vitest

## Fixed Data (do not change)

**Rooms:**
- A101 — open
- B205 — blocked
- C310 — open

**Bookings (minutes from 00:00):**
- A101: 600–660 (10:00–11:00)
- A101: 900–960 (15:00–16:00)
- B205: 480–540 (08:00–09:00)
- C310: 720–780 (12:00–13:00)

**Constants:**
- MAX_DURATION = 120
- DAY_END = 1440

## Acceptance Criteria

- AC1: Start time must be in the future
- AC2: Duration > 0 and ≤ 120 minutes
- AC3: Overlapping bookings → Unavailable
- AC4: Blocked room → Unavailable
- AC5: Clear result, bookings remain unchanged
- AC6: Invalid inputs show understandable feedback

## Setup

```bash
npm install