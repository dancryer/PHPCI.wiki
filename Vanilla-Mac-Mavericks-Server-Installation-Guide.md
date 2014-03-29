It is possible, with just a little bit of tweaking, to get PHPCI running on a vanilla Mavericks Server installation.

* Step 1. Install [Homebrew](http://brew.sh) as outlined on their site. Be sure to run 'brew doctor' to make sure everything is set up correctly.
* Step 2. Install MySQL using Homebrew. In your Terminal type: 'brew install mysql'.
  1. Follow the instructions at the end of the brew installation process for setting up MySQL to start automatically.
  2. Start MySQL as instructed.
  3. Log into MySQL as instructed.
  4. Create a new database 'phpci': ```CREATE DATABASE phpci;```
  5. Create a new user 'phpci' (substitute password, of course):
    ```
    use mysql;
    GRANT ALL PRIVILEGES ON *.* to 'phpci'@'localhost' IDENTIFIED by 'password' WITH GRANT OPTION;
    FLUSH PRIVILEGES;
    ```
  6. Exit out of MySQL by typing ```exit``` and hitting enter.
  7. Be sure to verify you can log into mysql using your newly created user:
```
mysql -u phpci -p password
```
  If this doesn't work, you will need to troubleshoot this before proceeding.
* Step 3. Now install PHPCI in the correct location:
```
cd /Library/Server/Web/Data/Sites
sudo git clone https://github.com/Block8/PHPCI.git
cd PHPCI
sudo composer install
sudo chmod +x ./console
sudo touch PHPCI/config.yml
sudo chmod 766 PHPCI/config.yml
sudo chmod 766 composer.json
```
* Step 4. Install [Composer](https://getcomposer.org/doc/00-intro.md) from your home directory (using Terminal):
```
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar composer
```
  Be sure to leave it in the PHPCI root directory ([issue explanation](https://github.com/Block8/PHPCI/issues/303)).
* Step 5. Next install Mavericks Server, if you haven't already, but do not turn Website services on just yet.
* Step 6. Open Server App, and go to the first item, typically named after your computer.
  1. Change your Host name to the url you want your machine accessed by.
  2. Change your computer name to something that makes sense.
* Step 7. Click on the Websites tab at the lower left.
* Step 8. If you want to host on a port other than 80, create a new website. Otherwise open the default web site settings by double-clicking on it.
* Step 9. Set the following items:
  1. Specify the root folder as '/Library/Server/Web/Data/Sites/PHPCI/public'
  2. Edit Advanced Settings and make sure that .htaccess overrides are turned on.
  3. Press OK.
* Step 10. Back at the terminal, edit the appropriate vhosts file in '/Library/Server/Web/Config/apache2/sites/'. If you are using the default site on port 80, it will be called 0000_any_80_.conf. Example: 'sudo nano /Library/Server/Web/Config/apache2/sites/0000_any_80_.conf'.
* Step 11. Make the following changes:
  1. Change the DocumentRoot to '"/Library/Server/Web/Data/Sites/PHPCI/public"'.
  2. Change the Directory directive to '<Directory "/Library/Server/Web/Data/Sites/PHPCI/public">'.
  3. Change AllowOverride to 'All'.
  4. Add the following before the closing </Directory> tag:
```
                RewriteEngine On
                RewriteCond %{REQUEST_FILENAME} !-f
                RewriteCond %{REQUEST_FILENAME} !-d
                RewriteRule . /index.php [L]
```
* Step 12. Back in Mavericks Server App, go to Web Sites, and turn the service on.
* Step 13. You should now be able to browse to your PHPCI server by clicking on the arrow at the bottom, by default called 'View Server Website'. But there is still a bit of Terminal work to do:
* Step 14. Run the following command to finish the installation on the Terminal (this will help if there are any errors):
```
cd /Library/Server/Web/Data/Sites/PHPCI/
sudo ./console phpci:install
```
  * Note that you may need to specify 127.0.0.1 as your database server, instead of using localhost.*
* Step 15. Once that is completed, verify that you can log into your PHPCI server.
* Step 16. If everything is working as expected, rename the install.php file for security:
```
sudo mv /Library/Server/Web/Data/Sites/PHPCI/public/install.php /Library/Server/Web/Data/Sites/PHPCI/public/install.old
``` 
* Step 17. That should be it!