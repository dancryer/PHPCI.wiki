## Pre-requisites:
* PHP 5.4+
* A web server such as Apache or Nginx. We prefer nginx.
* Composer (https://getcomposer.org/download/)
* Git (http://git-scm.com/downloads)
* A MySQL server to connect to (doesn't have to be on the same server.)
* PHPCI needs to be able to run `exec()` and `shell_exec()`, so make sure these functions are not disabled
* PHP must have OpenSSL support enabled.

## Mac Installation Guides
- Vanilla Mac Mavericks Server [Installation Guide](https://github.com/Block8/PHPCI/wiki/Vanilla-Mac-Mavericks-Server-Installation-Guide)
- Vanilla Mac Yosemite Server [Installation Guide](https://github.com/Block8/PHPCI/wiki/Vanilla-Installation-on-OS-X-10.10-Yosemite-with-OS-X-Server-4)

## Standard installation process:
* Go to your `www` directory, usually `/var/www`.
* Download composer `curl -sS https://getcomposer.org/installer | php`
* Get the project: `./composer.phar create-project block8/phpci phpci --keep-vcs --no-dev`
* Retrieve any missing composer dependencies: Go inside the installation dir with `cd phpci`. Bring composer inside with `cp ../composer.phar .`. Finally, update composer dependencies: `./composer.phar install` and then `./composer.phar update`
* Install the project: `php ./console phpci:install`
* Add a virtual host to your web server, pointing to the directory "public" where you cloned PHPCI into.
* You'll need to set up rewrite rules to point all non-existent requests to PHPCI.
* Set up a CRON or DAEMON job to automate the runs (see the FINALLY section below).

### Apache Example (require mod_rewrite installed):

`.htaccess` file inside the `public` directory of your PHPCI installation.
```sh
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.php [L]
</IfModule>
```

### Nginx Example: 

```
location / {
    try_files $uri /index.php$is_args$args;
}
```

### Lighttpd Example (lighttpd >= `1.4.24`):

This example uses the `$HTTP["host"]` conditional block because `$HTTP["url"]` blocks aren't supported with url rewriting in lighttpd <= `1.4.33` (source: [lighttpd docs for mod_rewrite](http://redmine.lighttpd.net/projects/1/wiki/Docs_ModRewrite)). In lighttpd >= `1.4.34` however, [this has been fixed](http://redmine.lighttpd.net/issues/2526).

### lighttpd <= `1.4.33`
```
$HTTP["host"] =~ "^phpci\.example\.com$" {
        # Rewrite all requests to non-physical files
        url.rewrite-if-not-file =
        (
            "^(.*)$" => "index.php/$1"
        )
}
```

### lighttpd >= `1.4.34`
```
$HTTP["url"] =~ "^\/PHPCI/$" {
        # Rewrite all requests to non-physical files
        url.rewrite-if-not-file =
        (
            "^(.*)$" => "index.php/$1"
        )
}
```

If you ~~would like~~ are forced to use lighttpd <= `1.4.24`, [you can use mod_magnet and Lua instead] (http://redmine.lighttpd.net/projects/1/wiki/AbsoLUAtion).

### Built-in PHP Server Example:

You can use the built-in PHP server `php -S localhost:8080` by adding `public/routing.php`.

```php
<?php

if (file_exists(__DIR__ . '/' . $_SERVER['REQUEST_URI'])) {
    return false; // serve the requested resource as-is.
} else {
    include_once 'index.php';
}
```

## Finally 

There are a couple ways of running PHPCI builds. If you want to run multiple builds at the same time, but don't mind waiting *up to* 1 minute for a cron job to execute, you should use the cron method.

### Cron method

You'll want to set up PHPCI to run as a regular cronjob, so run `crontab -e` and enter the following:

    * * * * * /usr/bin/php /path/to/phpci/console phpci:run-builds
    
Obviously, make sure you change the `/path/to/phpci` to the directory in which you installed PHPCI, and update the PHP path if necessary.

### Daemon method

If you only want to run one build at a time or want your builds to run immediately after they're created, you should use the daemonise method. Run the following command, from the root of your PHPCI installation:

```
nohup php daemonise phpci:daemonise > daemon.log &
```

Output will be streamed into the `daemon.log` file. You may encounter errors with composer (specifically related to the `$COMPOSER_HOME` environment variable) when running the above as root, so it may be necessary to run it as a normal user.


## Add Composer

```bash
cd /path/to/phpci
wget https://getcomposer.org/composer.phar
chmod +x composer.phar
```

## Permissions

The user under which your executed `crontab -e` above, should have write permissions to `PHPCI/build` directory.
So
```bash
chmod u+w PHPCI/build
```