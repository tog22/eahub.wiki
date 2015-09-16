There are several methods for getting a local development copy of EA Hub. These include:

* Using a premade vagrant image, which you may find easiest - for instructions see [[How to set up a local copy of EA Hub using the vagrant image]]
* Installing it on your computer's AMP stack - see 'How to set up a local development copy under Ubuntu' below (similar steps will work on other OSes, e.g. on Mac OS X using MAMP)
* Employing the user-friendly Acquia Dev Desktop program for Windows and Mac - see 'How to set up a local development copy using Acquia Dev Desktop' below

# How to set up a local development copy under Ubuntu

You can follow similar steps on a Mac using your own AMP stack (MAMP is recommended). The file paths will just be slightly different.

1. Install Drupal.
  1. Follow instructions on https://help.ubuntu.com/community/Drupal to install Apache, MySQL and PHP.
  1. Follow instructions on https://help.ubuntu.com/community/Drupal to install Drupal 7. Before actually running http://local.effectivealtruismhub.com/install.php you may need to do some of the set up steps below.
2. Clone the eahub Git repository into your directory of choice.
3. Copy the contents of `eahub/sites/all` into the `sites/all` of the Drupal `sites` directory. (For me, Drupal sites directory was located at `/usr/share/drupal7/sites`.)

   ```
   cp -r path-to-repo/eahub/sites/all /usr/share/drupal7/sites
   ```
4. Now you need to set up a multisite configuration for drupal. (Steps adapted from https://www.drupal.org/node/823990 . This uses a standard Apache 'virtual hosts' setup, which you can Google.)
  1. Append the line `127.0.0.1 local.effectivealtruismhub.com` to `/etc/hosts`.
  2. Add the following to your Apache config file (ideally the virtual hosts config file specifically), e.g. on Ubuntu `/etc/apache2/sites-enabled/000-default.conf`:

    ```
    <VirtualHost *:80>
      DocumentRoot /usr/share/drupal7
      ServerName local.effectivealtruismhub.com
    </VirtualHost>
    ```
  3. Create the MySQL database and user according to https://www.drupal.org/documentation/install/create-database
    * You can do this either via the command line (primarily using the `mysql` command) or via a GUI using 'phpMyAdmin'. YOu can install phpMyAdmin according to the first section of https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-14-04
  4. Tell drupal where to find your development directory (For me, drupal sites directory was located at /usr/share/drupal7/sites)

      ```
      ln -s path-to-repo/eahub/sites/effectivealtruismhub.com /usr/share/drupal7/sites/local.effectivealtruismhub.com
      ln -s path-to-repo/eahub/sites/effectivealtruismhub.com /usr/share/drupal7/sites/effectivealtruismhub.com

      ```

   5. Create local copy of dbconfig and settings. Afterwards, modify dbconfig.php to match the database, user and password you created in step 3 (replace mysql-db-for-eahub, mysql-user-for-eahub and mysql-user-for-eahub)

       ```
       cp path-to-repo/eahub/sites/effectivealtruismhub.com/dev.dbconfig.php path-to-repo/eahub/sites/effectivealtruismhub.com/dbconfig.php
       cp path-to-repo/eahub/sites/effectivealtruismhub.com/dev.settings.php path-to-repo/eahub/sites/effectivealtruismhub.com/settings.php

       ```
  6. Download and import the database.
    1. Download it using the details at http://bit.ly/1KXRPLu . You'll need to ask Tom Ash <tog.ash@gmail.com> for access to that, or just click "Request Access".
    2. Import it. You can do this with phpmyadmin or via the `mysql` command line command.
      * If you use phpmyadmin, you might need to increase the php upload limit in php.ini, follow instructions on http://stackoverflow.com/questions/3958615/import-file-size-limit-in-phpmyadmin (I found php.ini in /etc/php5/apache2/php.ini)
      * On the command line, run `mysql -u root_user_name -p local_database_name < /path/to/import_file.sql`
      * You might need to run local.effectivealtruismhub.com/install.php before importing the SQL (I did, but I don't think this is necessary)
5. Start your AMP stack if you haven't already. Visit http://local.effectivealtruismhub.com. If it looks like the EA Hub, congrats, you're up and running!
6. Log in via the link at the top right (which will take you to /user/login relative to your local install).
  1. An admin password for local copies is at http://bit.ly/1KXRPLu . If you don't already have access to it from getting the database ou'll need to ask Tom Ash <tog.ash@gmail.com> for access to that, or just click "Request Access".

The section Enabling Error Reporting on https://www.drupal.org/node/158043 can be helpful in dealing with situations where you get a completely blank page (index.php is at /usr/share/drupal7.index.php).

You might need to clear the caches (go to http://local.effectivealtruismhub.com/admin/config/development/performance and select to clear the caches) and reset the theme (http://local.effectivealtruismhub.com/admin/appearance/settings/corporateclean) before everything displays properly.

# How to set up a local development copy using Acquia Dev Desktop

This approach uses Acquia Dev Desktop, which is only available for Windows and Mac. Acquia Dev Desktop is a user-friendly program created by a company called Acquia to make installing Drupal locally easy.

1. Download and install Acquia Dev Desktop, or install an AMP stack
2. Go https://www.drupal.org/project/drupal and download and install the latest version of drupal.
3. Download a copy of the codebase and the database.
  2. https://github.com/tog22/eahub/tree/master/sites/effectivealtruismhub.com has the codebase. Run 'git clone https://github.com/tog22/eahub' to get a local copy of it. 
  3. Copy the contents of eahub/sites into the sites directory of your local drupal installation, including both the 'effectivealtruismhub.com' and 'all' directories. It's ok to overwrite the old 'all' directory, if you just downloaded drupal.
  4. Within your local version of /sites/effectivealtruismhub.com/, copy dev.settings.php and dev.dbconfig.php into versions of those files without the 'dev.' prefix. [not sure this is needed with Acquia DD - can someone confirm and edit if so? --Tom]
  1. http://bit.ly/1KXRPLu has instructions on getting the database. You'll need to ask Tom Ash <tog.ash@gmail.com> for access to that, or just click "Request Access".
4. Follow the standard Acquia Dev Desktop for importing a site from the Drupal code directory you just set up:
  1. Click the '+' button at the bottom left and select "Import local drupal site..." to get started.
  2. Set the local codebase folder to your Drupal code directory.
  3. Select "Start with MySQL database dump file" in the database menu
  4. To select a dump file, find the database file you just downloaded. It should be called something like eahub_db_day08-18hrs-30mins.sql.gz
  5. Click OK to move to the next screen
  6. Click the link to the local site. If it looks like the EA Hub, congrats, you're up and running!
5. Log in via the link at the top right (which will take you to /user/login relative to your local install).
  1. An admin password for local copies is at http://bit.ly/1KXRPLu . If you don't already have access to it from getting the database ou'll need to ask Tom Ash <tog.ash@gmail.com> for access to that, or just click "Request Access".

# Next steps

For more, see [[Administering Drupal]].