# Hotel Booking: Manual Testing (Test Cases and Bug Report)

Manual test cases and a bug log for a simulated hotel booking page, written while practicing black-box testing on the free **Bug Hunter** testing simulator from EGOTECHWORLD.

> **Note:** The application under test is a fictional practice app, not a real product or client project. This repository documents my testing practice.

**Simulator:** [Bug Hunter by EGOTECHWORLD](https://www.egotechworld.com/bughunter/), Hotel Booking lab

## Summary

| Item | Result |
|---|---|
| Test cases written | 33 |
| Passed | 27 |
| Failed | 6 |
| Distinct bugs found | 3 |

The 6 failed test cases trace back to **3 distinct bugs**. Failures that share one root cause are logged as a single bug.

## What is in this repository

| File | Description |
|---|---|
| `Hotel_Booking_QA_Practice.xlsx` | Test case table and bug log (one sheet) |
| `README.md` | This file |

## Application under test

A single-room booking page (Willow Stay, garden room, **$80 per night**) with three inputs: arrival day, departure day, and number of guests. The "Check availability" button returns either an availability result with a total price or an "Unavailable" result. The page states three rules, which I used as the requirements for every test:

1. Use days **1 to 30** of the same June. **Departure must be later than arrival.**
2. The room accommodates **1 to 3 guests**.
3. **$80 per night.** Stays of **5 or more nights get 20% off.**

## Test case sheet

Each row is one test case with these columns:

| Column | Purpose |
|---|---|
| Test ID | Unique ID (TC-001 to TC-033) |
| Test Scenario | The broader behavior being checked |
| Test Description | What this individual test verifies |
| Steps | Numbered steps to reproduce |
| Input | Arrival day, departure day, and guests used |
| Expected | Result calculated from the rules **before** running the test |
| Actual | What the app actually showed |
| Status | Pass or Fail |
| Rule tested | Which of the three rules the test targets |

### Coverage by scenario

| Scenario | Test cases |
|---|---|
| Valid dates are accepted and priced correctly | 3 |
| Dates outside days 1-30 are rejected | 4 |
| Departure must be later than arrival | 3 |
| Invalid date entries are rejected | 5 |
| Valid guest counts are accepted | 2 |
| Guest counts outside 1-3 are rejected | 3 |
| Invalid guest entries are rejected | 3 |
| Price does not change with the number of guests | 2 |
| No discount for stays shorter than 5 nights | 2 |
| 20% discount applies for stays of 5 or more nights | 3 |
| Discount depends on the number of nights, not the arrival day | 3 |

## Bugs found

The bug log at the bottom of the sheet lists each bug with a description, the related test cases, severity, priority, and status.

| ID | Title | Related test cases | Severity | Priority |
|---|---|---|---|---|
| B-001 | Departure on the same day as arrival is accepted (0-night stay) | TC-008, TC-010 | Medium | Medium |
| B-002 | 4 guests accepted although the room holds a maximum of 3 | TC-019 | High | High |
| B-003 | 20% discount is not applied to 5-night stays | TC-028, TC-032, TC-033 | High | High |

**B-001:** With arrival 5 and departure 5, the app shows the stay as available instead of rejecting it, because departure must be later than arrival. The same happens with arrival 30 and departure 30. A departure that is *earlier* than arrival is rejected correctly.

**B-002:** With 4 guests, the app reports availability instead of rejecting the request. Guest counts of 0, -1, and 100 are rejected correctly, so only the value just above the limit is affected.

**B-003:** A stay of exactly 5 nights is charged $400.00 instead of $320.00. The same happens for days 25 to 30 and days 10 to 15, so it does not depend on the arrival date. Stays of 6 nights or longer are discounted correctly.

All three bugs have the status **Open** in the sheet.

### A pattern worth noting
Every bug sits exactly on a boundary: departure equal to arrival, one guest above the maximum, and the exact 5-night threshold. These are classic off-by-one errors, and they are the cases that boundary value analysis is designed to find.

## Testing techniques used

- **Boundary value analysis:** days 0, 1, 30, 31; guests 0, 1, 3, 4; stays of 3, 4, 5, and 6 nights
- **Equivalence partitioning:** valid and invalid classes for dates and guest counts
- **Negative testing:** empty fields, decimals, negative numbers, and very large values
- **Combination testing:** guest count together with stay length, and the discount at the start, middle, and end of the month
- **Requirement-based expected results:** every expected total is calculated from the stated rules, not copied from the app's output
- **Bug reporting:** reproducible steps, expected vs. actual result, related test cases, severity, and priority

## Observations

- Empty fields and decimal values are stopped by the **browser's own field validation** before the app receives them. Validation that exists only in the browser can be bypassed, so a real system should also validate on the server.
- When the app rejects an input it shows only "Unavailable", without saying which rule was broken. A specific message would help users correct their entry.
- A 4-night stay and a 5-night stay both cost $320.00 (the 5-night total is $400.00 less 20%). This is correct by the rules, but it means a boundary mistake is easy to miss unless the expected total is calculated in advance.

## How to use

1. Download `Hotel_Booking_QA_Practice.xlsx` and open it in Excel or Google Sheets.
2. Read the three rules above, then follow the Steps column for any test case in the Hotel Booking lab of the simulator.
3. Compare your result with the Expected column.


Feedback and suggestions are welcome.