Runs PHP Coding Standards Fixer against your build.

## Configuration
### Options
* **verbose** [bool, optional] - Whether to run in verbose mode (default: false)
* **diff** [bool, optional] - Whether to run with the `--diff` flag enabled (default: false)
* **level** [string, optional] - `psr0`, `psr1`, `psr2` or `all` (default: all)
* **workingdir** [string, optional] - The directory in which PHP CS Fixer should work (default: build root)

### Example
```yml
test:
  php_cs_fixer:
    verbose: true
    diff: true
    level: "all"
    workingdir: "my/dir/path"
```
