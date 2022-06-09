<sub>[Home](./)</sub>

# Calculations

## Division and Percent Changes
The IIF() statement always evaluates both the true and false arguments. As a result, a IIF will return an error if either true or false arguments results in an error. Consider the following:

```
=IIF(IsNothing(Fields!LY.Value) Or Fields!LY.Value = 0, Nothing, TY / LY - 1)
```

This will result in `#Error` being displayed when LY is null or 0.  This is because the false argument `TY / LY - 1` is still evaluated and results in an error.

### Solution
One method to avoid this issue is to add Visual Basic code to the report to perform the desired calculation. To add Code, right-click in the report area in design view and choose Report Properties. Then switch to the Code screen in the dialog box.  Here are two methods I have found are commonly used to avoid the above scenario.

```VB
Public Function Divide(ByVal num As Double, ByVal den As Double) As Double?
   If den = 0 Then
      Return Nothing
   Else
      Return num / den
   End If
End Function

Public Function PercChg(ByVal curr as Double, ByVal prior as Double) As Double?
   If prior = 0 THEN
      Return Nothing
   Else
      Return curr / prior - 1
   End If
End Function
```

Notes
- The question mark after the type `Double?` indicates the value is nullable
  - This allows the `Return Nothing` to return a null
  - Otherwise, `Nothing` will return the default for the data type (0 for numeric values)
- Call the method in an expression using the syntax `Code.[name of function]()`
  - For example, `=Code.Divide(Fields!Booked.Value, Fields!OPC.Value)`