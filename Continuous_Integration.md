ci.phpmyadmin
-------------

Continous integration server runs at <https://ci.phpmyadmin.net/> . It is running Jenkins as described on [[Jenkins Setup|Jenkins_Setup]] page.

It does run following jobs:

- nightly full tests run
- tests master branch on every commit
- tests maintenance branches on every commit
- website tests
- error reporting server tests
- nightly documentation build and links tests

It is configured to send mails to all people who have commited code while the tests broke. This email is sent to devel mailing list as well.

Travis CI
---------

[Travis CI](https://travis-ci.org) is used with integration to GitHub to test all commits and notify about failures.

-   it tests master and maintenance branches on every commit
-   it tests all pull requests and feeds it's status into pull requests (see [their blog for examples](https://blog.travis-ci.com/2012-09-04-pull-requests-just-got-even-more-awesome/))

You can see current results here:

-   <https://travis-ci.org/phpmyadmin/phpmyadmin>
-   <https://travis-ci.org/phpmyadmin/website>
-   <https://travis-ci.org/phpmyadmin/error-reporting-server>

Coveralls (not used any more)
---------

[Coveralls](https://coveralls.io/) is a tool to show testsuite coverage. For us it shows results from Travis CI.

You can see current results here:

-   <https://coveralls.io/github/phpmyadmin/phpmyadmin>
-   <https://coveralls.io/github/phpmyadmin/error-reporting-server>

Codecov (currenly in use)
---------

[Codecov](https://codecov.io/) is a tool to show testsuite coverage. For us it shows results from Travis CI.

You can see current results here:

-   <https://codecov.io/gh/phpmyadmin/phpmyadmin>

Scrutinizer
-----------

The Scrutinizer service is another type of automated code checker. As of mid-2014, some of the checks might need tuning, but the nice thing is that it comments on pull requests and states the changes caused by it.

You can see current results here:

-   <https://scrutinizer-ci.com/g/phpmyadmin/phpmyadmin/>
-   <https://scrutinizer-ci.com/g/phpmyadmin/error-reporting-server/>

[[Category:Devel|Category:Devel]]
