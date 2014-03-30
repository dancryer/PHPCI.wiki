Note: This guide is not complete and is under review and revamping.

1. Install OS X Server from the App Store.
2. Install XCode from the App Store.
  1. Open XCode.
  2. Open Preferences > Locations.
  3. Select the latest version of the Command Line Tools.
  4. Close Preferences and Quit XCode.
  5. Open a Terminal and type: `xcode-select --install` and click the Install button in the resulting alert window.
3. Install MySQL:
  1. Open a Terminal, and type: `bash <(curl -Ls http://git.io/eUx7rg)`
  2. Enter your account password and follow the rest of the instructions.
  3. This will have installed MySQL, a preference pane, and MySQL Pro for you, if you chose to do so.
  4. Get your MySQL root password, which was saved in a text file on your desktop:
    ```
cat ~/Desktop/MYSQL_PASSWORD
    ```
  5. Use that password to log into mysql:
    ```
cd ~
mysql -u root -p
    ```
  6. Create the new PHPCI database:
    ```
CREATE DATABASE phpci;
    ```
  7. Create the new PHPCI user, of course supplementing 'password' with your own password:
    ```
use mysql;
GRANT ALL PRIVILEGES ON *.* to 'phpci'@'localhost' IDENTIFIED by 'password' WITH GRANT OPTION;
FLUSH PRIVILEGES;
    ```
  8. Exit MySQL if all went well using the `exit` command.
  9. Test that the new PHPCI user has access:
    ```
mysql -u phpci -p
    ```
    If all went well, you should now be at the mysql prompt. Go ahead and exit back out.
3. Install mCrypt:
  1. Open a Terminal and enter:
    ```
cd ~
mkdir ~/mcrypt
cd ~/mcrypt
curl -O http://tcpdiag.dl.sourceforge.net/project/mcrypt/Libmcrypt/2.5.8/libmcrypt-2.5.8.tar.gz
    ```
  2. Determine the version of PHP installed: `php -v`. As of Mavericks 10.9.2 PHP is running at version 5.4.24. If your version varies, please adjust the file names in the following steps accordingly.
  3. Download the appropriate [source code in tar.gz](http://php.net/releases/index.php) for your php version into the mcrypt folder.
  4. Expand both files and remove the archives:
    ```
cd ~/mcrypt
tar -zxvf libmcrypt-*.tar*
tar -zxvf php-*.tar*
rm *.tar*
    ```
  5. Install autoconf:
    ```
cd ~/mcrypt
curl -O http://ftp.gnu.org/gnu/autoconf/autoconf-latest.tar.gz
tar xvfz autoconf-latest.tar.gz
cd autoconf-*
./configure
make
sudo make install
    ```
  5. Configure libmcrypt:
    ```
cd ~/mcrypt/libmcrypt-*
./configure
make
sudo make install
    ```
  6. Compile PHP mcrypt extension:
    ```
cd ~/mcrypt/php-*/ext/mcrypt/
/usr/bin/phpize
    ```
    The output should look something like the following:
    > PHP Api Version:         20100412
    > Zend Module Api No:      20100525
    > Zend Extension Api No:   220100525
    ```
./configure
make
sudo make install
    ```
    This should result in the following text at the end:
    > Libraries have been installed in:
    >    /Users/localadmin/mcrypt/php-5.4.24/ext/mcrypt/modules
  7. Add the module to php.ini:
    ```
sudo nano /etc/php.ini
    ```
    If this file is empty, `CTRL-X` out of nano, and do the following, then nano back into php.ini with the above command (otherwise skip this):
    ```
sudo cp /etc/php.ini.default /etc/php.ini
sudo chmod u+w /etc/php.ini
    ```
    Scroll to the end of the file and add the following line:
    ```
extension=mcrypt.so
    ```
    Look for the `extension_dir` declaration using `CTRL-W`. It should look something like this:
    > extension_dir = "/usr/lib/php/extensions/no-debug-non-zts-20100525/"
  8. Restart Apache:
    ```
sudo apachectl restart
    ```
  9. Verify that mcrypt is installed, by searching through the output for crypt (open a new Terminal window using `CMD-T`, then type the following command, then use `CMD-F` to find 'mcrypt'):
    ```
php -i
    ```
  10. Delete the mcrypt folder we used for installation:
    ```
cd ~
rm -R mcrypt
    ```
4. (Optional) If your project uses MongoDB, you will need to install it as well:
  1. Install the latest version of MongoDB:
    ```
mkdir ~/mongo
cd ~/mongo
curl -O http://fastdl.mongodb.org/osx/mongodb-osx-x86_64-2.4.9.tgz
tar -zxvf mongodb-osx-x86_64-2.4.9.tgz
sudo mkdir -p /usr/local/mongodb-osx-x86_64-2.4.9
    ```
  2. Then (commands are separated to ensure that the sudo password isn't filled in by accident):
    ```
sudo cp -R -n mongodb-osx-x86_64-2.4.9/ /usr/local/mongodb-osx-x86_64-2.4.9
sudo mkdir /data
sudo mkdir /data/db
sudo chown `id -u` /data/db
    ```
  3. Now we need to add the MongoDB binaries to the environment PATH variable:
    ```
sudo nano /etc/paths
    ```
  4. Add the following to the end of the file on a new line:
    ```
/usr/local/mongodb-osx-x86_64-2.4.9/bin
    ```
    Then hit `CTRL-X` and save and close.
  5. At this point you will need to restart your Mac to see the path changes.
  6. Test that MongoDB works:
    ```
cd ~
mongod
    ```



Credits:
* [MySQL Installation Guide](http://www.macminivault.com/mysql-mavericks/)
* [mCrypt Installation Guide](http://coolestguidesontheplanet.com/install-mcrypt-php-mac-osx-10-9-mavericks-development-server/)
* [MongoDB Installation Guide](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/)
* 


It is possible, with just a little bit of tweaking, to get PHPCI running on a vanilla Mavericks Server installation.

1. Install [Homebrew](http://brew.sh) as outlined on their site. Be sure to run

  ```
brew doctor
  ```

  to make sure everything is set up correctly.
2. Install all requisites using Homebrew:

  ```
brew install php55
  ```
  Follow the instructions at the end of the install to get it configured on your system. Be sure to update the Apache and CLI settings. Be sure to [set your timezone in the new php.ini](http://stackoverflow.com/questions/16765158/date-it-is-not-safe-to-rely-on-the-systems-timezone-settings-in-codeigniter) file as well, as otherwise PHPCI will complain when running builds.
3. Then install the modules and packages we need:

  ```
brew install php55-xdebug php55-mcrypt mongodb composer
  ```

4. Install MySQL using Homebrew. In your Terminal type: 

  ```
brew install mysql
  ```

  1. Follow the instructions at the end of the brew installation process for setting up MySQL to start automatically.
  2. Start MySQL as instructed.
  3. Log into MySQL as instructed.
  4. Create a new database 'phpci':

    ```
CREATE DATABASE phpci;
    ```

  5. Create a new user 'phpci' (substitute password, of course):

    ```
use mysql;
GRANT ALL PRIVILEGES ON *.* to 'phpci'@'localhost' IDENTIFIED by 'password' WITH GRANT OPTION;
FLUSH PRIVILEGES;
    ```

  6. Exit out of MySQL by typing

    ```
exit
    ```

  and hitting enter.
  7. Be sure to verify you can log into mysql using your newly created user:

    ```
mysql -u phpci -p password
    ```

    If this doesn't work, you will need to troubleshoot this before proceeding.
4. Now install PHPCI in the correct location. Be sure to substitute <username> with the local computer admin user that set up OS X Server (you will get chmod() permission errors when building if this is set incorrectly, may require some troubleshooting):

  ```
cd /Library/Server/Web/Data/Sites
sudo git clone https://github.com/Block8/PHPCI.git
sudo chmod -R <username> PHPCI
cd PHPCI
sudo composer install
sudo chmod +x ./console
sudo touch PHPCI/config.yml
sudo chmod 766 PHPCI/config.yml
sudo chmod 766 composer.json
  ```

7. Next install Mavericks Server, if you haven't already, but do not turn Website services on just yet.
8. Open Server App, and go to the first item, typically named after your computer.
  1. Change your Host name to the url you want your machine accessed by.
  2. Change your computer name to something that makes sense.
9. Click on the Websites tab at the lower left.
10. If you want to host on a port other than 80, create a new website. Otherwise open the default web site settings by double-clicking on it.
Step 9. Set the following items:
  1. Specify the root folder as '/Library/Server/Web/Data/Sites/PHPCI/public'
  2. Edit Advanced Settings and make sure that .htaccess overrides are turned on.
  3. Press OK.
11. Back at the terminal, edit the appropriate vhosts file in '/Library/Server/Web/Config/apache2/sites/'. If you are using the default site on port 80, it will be called 0000_any_80_.conf. Example:

  ```
sudo nano /Library/Server/Web/Config/apache2/sites/0000_any_80_.conf
  ```

12. Make the following changes:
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

13. Back in Mavericks Server App, go to Web Sites, and turn the service on.
14. You should now be able to browse to your PHPCI server by clicking on the arrow at the bottom, by default called 'View Server Website'. But there is still a bit of Terminal work to do:
15. Run the following command to finish the installation on the Terminal (this will help if there are any errors):

  ```
cd /Library/Server/Web/Data/Sites/PHPCI/
sudo ./console phpci:install
  ```

  ** Note that you may need to specify 127.0.0.1 as your database server, instead of using localhost. **
16. Once that is completed, verify that you can log into your PHPCI server.
17. If everything is working as expected, rename the install.php file for security:

  ```
sudo mv /Library/Server/Web/Data/Sites/PHPCI/public/install.php /Library/Server/Web/Data/Sites/PHPCI/public/install.old
  ``` 

18. If you are using git for any of your projects, you will likely get the following error:

  ```
Failed to clone remote git repository.
  ```

  To get around this, schedule a build in PHPCI, then run the build command manually:

  ```
sudo /usr/bin/php /Library/Server/Web/Data/Sites/PHPCI/console phpci:run-builds
  ```

  This will add the RSA key for your git repo host to your key file, essentially telling the system that you trust this server. (This is discussed in detail in [issue #114](https://github.com/Block8/PHPCI/issues/114).)