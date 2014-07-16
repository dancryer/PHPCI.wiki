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
    - "chmod u+x %buildpath%/bin/console"
    - "%buildpath%/bin/console build"
```
[See variables which you can use in shell commands](https://github.com/Block8/PHPCI/wiki/Interpolation)