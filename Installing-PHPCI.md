####Pre-requisites:
* PHP 5.3.3+
* A web server. We prefer nginx.
* Git to clone this repository.
* A MySQL server to connect to (doesn't have to be on the same server.)
* PHPCI needs to be able to run `exec()` and `shell_exec()`, so make sure these functions are not disabled
* PHP must have OpenSSL support available and enabled.

#### The installation process:
(If you are installing on Mac, see [Vanilla Mac Mavericks Server Installation Guide](https://github.com/Block8/PHPCI/wiki/Vanilla-Mac-Mavericks-Server-Installation-Guide).)
* Step 1: `git clone https://github.com/Block8/PHPCI.git`
* Step 2: `cd PHPCI`
* Step 3: `composer install`
* Step 4: `chmod +x ./console`
* You can now choose to use either the web installer `/install.php` via your browser, or the console installer: `./console phpci:install`
* Add a virtual host to your web server, pointing to the directory "public" where you cloned PHPCI into.
* You'll need to set up rewrite rules to point all non-existant requests to PHPCI.

**Apache Example (require mod_rewrite installed)**:

```sh
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /path/to/phpci/public
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.php [L]
</IfModule>
```

**Nginx Example**: 

```
location / {
    try_files $uri $uri/ /index.php$is_args$args;
}
```

**Built-in PHP Server Example**:

You can use the built-in PHP server `php -S localhost:8080` by adding `public/routing.php`.

```
<?php

if (file_exists(__DIR__ . '/' . $_SERVER['REQUEST_URI'])) {
    return false; // serve the requested resource as-is.
} else {
    include_once 'index.php';
}
```

**Finally** 

You'll want to set up PHPCI to run as a regular cronjob, so run `crontab -e` and enter the following:

    * * * * * /usr/bin/php /path/to/phpci/console phpci:run-builds
    
Obviously, make sure you change the `/path/to/phpci` to the directory in which you installed PHPCI, and update the PHP path if necessary.