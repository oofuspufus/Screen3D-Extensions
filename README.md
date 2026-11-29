# Screen3D-Extensions
An addon to an existing module, Screen3D.


## Credits & Requirements
This is an unofficial extension addon for **[Screen3D](https://github.com/CatGuyMoment/Screen3D/)** and requires the original module to work.

* **Original Screen3D Creators:** [Blaise](https://github.com/ToriumSlurs) & [yqat](https://github.com/CatGuyMoment)
* **Screen3D Extensions Author:** [OofusPufus](https://github.com/oofuspufus)



## Additions:
* **Screen3D has received new functions:**
* GetAllComp3D(fresh : boolean?) -> returns a table with all the GUIObjects having a component3D assigned to them. Writing GetAllComp3D(true) will overwrite the Internal table containing all the Component3D and their values. Use GetAllComp3D(false) or GetAllComp3D() if you don't need to overwrite any values.
* EnableAll(customtable : {component3D}?) -> Enables every Component3D for 3D Rendering from an internal table or a custom table/container. Use EnableAll() to enable 3D Rendering of every Component3D inside the internal table and use EnableAll(customtable) if you need to enable 3D Rendering of every Component3D in a Custom table/container.
* DisableAll(customtable : {component3D}?) -> Same as EnableAll() but now disables 3D Rendering. Use DisableAll() to disable 3D Rendering of every Component3D inside the internal table and use DisableAll(customtable) if you need to disable 3D Rendering of every Component3D in a Custom table/container.
* GetAllAndEnableComp3D(fresh : boolean?) -> Returns a table containing component3D BUT now also enables all of them with use of only one function call. Fresh overwrites the internal table with freshly created Component3D, discarding the old values.
* **Component3D has received new functions:**
* ChangeZIndex(zIndex : number) -> Changes the display order of the Component3D. The default value of zIndex is 1.
