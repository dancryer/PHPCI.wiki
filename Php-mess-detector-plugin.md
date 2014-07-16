Runs PHP Mess Detector against your build. Records some key metrics, and also reports errors and warnings.

### Configuration Options:

* **allowed_warnings** - Optional - The warning limit for a successful build.
* **suffixes** - Optional - An array of file extensions to check.
* **ignore** - Optional - An array of files/paths to ignore, defaults to the build_settings ignore list.
* **path** - Optional - Directory in which PHPMD should run.
* **rules** - Optional - Array of rulesets that PHPMD should use when checking your build or a string containing at least one slash, will be treated as path to PHPMD ruleset.


### Example config:

```yml
php_mess_detector:
    rules: 
        - "codesize"
        - "unusedcode" 
        - "naming"
        - "somedir/customruleset.xml"
    allow_failures: true
    zero_config: true # do not make build as failed if something was detected
```