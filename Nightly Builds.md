If you would like to do for e.g. nightly builds, it is possible to perform a build via webhook.

**Example 1:**
`curl --data "branch=<branch>&commit=<commit>" http://phpci.example.com/webhook/git/<project_id>`

**Example 2:**
`curl http://phpci.example.com/webhook/git/<project_id>`

The default branch is the master branch.

If you want to do automatically nightly builds you can create a cron with one of the commands above.