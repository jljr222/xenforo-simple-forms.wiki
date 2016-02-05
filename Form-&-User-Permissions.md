Just like anything with XenForo, your access is defined by whatever is set in the permissions section.  Simple Forms has a few ways it handles permissions, but it should be fairly easy to setup.

## Form Permissions
Each form you create has its own permissions.  If you only wish a certain usergroup to have access to the form, you can set that up!  You can access the "Form Permissions" by logging into your Admin CP and click on the "Applications" tab.  On the left-hand menu you will see "Display Simple Forms", click on that.

Locate the "Permissions" button next to the "Controls" for each form.  Clicking on that will bring you to a page that lists out all of your usergroups.  Select the usergroup you wish to give/deny access to this form.

> **Pro Tip: Use Private Forms**
> If you check off "Private Form" from the permissions page you will ensure the form is only accessible to whatever usergroup you want.

The only permission you can set is if they can respond to the form.  The permissions act similarly to node permissions.  "Inherit" will just go with the usersgroups permissions (see below), "Allow" will give them access and "Revoke" will deny the user access.  "Never" will overwrite any permission and never allow the user to respond to the form.  Once you've made your changes you simply click on "Update Permissions" and you're all set with your form permissions for that usergroup!

## Usergroup Permissions
Simple Forms also has permissions under each usergroup you have.  You can edit these permissions by visiting your "User" tab of your Admin CP.  Look for the "Usergroup Permissions" link under "Permissions" to pull up your usergroups.  Select the usergroup you wish to adjust permissions for and scroll down to the bottom of the page.

You should see the "LiquidPro Simple Forms Permissions" section at some point on this page.  You have two different permissions you can set here:
* **View Form List:** This is the "Forms" tab list that you see on the front-end of your installation.  You can deny this user access by setting it to "Not Set (No)" or "Never".  Avoid using "Never" at all times, it is pretty permanent.
* **Respond to Forms:** This is the ability to respond to any form you create.  This is not any particular form, but global.  Setting this to No means the user will not be able to submit a form unless you specifically give them permission via Form Permissions (see above).
When you're all set, simply click on "Update Permissions" and you'll be all set.  See that, painless!