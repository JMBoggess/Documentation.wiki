<sub>[Home](./)</sub>

Hierarchies with varying levels are called ragged.

[YouTube: Recursive Groups in Tables](https://www.youtube.com/watch?v=CHbqIsw5X30)

Abbreviated steps are at the bottom.

# Data Structure
For this method, there must be two columns in the dataset:
- Child - the column defining the child nodes (e.g. employees)
- Parent - the parent of the given child (e.g. managers)
  - The Parent value must be present in the Child column
  - These can be any value (e.g. IDs), a third column can be used for display

# Table Grouping
- Bring a table into the report and add the child column (or display column) as the first column
  - If you plan on adding Expand/Collapse levels (see below), leave the first column blank and set the second column to the child/display column
  - For a Matrix, insert a column to the left of the first column (inside the group)
- Subsequent columns can be added as well (e.g. data columns)
- Row Groups > Details > Group Properties (Right click on Details in Row Groups)
  - General: Add a Group expression specifying the Child column (e.g. Employee)
  - Advanced: Select the Parent column for the Recursive parent

# Indenting Child Nodes
The table is now grouped recursively but there is little visual evidence. You can add padding (indentation) to child nodes showing the level or depth of each row in the hierarchy.

- Padding - Select the first column textbox containing the child column details
  - In Properties, expand Padding and change the Left padding to an expression
- Use the Level() function to add additional padding at each row, for example:
  - You may have to include the row-group name in the level function if using a matrix
```
=CStr(2 + (5 * Level())) & "pt"
```

# Level-based Formatting
You can change row or textbox specific properties using the Level() function to apply different formatting based on the level in the hierarchy. Use the Iif() and Switch() statements to apply the desired formatting based on level.

# Expand/Collapse Levels
Instead of showing all levels by default, you can add the ability to "drill" into levels.

- Add a column to the left of the first column
  - If you already left a blank column, use the blank column instead
  - Any format of the first column is automatically applied to this column (e.g. padding)
- Select the details textbox of the new column and name it ToggleBox
- Row Groups: Details - click on the Details under Row Groups to view the properties
- Visibility Properties - these are now visible in the Properties pane
  - Hidden - set to True
  - ToggleItem - set to ToggleBox

## Formatting the Toggle column
- Select the entire column
  - Border Style - None
  - Visibility: Hidden - set to expression `=Not Globals!RenderFormat.IsInteractive`
    - This will hide the column in print view

## Expand the first level by default
If desired, the first level (or any number of levels) can be shown by default when the report renders.

- Row Groups > Details > Visibility > Hidden
  - Change this to an expression: `=Iif(Level("Employee") < 2, False, True)`
- ToggleBox (textbox) > Visibility > InitialToggleState
  - False displays a plus, True displays a minus - this needs to be changed to accurately show the state of the rows
  - Set the expression: `=Iif(Level("Employee") < 1, True, False)`

# Steps
This section provides abbreviated steps while the above provides detailed explanation.

- Insert Matrix
- Set DataSetName of Matrix
- Row textbox (First column, second row - "detail" of row header), select Child column (e.g. Employee)
- Row Groups > "Child" (e.g. Employee) > Group Properties
  - Group on: Child - should already be set (change if different from what will be displayed)
  - Sorting: change if needed
  - Advanced > Recursive Parent > Parent (e.g. Manager)
- Insert column to left of first column - Inside; properties of new textbox (col 1: row 2)
  - Name: ToggleBox
  - Width: 0.25in
  - Visibility > InitialToggleState: `=Iif(Level("Employee") < 1, True, False)`
- Row Groups > "Child" (e.g. Employee) > Group Properties > Visibility
  - Show or hide based on an expression: `=Iif(Level("Employee") < 2, False, True)`
  - Display can be toggled (ToggleItem): `ToggleBox`
- Child Textbox (now Column 2, Row 2)
  - Alignment > Padding > Left (expr): `=CStr(2 + (5 * Level("Employee"))) & "pt")`
  - Width: 1.25in

