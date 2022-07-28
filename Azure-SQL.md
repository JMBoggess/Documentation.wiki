<sub>[Home](./)</sub>

# Azure SQL

## Querying DBFS
The Databricks File System (DBFS) can be queried directly using SQL.

```sql
select * from delta.`\mnt\path\archive\` limit 10;
```

The above would query files stored using delta storage.
- Note: Enclose the path with the grave accent not single quotation marks
