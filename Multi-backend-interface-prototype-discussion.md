_Vasily_:

I see the following schema from a user point of view:

`backend.py` is an abstract module or class that stores the info about current back end.

### 2-level hierarchy model
```python
import pywinauto

# mixed backend by default
pywinauto.backend.info()
# prints default settings:
# (("native", NativeElementInfo, HwndWrapper), ("UIA", UIAElementInfo, ElementWrapper))

# UIA only
pywinauto.backend.set_window("UIA", UIAElementInfo, ElementWrapper)
pywinauto.backend.set_controls("UIA", UIAElementInfo, ElementWrapper)

# native only
pywinauto.backend.set_window("native", NativeElementInfo, HwndWrapper)
pywinauto.backend.set_controls("native", NativeElementInfo, HwndWrapper)

# empty (current defaults for other platforms)
pywinauto.backend.set_window("empty", None, None)
pywinauto.backend.set_controls("empty", None, None)
```

### Entities
* `*ElementInfo` class can retrieve properties of an element (name, classname, automation_id etc.).
* `*Wrapper` class must be inherited from the `BaseWrapper`. It can override `__new__` method to call a metaclass method (like `FindWrapper` or _some user-defined callback_ (?)) that assigns appropriate wrapper to an element instance.

### Plain hierarchy model
On the other side we can count all possible elements (automation elements and handles). Some mixed class can return mixed list of children (`NativeElementInfo` and `UIAElementInfo` instances).
```python
import pywinauto

# mixed backend by default
pywinauto.backend.info()
# prints default settings:
# (("native", NativeElementInfo, HwndWrapper), ("UIA", UIAElementInfo, ElementWrapper))

# UIA only
pywinauto.backend.set("UIA", UIAElementInfo, ElementWrapper)
# native only
pywinauto.backend.set("native") # default classes are inside
# mixed UIA + native
pywinauto.backend.set("UIA_native", MixedElementInfo, ElementWrapper)

# empty (current defaults for other platforms)
pywinauto.backend.set("empty", None, None)
```