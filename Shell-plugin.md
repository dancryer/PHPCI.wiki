Runs a given Shell command.

**Note: ** _You must have defined, and set to true, the `ENABLE_SHELL_PLUGIN` flag in vars.php for this plugin to run.

### Configuration Options:

* **command** - Required - The shell command to run.

```yml
setup:
    shell:
        command: "bin/console build"
```
 You should understand, that in old configuration type, you can run only one command!

### New format of Configuration Options

```yml
setup:
   shell:
       - "cd /www"
       - "chmod u+x %buildpath%/bin/console"
       - "%BUILD_PATH%/bin/console build"
```

#### Each new command forgets about what was before

So if you want cd to directory and then run script there, combine those two commands into one like:

```yml
setup:
    shell:
        - "cd %BUILD_PATH% && php artisan migrate" # Laravel Migrations
```


[See variables which you can use in shell commands](https://github.com/Block8/PHPCI/wiki/Interpolation)