Sends a build status email.

### Configuration Options:

* **committer** - Whether or not to send the email to the committer that prompted this build.
* **addresses** - A list of addresses to send to.
* **default_mailto_address** - A default address to send to.


**Note:** _This plugin will only work if you configured email settings during installation or configured them later in Admin Options > Settings > Email Settings_

### Configuration Example
See [[Adding-PHPCI-Support-to-Your-Projects]] for more options.
```yml
failure:
    email:
        committer: true
        default_mailto_address: one@example.com
```