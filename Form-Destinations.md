When creating a form you there is a lot of information you have to give it.  From the basic form information to the fields that the users will be filling in.  A form destination will dictate what happens with the information submitted by the user.  By default all submissions are saved to the database which can be pulled into Excel at anytime.  There are also four (4) other types of destinations you can choose from:
* Email Destination
* New Conversation Destination
* New Post Destination
* New Thread Destination

> **Can I develop my own destination?**
> Absolutely. At this time we have no developer documentation, but we will invest time in creating one in the near future!

## Adding a Form Destination
Once you've finished setting up your basic form information and fields, all that is left is to decide where to put the information you're collecting.  Pull up one of the forms you're currently working on in the Admin CP and click on the tab "Form Destinations".  You'll notice it's completely blank with a little message telling you to add some.  Well, let's do that!

Click on the "Add Destination" button in the top right corner of your screen.   It's right next to the "Add Field" button.  A pop-up will appear asking you which type of destination you want to add.  Use the links above to find out more about each of those destination types.  Once you've figured out which one(s) you want to add, let's move on.

After filling out all of the available information, simply hit "Save Form Destination" and it will be added to destinations list for your form.  Make sure it's active and you're all set!

> **Pro Tip: Sending users to that destination**
> When you've added a destination, you can now actually go back to your basic form information and set the "Redirect" to go to a destination. What this will do is send your user to the destination you've created. If it creates a new thread for them in a specific forum, it will redirect the user to the thread Simple Forms created based off the information they've supplied. Cool huh?!

## Email Destination
An email destination can have its uses as well.  Not only can you have it send an email to the user who submitted the form, but you can also email yourself when a form submission has come in.  Below I'll show you how to setup an email destination for your form.

### General Settings
* **Name:** Pretty simple, this is a name for the destination.  You can call it whatever you want, only people with access to Simple Forms management will see it.  I recommend "Monkey Shoes".
* **Form Destination is Active:** Checking this off will make sure that your destination is active once you've saved it.  If it's unchecked then it will not run when a form is completed.

### Options
* **Subject:** This will be the subject of the email you receive.  You can use variables in this field as well.
* **Sender Email:** Set this to the email address this destination should come from.  If you've created a noreply email account for your forums, it may be wise to use that.
* **Recipient Email:** Set this to the email address that will be receiving this email destination.
* **Email Format:** You can send the email in either HTML or Plain Text format.  Keep in mind if you set this to Plain Text then your HTML in the Email Template field below will not work.
* **Email Template:** This field contains the message of your email.  If left blank it will simply send all of the fields from the form to the email address specified in "Recipient Email".
* **Hide Empty Fields:** Check this field if you wish to have any empty fields excluded from your email destination.
* **Enable Attachments:** Check this to allow attachments from your form to be sent via the email destination.  They will be included as attachments from the "Sender Email".

## New Conversation Destination
Conversations or Private Messages can be just as important as any other destination type.  It gives you a sense of privacy when communicating with each other.  This guide will show you how to setup a "New Conversation Destination" for your form.

### General Settings
* **Name:** Pretty simple, this is a name for the destination.  You can call it whatever you want, only people with access to Simple Forms management will see it.  I recommend "Monkey Shoes".
* **Form Destination is Active:** Checking this off will make sure that your destination is active once you've saved it.  If it's unchecked then it will not run when a form is completed.

### Options
* **Title:** This will be the title of the new conversation created.  You can use XenForo template variables in this field.
* **Sender User ID:** If you want the conversation sender to be someone OTHER than the user submitting the form, you can put that information here.  You can start typing their username here or find their ID manually.
* **Recipient User IDs:** Set these to the user(s) who will receive the conversation.  You can add multiple users by separating them by a comma.
* **Conversation Template:** This is the template that will be used for the contents of the conversation.  By default the destination will add in all the fields in a basic format (Ex: Field Name: Field Value).  You can use this area to customize this as you see fit.
* **Lock Conversation:** Check this if you wish to have only those originally included in the conversation participate.  Locking a conversation will keep other users from adding more people.
* **Hide Empty Fields:** If a field is left blank, you can have the destination hide them from being created.  This is helpful in keeping your thread content nice and tidy.
* **Enable Attachments:** This will allow users to attach files to the forms when they are filling them out.  This is dictated by whatever file types you have XenForo currently allowing users to post in conversations.

> You can use BB Code in this section if you need to have additional style options.

## New Post Destination
In an effort to give you flexibility with the level of scope for your forms, you can have your forms simply create a new post in an existing thread.  This way you don't have to create a whole new forum node for your form submissions.  This guide will show you how to setup exactly that.

### General Settings
* **Name:** Pretty simple, this is a name for the destination.  You can call it whatever you want, only people with access to Simple Forms management will see it.  I recommend "Monkey Shoes".
* **Form Destination is Active:** Checking this off will make sure that your destination is active once you've saved it.  If it's unchecked then it will not run when a form is completed.

### Options
* **Thread ID:** This is the thread ID for the thread you wish to have these new posts added to.  To find the thread id, simple look at the URL for the thread: http://xenforo.com/community/threads/simple-forms-paid.27945/ (The thread id for this post is 27945)
* **Poster ID:** If you want the poster to be someone OTHER than the user submitting the form, you can put that information here.  You can start typing their username here or find their ID manually.
* **Post Template:** This is the template that will be used for the content of this post.  By default the destination will add in all the fields in a basic format (Ex: Field Name: Field Value).  You can use this area to customize this as you see fit.
* **Hide Empty Fields:** If a field is left blank, you can have the destination hide them from being created.  This is helpful in keeping your thread content nice and tidy.
* **Enable Attachments:** This will allow users to attach files to the forms when they are filling them out.  This is dictated by whatever file types you have XenForo currently allowing to be posted on your forums.

> You can use BB Code in this section if you need to have additional style options.

## New Thread Destination
Destinations and what they do have now been explained.  Choosing the destination for you is not a hard decision, but getting it to do what you want may be a challenge if you're unfamiliar with it.  This guide is designed to help walk you through adding a "New Thread" destination.  When the form has been submitted a new thread will be created in the forum node of your choosing.

### General Settings
* **Name:** Pretty simple, this is a name for the destination.  You can call it whatever you want, only people with access to Simple Forms management will see it.  I recommend "Monkey Shoes".
* **Form Destination is Active:** Checking this off will make sure that your destination is active once you've saved it.  If it's unchecked then it will not run when a form is completed.

### Options
* **Forum Node ID:** This is the node id of the form you want the new thread to be created in.  You can either start typing the name of the form and autocomplete will help you out OR go to the URL of the forum node and grab it from there.  (Example: http://xenforo.com/community/forums/add-on-releases.72/ has a node id of 72)
* **Title:** This will be the title of the thread created.  You can use XenForo template variables in this field.
* **Poster ID:** If you want the poster of the thread to be someone OTHER than the user submitting the form, you can put that information here.  You can start typing their username here or find their ID manually.
* **Default Thread Prefix:** Select a thread prefix for this new thread if it requires one.
* **Enable Sticky:** This will simply sticky the new threads that are created for this form.
* **Lock Thread:** This will lock the thread after submission so no one can reply.
* **Thread Template:** This is the template that will be used for the content of this thread.  By default the destination will add in all the fields in a basic format (Ex: Field Name: Field Value).  You can use this area to customize this as you see fit.
* **Poll Question:** Set a question you would like answered here if the form results will also create a poll for the new thread.
* **Possible Choices:** Simply add the options you want the users to have for the poll question.  Similar to how you add a poll to a new thread normally.  You can also set it to allow multiple choices and have votes viewed publicly.
* **Hide Empty Fields:** If a field is left blank, you can have the destination hide them from being created.  This is helpful in keeping your thread content nice and tidy.
* **Enable Attachments:** This will allow users to attach files to the forms when they are filling them out.  This is dictated by whatever file types you have XenForo currently allowing to be posted on your forums.
* **Automatically Watch:** When the new thread has been created, you can set it so that the user submitting it will watch the thread immediately for updates.  You have a few options to choose from.

> You can use BB Code in this section if you need to have additional style options.