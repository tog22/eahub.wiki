This is an attempt to reorder the install instructions to be easier. It's in progress so needs work before it can actually be used.

# How to set up a local development copy under Ubuntu

You can follow similar steps on a Mac using your own AMP stack (MAMP is recommended). The file paths will just be slightly different.

1. Set up your local web server with a local domain name to install the site onto. (Steps adapted from https://www.drupal.org/node/823990 . This uses a standard Apache 'virtual hosts' setup, which you can Google.)
  9. Follow instructions on https://help.ubuntu.com/community/Drupal to install Apache, MySQL and PHP.
  1. Append the line `127.0.0.1 local.effectivealtruismhub.com` to `/etc/hosts`.
  2. Add the following to your Apache config file (ideally the virtual hosts config file specifically), e.g. on Ubuntu `/etc/apache2/sites-enabled/000-default.conf`:

    ```
    <VirtualHost *:80>
      DocumentRoot /var/www/drupal
      ServerName local.effectivealtruismhub.com
    </VirtualHost>
    ```
  9. Verify that you see the contents of /var/www/drupal when you visit http://local.effectivealtruismhub.com/
2. Install a stock copy of Drupal.
  9. Create the MySQL database and user to use, according to https://www.drupal.org/documentation/install/create-database
    * You can do this either via the command line (primarily using the `mysql` command) or via a GUI using 'phpMyAdmin'. YOu can install phpMyAdmin according to the first section of https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-14-04
  9. Follow instructions on https://help.ubuntu.com/community/Drupal to install Drupal 7.
  9. When you visit http://local.effectivealtruismhub.com/install.php enter the MySQL database and user you set up.
  9. This process will create a file at /var/www/drupal/sites/default/settings.php with your database details. Make a backup of this file in case you lose it.
2. Clone the eahub git repository (into your directory of choice)
3. Copy the contents of eahub/sites/all into the sites/all of the drupal sites directory (For me, drupal sites directory was located at /usr/share/drupal7/sites)

   ```
   cp -r path-to-repo/eahub/sites/all /usr/share/drupal7/sites
   ```
4. Now you need to set up a multisite configuration for drupal. (Steps adapted from https://www.drupal.org/node/823990 . This uses a standard Apache 'virtual hosts' setup, which you can Google.)
  4. Tell drupal where to find your development directory (For me, drupal sites directory was located at /usr/share/drupal7/sites)

      ```
      ln -s /usr/share/drupal7/sites/local.effectivealtruismhub.com path-to-repo/eahub/sites/effectivealtruismhub.com
      ln -s /usr/share/drupal7/sites/effectivealtruismhub.com path-to-repo/eahub/sites/effectivealtruismhub.com

      ```

   5. Create local copy of dbconfig and settings. Afterwards, modify dbconfig.php to match the database, user and password you created in step 3

       ```
       cp path-to-repo/eahub/sites/effectivealtruismhub.com/dev.dbconfig.php path-to-repo/eahub/sites/effectivealtruismhub.com/dbconfig.php
       cp path-to-repo/eahub/sites/effectivealtruismhub.com/dev.settings.php path-to-repo/eahub/sites/effectivealtruismhub.com/settings.php

       ```
  6. From Tom you need to get:
    1. A dump of SQL data, to import into the database (you can do this with phpmyadmin or via the `mysql` command line command)
      * If you use phpmyadmin, you might need to increase the php upload limit in php.ini, follow instructions on http://stackoverflow.com/questions/3958615/import-file-size-limit-in-phpmyadmin (I found php.ini in /etc/php5/apache2/php.ini)
      * On the command line, run `mysql -u root_user_name -p local_database_name < /path/to/import_file.sql`
    2. The admin password

The section Enabling Error Reporting on https://www.drupal.org/node/158043 can be helpful in dealing with situations where you get a completely blank page (index.php is at /usr/share/drupal7.index.php).

You might need to clear the caches (go to http://local.effectivealtruismhub.com/admin/config/development/performance and select to clear the caches) and reset the theme (http://local.effectivealtruismhub.com/admin/appearance/settings/corporateclean) before everything displays properly.
