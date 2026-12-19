# Progress

## Completed

- Implemented F1–F9 and reviewed the code against the acceptance criteria in `SPEC.md`.
- Fixed the week picker so it opens on the correct ISO week, including when a week spans two years.
- Added setup instructions and a worked exercise example to `README.md`.

## Checks passed

- `node --check script.js` found no syntax errors.
- For all 4,018 dates from 2020 through 2030, the calculated week contained the date being tested. December 19, 2026 returned week 51 of 2026 and January 1, 2027 returned week 53 of 2026.
- Browser tests in Brave passed for F1–F9. The planner rejected invalid entries, showed activities in the selected week and updated totals after deletion. Three 8-hour shifts totalled 24 hours, then 16 after deleting one.
- Cancelling the replacement kept the recorded times. Recording 1.5 hours of exercise against a 3-hour goal showed 50% progress.
- Activities, actual times, targets and recent suggestions survived a reload. Reusing an activity left its actual times blank.
- The planner flagged overlapping activities, 5 hours over the work limit and 2 hours below the rest minimum.

## Decisions and notes

- I use one set of weekly targets across all weeks.
- Recent activities reuse the name, category and planned times so I can choose new dates.
- The timetable scrolls horizontally on narrow screens so the time fields stay readable.
- Overlap warnings compare planned times. Hour limits apply to both planned and actual hours.
