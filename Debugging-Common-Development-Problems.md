## Circle Deployments
Because we use zero-downtime deployment, it can sometimes be difficult to see the logs of a failed build. To gain visibility into the logs:
1. Restart the deployment job in circle.
2. Log into the environment in the cloud foundry command line. `cf login --sso`
3. Wait for the deploy script in Circle to switch the `APP_NAME` to `APP_NAME-venerable`.
4. Begin trailing the logs in cloud foundry `cf APP_NAME`. 
5. Debug accordingly.

## Snyk updates
When a nightly deploy, or a PR triggers a snyk failure there are a number of remediations.
The first is to run `snyk wizard` to see if there is an available patch.
If there is no available patch, look at the Snyk vulnerability report an ensure that it is not a false positive.
If not, consider removing the dependency.

## Viewing log errors
1. Log into the Kibana instance hosted on [cloud.gov](logs.fr.cloud.gov).
2. If you know that the application error comes from a particular service (app) within Open Forest, you can filter by that application, by clicking on `Add a filter` and then in the `Fields` dropdown selecting `@cf.app`. 
3. For the `Operators` dropdown select `is`.
4. For the `Values` type in the app name. This will either be:
    * fs-middlelayer-api-staging
    * fs-middlelayer-api
    * fs-intake-api-trees-staging
    * fs-intake-api
    * forest-service-epermit (frontend production)
    * forest-service-trees-staging
5. Enter a query of what to search. If you want to search the message text enter `@message : YOURSEARCHTERM`. NOTE: If you like to search one of the commonly audit-able logging events you may want to try the following queries:
    * `@message : CONTROLLER`: to view what user has updated, created or accessed a resource
    * `@message : AUTHENICATION`: to view login and logout events
    * `@message : ERROR`: to view application errors.



