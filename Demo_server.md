You can test any action on current [[phpMyAdmin|phpMyAdmin]] versions on our demo servers.

You have full control over MySQL. Log in as **`root`** without a password (all released themes are available). You can [support this server by donating](https://www.phpmyadmin.net/donate/). You can play with MySQL example databases on this server.

Official demos
--------------

-   <https://demo.phpmyadmin.net/> - demos overview
-   [config authentication](https://docs.phpmyadmin.net/en/latest/setup.html#config-authentication-mode), no need to login
    -   <https://demo.phpmyadmin.net/master-config/> - latest development version ([master](https://github.com/phpmyadmin/phpmyadmin/branches))
    -   <https://demo.phpmyadmin.net/master-config-nopmadb/> - latest development version ([master](https://github.com/phpmyadmin/phpmyadmin/branches)) without [pmadb](https://docs.phpmyadmin.net/en/latest/config.html#cfg_Servers_pmadb)
-   [cookie authentication](https://docs.phpmyadmin.net/en/latest/setup.html#cookie-authentication-mode), login as `root` with empty password (or any user you create).
    -   <https://demo.phpmyadmin.net/master/> - latest development version ([master](https://github.com/phpmyadmin/phpmyadmin/branches))
    -   <https://demo.phpmyadmin.net/STABLE/> - latest released stable version
-   [http authentication](https://docs.phpmyadmin.net/en/latest/setup.html#http-authentication-mode), login as `root` with empty password (or any user you create).
    -   <https://demo.phpmyadmin.net/master-http/> - latest development version ([master](https://github.com/phpmyadmin/phpmyadmin/branches))

Technical details
-----------------

The source code is updated every hour, you can see current revision information in page footer.

Every 15 minutes the MySQL database is checked and several attempts to recover correct state are made. This includes permissions and standard database set (see below).

Every week the databases are cleaned up, but you can not rely on anything staying there as other users might delete your data :-).

Available databases
-------------------

The demo server always includes few databases which can help you show some features of phpMyAdmin:

-   [world database](https://dev.mysql.com/doc/world-setup/en/) contains list of countries, cities and languages
-   [sakila database](https://dev.mysql.com/doc/sakila/) is full featured example using all possible MySQL features
-   [opengis database](https://sourceforge.net/p/phpmyadmin/patches/644/) contains GIS data
-   [phpmyadmin database](https://wiki.phpmyadmin.net/pma/pmadb) for phpMyAdmin configuration storage
