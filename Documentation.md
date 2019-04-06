The documentation for phpMyAdmin is written using <https://sphinx-doc.org/> and is placed in doc/ folder. To build the documentation, you need to have Sphinx installed.

Installing Sphinx
-----------------

On Debian/Ubuntu system, you can install it via this command:

`sudo apt-get install python-sphinx`

For installation on other systems, see [Installing Sphinx](https://sphinx-doc.org/latest/install.html).

Editing
-------

The documentation is generated from the \*.rst files in the doc/ folder. To update the documentation, modify these \*.rst files and use the instructions below to (re)generate the documentation.

Building
--------

Building HTML version:

`make -C doc/ html`

The result will be in doc/html folder.

The documentation is automatically built on [Read the Docs](https://readthedocs.org/) service:

-   [HTML version](https://docs.phpmyadmin.net/en/latest/)
-   [Downloads of other formats](https://readthedocs.org/projects/phpmyadmin/downloads/)

Translating
-----------

The documentation is translated using Sphinx built-in localization support, however to keep our repository smaller, it is done in separate git repository - `localized_docs`.

### Translators

The documentation contains lot of [inline markup](https://sphinx-doc.org/rest.html#inline-markup), so please try to preserve that to match source. There are are also various references to other parts of the document such as `` :ref:`faq_3_3` ``, these should not be translated - the labels are kept same even for translated documents (so that external links can be used same for both of them).

### Updating

To update version for translation, you need to have installed Sphinx and Gettext. Updating is then just matter of calling:

    git submodule update --remote
    make

See <https://github.com/phpmyadmin/localized_docs/blob/master/README.rst> for more details.


Links
-----

There is a method PMA_Util::getDocuLink for getting link to documentation. It checks if it is locally available and if not, it generates link to Read the Docs.

[[Category:Devel|Category:Devel]] [[Category:Documentation|Category:Documentation]]
