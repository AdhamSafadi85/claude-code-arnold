# Repo map — roombook

## What the project does
`roombook` is a command-line tool for booking study rooms at the Kinneret library.
It lists rooms, shows bookings and free slots, and creates and cancels bookings.
The data is kept in JSON files under `data/`.

## Folders
| path | what is in it |
| --- | --- |
| `src/roombook/cli.py` | command line: reads the arguments and prints results |
| `src/roombook/service.py` | `BookingService`: create, cancel, list, free slots |
| `src/roombook/rules.py` | booking rules R1–R5 as pure functions |
| `src/roombook/models.py` | the `Room` and `Booking` dataclasses |
| `src/roombook/store.py` | `JsonStore` (files) and `MemoryStore` (tests) |
| `data/` | `rooms.json`, `bookings.json`: never edit by hand |
| `tests/` | pytest: `test_rules.py`, `test_service.py` |
| `docs/` | specs, ADRs, workshop issues |

## The path of `roombook book`, from command to saved file
1. **Entry point**: `pyproject.toml:12` maps the `roombook` command to `roombook.cli:main`.
2. **Parse**: `cli.py:38-43` defines `book` with `--room --student --start --end --group`.
3. **Wire up**: `cli.py:52` builds `BookingService(JsonStore(args.data))`.
4. **Call**: `cli.py:64-71` turns the strings into `datetime` and calls `svc.create_booking(...)`.
5. **Find the room**: `service.py:45` → `room()` (`service.py:30-34`) raises `UnknownRoom` if the id does not exist.
6. **Load**: `service.py:46` → `JsonStore.load_bookings()` (`store.py:36-40`) reads `data/bookings.json`.
7. **Build**: `service.py:47-54` makes a `Booking` with an 8-character id from `uuid4`.
8. **Check rules**: `service.py:55` → `validate_booking()` (`rules.py:41-85`):
   - R1 opening hours: 08:00–22:00, closed on Saturday (`rules.py:25-29`, `52-59`)
   - R2 length 30–180 minutes, on :00 / :30 (`rules.py:62-65`)
   - R3 no overlap in the same room (`rules.py:70-74`)
   - R4 at most 2 active bookings per student per day (`rules.py:77-79`)
   - R5 group size not above room capacity (`rules.py:82-83`)
9. **Reject**: any error code → `BookingError` (`service.py:56-57`); the CLI prints each message from `MESSAGES` and exits with 2 (`cli.py:75-78`).
10. **Save**: otherwise the booking is appended and the whole list is written back (`service.py:58-59` → `store.py:42-46`, `data/bookings.json`).
11. **Print**: `cli.py:72` prints `Booked: <id> | <room> | <dd/mm HH:MM-HH:MM>`.

## Things worth knowing
- Every save rewrites the whole `bookings.json` file.
- Cancelling does not delete a booking: it sets `cancelled: true` (`service.py:62-69`).
- `free_slots` reuses `validate_booking` and keeps only starts without `OVERLAP` (`service.py:81-99`).
