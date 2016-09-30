UCR allows the Plugin Author to add normal AHK GuiControls (eg EditBoxes, CheckBoxes etc) but have them store their contents between runs.
It also provides a handy mechanism for getting notification when the user changes the contents of the GuiControl.  

These GuiControls are generally used to allow the end-user to tweak various aspects of the plugin - eg an EditBox might be used to allow the user to type in a number which dictates how quickly a rapid-fire plugin sends output when the input is held.  

##Adding a Standard GuiControl

`this.AddControl(ControlType, ControlName, ChangeValueCallback, Options)`  

eg `this.AddControl("Edit", "MyEdit", this.MyEditChanged.Bind(this), "xm w300")`  

Parameter | Purpose
--- | ---
ControlType | The type of the GuiControl. This should be one of the [AHK Control Names](https://autohotkey.com/docs/commands/Gui.htm#Add) eg `Edit` or `CheckBox`
ControlName | The name that you wish the control to be known as. 
ChangeValueCallback | A bound function callback that gets executed whenever the GuiControl's contents change. This is basically the same as a "g-label".
Options | This is the same as the standard AHK option strings used to configure GuiControls and is generally used to configure positioning and size.  **Do Not** pass a `hwnd` option or any g-labels or v-labels