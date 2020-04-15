We have a staging environment hosted adjacent to the production site at https://twlight-staging.wmflabs.org/.

Staging uses a copy of the production database and in most respects behaves like the Production tool. EZProxy functionality may not work, because we don't have an equivalent staging environment for the proxy. If you have not been authorized to access a resource on production, becoming authorized on staging will not update the EZProxy configuration. To test EZProxy workflows you may need to authorize your access on production first.

If you would like to test your changes in this environment, to test against live data or in a close-to-production environment, please let a member of the TWL team know and we can pull your code down.