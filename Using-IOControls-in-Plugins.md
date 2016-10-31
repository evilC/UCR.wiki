UCR allows the plugin author to easily add custom GuiControls which allow the end-user to configure the Inputs and Outputs of a plugin. These are known as IOControls.  

Each IOControl is used to allow selection of a specific kind of IO - for example an InputButton IOControl allows the end-user to select an Input Button (Keyboard keys, Mouse buttons, Joystick buttons, Joystick Hat directions), while an OutputAxis IOControl allows an end-user to select a Virtual Joystick and Axis.  

When defining a IOControl in a plugin, the plugin author can specify callbacks which get called when the end-user changed the binding or (For Input IOControls) the Input changed state due to end-user interaction.  

Output IOControls also have methods that can be called which send the output that the end-user bound to them.  

UCR allows the Plugin Author to add normal AHK GuiControls (eg EditBoxes, CheckBoxes etc) but have them store their contents between runs.
It also provides a handy mechanism for getting notification when the user changes the contents of the GuiControl.  

These GuiControls are generally used to allow the end-user to tweak various aspects of the plugin - eg an EditBox might be used to allow the user to type in a number which dictates how quickly a rapid-fire plugin sends output when the input is held.  

##Adding an Input IOControl
Place a line like the following in your plugin's `Init()` method.  
`this.AddControl(ControlType, ControlName, ChangeValueCallback, ChangeStateCallback, Options)`  

eg
```
this.AddControl("InputButton", "IB1", 0, this.InputChangedState.Bind(this), "xm w300")
```

##Adding an Output IOControl
Place a line like the following in your plugin's `Init()` method.  
`this.AddControl(ControlType, ControlName, ChangeValueCallback, Options)`  

eg
```
this.AddControl("OutputButton", "OB1", 0, "xm w300") ; Callbacks are pretty useless for Outputs
```

Parameter | Purpose
--- | ---
ControlType | The type of the IOControl. This should be one of the supported IOControl types - InputButton, OutputButton, InputAxis, OutputAxis, InputDelta
ControlName | The name that you wish the control to be known as. 
ChangeValueCallback | A bound function callback that gets executed whenever the GuiControl's contents change. This is identical in function to the ChangeValueCallback parameter for standard GuiControls. It is probably unlikely that you would need this callback for IOControls, so you can just pass 0 to disable it.
ChangeStateCallback | A bound function callback that gets executed whenever the user changes the state of the input bound to the control.

##BindControl ChangeStateCallback callbacks
The function will be passed the new state of the control in a similar way to Standard GuiControls.  
For button types - 1 for press, 0 for release.  
For axis types - the new value for the axis, in the range 0...100.  
eg (This would be all you would need to do to implement a ButtonToButton plugin)
```
Init(){
	this.AddControl("InputButton", "IB1", 0, this.InputChangedState.Bind(this), "xm w300")
	this.AddControl("OutputButton", "OB1", 0, 0, "xm w300") ; Callbacks are pretty useless for Outputs
}

; Input IB1 changed state
InputChangedState(state){
	this.GuiControls.OB1.SetState(state)	; Map the input to the output
}
```
Obviously, this only really serves any use for Input types, not Output types.

##BindControl Methods
When created, the BindControl class will be added to the `GuiControls` object and be accessible via `this.GuiControls.<ControlName>` eg `this.GuiControls.IB1` 

###Get() 
To get the state of an input, use the `.Get()` method, eg `this.GuiControls.IB1.Get()`  

###Set()
To set the state of an Output GuiControl, use the `.Set()` method, eg `this.GuiControls.OB1.Set(1)`  