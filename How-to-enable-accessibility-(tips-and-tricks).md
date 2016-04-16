### About privileges
* Setting `UIAccess="true"` in the Application Manifest File is required on Win8+.
 - See [Security Considerations for Assistive Technologies](https://msdn.microsoft.com/en-US/library/windows/desktop/ee671610(v=vs.85).aspx).

###QT
* Use the QT_USE_NATIVE_WINDOWS=1 in your environment (see [the answer on StackOverflow](http://stackoverflow.com/questions/26464850/qmdiarea-containing-qmdisubwindows-not-visible-to-accessibility-apis))

###Google Chrome
* Run `chrome --force-renderer-accessibility` or
* type `chrome://accessibility/` in the Chrome tab and customize accessibility settings per page (see [the question on StackOverflow](http://stackoverflow.com/questions/30434961/google-chrome-accessible-tree-cache-issue-with-ui-automation))


(feel free to add another tricks here)