We have made the process of adding a form very simple.  To start adding your forms, simply go to the "Applications" tab in your Admin CP and select "Create New Simple Form" from the left-hand menu.

> **Wait! I don't see Simple Forms under Applications...**
> This might be the case for your account because you're not a super administrator. The super administrator will need to give you access to Simple Forms by going to "Users" > "Administrators". Click on the username that needs the permission and check off "Manage Simple Forms".

## Basic Form Information
When you click on "Create New Simple Form", you will be brought to a page like the one below which will ask you for specific information.  I'll go over each of the available options for you and their practical use:
* **Title:** This is simply the name of the form.  This will be accessible to the public, so make it pretty self-explanatory.
* **Description:** You can put a pretty lengthy or small description that explains your forms purpose.  You can also include HTML as well.
* **Form is Active:** If you're not ready for this form to be available, you can leave this unchecked.  When it's ready for "prime-time", simply check this off!
* **Hide from Form List:** If you would like to keep this form out of the form list on the "Forms" tab, you can check this off.
* **Maximum Responses:** This is the total amount of responses that you will want for the form.  This is not a per user feature, see below for that.
* **Maximum Responses Per User:** This is the total amount of responses a particular user can send you.  This is useful for contests and what not.
* **Complete Message:** This is a quick message that drops down from the top of the site to let the user know they have successfully filled out the form.
* **Redirect:** When the form has been submitted, you can have the user redirected back to the form list, destination or URL.
* **Start Date/End Date:** You can select a start date and end date for any form.  The form will be inaccessible outside of the dates specified.  You can also specify a timezone if you do not want it to default to your users specific timezone.

> You may not see the "Destination" option when you're first creating the form. You need destinations available before you can select one.

## Creating Form Fields
Once you've saved the form you started to create you will be redirected to the fields tab for that particular form.  In the upper right hand corner is a button that says "Add Field", click it and let's start the fun!

Select the type of field you wish to create.  You can choose from "Field", "Global Field" or "Template Field".  Each has its own unique function, so choose wisely.  If you're unsure, simply create a normal "Field" type.

### General Form Field Info
* **Field ID:** This is a unique identifier for your field for this particular form. Please enter an ID using only a-z, A-Z, 0-9, and _ characters.
* **Title:** This is the heading for your field.  You should set this to something your users and you will easily recognize.  You can also hide the heading by checking off "Hide this title from display?"
* **Description:** This will be placed under your field in small gray text.  It's a way to explain what you want your users to put in this field.
* **Field Is Active:** Check this off to ensure your field is actually displayed to your users.  If it's unchecked it will not be displayed.
* **Display Order:** This is automatically filled in based off the last display order for your form fields.  You can also manually change this if you like.
* **Field Type:** Simple Forms supports a variety of field types...
* **Pre-text/Post-text:** This field allows you to put whatever copy you want above/below your field.  This is good for creating a headline above your field or calling out some copy that is partitive for your users.  Perhaps a link to something important?

### Options for Text Fields
* **Value Match Requirements:** Useful for text fields that require specific information like an email address.  You can choose from a variety of options.
* **Minimum Length:** Set this to the minimum number of characters this text field will allow.
* **Maximum Length:** Set this tot he maximum number of characters this text field will allow.

### Options for Choice Fields
This is pretty self-explanatory, but essentially you add your choices for fields in which have multiple options for you to choose from (drop down, radio group, check boxes, etc).  You will add a value for the choice and then the text that will be used for the front-end.  You can add more choices by hitting the "Add Additional Choice" button.

### General Options
* **Field is Required:** If this field must be filled in for your users to submit the form, then check this option off.
* **Placeholder:** This is text that will be placed into the field when the user first loads the form.  It will disappear immediately when they fill the field in.
* **Default Value:** You can also have the field show default text that does not remove itself when selected.  A good example is if you're asking your user for a URL and want to already add "http://" to the field.

## Form Destinations
If you want to learn more about Form Destinations, please check out that section of the wiki.  It is not required that you have a destination for the form to function.  It will simply save all submitted data to the database for you to view or export later.

## Design
This field allows you to add custom CSS (Cascading Style Sheet) information to the page.  For example, if you wish to make the background red on your form, you would add this to the "Custom CSS" box.