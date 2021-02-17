List of ideas for Google Summer of Code 2021. Our development efforts aim towards the release of phpMyAdmin 5.2.

For details about participating in the Summer of Code for the phpMyAdmin project, please refer to our [GSoC 2021 applicant guide](GSoC_2021_applicant_guide).

Possible mentors are listed for each idea; however, *mentors generally do not wish to help a student drafting his proposal*. You can use the phpmyadmin-devel mailing list to ask *specific questions* about these ideas.

For a general reference about Refactoring, see <https://en.wikipedia.org/wiki/Code_Refactoring>.

On this page:
* [Error reporting server](#error-reporting-server)
* [Introduce modern JS features and tools to phpMyAdmin codebase](#introduce-modern-js-features-and-tools-to-phpmyadmin-codebase)
* [General improvements](#general-improvements)
* [Refactoring and improving Designer](#refactoring-and-improving-designer)
* [Your idea](#your-idea)


***

General improvements
--------------------

There are many small enhancements in the bug tracker which are too small to make a single project, but they can be grouped together to make a suitable GSoC project.

* [Bugs](https://github.com/phpmyadmin/phpmyadmin/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
* [Enhancements](https://github.com/phpmyadmin/phpmyadmin/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)

Possible mentors: [William Desportes](https://github.com/williamdes) and [Maurício Meneghini Fauth](https://github.com/mauriciofauth)

***

Replace jQuery UI and other jQuery plugins
--------------------

Most of jQuery plugins that phpMyAdmin uses are not maintained anymore.

Possible mentors: [Maurício Meneghini Fauth](https://github.com/mauriciofauth)

***

Your idea
---------

None of above did attract you? Feel free to come up with your own idea, you can take inspiration from the enhancement requests: <https://github.com/phpmyadmin/phpmyadmin/issues?q=is%3Aopen+is%3Aissue+label%3Aenhancement>

Please note that the project is supposed to take the whole summer, so you will most likely have to combine several enhancement requests to get a big enough project.

# Unlikely projects

Due to a number of scheduling conflicts this year, we have a number of projects without available mentors. We'll likely be unable to accommodate applicants for these project. We don't make final determinations of students, mentors, or even which projects to accept until after the application period has ended, but by indicating that these projects are less likely to be accepted, we hope to give students a fair and open understanding of our plans and intentions.

Error reporting server
----------------------

phpMyAdmin's error reporting server is a service which collects failures happening on the phpMyAdmin installations all around the world. It's implemented in CakePHP and is serving us already few years.

However the server would need quite some improvements (see the [issue tracker](https://github.com/phpmyadmin/error-reporting-server/issues)), for example:

-   Improved stats page
-   Mass operations on incidents and notifications
-   Public read only interface
-   Persistent settings

See its code at <https://github.com/phpmyadmin/error-reporting-server/>

Requirements: PHP and MySQL knowledge, CakePHP experience welcome.

Possible mentors:

***

Refactoring and improving Designer
----------------------------------

The Designer was written without any library like jQuery, thus the JavaScript needs to be rewritten and some issues need to be fixed. Feel free to explore what you can do to improve Designer.

It's good to have some experience with JavaScript and jQuery.

Possible mentors:


[[Category:Google Summer of Code 2021|Category:Google_Summer_of_Code_2021]]
