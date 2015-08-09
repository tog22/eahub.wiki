This wiki is very much a collection of stubs - do expand on it.

# How to set up a local development copy of EA Hub itself

1. Download and install Acquia Dev Desktop (easiest approach for Windows and Mac), or install an AMP stack (for ubuntu, instructions on https://help.ubuntu.com/community/Drupal are fairly straightforward)
2. Download a copy of the codebase and the database (instructions to come, for now contact Tom). Extract them if they're compressed.
3. Follow the standard Acquia Dev Desktop for importing a site based on these (you can see them at http://tog.philosofiles.com/uploads/specific-people-only/eahub-tutorials-for-chris-c/how-to-set-up-acquia-dev-desktop-for-chris.mov )

# Setting up a local development copy under ubuntu
1. Follow instructions on https://help.ubuntu.com/community/Drupal to install Apache, MySQL, PHP, and finally Drupal.
2. Follow instructions on https://www.drupal.org/node/823990 to set up a multisite configuration for Drupal.
  1. Append the line `127.0.0.1 dev.effectivealtruismhub.com` to `/etc/hosts`.
  2. Add the following to `/etc/apache2/sites-enabled/000-default.conf`:

    ```
    <VirtualHost *:80>
      DocumentRoot /var/www/drupal
      ServerName dev.effectivealtruismhub.com
    </VirtualHost>
    ```

3. Create the MySQL database and user according to https://www.drupal.org/documentation/install/create-database#direct.
  1. Install phpMyAdmin according to https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-14-04.
  2. You might need to increase the php upload limit when importing the dump of the SQL data, follow instructions on http://stackoverflow.com/questions/3958615/import-file-size-limit-in-phpmyadmin
  