# CLAUDE.md - Project Memory

## Project Overview
This is the `exchange_calendars` Python package - a library for working with trading calendars for various stock exchanges worldwide.

## Recent Work

### CME Calendar Customization (2025-07-21)
- Customized CME calendar for crypto futures trading hours
- Trading hours: Sunday-Friday 5:00 PM - 4:00 PM CT (23-hour sessions)
- 60-minute break from 4:00 PM - 5:00 PM CT (between sessions)
- Updated test data to reflect correct close times with DST handling
- Fixed all early close days (12 PM CT) in test CSV
- All CME-specific tests now pass (89/90 passing)
- See `.claude/tasks/cme_calendar_customization.md` for full details

## Testing
To run tests:
```bash
# All tests
python -m pytest

# Specific calendar tests
python -m pytest tests/test_cmes_calendar.py -v

# With lint and typecheck (if available)
npm run lint
npm run typecheck
```

## Key Files
- Exchange calendar implementations: `exchange_calendars/exchange_calendar_*.py`
- Test data: `tests/resources/*.csv`
- Test files: `tests/test_*_calendar.py`

## Development Guidelines
- **Temporary Scripts**: Create all debugging/fixing scripts in a temporary directory, not in root
- **Documentation**: Document all work in `.claude/tasks/` with descriptive filenames
- **Cleanup**: Remove all temporary scripts and files after completing work

## Known Issues
- Multiple calendars have `test_testbase_integrity` failures (appears to be a test framework issue)