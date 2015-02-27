A simple plugin that allows you to run [Codeception](http://codeception.com/) tests.

### Configuration Options:

* **config** - Required - Can be either a single string pointing to a Codeception configuration file, or an array of configuration file paths. By default this is called `codeception.yml` and will be in the root of your project.

##### Example on running codeception with default settings (when tests are in tests/ directory):

```
  codeception:
    config: "."
    log_path: "tests/_log"
```

The log_path value will need to be changed if you have your tests directory somewhere other than in the root of the project.