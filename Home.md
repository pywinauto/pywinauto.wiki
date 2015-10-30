GUI Automation with Python

![Notepad.exe automation example](https://github.com/pywinauto/pywinauto/blob/wiki/notepad-simple2-ir.gif?raw=true)

It is simple and the resulting scripts are very readable. How simple?

```python
app.UntitledNotepad.MenuSelect("Help->About Notepad")
app.AboutNotepad.OK.Click()
app.UntitledNotepad.Edit.TypeKeys ("pywinauto Works!", with_spaces = True)
```

Current project page: http://pywinauto.github.io/

Previous project page: https://code.google.com/p/pywinauto/

Mailing list: https://sourceforge.net/p/pywinauto/mailman/