<sub>[Home](./)</sub>

# Render Format Name Values
Use the built-in field RenderFormat.Name for formatting reports based on how they are viewed.

| Value | Application |
| --- | --- |
| RPL | Power BI Report Builder (developer's tool) |
| JSONRPL | Power BI Published App |
| EXCELOPENXML | Excel Workbook |
| PDF | Adobe PDF |
| WORDOPENXML | Word Document |
| PPTX | PowerPoint |

# Render Format Is Interactive
The built-in field RenderFormat.IsInteractive is supposed to indicate if the viewing format is interactive. However, the format used when a report is published to a Power BI app shows this as False. Use RenderFormat.Name, as described here, instead.

# Hide Columns
**Not all columns can be hidden**<br />
Right click on a column and choose Column Visibility. Use the following expression:

```
=Iif(Globals!RenderFormat.Name = "RPL" Or Globals!RenderFormat.Name = "JSONRPL",False,True)
```
