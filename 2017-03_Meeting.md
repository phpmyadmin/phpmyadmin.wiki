See also [IRC Log](https://irc.phpmyadmin.net/meetbot/phpmyadmin/2017/phpmyadmin.2017-03-08-12.01.log.html)
and
[Minutes](https://irc.phpmyadmin.net/meetbot/phpmyadmin/2017/phpmyadmin.2017-03-08-12.01.html).

## Supporting Conservancy
### Agenda
In [[March 2015|2015-03_Meeting]], we decided to support Conservancy by donating "Supporter" status for each team member; which we did in two phases (April and November). In [[April 2016|2016-04_Meeting]], we elected to do this again. Do we wish to continue? --ibennetch
### Meeting

We will get supported status for each team member.

## Using Gitter/Slack/whatever instead of IRC
### Agenda

The web based cloud services for chat are quite popular, we've got suggestion to move to Slack on the mailing list.

I've set up both Gitter and Slack for testing:

* https://phpmya.slack.com/
* https://gitter.im/phpmyadmin

The questions:

* Do we want to use some of these services? If yes, which of them?
* Should it replace IRC or be an addition to it?

--nijel

### Meeting

We don't see compelling reasons to switch, so let's stick with existing tools for now.

## GSoC
### Agenda

We've been accepted to GSoC, this opens up some questions:

- Do we have more mentors than Michal and Isaac?
- Will we distribute the mentorship money to mentors as in past years?

### Meeting

- No more mentors as of now.
- Mentorship money will go directly to mentors.

## Improve table structure tab
### Agenda

Isaac is looking for developer input about the "Proposed ideas" and "Needs decision" sections of the [proposal to improve the table structure tab](https://github.com/phpmyadmin/phpmyadmin/projects/1)?

### Meeting

This seems to be good direction to improve look of the page.

## Roadmap to 4.7
### Agenda

Let's hear from Isaac about the path towards 4.7. Will we release an -rc1? Are there any blocking issues?

### Meeting

There will be rc1 released today and we don't see any blockers right now.

## Issue discussion
### Agenda

Isaac and Michal are initiating discussion about these issues:
* [OpenSSL error](https://github.com/phpmyadmin/phpmyadmin/issues/12924) - can we handle this in-application?
* [Export SQL uses \r\n](https://github.com/phpmyadmin/phpmyadmin/issues/12930) - This seems like the desired behavior to me, any disagreement?
* [Phalanger/peachpie compatibility](https://github.com/phpmyadmin/phpmyadmin/issues/12773) - propose to close
* [Field names in Excel exporter](https://github.com/phpmyadmin/phpmyadmin/issues/12951) - propose to close without implementing
* [Remove lines to free up space](https://github.com/phpmyadmin/phpmyadmin/issues/12833) (_not_ with tree view) - discussion about whether this is possible to do well.
* [Theme selection for future releases](https://github.com/phpmyadmin/phpmyadmin/issues/12373) - we should really decide

### Meeting

The decision will be marked in each issue.

[[Category:Meetings|Category:Meetings]]
