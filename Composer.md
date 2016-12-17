Beginning with version 4.7.0, phpMyAdmin uses [Composer](https://getcomposer.org/) to manage external library dependencies.
Composer is a dependency manager similar to npm and Ruby's bundler. Official release downloads include all required libraries as part of the download file.

This means anyone using the development [zipfile downloads](https://github.com/phpmyadmin/phpmyadmin/archive/master.zip)
or Git source must use Composer to install/update their dependencies.

First, make sure you have [Composer](https://getcomposer.org) installed.

Then, from within the phpMyAdmin directory: `php composer.phar install` (or, depending on your system configuration, simply `composer install`).
To update the library files to the latest version, you should occasionally also run `php composer.phar update` (or `composer update`).

See also [[Libraries]].

[[Category:Devel|Category:Devel]]