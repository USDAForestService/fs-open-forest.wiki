# Development Workflow

* ### Three long running branches “master”  “dev” and “staging” with a transient number of feature branches

* ### Internal workflow:
  *  Create a feature branch off the dev branch
  *  Commit changes to feature branch
  *  If tests pass: Create a “pull request” (pr) targeting the dev branch
  *  Merge PR after it has been peer reviewed
  *  Run existing tests, plus build tasks and tests
  *  Delete feature branch after Jenkins builds and Deploys the application
