# What are the differences between SaaS, SH, or On Premise developments? 

| Saas | SH | On Premise |
| ----------- | ----------- | ----------- |
| no Python files (except __manifest__.py and __init__.py) | All file types okay | All file types okay
| All fields created in xml files as records | Fields created in python(prefered) or xml files(technically doable but not recommended) | Fields created in python(prefered) or xml files(technically doable but not recommended)
| Import(button) to install Custom Modules | Github manages code to install Custom Modules | Give Partner Module Zip
| Test in Trial Database | Test in Staging Branch | Customer Installs/Tests by themselves
| Less common development type | Most common development type | Rare development type

## Did the customer purchase SH?

The customer might have purchased SH but still could be on Saas(we might have to migrate them or they can do the migration themselves, or they still need to create the project). We can check if they have SH purchased on their subscription.
1. On the development task check “Extra Info” Tab for Subscription
2. Click on Subscription Field and Look at “Subscription Lines” Tab
3. Look for “Odoo.sh GB”, “Odoo.sh Staging Branches”, and “Odoo.sh Worker”
   - This means customer has purchased SH on their subscription

## Is a Customer on SaaS, SH, or On Premise?
There are multiple ways to check
1. On the development task check “Databases” Tab for “On SaaS” field
   - On SaaS = ✓
      - Customer is on SaaS
   - On SaaS = ✖
      - Customer not on SaaS (But could be On Premise or SH)

2. On the development task check “Extra Info” Tab for “Has Odoo.sh” field
   - This is not 100% reliable, but usually correct

3. Guaranteed Way - Databases > “Hosted On”
   - Customer > Subscription > Databases > Customer’s Database > “Hosted on” Value
   - On the development task check “Extra Info” Tab for Subscription.

   - Click on Subscription Field and find the “Databases” Smart button

   - Click button to show all database(s) that customer has linked to their subscription

   - Find the “Hosted on” Field this will tell what that database is it is hosted on






