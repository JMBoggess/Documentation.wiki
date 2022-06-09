<sub>[Home](./)</sub>

# Conditional Aggregates in Matrix
You can create conditional aggregates by nesting an IIF() statement within the aggregate. Such as:

`=SUM(IIF(Condition=True, Fields!col.Value, 0))`

I found, however, this does not work in some instances within a matrix. Specifically on subtotal rows/cols. To correct, nest the IIF statement in a VAL function.

`=SUM(VAL(IIF(Condition=True, Fields!col.Value, 0)))`

Solution found at this [blog post](http://pmugleston.blogspot.com/2011/08/ssrs-sum-if.html)
- Basically, for some reason Report Builder doesn't recognize the result of the IIF statement as numeric
- Val forces the result to be interpreted as a number

## Val vs CDec/CDbl
Aggregate functions like Sum return either a Decimal or Double datatype depending on the input. When using SQL Server as the data source, I have found these functions return Decimal types.  Double, however, is the default. This can cause issues when using VB Code as the data type sent to a function may be either decimal or double. CDec can be used in place of Val as one potential work around.

References
- [Calculations](Report_Builder_Calculations)
- [Microsoft Docs: Sum Function](https://docs.microsoft.com/en-us/sql/reporting-services/report-design/report-builder-functions-sum-function?view=sql-server-ver15)