### pywinauto 0.6.0 release
* [ ] 1) Make `BaseWrapper` abstract class.
* [ ] 2) Create many UIA wrappers for every control type.
  - [ ] 2.1) Checkable & button controls like check boxes, radio buttons, buttons, group boxes etc.
  - [ ] 2.2) Plain list controls like list boxes and list views.
* [ ] 3) [Vasily] Avoid `__new__` method duplication in HwndWrapper, UIAWrapper & BaseWrapper.
* [x] 4) [Vasily] Rewrite `__getattr__` to `__getattribute__` for new-style classes.
* [ ] 5) Make most of the code PEP-8 complaint. Old native methods should have non-PEP-8 aliases for compatibility reasons.
* [ ] 6) Make backend switching application-specific, not global. Expected result: `app = Application(backend="uia").start('WpfApplication1.exe')`.

### Future big TODOs
* [ ] Review localization testing functionality (matching history) and write examples. [useful link 1](http://www.thinksys.com/blog/key-considerations-in-localization-testing/)
* [ ] Review optional `tests` sub-package and describe it in the blog.
* [ ] Write `hooks.py` module and probably related `recorder.py`.
* [ ] 