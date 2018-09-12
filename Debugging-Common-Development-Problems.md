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
