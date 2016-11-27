A web application like phpMyAdmin can be vulnerable to a number of attacks. Even though the team does it's best to code securely things happen...we're human.

On this page we try to differentiate between the different threats. And explain how phpMyAdmin sees these.

Think you have found an issue, please contact the security team via <security@phpmyadmin.net>

Technical kinds of vulnerability
--------------------------------

### XSS - Cross Site Scripting

The most common threat is [[XSS|XSS]]

General description: [[Cross-site_scripting|https://en.wikipedia.org/wiki/Cross-site_scripting]]

When phpMyAdmin shows a piece of user data, e.g. something inside a user's database, all html special chars have to be escaped. When this escaping is missing somewhere a malicious user might fill a database with specially crafted content to trick an other user of that database into executing something. This could for example be a piece of JavaScript code that would do any number of nasty things.

phpMyAdmin tries to escape all userdata before it is rendered into html for the browser.

### SQL injection

General description: [[SQL injection|https://en.wikipedia.org/wiki/Sql_injection]]

As the whole purpose of phpMyAdmin is to preform sql queries, this is not our first concern. SQL injection is sensitive to us though when it concerns the mysql control connection. This controlconnection can have additional privileges which the logged in user does not poses. E.g. access the [[Configuration storage|Configuration_storage]].

User data that is included in (administrative) queries should always be run through PMA_Util::backquote()

### CSRF - Cross site request forgery

General description: [[Cross-site request forgery|https://en.wikipedia.org/wiki/Cross-site_request_forgery]]

An attacker would trick a phpMyAdmin user into clicking on a link to provoke some action in phpMyAdmin. This link could either be sent via email or some random website. If successful this the attacker would be able to perform some action with the users privileges.

To mitigate this phpMyAdmin requires a token to be sent on sensitive requests. The idea is that an attacker does not poses the currently valid token to include in the presented link.

The token is regenerated for every login, so it's generally valid only for limited time, what makes it harder for attacker to obtain valid one.

When are security updates released?
-----------------------------------

When notified of a problem the security team does it's best to quickly come up with a patch.

TODO: specify the levels we also use in advisories

### Critical

For critical issues it can be necessary to immediately make a release.

These releases usually contain only security fixes and use four digit version number.

### Minor

When an issue is deemed minor no special release is made, the fix will be included in the next stable release. The Changelog would describe the fix and should include the \[security\] prefix.

Process
-------

### The security coordinator

-   is the official voice of communication for security issues
    -   acknowledges issues with the reporters
    -   requests CVE ids
    -   communicates the outcome to the reporters when fixes are released
-   ensures that all issues have been answered

### The security team

-   communicates on the private security mailing list only
-   verifies issues
-   prepares and test fixes
-   discusses the target version for fixes

### PGP handling

- every security member has access to shared PGP key
- reporters can encrypt reports to make them secret
- the PGP key is sent to every member encrypted
- every member of security team is expected to sign this key and publish the signature on keyservers

### Tracking issues

Tracking of security issues happens in the phpmyadmin-security repository:

-   Every issue is created once the report is received
-   Anybody working on that can assign it to himself
-   The issue is assigned labels according to release which need fixes (eg. ```4.6.x```)
-   Once it is clear we need PMASA for this issue, it gets ```pmasa needed``` label
-   Once the issue is fixed in the security repos (all branches), it gets ```resolved``` label
-   Once PMASA is written, it's number is written at the end of summary, linked from the issue comment and label ```pmasa needed``` is removed
-   Once the security release is out, the issue is closed

The tracker is here: <https://github.com/phpmyadmin/phpmyadmin-security/issues>

### Preparing fixes

Preparation takes place in the [[Git_Security|Git_Security]] repository, and is internally communicated via the security mailinglist.

- Add separate commit to every affected (and supported) branch (usually bunch of older ```MAINT_*-security``` and last ```QA_*-security```).
- Merge the latest ```QA_*-security``` branch with fix to ```master-security``` (this is especially needed with intrusive fixes or things which have meanwhile changed in master to ensure we have master branch ready with all the fixes at time of release).

### Preparing a PMASA

See the template guide in [[PMASA|PMASA]] for details. The PMASA should be drafted and reviewed by several security team members for accuracy, then published when a new phpMyAdmin release occurs.

### Obtaining CVE ID

If the issue has not yet assigned CVE ID, the security coordinator will ask for one by submitting through the CVE web form at http://iwantacve.org/

The web form has several questions that we should attempt to answer consistently.

* Contact email address: the security submission email list
* Product name: phpMyAdmin
* Vendor name: phpMyAdmin
* Version affected: example: "4.0.10.17 and older, 4.4.15.8 and older, 4.6.4 and older"
* Version fixed: example: 4.0.10.18, 4.4.15.9, 4.6.5

### Preparing for release

If the issue is not yet disclosed, the release date and possible references should be checked with reporter.

Reporter might want to include his or company name together with link in PMASA, whould should be honored.

### Releasing and disclosing

Once all changes are ready, they are pushed to public repository together with PMASA announcements and standard release process follows, see [[Releasing|Releasing]] for more details.

[[Category:Security|Category:Security]] [[Category:Devel|Category:Devel]]
