# Peer review process

*A programmer writes code that will work for a day, a software engineer writes code that will survive the challenges of time (maintainability, scalability,..)*

Every development from all team members will go to STAGING via a **pull request only**.

It will be **reviewed** by other developers according the following rules.

## When you're reviewing

### 1. The Branch/Build is green

Level 1 (Mandatory) - Tests are monkey patched 

```
import unittest

from 9d00-addons: account. follow testsutestautimport TestUi as accountFollowupTestUiTestui

@aunittest.skip( 'Need to adapt')
def uni_pass(self):
   pass

accountFolloupTestUiTestUi.setUpClass = uni_pass
```

Level 2 (Optional) - Tests are fixed

Level 3 (Optional) - Tests for complex logic are added

### 2. PR Traceability

Add PR link to original task 

![image](https://user-images.githubusercontent.com/104387570/187300501-349ae7b8-3b74-4b3c-829a-9de641a9643c.png)

### 3. Feature demo 

Once you are done with the development, record a small video explaining and add it to task / chatter. 

Recommended app: screencastify

Video examples:

https://watch.screencastify.com/v/smaQZyv4Fr0OHq8D7VmA 
https://watch.screencastify.com/v/4pYf1moB30xO2xr12BL8 
https://watch.screencastify.com/v/dE6wKW4onkHQFBbEe9Jh 
https://watch.screencastify.com/v/yCqUzEesJsEXvBBeRzIj 
https://watch.screencastify.com/v/PpWw02pMvy578AtCINJT

### 4. No studio 

- Your dev has 0 dependencies on studio fields / views. 

- If there were studio dependencies, you re-create them, and the consultant will migrate them.

**Studio is Taboo**

### 5. Consistency is key

- Use the same **indentation** everywhere
- Use the same **spacing** everywhere
- Use the same **quotes** everywhere
- Use the same **naming convention** everywhere

### 6. Code quality

- Level 1 - Enforce [Odoo guidelines](https://www.odoo.com/documentation/15.0/contributing/development/coding_guidelines.html)
- Level 2 - More Pythonic and concise code 
  - The less code the better
- Level 3 - Review logic, performance
  - Most complex tings to spot on (compute method, loops,...)

## When you're coding

Remember...

- **Branch name** =  odooversion-taskid-module_name-trigram (module_name / functional desc not mandatory)

- **Commit** = [ADD][FIX][IMP][MIG] module_name: short description
  [ADD] watercraft_sales: update the sale report to take cost into account

- **Module name**: clientname_modulename  (module name is close to standard module name, e.g. template in anime NO)
  watercraft_sales

- **Every line of code you write will be read by another developer during the upgrade / maintenance process**

The goal is to...

- Reduce the number of bugs 

- Ease the upgrade process

- Become better developers


