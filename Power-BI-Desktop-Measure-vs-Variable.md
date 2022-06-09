<sub>[Home](./)</sub>

# Measure vs. Variable
Consider the following:
```
Measure Name = 
var volume = 
    SWITCH(SELECTEDVALUE(LUnitOfMeasure[Unit of Measure]),
        "Dollars", SUM(FactAttrbiute[Dollars_TY]), 
        "Packages", SUM(FactAttribute[Packages_TY]),
        BLANK()
    )

RETURN CALCULATE(volume, ALL(FactAttribute[Retailer]))
```
It would appear one would receive back either Dollars or Packages for all Retailers. This is not, however, the behavior that occurs. Since the SUM calculation is performed in the variable "volume" the ALL filter is not applied until after the number is summed. Thus the filter does not function as expected.

To correct this, a separate measure must be created:
```
Volume = 
    SWITCH(SELECTEDVALUE(LUnitOfMeasure[Unit of Measure]),
        "Dollars", SUM(FactAttrbiute[Dollars_TY]), 
        "Packages", SUM(FactAttribute[Packages_TY]),
        BLANK()
    )
```
The "Volume" measure can then be used as expected:
```
Measure Name = CALCULATE([Volume], ALL(FactAttribute[Retailer]))
```
The ALL filter is now applied _while_ the SUM is being calculated.