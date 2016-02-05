You can find many uses for this if you're creating more personalized forms for your users.  For example if you're sending out survey links that use Simple Forms and want to make sure that the username is already set for the user, you can do so by setting that fields default value via the URL.  How?  Well let us show you!

## How do I accomplish this?
An example form URL may look like this "http://yourdomain.com/xenforo/forms/example-form.1/respond".  By using standard GET query strings at the end of this URL you can change the value of any field on your form.  See some examples below:
* If you have a field with the name of "first-name", you would simply add "?first-name=John" to have the value of "John" pre-populated in that field.
* If you have a field type like a radio selection group with the name "radiocheckboxes", you could add "?radiocheckboxes=option1" to have it select the radio input with the value of "option1" by default.

> Keep in mind that the values you specify via the query strings will take priority over any default values you set for the fields when you created them. So if you set a field with a value of "Hello" and have a query string added with a value of "World", it will change the default value to "World".