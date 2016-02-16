### pywinauto 0.6.0 release
* [ ] UI Automation API support (WPF, WinForms, Qt, browsers). Available backends: `"native"` (default) and `"uia"` (new).
* [ ] Application-specific backend switching.
  - `app = Application(backend="uia").start('WpfApplication1.exe')`
* [ ] Better PEP-8 compliance.

### Future big TODOs
* [ ] Review localization testing functionality (matching history) and write examples. [useful link 1](http://www.thinksys.com/blog/key-considerations-in-localization-testing/)
* [ ] Review optional `tests` sub-package and describe it in the blog.
* [ ] Write `hooks.py` module and probably related `recorder.py`.
* [ ] 