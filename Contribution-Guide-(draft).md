Contributions to the project are very welcome. There are several recommendations that would help to merge your pull request faster.

### Run Unit Tests on local machine
When you are done with a bug fix or with a feature implementation, make sure the changes do not crash the existing tests. The following steps will help to run the tests:

1. Install the required dependencies with `pip install -U -r dev-requirements.txt`
2. Run `nosetests --with-coverage --cover-html --cover-html-dir=Coverage_report pywinauto\unittests`

If your OS Windows interface language is not English, you may experience some failures because several tests still use a language-dependent `notepad.exe` as an under-test app. Reducing the number of such tests would also be a valuable contribution.

### Write Unit Tests for Every New Functionality
To be done: explain possible problems and best coding practices for the unit tests.

### Setup Continuous Integration Services for Tests and Code Checks
Every push to the fork could be checked automatically with CI services (AppVeyor runs all the tests on many Python versions, QuantifiedCode and LandScape.io perform code health checks) in a cloud. While you're driving or sleeping, CI services do the job.

It's easy to set them up for your fork.

1. Just go to the **settings** of your fork and open the **Webhooks and services** page.
2. Add webhook URLs for every CI service (LandScape can be added in the **Services** section).