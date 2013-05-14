These are just some example yaml config files

```
setup:

prebuild:
  preferSymlink: true

verbose: true

test:
    php_unit:
        directory: "test/phpunit/"
        args: "--bootstrap 'test/phpunit/bootstrap.php' --configuration 'test/phpunit/phpunit.xml'"

complete:
```