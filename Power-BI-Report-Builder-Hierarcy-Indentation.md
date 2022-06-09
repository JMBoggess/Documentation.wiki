<sub>[Home](./)</sub>

# Adding Indentation for a Hierarchy

```
=Replace(Space(3*(Fields!NodeLevel.Value - 1))," ", " ") & Fields!Node_Text.Value
```
- The second space is: Alt (hold) + 0160
  - This is a non-truncating space ASCII character
- In SQL, use CHAR(160) to produce the same space