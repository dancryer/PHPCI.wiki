Runs PHP Mess Detector against your build. Records some key metrics, and also reports errors and warnings.

## Configuration
### Options
* **allowed_warnings** [int, optional] - The warning limit for a successful build.
* **suffixes** [array, optional] - An array of file extensions to check.
* **ignore** [array, optional] - An array of files/paths to ignore, defaults to the build_settings ignore list.
* **path** [string, optional] - Directory in which PHPMD should run.
* **rules** [array, optional] - Array of rulesets that PHPMD should use when checking your build or a string containing at least one slash, will be treated as path to PHPMD ruleset.


### Example
```yml
test:
  php_mess_detector:
    rules: 
        - "codesize"
        - "unusedcode" 
        - "naming"
        - "somedir/customruleset.xml"
    allow_failures: true
    zero_config: true # do not make build as failed if something was detected
```