UCR plugins are simply AHK scripts that reside in the `Plugins` folder. A new plugin can easily be created by either starting from scratch or duplicating an existing plugin and altering it as desired.  

There are two types of Plugin - "Core" plugins ship as part of UCR and cover most basic functionality (eg Remapping one IO type to another) and "User" plugins are third-party plugins created by end-users.

`Plugins\Core` contains plugins that ship with UCR. Unless you are trying to improve one of these core plugins, then you should not edit files in here, but they make great templates to use as a basis for your plugin.  
`Plugins\User` is for your custom plugins. When writing a new plugin, place the file in this folder.  

A plugin is simply an AutoHotkey script that lives in one of the Plugin folders.  

##Creating the Class
All of the functionality of a plugin **must** be encapsulated within a class, as in UCR, all plugins run in the same thread, and so share one global namespace.  

Plugin classes must follow a specific template. For example, to create a plugin called `MyPlugin`, you must call the file `MyPlugin.ahk` and the class must be declared like so:

```
class MyPlugin extends _UCR.Classes.Plugin {
	Type := "My Plugin"
	Description := "Does something useful"
}
```

> Important note.  
> **Do Not** use a standard `__New()` Constructor in your class.  

##Mandatory class properties
Your class must implement the following properties:  
###Type
The name of the type of the plugin, eg `"Remapper (Button To Axis)"`

###Description
A description for what your plugin does.  
eg `"Remaps up to four button inputs (eg WSAD, a stick POV hat) to two virtual joystick axes"`

##Mandatory class methods
All plugins must implement the following methods:  

###Init()
The Init() method is your constructor for the class. Use it to add the GuiControls / IOControls that your plugin will need and initialize any variables.  

###KillReferences()
If your class contains any self-references, this class must clear those references.  
Your plugin will still work without this method, but if you delete the plugin, it will not free the memory that it used.  
For example, if in your `Init()` method, you had the line `this.SomeFn := this.MyFunc.Bind(this)` then your KillReferences method should contain `this.SomeFn := ""`

##Optional class methods
###OnActive()
This will be called whenever your plugin becomes Active (eg the user switched to a profile containing your plugin)

###OnInActive()
This will be called whenever your plugin becomes InActive (eg the user switched from a profile containing your plugin)

