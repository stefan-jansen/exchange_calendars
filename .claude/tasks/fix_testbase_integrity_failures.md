# Fix test_testbase_integrity Failures Across Multiple Calendars

## Date: 2025-07-21

### Issue Description
Multiple calendar tests were failing with the error:
```
RuntimeError: fixture 'name' should not be overriden!
```

This affected numerous calendars including AIXK, ASEX, XAMS, BVMF, and many others.

### Root Cause
The `test_testbase_integrity` method in `ExchangeCalendarTestBase` was comparing pytest fixture objects directly. When pytest wraps fixtures in `FixtureFunctionDefinition` objects, it creates different wrapper objects even when they point to the same underlying function. This caused the comparison to fail even though the fixtures weren't actually overridden.

### Solution
Modified the comparison logic in `test_testbase_integrity` to:
1. Check if both attributes have a `__wrapped__` attribute (indicating pytest fixtures)
2. If so, compare the wrapped functions using `is` to check if they're the same object
3. Otherwise, fall back to direct comparison

### Code Change
In `tests/test_exchange_calendar.py`, the test method was updated to properly handle pytest fixture comparisons:

```python
# For pytest fixtures, compare the wrapped functions
if hasattr(cls_attr, '__wrapped__') and hasattr(base_attr, '__wrapped__'):
    if cls_attr.__wrapped__ is not base_attr.__wrapped__:
        raise RuntimeError(f"fixture '{fixture}' should not be overriden!")
elif cls_attr != base_attr:
    raise RuntimeError(f"fixture '{fixture}' should not be overriden!")
```

### Result
- Fixed the common test framework issue affecting 60+ calendar tests
- All `test_testbase_integrity` tests now pass
- No calendar-specific changes were needed
