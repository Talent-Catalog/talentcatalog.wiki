Hotfix branches are used for preparing an unplanned release to production. You should use them when it is necessary to act immediately upon an undesired state of a live production version. For example, when a critical bug in production must be resolved immediately.

The sprint work of team members (on the staging branch) can continue, while another team member is preparing a quick production fix.

## Preparing the hotfix branch

A hotfix branch is created from master. For example, say version 2.1.0 is currently running in production but causing trouble due to a severe bug. But changes in staging are yet unstable. You may then branch off a hotfix branch and start fixing the problem:

```
# git checkout -b hotfix-2.1.1 master
```

Then, fix the bug and commit the fix in one or more separate commits.

```
# git commit -m "Fixed sever production problem"
```

## Finishing a hotfix branch

When the fix is ready and tested, the hotfix branch needs to be merged back into master, but also needs to be merged back into staging, in order to safeguard that the fix is included in the next release as well.

First, update master and tag the release:

```
# git checkout master
# git merge --no-ff hotfix-2.1.1
# git tag -a 2.1.1
```

Next, include the fix in staging too:

```
# git checkout staging
# git merge --no-ff hotfix-2.1.1
```

Finally, remove the temporary branch:

```
# git branch -d hotfix-2.1.1
```