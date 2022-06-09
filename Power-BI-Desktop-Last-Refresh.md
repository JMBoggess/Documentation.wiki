<sub>[Home](./)</sub>

# Last Refresh Visual
A common need is to display a timestamp of the last time the dataset was refreshed. When a Power BI report is published to the workspace or app (i.e. "cloud"), "local" time functions return UTC. In essence, it is not possible to infer the user's time zone. As a best practice, convert all times from UTC to EST and include an indication in the report of the time zone.

## Table Query
Create a new blank query, go to the Advanced Editor and past the following:

```
let
    CurrYear = Date.Year(DateTime.LocalNow()), 
    SummerTime = Date.StartOfWeek( #date(CurrYear, 3, 14), Day.Sunday),
    WinterTime = Date.StartOfWeek( #date(CurrYear, 11, 7), Day.Sunday),
    CurrentDateTime = DateTimeZone.RemoveZone( DateTimeZone.UtcNow() ),
    TimeShiftFromUtc = if CurrentDateTime < SummerTime & #time(1, 0, 0) or CurrentDateTime > WinterTime & #time(1, 0, 0) then -5 else -4,
    TimeStamp = DateTimeZone.SwitchZone( DateTimeZone.UtcNow(), TimeShiftFromUtc, 0),
    #"Converted to Table" = #table(type table[Data Last Refreshed=datetimezone], {{TimeStamp}})
in
    #"Converted to Table"
```