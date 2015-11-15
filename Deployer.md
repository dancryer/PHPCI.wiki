Triggers a deployment to run via Deployer(http://phpdeployment.org)

### Configuration Options:

* **remove** - Required - An array of files and / or directories to remove.

### Example Configuration:

```yml
complete:
    clean_build:
        remove:
            - composer.json
            - composer.phar
            - config.dev.php
```