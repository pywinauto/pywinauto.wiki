##How to enable RDP and/or screenshots for unittests

### Create automatic screenshots immediately after error or failure in the unit tests.

1. In `appveyor.yml` uncomment the desktop activation:
<a name="desktop_activation"></a>

    ```code
    ...
    # Enable desktop (for correct screenshots).
    - ps: iex ((new-object net.webclient).DownloadString('https://raw.githubusercontent.com/appveyor/ci/master/scripts/enable-desktop.ps1'))
    ...
    ```
2. In `appveyor.yml` uncomment the screenshots collecting:
<a name="screenshots_collecting"></a>

    ```code
    ...
    on_failure:
      # Collect screenshots.
      - "7z a screenshots.zip %APPVEYOR_BUILD_FOLDER%\\scr-*.jpg"
      - "appveyor PushArtifact screenshots.zip"
    ...
    ```
3. Inherit your test case from `AutoScreenshotTestCase`:

    ```code
    from pywinauto.unittests import AutoScreenshotTestCase
    ...
    class ApplicationTestCases(AutoScreenshotTestCase):  #(unittest.TestCase):
    ...
    ```

### Create additional screenshots in any place.

1. [Activate desktop](#desktop_activation)
2. [Enable screenshots collecting](#screenshots_collecting)
3. Use `save_screenshot` method in any place of the test:

    ```code
    from pywinauto.unittests import save_screenshot
    ...
    def testTopWindow(self):
        save_screenshot('step1')
        ...
        save_screenshot('step2')
    ...
    ```

### Connect via RDP during the build

1. In `appveyor.yml` uncomment the RDP server activation:

    ```code
    ...
    - init:
        # Enable RDP.
    - ps: iex ((new-object net.webclient).DownloadString('https://raw.githubusercontent.com/appveyor/ci/master/scripts/enable-rdp.ps1'))
    ...
    ```

Once the building starts, you will see the connection information in the console:

    ```code
    ...
    Remote Desktop connection details: 
    Server: 104.197.110.30:33816 
    Username: appveyor 
    Password: o(5b!hv54swpYP2
    ...
    ```

It is also possible to connect via RDP, even after completion of the build. [details](http://www.appveyor.com/docs/how-to/rdp-to-build-worker)
