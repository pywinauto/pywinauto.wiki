### About privileges (Windows)
* Setting `UIAccess="true"` in the Application Manifest File is required on Win8+. For Python it usually means you need to run the script as Administrator.
 - See [Security Considerations for Assistive Technologies](https://msdn.microsoft.com/en-US/library/windows/desktop/ee671610(v=vs.85).aspx).

### QT (Windows)
* Use the `QT_USE_NATIVE_WINDOWS=1` in your environment (see [the answer on StackOverflow](http://stackoverflow.com/questions/26464850/qmdiarea-containing-qmdisubwindows-not-visible-to-accessibility-apis))

### Google Chrome (Windows)
* Run `chrome --force-renderer-accessibility` or
* type `chrome://accessibility/` in the Chrome tab and customize accessibility settings per page (see [the question on StackOverflow](http://stackoverflow.com/questions/30434961/google-chrome-accessible-tree-cache-issue-with-ui-automation))

### AT-SPI accessibility (Linux)
* Some applications need explicit accessibility enabling:
```bash
export GTK_MODULES=gail:atk-bridge
export OOO_FORCE_DESKTOP=gnome
export GNOME_ACCESSIBILITY=1
export QT_ACCESSIBILITY=1
```
Got from [here](https://www.freedesktop.org/wiki/Accessibility/AT-SPI2/).

(feel free to add another tricks)