<sub>[Home](./) > Azure > SQL</sub>

# Time Calendars
A common database need is the ability to represent a business calendar as a table. The following is SQL code I developed in Azure for creating a series of Time tables. These are specific to the needs of: 1) HBI - a business working from a Jan-Dec calendar and 2) the Walmart fiscal calendar - Feb-Jan calendar.

## TWID and TMID
These stand for "Time Week ID" and "Time Month ID" respectively. The purpose of these was to simplify working with time and shifting. For example, if a the starting week is 202202 (YYYYWW: week 2 in 2022), what is 4 week's prior? It would be 202151 (or Week 51 and 52 of 2021 and weeks 1 and 2 of 2022). Using a six-digit number (YYYYWW), you cannot simply subtract 3 (202202 - 3 = 202199). By converting all week's to "Time Week IDs" (a continuous number), you can perform simple subtraction and then use the tables to look up the corresponding business calendar week.

# Time Day
The following code produces a table ranging from 1/1/2000 to 12/25/2049 with the following structure:

| PK | Column | Type | Notes |
| --- | --- | --- | --- |
| PK | Daily | Date | Day |
| | TWID_Saturday | int | Foreign Key to Time_Week.TWID ("Time Week ID") - where week starts on Saturday (e.g. Walmart Weeks) |
| | TWID_Sunday | int | Foreign Key to Time_Week.TWID ("Time Week ID") - where week starts on Sunday (e.g. HBI Weeks) |
| | DOW_Saturday | int | Day of Week starting Saturday (Saturday = 1, Sunday = 2, ... Friday = 7) | 
| | DOW_Sunday | int | Day of Week starting Sunday (Sunday = 1, Monday = 2, ... Saturday = 7) |

SQL:<br />
```sql
with daterange as (
  select explode(sequence(date'2000-01-01', date'2049-12-25', interval 1 day)) as Daily 
), dow as (
  select Daily, case dayofweek(Daily) when 7 then 1 else dayofweek(daily) + 1 end as DOW_Saturday, dayofweek(Daily) as DOW_Sunday from daterange 
)
select Daily, (row_number() over(order by Daily) + 6) div 7 as TWID_Saturday, 
  (row_number() over(order by Daily) + 5) div 7 as TWID_Sunday, 
  DOW_Saturday, DOW_Sunday 
from dow;
```

Example Output
| Daily | TWID_Saturday | TWID_Sunday | DOW_Saturday | DOW_Sunday |
| --- | --- | --- | --- | --- |
| 1/1/2000 | 1 | 0 | 1 | 7 |
| 1/2/2000 | 1 | 1 | 2 | 1 |
| 1/3/2000 | 1 | 1 | 3 | 2 |
| ... | | | | |
| 2/5/2022 | 1154 | 1153 | 1 | 7 |
| 2/6/2022 | 1154 | 1154 | 2 | 1 |
| 2/7/2022 | 1154 | 1154 | 3 | 2 |

