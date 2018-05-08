# Git flow

## Develop Branch

### Fork repo
Fork project into your repositories.

### Checkout a working branch from develop branch
Checkout a new branch from the develop branch with a descriptive name:

`$ git checkout -b new_approve_function`

### Write code and tests
Write all your code and write tests when appropriate.

### Test your work
Make the test command passes with no warnings:
`$ npm run test`

### Add, commit, and merge
`$ git add -A`

`$ git commit -m "my changes info"`

`$ git checkout develop`

`$ git merge new_approve_function`

`$ git push`

### Submit PR
Open a PR into the develop branch.

### Build
Travis will build the project and push the new image:develop to Docker. If everything is working properly then we can merge to master.

## Master Branch (Admin only)
### Branch develop
Branching off develop into new branch, delete the following files:
`.dockerignore`
`Dockerfile`
`.travis.yml`
`README.md`

### New version
Update version in `package.json` and `ethpm.json`

### Merge with master branch
Merge with master and publish new package:

`$ truffle publish`

Eventually `.travis.yml` will do this in master, when the network [bug](https://github.com/trufflesuite/truffle/issues/354) in `truffle publish` is fixed.

### Update Docker
In https://github.com/NFhbar/Docker-SingleTxMultisig update `ENV SINGLE_TX_VERSION` and push.