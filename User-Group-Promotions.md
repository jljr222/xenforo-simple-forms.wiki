Oh yea, Simple Forms can also promote your users to a new usergroup once they've filled out a form.  Cool huh?  Well let's check out just how cool it can be.

## Setting Up a Promotion
Head over to the Admin CP of your XenForo installation click on the "Users" tab.  You'll see a link for "User Group Promotions" on the left-hand menu under "User Groups".

You may not have any promotions setup, but if you do then you're going to fly by this guide.  If you're new to promotions, simply click on the "Create New Promotion" button to proceed.

Fill out all of the information under the "Promotion Options" tab.  Under "Apply this Promotion While..." tab, you set specifics of what your user is currently doing on your forum.  What you're going to be looking for though is the "Custom User Field Criteria" tab which will have the above section on it.  Check off the "User responded to any of the selected form:" option and select the forms you want this to apply to.  If you don't care which form, then select check off "User responded to any form".

> Xenforo handles promotions based on the cron job created when you install the software. If you notice people aren't being moved or have the usergroup added to their user, then re-run the cron manually.