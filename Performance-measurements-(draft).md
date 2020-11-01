# UIA backend
## Performance comparison of UIA backend implementations using `IUIAutomationElement::FindAll` and `IUIAutomation::RawViewWalker` COM methods.  
Related PR [#1001](https://github.com/pywinauto/pywinauto/pull/1001)

Test application: modified *widgets\mainwindows\mainwindow* example from Qt5 with number of dock windows and nested groupboxes specified via command line arguments

**Window with 7 children elements, average tree depth 2**

|Function|FindAll median time (seconds)|UIA median time (seconds)|
|---------|---------|------------|
|children()|0.115|0.191|
|descendants(depth=3)|0.699|0.297|
|descendants()|0.211|0.390|

**Window with 12 children elements, average tree depth 7**

|Function|FindAll median time (seconds)|UIA median time (seconds)|
|---------|---------|------------|
|children()|0.113|0.220|
|descendants(depth=3)|0.979|0.329|
|descendants()|0.217|0.774|

**Window with 67 children elements, average tree depth 62**

|Function|FindAll median time (seconds)|UIA median time (seconds)|
|---------|---------|------------|
|children()|0.127|0.367|
|descendants(depth=3)|22.766|1.285|
|descendants()|3.384|74.173|

Source of used benchmarks available [here](https://github.com/eltimen/pywinauto/blob/perf/perftests/benchmark.py)