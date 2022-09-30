At present the development environment is currently being created. In the meantime the following is what we know so far:

## Git Workflow

The following is the flow of branches we will develop against:

### Feature Branch

Feature branches will be fully utilised, these will contain minimal changes to make the intended function work and should not contain work to facilitate other functionality.

Feature branches should be created from a feature branch, prior to merging a feature branch should be be updated from origin/development

### development

The development branch contains the code that is intended to be deployed onto production but awaiting a release. All feature branches are based from this branch.

Anyone is free to request a merge into development.

Once ready for release development will be merged into main

### main

The main branch is essentially the code that has been deployed to production (or is about to be).

Only the site admin is allowed to create a merge request into main.

At this point the version is tagged using [semver versioning](https://semver.org/).

## Releases

Production systems will be set to pull from the main branch in the remote Git on a nightly basis. In the event that database changes are required either of the following 2 will occur:

1. A script will be developed that the nightly job will run (this will use the tagged version number to identify what updates are required)
2. Manual intervention will take place to carry out the relevant upgrade

## Testing

Unit testing will be carried out using the test framework within dJango througout the CICD process.

Deployment testing (to be developed) will test to ensure the expected version has been deployed. This could for example be through [Selenium](https://www.selenium.dev/) testing