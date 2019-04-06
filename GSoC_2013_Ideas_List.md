List of ideas for Google Summer of Code 2013. Our development efforts aim towards the release of phpMyAdmin 4.1.

For details about participating in the Summer of Code for the phpMyAdmin project, please refer to our [[GSoC 2013 Applicant Guide|GSoC_2013_Applicant_Guide]].

Possible mentors are listed for each idea; however, *mentors generally do not wish to help a student drafting his proposal*. You can use the phpmyadmin-devel mailing list to ask *specific questions* about these ideas.

For a general reference about Refactoring, see <https://en.wikipedia.org/wiki/Code_refactoring>.

Automated testing
-----------------

phpMyAdmin already has some unittests and a start has been made with [selenium](https://www.seleniumhq.org/) tests. We would welcome someone who could create more test cases to increase the code-coverage of the test-suite and further set up the necessary scripts to automate this.

Due to the large amount of ongoing refactoring, the major challenge here will be to keep up with changing code and also help others with creating tests.

Requirements: PHP and MySQL knowledge, unit testing experience welcome.

Mentor: [[User:Nijel|User:Nijel]]

Refactoring: Designer/schema integration
----------------------------------------

We currently have two pieces of code dealing with a similar topic - designer and schema (export) feature. These should be tightly integrated and refactored to use as much shared code as possible.

This project should at least bring:

-   Provide single GUI editor for schema (currently there is designer and editor on schema pages)
-   Direct export of schema from editor
-   Usability of designer (with schema export) without configuring the phpMyAdmin configuration storage
-   Reduce huge duplication of code in schema handling

Mentor: [[User:Nijel|User:Nijel]]

Refactoring: SQL executor, Column's structure manipulation
----------------------------------------------------------

The SQL executor (sql.php) is a central part of phpMyAdmin. It needs refactoring and better integration with the other scripts that are calling it.

The tbl_create.php, tbl_structure.php, tbl_addfield.php and libraries/tbl_properties.inc.php scripts handle adding or changing columns' structure. They need refactoring (but some of them already have received some refactoring efforts).

The tbl_indexes.php handles the index creation and modification.

Mentor: [[User:Lem9|User:Lem9]]

Refactoring: Server view
------------------------

The Server view is accessible from the main page and contains links like Databases, Status, Privileges, and so on. The names of the scripts involved begin with "server_". They need refactoring (but some of them already have received some refactoring efforts).

Mentor: [[User:Lem9|User:Lem9]]

Synchronize data
----------------

The recently removed synchronize feature had many shortcomings, mostly regarding data sync for big tables. However we would like to have first class synchronization support and that would be your task. To prepare yourself for this project, it is suggested to test the removed feature (it was included in 3.5 releases) to find out where original implementation had problems and propose good solution to these in your application.

Mentor: [[User:Ruleant|User:Ruleant]]

AJAX error reporting
--------------------

Please see: [[GSoC_2013_AJAX_error_reporting|GSoC_2013_AJAX_error_reporting]]

Mentor: [[User:Roccivic|User:Roccivic]]

Co-mentor: [[User:Ruleant|User:Ruleant]]

Interface improvements
----------------------

Here is a list of improvements; a student's proposal should include more or less all these items.

Find and replace by column

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1405/>
-   <https://sourceforge.net/p/phpmyadmin/feature-requests/487/>

Navigation panel and current table

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1398/>

Hide/unhide tables

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1385/>

reCAPTCHA support on login panel

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1382/>

Change icons in left pane based on the link target

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1374/>

Ajax dialog for editing a view

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1373/>

Export view as if it was a table

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1321/>

Improve "Relational View" Interface

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1283/>
-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1233/>

Single Row Editor: Value column too small

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1193/>

Preview SQL instead of executing it

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1145/>

Allow SQL query textarea growable / resizable

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/1126/>

On user creation, warn if the user already exists

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/499/>

Configurable menus

-   <https://sourceforge.net/p/phpmyadmin/feature-requests/316/>

Mentor: [[User:Ibennetch|User:Ibennetch]]

Your idea
---------

None of above did attract you? Feel free to come up with your own idea, you can take inspiration from our feature requests: <https://sourceforge.net/p/phpmyadmin/feature-requests/>

Please note that the project is supposed to take whole summer, so you will most likely have to combine several feature requests to get big enough project.

[[Category:Google Summer of Code 2013|Category:Google_Summer_of_Code_2013]]