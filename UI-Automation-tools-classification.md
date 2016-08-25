## Automation approach
Three main techniques can be used for GUI automation.

 1. Coordinate method.
 2. Image recognition based approach using machine learning.
 3. Accessibility technologies.

|                 | Coordinate method     | Image based technique | Accessibility |
|-----------------|-----------------------|-----------------------|---------------|
| Cross-platform  | **OK**                |  **OK**               | hard to impl. |
| Reliability     | very low              | low-to-medium         | **OK**        |
| Text based      | No                    | No                    | **OK**        |

## Known open source tools classification (approach based)

| Tool      | Coordinate method   | Image based technique | Accessibility | requires compilation |
|-----------|---------------------|-----------------------|---------------|----------------------|
| autopy    | Yes (Win,Lin,OS X)  | Partially             | No            | Yes                  |
| PyAutoGUI | Yes (Win,Lin,OS X)  | **Yes**               | No            | **No**               |
| pywinauto | Yes (Win,Lin)       | No                    | **Yes** (Win) | **No**               |
