# Odoo.sh branch management policies
Our goal of this policy is to avoid BSAs losing any configuration or data that was created during testing in the staging branches. We want to maintain the work that has been put into implementation while also giving the developer a place to work and finish their task as smoothly as possible. 

Developers may need to rebuild staging branches for different reasons, some being: the code will need to be pulled to a new database, the data on the staging branch is outdated and needs to pull a new copy from production, upgrade requires restoring a dump for testing, etc. 

For Odoo Managed github repositories and SH projects, the Odoo PS team adheres to the following conventions:
* Odoo.sh with one staging branch: we will name the staging branch “sandbox”
* Odoo.sh with two or more staging branches: we will name one branch “sandbox” and second branch “dev-staging” and rest will named to BSA or Customer liking

“sandbox” branch is for functional testing/configuration. It should always be updated to the code/data of production. The data should not be more than 3 months old. 

“dev-staging” branch is for developments/upgrades/bug fixes. And this branch should not be used by the BSA or the customer to enter large data or testing configurations.

Customer owned SH projects will have naming conventions based on their own processes, but we do recommend them to follow the ones we have listed above. 

The PSUS - Tech Quickstart development task template has been updated to include a section for the BSA to fill out which staging branch the customer grants access/control over for the duration of the development. For PSUS owned SH projects we will use the “dev-staging” branch by default for development. 

For version upgrade tasks, the developer will request which staging branch they can use for the upgrade. There should not be any development going on at the same time as an upgrade. For PSUS owned SH projects, the developer may replace the “dev-staging” branch with an “version-upgrade” branch for completing the customer upgrade request .

For maintenance tasks, the developer will request which staging branch they can use for the bug fix. For PSUS owned SH projects, the developer will use the “dev-staging” branch for investigation and testing.

If in the case the customer only has one staging branch, this will be the branch Odoo Developers will also use during the duration of all the development requested. However, we have always highly recommended that the customer must purchase a second staging branch in this case. (NOTE: We are unable to guarantee that a branch will not rebuild with a single branch. Odoo.sh Platform may auto rebuild a branch, if it experiences technical difficulties during merge or upload of a database. The developers have no control on this. However we will try our best to follow the policy and save the build if we can by making manual backups beforehand).

Or if they are deciding to use SH, to purchase two staging branches to begin with. We always recommend having one dedicated development staging branch and one dedicated sandbox staging branch for function testing and configuration. 

The customer can choose to go back to one staging branch after the development/upgrade is completed. They can only pay for it during the length of the task. 

The specified staging branch will come with the following rules:
* The developer can/will Rebuild the staging branch at any time without prior notice as required
* The developer will be pushing code to the branch as required
* The developer may change staging branch configuration and create random data for  testing in the staging branch
## Summary
* If a customer has only one staging branch then the Odoo Developers are required to make a manual backup of the staging branch before rebuilding as a precaution. This way if it ever needs to be restored, we do have a copy of the data. Important note here, this manual backup may increase their storage usage and also on SH, manual backups are kept for only 7 days. 
* If a customer has more than one staging branch then, the Odoo Developers will always use a staging branch named “dev-staging” unless a specific branch name is specified in the task. The developer will not make any manual backup of this branch and may rebuild the branch as required. No configuration should be done on this branch for testing purposes. This branch should not have stale data, i.e. older than one month.
It is the BSA's responsibility to educate customers on how these branches are managed and the rules around it.

# Creating a new SH Project
[Creating a new SH Project](https://docs.google.com/document/d/1uXA_GnHJwtv6A8l0XAGJle1a3j43Cex_tMATHL2oAQU/edit#)
# Developments (Customizations)
## Adding yourself to the SH project
* Go to the db’s support page: <business_url>/_odoo/support using incognito (or similar based on browser) 
* Log in using your Odoo credentials
* Note: Don’t use: [gram@odoo.com](mailto:gram@odoo.com), just use your gram on the user field.
* Impersonate a user with admin privileges (Users with stars).
* Once on the project page, go to the Project settings, and under contributors add your github username.
* Log out, and log in again in odoo.sh with your credentials, and the project should be under your username>My Projects.

## Requesting access to repositories not owned by Odoo
There are some cases where the customer or partner manages the SH project repository, when this is the case we won’t be able to create new development branches (Or git operations for that matter) on the project, so we need to ask for repo access to the BA of the project.

* Check if Github Collaborator Access needs to be requested
  * Tip: A quick way to find out if the github repository is owned by us, is to check the project name on the top right corner of the SH project. If it starts with ‘odoo-ps’, the PSUS team owns it and all of us should have access.
  * If this is not the case: 
    * Mark the task as blocked (Kanban stage **Red**) if it has been a while
    * Recommendation: Schedule an activity to follow up.
* Tip: Another quick way to find the repo linked to the project, is to go to any of the branches on the SH project, and on it’s history you can click on any of the commits made on that branch, that’ll lead you to the commit on Github, there you can navigate to the repository itself, if you encounter a 404 error, the repo is private, and you don’t have access, sometimes they are visible but until they add you as a contributor you won’t be able to create the branch for your dev.

## Creating your development branch
To create a new development branch for your development, you need to click the ‘+’ button on the project page, on the left pane, where the branches are, there is a section called “Development”, fork it from production and give it a name using the following structure:
* **`<odoo_version>-<task_id>-<consise_module_name_description>-<gram>`**

## Moving Dev into UAT
Once that your PR is approved, then you can merge your branch into the staging branch for **U**ser **A**cceptance **T**esting, you can do this by dragging your development branch to the staging branch, you should click on “Merge” on the pop up. However the best practice is to squash your commits to make the commit history cleaner.

You can do so from your CLI by issuing the following steps:

* Commit all your changes into your dev branch before the merge.
* Git pull, to ensure that your repo is up to date.
* Move into the staging branch by using `git [switch | checkout] <branch_name>`
  * Example: `git switch staging`
* Issue the `git merge: git merge <your_dev_branch> --squash`
  * In some cases there might be merge conflicts, you must resolve them before finishing the merge, VScode and other IDEs have great tools to solve conflicts.
  * If there are no conflicts, you must add your changes using `git add .` and then `commit` and `push` your changes.
* Once the merge is complete the staging branch will update.
* Go to Apps inside the Odoo instance using debug mode, select “Update Apps list” then find your module and install it. There you can test your development and, if working correctly. 
* In case you need to make changes you should Never commit changes directly to the staging branch, in case you need to make modifications, you should make them on your dev branch and do the merge process again.
  * Tip: By going to the “Editor” tab on the staging branch, you will find your code under the /src/user directory, here you could test out some small changes to test small fixes with the staging data without having to go through the whole process by modifying a part of your code, then under the “Odoo” tab of the editor, you can click on “Update current module” and it will update the code on the branch. **However be aware that these changes won't take effect on the Github branch**, and all of these modifications should be made to test solutions that should end up on your dev branch while doing the merge process again. If the branch rebuilds, **all these changes will be lost**.
## Moving Dev into Production
The process of moving to production is almost the same as the move to staging, just, instead of merging into staging, merge your dev branch into the production branch. Once the merge is done Go to **Apps inside the Odoo instance using debug mode**, select “**Update Apps list**” then find your module and install it.
# Bug Fix Flow in SH
To start the bugfix flow, first, we have to add ourselves to the SH project in order to start working on it, to do so, follow these steps: [Adding yourself to the SH project](#Adding-yourself-to-the-SH-project)

If the project is not hosted by Odoo, ask the reviewer for Github access ([Requesting access to repositories not owned by Odoo](#Requesting-access-to-repositories-not-owned-by-Odoo)) in order to provide a fix. This should not block you from reproducing the issue. Ask the reviewer for which staging to use for reproducing the issue.
Use the dev-staging if SH is managed by odoo.
* It is advisable to rebuild dev-staging, so that you will have fresh data from production to test. This will also match the steps to reproduce in the task description.
* **NOTE: Don’t Rebuild staging without confirming with the reviewer/customer in case SH is owned/managed by the customer.**
## Testing the bugfix
Create a new development branch from production for your fix by clicking the ‘+’ button on the project page, under the “Development” section, and give it a name using the following structure:
* **`<odoo_version>-<task_id>-fix-<odoo_gram>`**
  * I.e: `15.0-435244-fix-cvan`
* Once the fix is ready, merge your development branch into the designated staging branch, following the same steps as here: [Moving Dev into UAT](#Moving-Dev-into-UAT).
* Send the url of the instance to the reviewer and ask for testing. Move the task to **UAT**.
## Applying the bugfix
If the customer is satisfied with the fix you applied on the staging branch. Apply the same fix to the production following these steps: [Moving Dev into Production](#Moving-Dev-into-Production)

# Upgrade
For DB upgrades we need to have access to the SH project [Adding yourself to the SH project](#Adding-yourself-to-the-SH-project) as well as the Github repository ([Requesting access to repository](#Requesting-access-to-repository)). Once we have access to the project and the repository;
## Code Upgrade
* Create a new development branch from production for your fix by clicking the ‘+’ button on the project page, under the “Development” section, and give it a name using the following structure:
* **`<odoo_version>-<task_id>-upgrade-<odoo_gram>`**
  * I.e: `15.0-123456-upgrade-cvan`
* In case of migrating code from SaaS to SH (From [Code upgrade: Saas to SH](https://docs.google.com/document/d/1TTLwS_7W8UAszjwaDZptmGCts0cASS5aFRYMiEveNlo/edit)):
1. Convert fields and models from XML to PY.
  * Create a model.py file for every new model or standard model that has fields added.
  * Rename x_ models by removing the x_ prefix, and replacing _ with . (except when a model without x_ already exists).
  * Rename fields by removing the x_ prefix. (Except when a field without x_ already exists).
  * If the models/fields are not in English, you can translate them (it's recommended to leave a comment next to the model/field with its previous name, so you can find it easily in case there are references to it). This is NOT mandatory, it's just improvement for the developers, not for the customer. If it's likely to create more work than advantages, avoid it, or leave it for the end. (You might need to fix views, reports, templates, translations, actions, ...).
2. Everything that uses models/fields should be adapted to use the new name. 
  * E.g.: domains, views, filters, ...
3. Convert Server Action from XML to PY with comment (E.g.: #SA756 for server action 756):
  * Move the Server Action to the corresponding model.py file (create a new file if necessary).
  * Replace call to actions for the model method.
  * Pay attention, some Server Actions could have been created to update every model record after development and might not be required anymore.
  * Upgrade Server Actions that are not declared in the modules are referenced in views/code.
4. Apply flag ‘imported’: False to the module __manifest__ in case an importable module is being converted to a python module.
## Setting up staging branch
You may need a new staging branch if there is only one staging branch available with old changes made by the client or partner that are not up to date with production.
* **DO NOT Delete** the current staging branch - move it to Development instead.
* Check how many staging branches the customer is paying for under the Settings tab up top.
  * If they have extra branches that are not being used
    * Create a new staging branch by forking production.
  * If they do not have extra staging branches
    * Ask BSA first if it’s okay to drop and move a new dev branch up as the upgrade branch for upgrade staging testing
    * They may want to make a backup or have the customer purchase another staging branch(we recommend they have at least 2, one for the upgrade testing and one for functional testing)
* Staging branch Naming convention should follow:
  * **`<version>-upgrade-test`**
    * ex: `15.0-upgrade-test`
