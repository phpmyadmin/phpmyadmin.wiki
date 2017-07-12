See also the [[2015-06 Meeting IRC Log|2015-06_Meeting_IRC_Log]]

BUG Supporting huge databases
-----------------------------

### Agenda

-   <https://sourceforge.net/p/phpmyadmin/bugs/4926/>

According to the bug report phpMyAdmin chokes on 30k tables in a single database. Should phpMyAdmin be supporting such huge databases?

[Madhuracj](https://github.com/Madhuracj) 06:42, 5 June 2015 (CEST)

### Meeting

We agree that this is an edge case and we should not give it priority, but Madhura will have a look.

RFE Bring back Show: start row in Browse
----------------------------------------

### Agenda

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1666/>
-   This change was done for version 4.1.0 in December 2013, as asked in RFE 1434 and I don't think we should bring this back

--[Lem9](https://github.com/Lem9) 11:57, 6 June 2015 (CEST)

### Meeting

Feature declined.

RFE Browse mode: apply functions to columns
-------------------------------------------

### Agenda

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/520/>

--[Lem9](https://github.com/Lem9) 12:06, 6 June 2015 (CEST)

### Meeting

Feature declined.

Workaround for PHP bug ?
------------------------

### Agenda

-   <https://sourceforge.net/p/phpmyadmin/bugs/4952/>
-   <https://github.com/phpmyadmin/phpmyadmin/pull/1719>

--[Lem9](https://github.com/Lem9) 21:07, 9 June 2015 (CEST)

### Meeting

No workaround for a PHP bug (it even has been fixed in PHP).

Unit tests on HTML
------------------

### Agenda

As written on phpmyadmin-devel by Atul Pratap Singh: "I \[...\] doubt the usefulness of unit tests that are just asserting for static HTML strings in a dynamic HTML output and one that will keep evolving with course of development."

Let's discuss our orientation about these tests.

### Meeting

We won't add more tests that assert HTML tags; as we move to templates, we won't assert HTML tags, just data.

[[Meetings]]