# Deployment #

All services are automatically deployed when pull requests are merged into `master` (for production),
`staging` for staging or `dev` (for development) branches.

When pull request is merged, GitHub or Bitbucket triggers a hook which sends a request to Jenkins server.

Jenkins deploys a service depending on branch and repo.

Deployment process includes:

* updating source files on server,
* cleaning up assets folders,
* migrating working database,
* migrating test database,
* running tests.
