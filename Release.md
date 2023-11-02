# Release Runbook

## Pre-Release

**Release Notes**

* Ensure release notes are up to date with all the changes and enhancements included in this release.
* Include any library version updates in developer notes.
* Distribute the final release notes to users, notifying them of the upcoming release.

**Freeze Staging Environment**

* Temporarily restrict any changes to the staging environment for a week to ensure stability for testing purposes.

**Mob Testing**

* Organise mob testing session(s) to evaluate the new features and changes in the staging environment.

## Release

**Merge Staging Branch into Master**

* Execute the merge from the staging branch to the master branch.

**Confirm AWS Task Definition**

* Prior to restarting the AWS service verify that it is correctly pointing to the correct task definition for the release.

**Restart AWS Production Service**

* Notify users that the service will be restarted.
* Perform the necessary steps to restart the production deployment.
* Notify users that the service has been restarted.

## Post-Release

**Confirm External System Connections**

Verify the Talent Catalog service is connected to Salesforce and Elasticsearch.

**Re-index Production Elastic Search Cluster**

* If necessary, execute the re-indexing process on the production elastic search cluster using the esload?reset system API
* Post an update on Slack informing users that the re-indexing process is currently underway.
* Post an update on Slack when the re-indexing is complete.

Note: Ensure that all team members involved in the release are notified in advance of their respective tasks and are available during their designated time slots.


# Hotfix Branches

Hotfix branches are used for preparing an unplanned release to production. You should use them when it is necessary to act immediately upon an undesired state of a live production version. For example, when a critical bug in production must be resolved immediately.

The sprint work of team members (on the staging branch) can continue, while another team member is preparing a quick production fix.


## Prepare the hotfix branch

A hotfix branch is created from master. For example, say version 2.1.0 is currently running in production but causing trouble due to a severe bug. But changes in staging are yet unstable. You may then branch off a hotfix branch and start fixing the problem:

```
# git checkout -b hotfix-2.1.1 master
```
or in Intellij, click on drop down of branches, click on master, then click on "New branch from master"

Then, fix the bug and commit the fix in one or more separate commits.

```
# git commit -m "Fixed severe production problem"
```
or in Local Changes, click on Commit icon, select any extra options (such as Optimize imports, Analyze code, Check Todos, Update copyright etc), and click on Commit and push.


## Merge the hotfix branch into master

When the fix is ready and tested, the hotfix branch needs to be merged back into master, but also needs to be merged back into staging, in order to safeguard that the fix is included in the next release as well.

First, update master and tag the release:

```
# git checkout master
# git merge --no-ff hotfix-2.1.1
# git tag -a 2.1.1
# git push origin master --tags
```

Or in Intellij, switch to master branch, and select Git|Merge from the menu and select the hotfix branch from the drop down. Then select Git | Push from the menu to push up to the Git server.


## Open a Git issue for the hotfix

Go to GitHub and navigate to the Talent Catalog repository [issues](https://github.com/Talent-Catalog/talentcatalog/issues).

Create a new issue and provide full details about the hotfix.


## Create a pull request for the hotfix branch into staging

Before creating a pull request, make sure the hotfix-2.1.1 branch is pushed to your remote repository:

```
# git push origin hotfix-2.1.1
```

Or in Intellij, switch to hotfix-2.1.1 branch, and select Git | Push from the menu to push up to the Git server.

On GitHub navigate to the Talent Catalog repository [branches](https://github.com/Talent-Catalog/talentcatalog/branches).

Click on the "New pull request" button next to the hotfix-2.1.1 branch selection.

On the compare page, make sure the base repository branch is set to the staging branch. Ensure the head repository branch is set to the hotfix-2.1.1 branch.

Review the changes that will be included in the pull request. Ensure they are correct.

Give your pull request a title and description to explain the changes. Then click on the "Create pull request" button.

The pull request will be created for team review. When approved, merge the pull request into the staging branch and delete the hotfix-2.1.1 branch to complete the workflow.



