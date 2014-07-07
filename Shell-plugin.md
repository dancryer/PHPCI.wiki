Runs a given Shell command.

**Note: ** _You must have defined, and set to true, the `ENABLE_SHELL_PLUGIN` flag in vars.php for this plugin to run.

### Configuration Options:

* **command** - Required - The shell command to run.

```yml
shell:
    command: "bin/console build"
```
 You should understand, that in old configuration type, you can run only one command!

### New format of Configuration Options

```yml
shell:
    - "cd /www"
    - "chmod u+x %BUILD_PATH%/bin/console"
    - "%BUILD_PATH%/bin/console build"
```

