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

# Time Week HBI
This code produces a table for working with a business calendar whose year begins in January. The calendar is characterized by:
- 53rd week added every 6 years (e.g. 2008, 2014, 2020, 2026)
  - Saturday, 1/13/1900 can be used as a starting point
- Week begins on Sunday and ends on Saturday

| PK | Column | Type | Notes |
| --- | --- | --- | --- |
| PK | TWID | int | Time Week ID - universal ID for working with times |
| | TMID | int | Foreign Key to Time_Month (Time Month ID) |
| | Week_Start | date | Beginning of week date (Sunday) |
| | Week_End | date | End of week date (Saturday) |
| | YearWeek | int | 6-digit year-week (format YYYYWW) |
| | Year | int | Year in the calendar |
| | Week | int | HBI Week number |

```sql
with range_start as (
  -- Week Start rows
  select row_number() over(order by Week_Start) as TWID, explode(sequence(date'2000-01-02', date'2049-12-19', interval 1 week)) as Week_Start 
), range_end as (
  -- Week End rows
  select row_number() over(order by Week_End) as TWID, explode(sequence(date'2000-01-08', date'2049-12-25', interval 1 week)) as Week_End 
), twid_range as (
  -- Time Week range (start and end joined)
  select a.TWID, Week_Start, Week_End 
  from range_start as a join range_end as b on a.TWID=b.TWID 
), year_gap as (
  -- Determine number of years since 1900 as two components:
  --   1. Extra_Week_Years - years containing a 53rd week
  --   2. Regular_Years - years with 52 weeks
  -- Also compute for the prior year
  select TWID, Week_Start, Week_End, 
    ceil((year(Week_End) - 1900) / 6) as Extra_Week_Years, 
    ceil((year(Week_End) - 1901) / 6) as Extra_Week_Years_Prior, 
    (year(Week_End) - 1900) - ceil((year(Week_End) - 1900) / 6) as Regular_Years, 
    (year(Week_End) - 1901) - ceil((year(Week_End) - 1901) / 6) as Regular_Years_Prior 
  from twid_range
), first_saturday as (
  -- First Saturday of the year (and the prior year)
  select TWID, Week_Start, Week_End, 
    DateAdd(day, (Regular_Years * 364) + (Extra_Week_Years * 371), date'1900-01-13') :: date as First_Sat, 
    DateAdd(day, (Regular_Years_Prior * 364) + (Extra_Week_Years_Prior * 371), date'1900-01-13') :: date as First_Sat_Prior 
  from year_gap
), year_week as (
  -- HBI Year and Week numbers
  select TWID, Week_Start, Week_End, 
    case when First_Sat > Week_End then year(First_Sat_Prior) else year(First_Sat) end as Year, 
    case when First_Sat > Week_End then datediff(week, First_Sat_Prior, Week_End) else datediff(week, First_Sat, Week_End) end + 1 as Week 
  from first_saturday 
), month_id as (
  -- Lookup table for months
  select Week, month_id 
  from (values (1,1),(2,1),(3,1),(4,1),(5,1),(6,2),(7,2),(8,2),(9,2),(10,3),(11,3),(12,3),(13,3),
    (14,4),(15,4),(16,4),(17,4),(18,4),(19,5),(20,5),(21,5),(22,5),(23,6),(24,6),(25,6),(26,6),
    (27,7),(28,7),(29,7),(30,7),(31,7),(32,8),(33,8),(34,8),(35,8),(36,9),(37,9),(38,9),(39,9),
    (40,10),(41,10),(42,10),(43,10),(44,10),(45,11),(46,11),(47,11),(48,11),(49,12),(50,12),(51,12),(52,12),(53,12)) as x(Week, month_id)
)
SELECT TWID, 
  month_id + ((Year - 2000) * 12) TMID, 
  Week_Start, Week_End, (Year * 100) + year_week.Week as YearWeek, Year, year_week.Week 
from year_week join month_id on year_week.Week=month_id.Week;
```

Example Output
| TWID | TMID | Week_Start | Week_End | YearWeek | Year | Week |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2000-01-02 | 2000-01-08 | 200001 | 2000 | 1 |
| 2 | 1 | 2000-01-09 | 2000-01-15 | 200002 | 2000 | 2 |
| ... | | | | | | |
| 1153 | 265 | 2022-01-30 | 2022-02-05 | 202205 | 2022 | 5 |
| 1154 | 266 | 2022-02-06 | 2022-02-12 | 202206 | 2022 | 6 |

# Time Week Walmart
This code produces a table for working with a business calendar whose year begins in February (Walmart). The calendar is characterized by:
- Week 1 always includes Feb 1
  - 53rd weeks are determined by this rule
- Week begins on Saturday and ends on Friday

| PK | Column | Type | Notes |
| --- | --- | --- | --- |
| PK | TWID | int | Time Week ID - universal ID for working with times |
| | TMID | int | Foreign Key to Time_Month (Time Month ID) |
| | Week_Start | date | Beginning of week date (Sunday) |
| | Week_End | date | End of week date (Saturday) |
| | YearWeek | int | 6-digit year-week (format YYYYWW) |
| | Year | int | Year in Walmart calendar |
| | Week | int | HBI Week number |

```sql
with range_start as (
  -- Week Start rows
  select row_number() over(order by Week_Start) as TWID, explode(sequence(date'2000-01-01', date'2049-12-18', interval 1 week)) as Week_Start 
), range_end as (
  -- Week End rows
  select row_number() over(order by Week_End) as TWID, explode(sequence(date'2000-01-07', date'2049-12-24', interval 1 week)) as Week_End 
), twid_range as (
  -- Time Week range (start and end joined)
  select a.TWID, Week_Start, Week_End 
  from range_start as a join range_end as b on a.TWID=b.TWID 
), feb_first as (
  -- Feb First date for appropriate year
  select TWID, Week_Start, Week_End, 
    case when Week_End < make_date(year(Week_End), 2, 1) then make_date(year(Week_End) - 1, 2, 1) else make_date(year(Week_End), 2, 1) end Feb_First
  from twid_range
), first_friday as (
  -- First Friday of the Walmart year
  select TWID, Week_Start, Week_End, 
    DateAdd(day, 6 - case when dayofweek(Feb_First) = 7 then 0 else dayofweek(Feb_First) end, Feb_First) :: date as First_Friday 
  from feb_first
), year_week as (
  -- HBI Year and Week numbers
  select TWID, Week_Start, Week_End, year(First_Friday) as Year, datediff(week, First_Friday, Week_End) + 1 as Week 
  from first_friday
), month_id as (
  -- Lookup table for months
  select Week, month_id 
  from (values (1,1),(2,1),(3,1),(4,1),(5,2),(6,2),(7,2),(8,2),(9,2),(10,3),(11,3),(12,3),(13,3),
    (14,4),(15,4),(16,4),(17,4),(18,5),(19,5),(20,5),(21,5),(22,5),(23,6),(24,6),(25,6),(26,6),
    (27,7),(28,7),(29,7),(30,7),(31,8),(32,8),(33,8),(34,8),(35,8),(36,9),(37,9),(38,9),(39,9),
    (40,10),(41,10),(42,10),(43,10),(44,11),(45,11),(46,11),(47,11),(48,11),(49,12),(50,12),(51,12),(52,12),(53,12)) as x(Week, month_id)
)
select TWID, case when Year = 1999 then 1 else (Year - 2000) * 12 + month_id + 1 end as TMID, 
  Week_Start, Week_End, (Year * 100) + year_week.Week as YearWeek, Year, year_week.Week 
from year_week join month_id on year_week.Week=month_id.Week;
```

Example Output
| TWID | TMID | Week_Start | Week_End | YearWeek | Year | Week |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2000-01-01 | 2000-01-07 | 199949 | 1999 | 49 |
| 2 | 1 | 2000-01-08 | 2000-01-14 | 199950 | 1999 | 50 |
| ... | | | | | | |
| 1153 | 266 | 2022-01-29 | 2022-02-04 | 202201 | 2022 | 1 |
| 1154 | 266 | 2022-02-05 | 2022-02-11 | 202202 | 2022 | 2 |

