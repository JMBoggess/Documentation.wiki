<sub>[Home](./)</sub>

# C# Windows Forms Setup
Common steps taken when setting up a Windows Forms app.

## Child Icon Display Issue
When using mdi containers, showing a child form will cause undesired shifting in menu items due to icon display of the child form. Setting the icon display property to no/none, does not, however, correct this. Instead, capture the ItemAdded event of the menu on the parent form and add the following code:

```C#
// Menu - Item Added (handles Icon displayed when child form is loaded)
private void msMain_ItemAdded(object sender, ToolStripItemEventArgs e)
{
    if (e.Item.Text.Equals(""))
        e.Item.Image = null;
}
```

## Load Single Instance of Child Form
Calling the `show` function of a form will instantiate a new instance of the form. Often you want to allow a user to select menu items to switch or load forms. When the user clicks on a menu item, code must first determine if an instance of the form already exists. If it does, this instance should be made active, otherwise, the form should be instantiated.

```C#
/// <summary>
/// Searches for an existing instance of the desired form, if found it is displayed
/// <summary>
/// <param name="strForm">Name of form to search for</param>
/// <returns>Boolean indicating if the form already exists</returns>
private bool Load_Form(string strForm)
{
    bool bolFound = false;
    foreach (Form frm in this.MdiChildren)
        {
            if (frm.Name.Equals(strForm))
            {
                frm.Activate();
                bolFound = true;
            }
    }
    return bolFound;
}

// Example menu item click event handler
private void menuitem_Click(object sender, EventArgs e)
{
    if (!Load_Form("FormName"))
    {
        FormName frm = new FormName()
        {
            MdiParent = this,
            WindowState = FormWindowState.Maximized
        };
        frm.Show();
    }
}
```