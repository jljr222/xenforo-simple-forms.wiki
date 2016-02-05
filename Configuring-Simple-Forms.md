Before you can get started using your Simple Forms addon, you have to configure a few options.  It's pretty easy to do, so don't start stressing out now!  Let's go over each of the available options:

**Disable Forms Tab**
By default, Simple Forms will create a new tab on your XenForo installation called "Forms".  This tab can be removed completely by checking this option and not even Administrators will see the tab!  If you want to hide it for particular users, you can do so by setting your Usergroup Permissions.

> **How do I change the "Forms" language?**
> This is a frequently asked question. Everything on Simple Forms is phrase based just like any XenForo feature. Simply edit the phrase "forms_tab". Change it to say whatever you would like!

**Forms to List Per-Page**
On the "Forms" landing page, you can set this to list as many forms you want until a pagination menu is created.  By default it is set to "20".

**User Deletion Logic**
When a user creates a form submission it is registered to their username.  If by some chance you delete that user then this option will activate based off whatever you select.  You have two ways of handling a user who has been deleted:
1. Delete the responses completely so that there is no record of their submission.
1. Re-assign all of a deleted users responses to a guest.

> User Deletion Logic does not remove any of the threads, conversations and posts a deleted user has made. This should be handled when you're deleting the user from the Admin CP.

**Delete Global Fields Handling**
Like the "User Deletion Logic", this option is designed to handle when "Global Fields" are deleted.  If you're unfamiliar with "Global Fields" you can learn more about them later through this guide.  You have a few different options to choose from below:
1. Delete the fields and the data associated with the global field.
1. Convert the global field to a regular field and preserve the data for each individual form using the field.
1. Prevent an admin from deleting a global field that is currently in use on any form.

**Maximum Rating**
Now in Simple Forms 2.1.4 you can set the maximum rating used for the new "Rating Field".  A rating field allows your users to rate anything on a scale of 1-X.  X is the number you have in the Maximum Rating section.  The default value is 10.