Triggers a deployment of the project to run via [Deployer](http://phpdeployment.org)

**Configuration Options:**

| Field | Required? | Description |
|-------|-----------|-------------|
| `webhook_url` | Yes | The URL to your Deployer WebHook |
| `reason`      | No | Your deployment message. Default - PHPCI Build #%BUILD% - %COMMIT_MESSAGE% |
| `update_only` | No | Whether the deployment should only be run if the currently deployed branches matches the one being build. Default - true

Send a message if the build fails:
```yaml
success:
    deployer:
        webhook_url: "https://deployer.example.com/deploy/QZaF1bMIUqbMFTmKDmgytUuykRN0cjCgW9SooTnwkIGETAYhDTTYoR8C431t"
        reason: "PHPCI Build #%BUILD% - %COMMIT_MESSAGE%"
        upload_only: true
```