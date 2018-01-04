List of ideas for Google Summer of Code 2018. Our development efforts aim towards the release of phpMyAdmin 5.0.

For details about participating in the Summer of Code for the phpMyAdmin project, please refer to our [[GSoC 2018 applicant guide|GSoC_2018_applicant_guide]].

Possible mentors are listed for each idea; however, *mentors generally do not wish to help a student drafting his proposal*. You can use the phpmyadmin-devel mailing list to ask *specific questions* about these ideas.

For a general reference about Refactoring, see <http://en.wikipedia.org/wiki/Refactoring>.

On this page:
* [Error reporting server](#error-reporting-server)
* [Theme generator](#theme-generator)
* [Your idea](#your-idea)

***

Error reporting server
----------------------

phpMyAdmin's error reporting server is a service which collects failures happening on the phpMyAdmin installations all around the word. It's implemented in CakePHP and is serving us already few years.

However the server would need quite some improvements (see it's [issue tracker](https://github.com/phpmyadmin/error-reporting-server/issues)), for example:

-   Improved stats page
-   Mass operations on incidents and notifications
-   Public read only interface
-   Persistent settings

See its code at <https://github.com/phpmyadmin/error-reporting-server/>

Requirements: PHP and MySQL knowledge, CakePHP experience welcome.

Possible mentors: [Michal Čihař](https://github.com/nijel/)


***

Theme generator
---------------

This would be a tool that automates and/or makes easier the task of creating themes. Such tool could ask the user for things like link color and text style, then create a theme that matches those characteristics.

Note that actually creating themes is not generally approved by Google as part of GSoC, so if you have a great idea for a standalone theme it probably will not make a good GSoC project.

Possible mentors: [[User:Ibennetch|User:Ibennetch]]

***

Refactoring Twig templates
--------------------------

Since version 4.8, phpMyAdmin started using Twig as a template engine and all templates were ported to that format.

The idea is to refactor the Twig templates and extensions to use the Twig features as inheritance, blocks, macros and escaping.

Twig experience is welcome.

Possible mentors: [Maurício Meneghini Fauth](https://github.com/mauriciofauth/)

***

Your idea
---------

None of above did attract you? Feel free to come up with your own idea, you can take inspiration from the enhancement requests: <https://github.com/phpmyadmin/phpmyadmin/issues?q=is%3Aopen+is%3Aissue+label%3Aenhancement>

Please note that the project is supposed to take the whole summer, so you will most likely have to combine several enhancement requests to get a big enough project.

[[Category:Google Summer of Code 2018|Category:Google_Summer_of_Code_2018]]
