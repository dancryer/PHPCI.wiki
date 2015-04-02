Similar to the [standard PHP Lint plugin](https://github.com/Block8/PHPCI/wiki/Lint-plugin), except that it uses the [PHP Parallel Lint](https://github.com/JakubOnderka/PHP-Parallel-Lint) project to run.

## Configuration
### Options
* **directory** [optional] - directory to inspect (default: build root)
* **ignore** [optional] - directory to ignore (default: inherits ignores specified in setup)

### Example
```yml
test:
  php_parallel_lint:
    directory: "app"
    ignore: "test"
```
