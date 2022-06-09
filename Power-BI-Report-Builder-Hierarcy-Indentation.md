<sub>[Home](./)</sub>

# Adding Indentation for a Hierarchy

```
=Replace(Space(3*(Fields!NodeLevel.Value - 1))," ", " ") & Fields!Node_Text.Value
```
- The second space is: Alt (hold) + 0160
  - This is a non-truncating space ASCII character
- In SQL, use CHAR(160) to produce the same space

## Space Function
Use this function to insert a variable number of spaces based on a field such as levels in a hierarchy.

## Replace Function
Leading spaces are truncated when published to a Power BI Workspace or App. To get around this, a non-truncating space must be inserted.
- The last space " " in the method call should be added by holding Alt+0160
- I tried using the StrDup function with the non-truncating space but that resulted in a formula error when attempting to view the report
