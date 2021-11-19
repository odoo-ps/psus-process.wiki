Steps related to Custom Code Migration

1. Make sure there is no ongoing development exists in _PS - US Saas Custimization_ for customer.
2. Gather all the information about the project.
    * Get details of SH/Saas instance.
    * Gather all the development tasks for the customer.
    * Understand functional requirements. Figure out what has been added in standard.
    * Request access to GitHub repo of project in case of **SH**.
3. Request migrated database.
    * Check the upgrade request status on https://upgrade.odoo.com for customer using 
      their enterprise code.
    * If the request process done successfully. Download it.
4. Install custom module(s) on empty database.
    1. Make a template of your db with all required modules installed. (Will help you save time during numerous drop/create).
        * Sample command: `createdb mydb_template -T db_template`
    2. Check __manifest__ for dependencies and module version.
        * Add/Remove dependencies based on the changes in new version.
        * Upgrade module version.
            > Version convetion: ODOO_MAJOR.ODOO_MINOR.MODULE_MAJOR.MODULE_MINOR.BUGFIX.
            > It should look like: **15.0**.1.0.0 where 15.0 describes full odoo version and 1.0.0 is the module version.

    3. 
             

  