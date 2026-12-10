# TODO 12 · Test Log and Reflection

Name: Mark Stephen Gregorio  Section: COM242  Date: 12/10/26

Device or emulator used (name and API level):Pixel 6, API 35
Does it have a map app? (yes / no / tested both): yes

## Self-check result

LabSelfCheckTest: 8 / 8 passed. If any failed, write the test name and what you think caused it: It only failed if I run it on different emulators

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila |It shows exactly what the expected result|yes|
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 |It shows 0 seat|yes|
| 3 | Blank title | (spaces), 40 | Error on title, stays on form |It does show an error on title|yes|
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form |Also error on seats|yes|
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form |Also shows an error as it needs whole number of 0 or more|yes|
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled |Seat & Venue Unavailable |yes|
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open |Yes map does opens|yes|

Screenshots attached (file names): ______________________

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

Answer: The exact destination of the app is the EventDetailsActivity that's why opening event details uses an explicit intent.
Opening the venue uses an implicit intent to let android open the venue in a map app.
We use -1 for missing seat data while 0 counts means zero seats that's why it can tell that the seat is a missing data.

> 
