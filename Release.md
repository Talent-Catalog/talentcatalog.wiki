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

**Re-index Production Elastic Search Cluster**

* If necessary, execute the re-indexing process on the production elastic search cluster using the esload?reset system API
* Post an update on Slack informing users that the re-indexing process is currently underway.
* Post an update on Slack when the re-indexing is complete.

Note: Ensure that all team members involved in the release are notified in advance of their respective tasks and are available during their designated time slots.




