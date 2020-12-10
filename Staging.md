We have a staging environment hosted adjacent to the production site at https://twlight-staging.wmflabs.org/.

Staging uses a copy of the production database and in most respects behaves like the Production tool.

[//]: # ( Preprod workflow routes users back to production site: We also have a pre-production EZProxy environment, which is linked to Staging and should allow testing of most authentication workflows.)

To test your changes on the Staging site, to test against live data or in a close-to-production environment, simply (force) push your commits to the `staging` branch (e.g. `git push origin <local_branch_name>:staging --force`).

Travis CI will build the staging branch (see branch builds [here](https://travis-ci.org/github/WikipediaLibrary/TWLight/branches)) and publish it to the `branch_staging` tag on [https://quay.io/repository/wikipedialibrary/twlight](https://quay.io/repository/wikipedialibrary/twlight?tab=tags). The staging server polls for new images with this tag every few minutes.

If you would like to test your changes in this environment and don't have push permissions for the repository, please let a member of the TWL team know and we can pull your code down.

## Fix migrations on staging.

The chances are good that the database will break when overwriting staging from a new branch due to incompatible migration graphs. The simplest fix is to restore a backup of production data in order to test your changes against real state; this requires SSH access to the staging server. These steps assume you have a working twlight stack.

* shell in: `ssh <staging.fqdn>`
* determine the most recent backup in the production directory: `ls -tr /data/project/prod/ | tail -n 1`
* copy that file into the staging folder: `sudo cp /data/project/prod/<filename> /data/project/staging/`
* become the twlight user `sudo su twlight`
* restore the backup `docker exec -it $(docker ps -q -f name=staging_twlight) /app/bin/twlight_restore.sh /app/backup/<filename>`

The restore script imports the database and files and then runs migrations, so the environment should be working correctly assuming that you don't see any console errors.