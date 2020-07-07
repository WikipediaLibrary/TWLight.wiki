We have a staging environment hosted adjacent to the production site at https://twlight-staging.wmflabs.org/.

Staging uses a copy of the production database and in most respects behaves like the Production tool. We also have a pre-production EZProxy environment, which is linked to Staging and should allow testing of most authentication workflows.

To test your changes on the Staging site, to test against live data or in a close-to-production environment, simply (force) push your commits to the `staging` branch (e.g. `git push origin <local_branch_name>:staging --force`) and your changes will be reflects in the staging tool before long.

If you would like to test your changes in this environment and don't have push permissions for the repository, please let a member of the TWL team know and we can pull your code down.