<sub>[Home](./) > Azure > SQL</sub>

# Functions

## Explode and Sequence: Create rows from a sequence
- Databricks documentation
  - [Explode](https://docs.databricks.com/spark/latest/spark-sql/language-manual/functions/explode.html)
  - [Sequence](https://docs.databricks.com/spark/latest/spark-sql/language-manual/functions/sequence.html)

Example: create a table with a range of dates
```sql
select explode(sequence(date'2000-01-01', date'2049-12-25', interval 1 day)) as Daily;
```
| Daily |
| --- |
| 2000-01-01 |
| 2000-01-02 |
| ... |
| 2049-12-24 |
| 2049-12-25 |

Example: create a table from a range of values
```sql
select explode(sequence(1, 3)) as ID;
```
| ID |
| --- |
| 1 |
| 2 |
| 3 |
