### Automation approach
Three main techniques can be used for GUI automation.

 1. Coordinate method.
 2. Image recognition based approach using machine learning.
 3. Accessibility technologies.

|                 | Coordinate method     | Image based technique | Accessibility |
|-----------------|-----------------------|-----------------------|---------------|
| Cross-platform  | **OK**                |  **OK**               | hard to impl. |
| Reliability     | very low              | low-to-medium         | **OK**        |
| Text based      | No                    | No                    | **OK**        |

### Known Python open source tools classification (approach based)

| Tool      | Coordinate method   | Image based technique | Accessibility | requires compilation |
|-----------|---------------------|-----------------------|---------------|----------------------|
| autopy    | Yes (Win, Lin, OSX) | Partially             | No            | Yes                  |
| PyAutoGUI | Yes (Win, Lin, OSX) | **Yes**               | No            | **No**               |
| pywinauto | Yes (Win, Lin)      | No                    | **Yes** (Win32,UIA) | **No**               |
| pyatom    | Yes (OS X)          | No                    | **Yes** (OS X)| Yes                  |
| pyautoit  | Yes (Win)           | No                    | Win32API only | **No**               |
| lackey    | Yes (Win)           | **Yes**               | No            | **No**               |
| Guibot    | Yes (Any)           | **Yes**               | No            | **No**               |
