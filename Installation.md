## Installing version 1

### MySQL database tables

The module requires the LTI database tables to be added to the same database schema as WebPA. Details of these tables can be found in the [PHP LTI Tool Provider class](http://www.spvsoftwareproducts.com/php/lti_tool_provider/) documentation (see the Installation section). The tables should be given the same prefix as used when installing WebPA. The [`webpa-lti-tables.sql`](sql/webpa-lti-tables.sql) file contains the SQL statements required to create these tables. The file assumes the default prefix of `pa2_`; it should be edited to replace this prefix if a different one was used for the WebPA tables.

### PHP source files

The download file available from OSCELOT (see Licence section below) includes the following file:
* `lti.zip`

This file contains the PHP source files for the module which should be added to the WebPA server:
1.  Extract the `lti.zip` file and upload it to the `mod` directory on the WebPA server.
1.  Extract the contents of the `lti.zip` file to create a directory named `lti` containing all the module source files.

## Installing version 2

### MySQL database tables

The module requires the LTI database tables to be added to the same database schema as WebPA. Details of these tables can be found in the [PHP LTI class library](https://github.com/celtic-project/LTI-PHP/) documentation (see the Installation section). The tables should be given the same prefix as used when installing WebPA. The [`webpa-lti2-tables.sql`](sql/webpa-lti2-tables.sql) file contains the SQL statements required to create these tables. The file assumes the default prefix of `pa2_`; the file should be edited to replace this prefix if a different one was used for the WebPA tables.

### PHP source files

The download file available from the [OSCELOT repository](https://github.com/OSCELOT/webpa-lti) includes the following file:
* `lti.zip`

This file contains the PHP source files for the module which should be added to the WebPA server:
1. Extract the `lti.zip` file and upload it to the mod directory on the WebPA server.
1. Extract the contents of the `lti.zip` file to create a directory named `lti` containing all the module source files.
1. Use the `composer install` command to install the LTI class library files; or, if composer is not available, download the source files for the LTI class library and manually extract them into the `vendor` directory.

### Updating from version 1

An existing implementation using version 1 of this connector can be upgraded to version 2 by:
1.  Deleting the existing `mod/lti` directory.
1.  Installing the version 2 PHP source files in the `lti` directory (see above);
1.  Creating the version 2 LTI database tables (see above);
1.  Running the [`webpa-upgrade-lti-tables.sql`](sql/webpa-upgrade-lti-tables.sql) script.

## Installing version 3

### MySQL database tables

The module requires the LTI database tables to be added to the same database schema as WebPA. Details of these tables can be found in the [PHP LTI class library](https://github.com/celtic-project/LTI-PHP/) documentation (see the Installation section). The tables should be given the same prefix as used when installing WebPA. The [`webpa-lti3-tables.sql`](sql/webpa-lti3-tables.sql) file contains the SQL statements required to create these tables. The file assumes the default prefix of `pa2_`; the file should be edited to replace this prefix if a different one was used for the WebPA tables.

### PHP source files

The simplest way to install the WebPA module is by using *Composer*:
1.  Log into the WebPA server.
1.  Navigate to the directory containing the WebPA source files.
1.  Create a directory named `mod` if it does not already exist.
1.  Navigate to the the `mod` directory.
1.  Run the command `composer create-project celtic/webpa-lti lti`.

Alternatively, the source files can be installed manually as follows:
1.  Extract the `lti.zip` file from the download file available from the [OSCELOT repository](https://github.com/OSCELOT/webpa-lti).
1.  Extract the contents of the `lti.zip` file into the `mod` directory on the WebPA server to create a directory named `lti` containing all the module source files.
1.  Use the `composer install` command to install the LTI class library files; or, if composer is not available, download the source files for the LTI class library and its dependencies and manually extract them into the `vendor` directory (see the [documentation for the LTI class library](https://github.com/celtic-project/LTI-PHP/wiki/Installation) for details).

The `settings-dist.php` file should be copied to `settings.php` and, when LTI 1.3 connections are to be used, the private key (in PEM format) for your instance of WebPA and a random value for its `kid` (key ID) should be added.

### Updating from version 2

An existing implementation using version 2 of this connector can be upgraded to version 3 by:
1.  Keeping a copy of your existing `settings.php` file if you have changed any of the default values.
1.  Deleting the existing `mod/lti` directory.
1.  Installing the version 3 PHP source files in the `lti` directory (see above).
1.  Updating the new `settings.php` file with any changes made in the old file.
1.  Running the [`webpa-lti3-upgrade-mysql.sql`](sql/webpa-lti3-upgrade-mysql.sql) script to upgrade the LTI tables.

## Enabling the module

To enable the module, open the includes/inc_global.php file in a text editor, locate the line containing $INSTALLED_MODS = array(); and insert the following line after it:

```php
$INSTALLED_MODS[] = 'lti';
```

Once the module has been enabled, additional menu options will be added to the menu for administrator and tutor users.
