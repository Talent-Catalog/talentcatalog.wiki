# Release Notes
* https://talent-catalog.github.io/talentcatalog/v260
* https://talent-catalog.github.io/talentcatalog/v251
* https://talent-catalog.github.io/talentcatalog/v250
* https://talent-catalog.github.io/talentcatalog/v240
* https://talent-catalog.github.io/talentcatalog/v230
* https://talent-catalog.github.io/talentcatalog/release_notes_v2_2_3.html
* https://talent-catalog.github.io/talentcatalog/release_notes_v2_2_2.html
* https://talent-catalog.github.io/talentcatalog/release_notes_v2_2_1.html
* https://talent-catalog.github.io/talentcatalog/release_notes_v2_2_0.html
* https://talent-catalog.github.io/talentcatalog/release_notes_v2_1_0.html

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

**Complete Pre-release actions**

* Check and execute any pre-release tasks in the Release Planning task list.

## Release

**Merge Staging Branch into Master**

* Execute the merge from the staging branches to the master branches for each service repository that is being released.

**Confirm AWS Task Definition**

* Prior to restarting the AWS service verify that it is correctly pointing to the correct task definition for the release.

**Trigger Production Image Deployment**

Production image deployments for GRN and TC (TBB + OPC) are independent and manually triggered.
Use the production workflow dispatch to run build, test, and deployment in one flow:

1. Go to the [Actions tab](https://github.com/Talent-Catalog/talentcatalog/actions) of the repository
2. Select the workflow `tc-prod-build-deploy`
3. Click Run workflow and select the target environment from the dropdown:

Option | What it deploys
--     | --
grn    | GRN production only (eu-west-2, ECR: grn-core:grn-prod)
tbb    | TC production: TBB legacy prod (us-east-1) and OPC prod (eu-west-2) in a single run
both   | GRN production and TC production (all three ECR targets)

The build and test step runs first and must pass before any deploy job starts. The deploy-grn-prod and deploy-tc-prod jobs run in parallel once tests pass.

Important notes:

- Use grn when GRN is being released independently of TC.
- Use tbb when releasing TC to both the TBB legacy and OPC production accounts simultaneously.
- Use both only when GRN and TC are being released together in the same release cycle.
- Staging deployments are unaffected and continue to trigger automatically on any push to the staging branch via tc-test-build-deploy.

Future migration note: Once OPC fully replaces TBB legacy as the TC production environment, the TBB legacy deploy step will be removed from the tbb option. The Wiki will be updated at that point.



**Restart AWS Production Service**

* Perform the necessary steps to restart the production deployment for all the services that are being updated.
* Check the Release Planning task list for any post-release, system-admin or translation actions that need to be performed before users are notified. If so, action these.
* Notify users that the service has been (successfully) restarted.

## Post-Release

**Confirm External System Connections**

Verify the Talent Catalog service is connected to Salesforce.

Note: Ensure that all team members involved in the release are notified in advance of their respective tasks and are available during their designated time slots.


# Hotfix Branches

Hotfix branches are used for preparing an unplanned release to production. You should use them when it is necessary to act immediately upon an undesired state of a live production version. For example, when a critical bug in production must be resolved immediately.

The sprint work of team members (on the staging branch) can continue, while another team member is preparing a quick production fix.


## Prepare the hotfix branch

A hotfix branch is created from master. For example, say version 2.1.0 is currently running in production but causing trouble due to a severe bug related to a search filter, described in GitHub issue #1209. You may then branch off an updated version of master, applying the naming convention `hotfix-<tcversion#>-<githubissue#>-<descriptive-name>` — in this case, `hotfix-2.1.0-1209-occupation-search-filter-bug`.

Remember to periodically merge the updated version of master into your working branch, in case other hot fixes have been added since your work began. As always it's better to resolve merge conflicts on an ongoing basis rather than altogether at the end. This is particularly true in the case of hot fixes since only maintainers have the ability to push to master and so a colleague may be completing your work in this instance.

```
# git checkout -b hotfix-2.1.0-1209-occupation-search-filter-bug master
```
Or in Intellij, click on drop down of branches, click on master, then click on "New branch from master"

Then, fix the bug and commit the fix in one or more separate commits and push your changes up to GitHub.

```
# git commit -m "Fixed severe production problem"
# git push origin hotfix-2.1.0-1209-occupation-search-filter-bug
```

Or in Local Changes, click on Commit icon, select any extra options (such as Optimize imports, Analyze code, Check Todos, Update copyright etc), and click on Commit and push.


## Merge the hotfix branch into master

When the fix is ready and tested, the hotfix branch needs to be merged back into master, but also needs to be merged back into staging, in order to safeguard that the fix is included in the next release as well.

First, update master and tag the release, resolving any conflicts before pushing:

```
# git checkout master
# git merge --no-ff hotfix-2.1.0-1209-occupation-search-filter-bug
```

Resolve any conflicts from the command line or IntelliJ UI.

```
# git tag -a tcversion#
# git push origin master --tags
```

Or in Intellij, switch to master branch, and select Git|Merge from the menu and select the hotfix branch from the drop down. Then select Git | Push from the menu to push up to the Git server.


## Create a pull request for the hotfix branch into staging

Navigate to the Talent Catalog repository on GitHub and locate the [branches](https://github.com/Talent-Catalog/talentcatalog/branches) section.

Click on the "New pull request" button next to the hotfix branch.

On the comparison page, ensure that the base repository branch is set to the staging branch, and that the head repository branch is set to the hotfix branch.

Review the changes that will be included in the pull request. Provide a descriptive title and description for the pull request that explains the production issue and the changes you've made in the hotfix to resolve it. Then, click on the "Create pull request" button.


## Closing the hotfix branch

The pull request will be generated for team review. Once it's approved, proceed to merge the pull request into the staging branch in the usual way. 

After merging, you can safely delete the otfix branch to complete the workflow.


# Cherry-picking Hot-fixes

Sometimes, after changes are committed to a branch opened against the **staging** branch, it becomes necessary to release those changes into **production** immediately without waiting for the next full release. In such cases, the required changes can be cherry-picked from **staging** into a **hotfix branch** taken off of **master**. 

This process is typically used when a feature or fix committed to staging is deemed critical enough to warrant a production release ahead of schedule.

## Prepare the Hotfix Branch

To begin, create a **hotfix branch** from the `master` branch, just as you would with any hotfix. This branch will be used to isolate the urgent changes and push them to production. 

Taking our earlier example, but in this case the bug fix had already gone into staging, you would create a new hotfix branch as follows:

```bash
# git checkout -b hotfix-2.1.0-1209-occupation-search-filter-bug
```
Or, in IntelliJ, click on the drop-down of branches, select `master`, then click on "New branch from master."

## Cherry-pick Changes from your Feature Branch

Below is the process for cherry-picking changes using IntelliJ.

**1. Identify the Commits to Cherry-pick from your Feature Branch**

In IntelliJ, use the branch selector to find and check out the desired feature branch. Once the branch is checked out, pull any latest updates by selecting Git -> Pull. 

Then, in the **Git tool window** select the **Log** tab, then find and select the relevant feature branch from the list of branches. Browse through the commit history and identify the specific commits to cherry-pick.

**2. Switch to the Hotfix Branch and Cherry-pick the Commits**

Next, switch to your **hotfix branch** that you created from master a few steps prior.

With the hotfix branch checked out, return to the **Git Log** window, right-click on the desired commit and choose **Cherry-pick** from the context menu. If you need to cherry-pick multiple commits, you can select them by holding down `Ctrl` (Windows/Linux) or `Cmd` (Mac) while clicking, then right-click and choose **Cherry-pick**.

_Note that Cherry Picking on pull request log entries on your branch using Intellij won't work (a Git error occurs). You can ignore pull requests unless subsequent commits build on code brought in by the pull requests. If that is the case - you will have to find another way to do the hotfix._

**3. Resolve Conflicts (if any)**

If there are any conflicts during the cherry-pick process, IntelliJ will notify you. You can resolve these conflicts using IntelliJ’s **Merge Conflicts** tool. After resolving the conflicts, to continue the cherry-pick, select **Continue Cherry-pick** from the notification or through the **Git** menu.

**4. Push the Changes to GitHub**

Once the cherry-pick operation is complete and any conflicts have been resolved, you can push the changes to GitHub. Use **Git -> Push** to push the changes in the hotfix branch to the remote repository.


## Merge the Hotfix Branch into Master

Once the cherry-picked changes have been tested and validated in the **hotfix branch**, they can be merged into **master** to deploy the fix or feature to production.

In IntelliJ, switch to the `master` branch, use the **Merge** option from the Git menu to merge the hotfix branch, and then **Push** the changes to the remote repository.

## Merge master into staging

Since the fix originally came from staging, the code is already there. However it is good to merge master back into staging. Otherwise the two branches commit history will diverge.


# Applying Hot-fixes as Patches

In some situations, cherry-picking commits from a feature branch into a hotfix branch may not be practical or safe -- especially when the feature branch contains multiple merge commits or entangled changes that are difficult to isolate. In these cases, you can use a **patch-based approach** to apply the desired code changes cleanly onto a hotfix branch taken from master.

This method exports the final file-level code differences as a patch file, which can then be previewed and applied to a clean hotfix branch.

## Prepare the Hotfix Branch

Begin by creating a hotfix branch from master, as with any hotfix:

```bash
git checkout -b hotfix-2.1.0-1209-occupation-search-filter-bug master
```

Or, in IntelliJ, click on the branch dropdown, select `master`, then click **New branch from master**.

## Generate the Patch

In IntelliJ:

1. Checkout the feature branch (e.g. `2171-candidates-not-reassigned`).
2. In the **Git Log** window, select all relevant commits in the history (Ctrl/Cmd + Click).
3. Right-click and choose **Create Patch...**, then save the `.patch` file.

> ⚠️ When selecting commits in IntelliJ, avoid selecting merge commits.

## Apply the Patch to the Hotfix Branch

With your hotfix branch checked out, apply the patch:

In IntelliJ:

1. Go to **Git > Patch > Apply Patch…**
2. Select the `.patch` file you saved earlier.
3. IntelliJ will preview the changes. If they look correct, click **Apply**.

If no errors occur, the changes were applied cleanly.

## Commit and Push the Patch

Once the patch is applied, in IntelliJ, go to the **Commit** window, write your message, and click **Commit and Push**.

## Merge the Hotfix Branch

After testing the patch, merge the hotfix into `master` to deploy to production, and into `staging` to ensure the fix is included in future releases —- just as with any other hotfix process.

Paste this into the production migration issue.

# Show a maintenance page on the production load balancer

This returns a maintenance page for every request to `https://tctalent.org/` and stops those requests reaching the application. It does not stop the running tasks, so the database stays in use until the ECS service desired count is set to 0.

Do this in the OPC production account, region `eu-west-2`. The load balancer is `tc-server-opc-prod`.

## Turn the page on

1. Open the EC2 console and go to **Load Balancers**.
2. Select `tc-server-opc-prod`.
3. On the **Listeners and rules** tab, select the text **HTTPS:443** to open that listener. Do not add the rule to HTTP:80. Port 80 only redirects to port 443.
4. On the **Rules** tab, choose **Add rule**.
5. Add a condition: **Path**, value matching, path `/*`.
6. For the routing action, choose **Return fixed response**.
   - Response code: `503`
   - Content type: `text/html`
   - Response body, under 1024 characters:

```html
<html><body><h1>Talent Catalog is temporarily unavailable</h1><p>We are performing scheduled maintenance. Please try again later.</p></body></html>
```

7. Choose **Next**. Set the priority field on this page. Enter `1`.
8. Choose **Next**, then **Create**.

Priority `1` is evaluated before the listener's default rule, which has no priority and always runs last. That default rule is what normally forwards traffic to the tasks.

9. Open `https://tctalent.org/` and confirm the maintenance page is shown.

The rule exists only in the console. A normal Terraform apply does not remove it.

## Turn the page off

1. Open the same **HTTPS:443** listener on `tc-server-opc-prod`.
2. On the **Rules** tab, select the maintenance rule.
3. Choose **Actions**, then **Delete rules**, and confirm.

Requests then follow the default rule again and reach the application. Confirm `https://tctalent.org/` loads the site.