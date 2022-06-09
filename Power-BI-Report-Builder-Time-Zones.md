<sub>[Home](./)</sub>

<sub>[Home](./)</sub>

# Current DateTime in EST

## Issue
When a paginated report is posted to a Power BI workspace, DateTime functions return UTC-based results. For example,

`=Now()`
- This will return UTC
- Daylight Savings Time (DST) causes the time between a given time zone and UST to vary
  - Solutions involving simply adding/removing a static number of hours are incorrect

## Solution
Visual Basic functions are needed to solve this issue. This involves adding custom functions.

1. Open Report Properties (right-click in gray area of report)
2. Select Code on the left-side navigation
3. Enter the function:

```
Public Function NowEST As DateTime
    return TimeZoneInfo.ConvertTimeFromUtc(DateTime.UtcNow, TimeZoneInfo.FindSystemTimeZoneById("Eastern Standard Time"))
End Function
```

4. Add the following expression in the report at the desired location:

`=Code.NowEST()`

