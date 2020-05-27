## Development Workflow

* Technology stack: Node.js, Angular 7, PostgreSQL, Docker

* Three long running branches “master”  “dev” and “staging” with a transient number of feature branches

![Failed Deployment Pipeline](https://github.com/USDAForestService/fs-open-forest/blob/master/imgs/failed_deployment_pipeline.jpg)

***

![Successful Deployment Pipeline](https://github.com/USDAForestService/fs-open-forest/blob/master/imgs/successful_deployment_pipeline.jpg)

* Internal workflow as depicted both failed and successful above:
  *  Create a feature branch off the dev branch
  *  Commit changes to feature branch
  *  If tests pass: Create a “pull request” (pr) targeting the dev branch
  *  Merge PR after it has been peer reviewed
  *  Run existing tests, plus build tasks and tests
  *  Delete feature branch after Jenkins builds and Deploys the application

## Deployment Pipeline Overview

* High level view of the deployment pipeline:
  * Provides a view into a specific deployment, how long a deployment took and what tests passed/failed. 
  * Gives you drill down capabilities into logs for each test to assist with remediating issues and dependencies.

![Deployment Pipeline Overview](https://github.com/USDAForestService/fs-open-forest/blob/master/imgs/development_overview_crop.png)

## Deployment Pipeline Checks

* Complete A-Z Build Time from push: 15-20min 

* If any of these tests fail, the request gets kicked back.

* Tests that run:
  * **Pa11y:** 508 accessibility compliance testing to WCAG2AA standards. 
  * **esLint:** Checks all code for pre-defined formatting.
  * **Sonarqube:** Vulnerability testing.
  * **Unit-Testing:** Every Angular component has an accompanying Unit test built to ensure all code is functioning the way it should.
  * **End to End Testing:** Building and testing the entire application and suite of tests against itself. 
