**Update**: _since version 0.6.5, the pywinauto default COM client model is changed to MTA (Multi Threaded Appartment) meaning that there is no need for a special COM initialization when running in a separate thread. Additional info: [COM model how to.](https://pywinauto.readthedocs.io/en/latest/HowTo.html#com-model) . The article below is left as a recipe for older versions of pywinauto._


You may face `COMError` problem when use "uia" backend in threads.

```python
def x():
    app = Application().Start(os.path.join('apps/WPF_samples', u"WpfApplication1.exe"))
    dlg = app.WPFSampleApplication
    button = UIAWrapper(dlg.Button.element_info)
    print(type(button))

thread.start_new_thread(x, ())
```


**_ctypes.COMError: (-2147467259, '\xcd\xe5\xee\xef\xee\xe7\xed\xe0\xed\xed\xe0\xff \xee\xf8\xe8\xe1\xea\xe0', (None, None, None, 0, None))**

Although everything works fine in the MainThread (one thread).

There is an [easy way](http://stackoverflow.com/questions/3246525/why-cant-i-create-a-com-object-in-a-new-thread-in-python) to deal with such problems.  You need to have called `CoInitialize()` before creating a COM object in each new thread.

```python
import os
import time
import six
from pywinauto.application import Application
from pywinauto.controls.uiawrapper import UIAWrapper
from pywinauto import backend
import pythoncom

def x():
    pythoncom.CoInitialize()
    app = Application(backend="uia").start(os.path.join('apps/WPF_samples', u"WpfApplication1.exe"))
    dlg = app.WPFSampleApplication
    button = UIAWrapper(dlg.Button.element_info)
    print(type(button))

six.moves._thread.start_new_thread(x, ())
time.sleep(3)