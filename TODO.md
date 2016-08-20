## pywinauto 0.6.0 release
* [ ] UI Automation API support (WPF, WinForms, Qt, browsers). Available backends: `"native" (default) and "uia"`.
  - [ ] Rename "native" backend to "win32", add more tests for backends.py.
  
  ### Implement wrappers covering all the control types (30% done):
    * [ ] Menu, MenuBar, MenuItem, Separator (?)
    * [ ] Group
    * [x] Button, CheckBox, RadioButton
    * [x] ComboBox
    * [ ] [80% done] Edit
    * [x] Tab, TabItem
    * [x] Slider
    * [x] List, Header, DataItem, ListItem
    * [ ] HeaderItem
    * [ ] Tree, TreeItem
    * [ ] Document
    * [ ] Window (a la DialogWrapper)
    * [ ] ToolBar, Separator (?)
    * [ ] SplitButton
    * [ ] Text
    * [ ] Table
    * [ ] Calendar
    * [ ] Hyperlink
    * [ ] StatusBar
    * [ ] SemanticZoom
    * [ ] ProgressBar
    * [ ] ScrollBar, Thumb (?)
    * [ ] ToolTip
    * [ ] TitleBar, AppBar
    * [ ] Spinner
    * [ ] Image
    * [ ] Pane
    * [ ] Custom (?)

  ### Use all the control patterns
    #### Windows 7/Vista/XP and later (62% done)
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
    * [ ] VirtualizedItem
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

* [x] Application-specific backend switching.
  - `app = Application(backend="uia").start('WpfApplication1.exe')`
* [ ] [80% done] Better PEP-8 compliance.
* [ ] Documentation issues:
  - [ ] Debugging tips and tricks (print_control_identifiers, wrapper_object etc.).
  - [ ] Better index page, supported controls/frameworks, more detailed main example.
  - [ ] Explain 2-level (multilevel?) `WindowSpecification`->wrappers concept ([issue 120](https://github.com/pywinauto/pywinauto/issues/120)).
  - [ ] Enrich the docs for menu ([issue 130](https://github.com/pywinauto/pywinauto/issues/130)).
  - [ ] Explain that menu item is not a wrapper or WindowSpecification object.

### Future big TODOs
* [ ] Review localization testing functionality (matching history) and write examples. [useful link 1](http://www.thinksys.com/blog/key-considerations-in-localization-testing/)
* [ ] Review optional `tests` sub-package and describe it in the blog.
* [ ] [30% done] Write `hooks.py` module and probably related `recorder.py`.
* [ ] Java/Swing support (probably using [python-javabridge](https://github.com/LeeKamentsky/python-javabridge)).