### pywinauto 0.6.0 release
* [ ] [60% done] UI Automation API support (WPF, WinForms, Qt, browsers). Available backends: `"native" (default) and "uia"`.
  - [ ] Rename "native" backend to "win32", add more tests for backends.py.
  - [ ] Implement MenuWrapper for UIA.
  - [ ] Implement the rest of wrappers covering the number of control types:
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
    * [ ] Window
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