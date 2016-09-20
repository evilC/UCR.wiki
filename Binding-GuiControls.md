# Binding GuiControls
UCR allows the plugin author to easily add custom GuiControls which allow the end-user to configure the Inputs and Outputs of a plugin.  

Each GuiControl is used to allow selection of a specific kind of IO - for example an InputButton GuiControl allows the end-user to select an Input Button (Keyboard keys, Mouse buttons, Joystick buttons, Joystick Hat directions), while an OutputAxis GuiControl allows an end-user to select a Virtual Joystick and Axis.  

When defining a Binding GuiControl in a plugin, the plugin author can specify callbacks which get called when the end-user changed the binding or (For Input GuiControls) the Input changed state due to end-user interaction.  

Output GuiControls also have methods that can be called which send the output that the end-user bound to them.  