# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **literate programming** project written in CWEB (C + TeX). The single source of truth is `sunrise.w`, which is simultaneously documentation and code. All `.c`, `.h`, and `.tex` files are generated artifacts — edit only `sunrise.w`.

The program calculates sunrise, sunset, and total sunshine duration using the NOAA Solar Calculator algorithm for any latitude/longitude/date, with support for Pacific, Alaska, and UTC timezones including automatic DST adjustment.

## Build System

CWEB tools (`ctangle`, `cweave`, `pdftex`) run inside Docker. The Docker image is `evansjr/cweb:latest`.

```bash
# Ensure Docker is running first
./check_docker.sh

# Full build: extract C, compile executable, generate PDF docs
make all

# Individual targets
make code   # Run ctangle to extract sunrise.c and sunrise.h from sunrise.w
make exe    # Compile sunrise.c → sunrise executable (uses local cc)
make doc    # Run cweave + pdftex twice to produce sunrise.pdf
make ios    # Build the iPhone app for the simulator (needs Xcode)

# Install the executable into /usr/local/bin (root-owned, so use sudo)
sudo make install   # Override location with: make install PREFIX=/some/dir

# Clean generated files (keeps PDF)
make clean

# Clean everything including PDF
make cleanall
```

The PDF requires two `pdftex` passes because of the cross-reference system (`\pageref` for glossary links).

## Running the Program

```bash
./sunrise <latitude> <longitude> <year> <month> <day> [timezone]
```

- Timezone: `P` = Pacific (default), `A` = Alaska, `U` = UTC
- DST is determined automatically from the date

```bash
# San Diego, CA example
./sunrise 32.7157 -117.1611 2026 1 31 P

# Anchorage, AK example
./sunrise 61.2181 -149.9003 2026 2 3 A
```

Helper scripts: `run_sandiego.sh` (fixed dates), `run_sandiego_to_solstice.sh` (date range loop).

## CWEB Workflow

CWEB interleaves documentation (plain TeX prose) and C code in named sections called "chunks" using `@<chunk name@>` syntax.

- `@*` — starts a starred section (major heading)
- `@` — starts a minor section
- `@<chunk name@>=` — defines a chunk
- `@<chunk name@>@;` — references/expands a chunk
- `@c` — top-level C code section
- `@^term@>` — adds term to the index

**Key workflow rule:** After modifying `sunrise.w`, always regenerate `sunrise.c` and `sunrise.h` with `make code` before compiling with `make exe` or building the iPhone app.

## Architecture

All logic lives in `sunrise.w` in this order (as assembled by ctangle):

1. **Header files** — standard C includes, plus the generated `sunrise.h`
2. **Global constants** — `PI`, `ZENITH` (90.833°), timezone offsets/flags
3. **Main program** — argument parsing, timezone selection, output; left out when `SUNRISE_NO_MAIN` is defined
4. **Function implementations** (in order):
   - `calculate_julian_day` — converts calendar date to Julian Day Number
   - `day_of_year` — handles leap years
   - `calculate_sun_times` — orchestrates sunrise/sunset calculation
   - `calculate_time_utc` — core NOAA algorithm (broken into sub-chunks)
   - `get_timezone_offset` — returns UTC offset based on `selected_timezone` + `is_dst` globals
   - `utc_to_local_time` — applies offset, handles midnight crossing
   - `calculate_total_sunshine` — difference between sunset and sunrise in hours
   - `compute_sun_report` — sets the timezone and DST globals and gathers every reported value; the entry point for both `main` and the iPhone app
   - `get_day_of_week` — Zeller's congruence
   - `is_daylight_saving_time` — US DST rules (second Sun of March → first Sun of November)

The `calculate_time_utc` function uses sequential named chunks for each step of the NOAA algorithm: solar mean longitude → mean anomaly → eccentricity → equation of center → true longitude/right ascension → solar declination → equation of time → hour angle → final UTC time.

`sunrise.h` is a second `ctangle` output holding the **type definitions** (`SunTime`, `SunTimes`, `SunTimesSet`, `SunReport`) and **function prototypes**.

Global mutable state: `selected_timezone` (char) and `is_dst` (int) are set in `compute_sun_report` and read by `get_timezone_offset`.

## iPhone App

`ios/Sunrise.xcodeproj` is a SwiftUI app. It compiles the generated `../sunrise.c` with `SUNRISE_NO_MAIN` defined and imports `../sunrise.h` through a bridging header, so run `make code` before opening it in Xcode. All calculations stay in `sunrise.w`.

The Swift files in `ios/Sunrise` are edited directly, because `ctangle` and `cweave` parse their input as C:
- `SunCalculator.swift` — calls `compute_sun_report` and formats the results like the command-line program
- `ContentView.swift` — the form: coordinates, places, date, timezone, results
- `LocationProvider.swift` — one-shot Core Location request for "Use My Location"

To run on a real iPhone, choose a Development Team under Signing & Capabilities in Xcode.

## Docker Helper

`cweb.sh` provides a command-line interface to the Docker container:
```bash
./cweb.sh ctangle sunrise.w   # Extract C code
./cweb.sh cweave sunrise.w    # Generate TeX
./cweb.sh shell               # Interactive shell in container
./cweb.sh build               # Rebuild Docker image
```
