There are several options for installing phpMyAdmin on a Debian or Ubuntu system.
Most Debian and Ubuntu versions have official packages that can be installed with
`apt-get install phpmyadmin`.

If you are using a version that does not have phpMyAdmin included, or wish to use
a newer version, you have several alternatives available.

# Buster backports

To install from buster-backports, create a new apt sources file, `/etc/apt/sources.list.d/buster-backports.list`, and add this line:

```
deb http://deb.debian.org/debian buster-backports main
```

Then run `apt-get update` to refresh the package cache.

Because Buster comes with an older version of php-twig, you probably have to manually install the backports version:

```
apt-get install -t buster-backports php-twig
```

You can now install phpMyAdmin normally:

```
apt-get install -t buster-backports phpmyadmin
```

# Ubnutu PPA

There is a Ubuntu PPA maintained by phpMyAdmin team members. Using it is simple:

```
sudo add-apt-repository ppa:phpmyadmin/ppa
sudo apt-get update
sudo apt-get install phpmyadmin
```

# Manually

Finally, you can always perform a [manual installation](https://docs.phpmyadmin.net/en/latest/setup.html#quick-install).

# Packaging status

[![Packaging status](https://repology.org/badge/vertical-allrepos/phpmyadmin.svg)](https://repology.org/project/phpmyadmin/versions)