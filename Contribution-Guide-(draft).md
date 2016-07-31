Contributions to the project are very welcome. There are several recommendations that would help to merge your pull request faster.

### Run Unit Tests on local machine
When you've done with a bug fix or with a feature implementation, first make sure the changes do not crash existing tests.

### Write Unit Tests for Every New Functionality
To be done: explain possible problems and best coding practices for the unit tests.

### Setup Continuous Integration Services for Tests and Code Checks
Every push to the fork could be checked automatically with CI services (AppVeyor runs all the tests on many pythons, QuantifiedCode and LandScape.io perform code health checks) in a cloud. While you're driving or sleeping, CI services do the job.

It's easy to set them up for your fork.

1. Just go to the **settings** of your fork and open the **Webhooks and services** page.
2. Add webhook URLs for every CI service (LandScape can be added in the **Services** section).