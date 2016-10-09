## pywinauto 0.6.0 release
* [ ] UI Automation API support (WPF, WinForms, Qt, browsers). Available backends: `"win32" (default) and "uia"`.
  - [x] Rename "native" backend to "win32", add more tests for backend.py.
* [x] Application-specific backend switching.
  - `app = Application(backend="uia").start('WpfApplication1.exe')`
* [ ] [80% done] Better PEP-8 compliance.
* [ ] Documentation issues:
  - [ ] Debugging tips and tricks (print_control_identifiers, wrapper_object etc.).
  - [ ] Better index page, supported controls/frameworks, more detailed main example.
  - [ ] Explain 2-level (multilevel?) `WindowSpecification`->wrappers concept ([issue 120](https://github.com/pywinauto/pywinauto/issues/120)).
  - [x] Enrich the docs for menu ([issue 130](https://github.com/pywinauto/pywinauto/issues/130)).
  - [ ] Explain that native menu item is not a wrapper or WindowSpecification object.

  [Control Types to Patterns matrix at MSDN](https://msdn.microsoft.com/en-us/library/ms750574.aspx).
  
  ### Implement wrappers covering all the control types:
    * [x] Menu, MenuBar, MenuItem
    * [x] Button, CheckBox, RadioButton
    * [x] ComboBox (except multi-selection)
    * [x] Edit
    * [x] Tab, TabItem
    * [x] Slider
    * [x] List, Header, DataItem, ListItem
    * [ ] Tree, TreeItem
    * [x] ToolBar
    * [ ] Table
    * [x] ToolTip
    * [ ] StatusBar, ProgressBar
    * [ ] HeaderItem
    * [ ] Document
    * [ ] Window (a la DialogWrapper)
    * [ ] Calendar, Group, Hyperlink, SemanticZoom, ScrollBar, Thumb (?), SplitButton
    * [ ] TitleBar, AppBar, Spinner
    * [ ] Text, Image, Pane, Custom (?)

  ### Use all the control patterns
    * [ ] Dock
    * [x] ExpandCollapse
    * [x] GridItem
    * [x] Grid
    * [x] Invoke
    * [ ] ItemContainer
    * [ ] LegacyIAccessible (?)
    * [ ] MulipleView
    * [x] RangeValue
    * [ ] ScrollItem
    * [ ] Scroll
    * [x] SelectionItem
    * [x] Selection
    * [ ] SynchronizedInput
    * [x] TableItem
    * [x] Table
    * [x] Text
    * [x] Toggle
    * [x] VirtualizedItem
    * [x] Value
    * [x] Window
    
    #### Windows 8 and later
    * [ ] Annotation
    * [ ] Drag
    * [ ] Drop
    * [ ] ObjectModel
    * [ ] Spreadsheet
    * [ ] SpreadsheetItem
    * [ ] Styles
    * [ ] TextChild
    * [ ] TextV2
    * [ ] TransformV2
    
    #### Windows 8.1 and later
    * [ ] TextEdit
    
    #### Windows 10 and later
    * [ ] CustomNavigation


### Future big TODOs
* [ ] Review localization testing functionality (matching history) and write examples. [useful link 1](http://www.thinksys.com/blog/key-considerations-in-localization-testing/)
* [ ] Review optional `tests` sub-package and describe it in the docs/blog; maybe add some more tests.
* [ ] [30% done] Write `hooks.py` module and probably related `recorder.py`.
* [ ] Java Swing/AWT support (probably using [python-javabridge](https://github.com/LeeKamentsky/python-javabridge) or [JPype](https://github.com/originell/jpype)).