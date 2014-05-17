Updating PHPCI to the latest release, or even dev-master updates is something that will need to be done from time to time. Most of this may be self-explanatory, but for clarity and completeness, it should be added to the documentation.

1. Go to your PHPCI root folder in a Terminal.
2. Pull the latest code. On Linux and Mac this would look like this: `sudo git pull`
3. Go to the PHPCI Plugin Admin page, and re-add the plugins you use, if necessary.
4. Return to the PHPCI root folder in your Terminal window.
5. Update the PHPCI database: `sudo ./console phpci:update`
6. Update the composer and its packages:
  ```shell
  sudo composer self-update
  sudo composer update
  ```
7. Return to the PHPCI admin and run a build to make sure everything is working as expected.