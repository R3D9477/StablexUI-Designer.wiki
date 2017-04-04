#### Top Menu
* Make a new GUI<br/>![New GUI](https://github.com/r3d9u11/StablexUI-Designer/blob/master/StablexUI-Designer/Assets/graphics/tools/new.png)
* Load existing GUI from XML-file<br/>![Load GUI](https://github.com/r3d9u11/StablexUI-Designer/blob/master/StablexUI-Designer/Assets/graphics/tools/load.png)
* Save current GUI to XML-file<br/>![Save GUI](https://github.com/r3d9u11/StablexUI-Designer/blob/master/StablexUI-Designer/Assets/graphics/tools/save.png)

#### Tab: Project
* Main Info<br/>![Main Info](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabProject/tabProject_1.png)
  * Current GUI Name - the name of the current root widget
  * Parent - the path to xml-file of parent gui (if flag "autoregistration" is checked,then xml-tag of current gui will be inserted at parent xml-node automatically)
  * OpenFL/Lime project - the path to xml-file of current openfl/lime project
* Sources<br/>![Sources](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabProject/tabProject_2.png)<br/>There can be set actions with sources of custom widgets
  * nothing - nothing to do
  * add sources dir to project - will inserted instruction `<source path="path/to/wgt/src"/>` into your current openfl/lime project
  * copy sources to spec directory - will copied sources of widgets into selected directory
  * make instance - the flag that talk to need make an instance-file of GUI (to easy access to widgets from project's sources); and select needed template of instance-file from dropdown list
  * instance file - the path to resultant instance-file (better if it will be placed in one directory with Main.hx)
  * instance function - the full name of the instance-function (it will be called in macro-time, see [StablexUI docs](http://ui.stablex.ru/doc/#manual/12_XML_based_classes.html) for more information)
* Presets(Defaults)<br/>![Presets(Defaults)](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabProject/tabProject_3.png)<br/>
  * StablexUI-Designer using [Presets (Defaults)](http://ui.stablex.ru/doc/#manual/07_Presets(Defaults).html) as GUI-theme
  * all colors, borders, textures and etc. are defined in presets
  * you can change available presets on the fly and prewivew result
  * also flag "Embed assets..." will talk, that needed to insert coincident instructions into current openfl/lime project automatically
* Grid<br/>![Grid](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabProject/tabProject_4.png)

#### Tab: Designer
* "Select" and "Delete" mode<br/>!["Select" and "Delete" mode](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabDesigner/tabDesigner_1.png)
* Groups of Widgets<br/>![Widget Groups](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabDesigner/tabDesigner_2.png)
* Widgets of Selected Group<br/>![Widgets of Selected Group](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabDesigner/tabDesigner_3.png)
* Widgets of Selected Group<br/>![Working Area](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabDesigner/tabDesigner_4.png)
* Widgets of Working Area<br/>![Widgets of Working Area](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabDesigner/tabDesigner_5.png)
* Propertoies List of Selected Widget<br/>![Property Builder](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabDesigner/tabDesigner_7.png)

#### Tab: Xml
* XML Editor<br/>![XML Editor](https://github.com/r3d9u11/StablexUI-Designer/blob/master/wiki/tabXml/tabXml_1.png)