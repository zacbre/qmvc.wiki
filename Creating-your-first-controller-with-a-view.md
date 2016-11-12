### Welcome back! 
You've passed section one! Let's move on to some more complex things.  

***

Let's discuss some built-in functions in a controller:
* uses({string}) - This will load a module. We'll cover modules later on.
* loadModel({string}) - Loads a model. We'll cover models later on.
* prepend({string},{string}) - This will prepend an element with content. We'll cover elements later on.
* append({string},{string}) - This will append an element with content. Again, we'll cover elements later on.
* set({string|array}, {optional string}) - This will set a variable to be accessed by a view.
* get({string}) - This will grab content for a view. Used in layouts. We'll cover layouts later on.
* getURL({string}) - Gets an absolute URL based on the relative URL that was passed in.
* setlayout({string}) - Sets the layout for the action.
* setview({string}) - Sets the view for the action. View names are automatically assumed unless specified.
* redirect({string}) - Redirects a visitor to a URL.
* fetch({string}) - Fetches an element.
--- Optional (if using the auth module)
* needs_auth({string}) - Forces a visitor to be logged in, otherwise they will be redirected to the passed-in URL.
* needs_guest({string}) - Forces a visitor to be not logged-in, otherwise they will be redirected to the passed-in URL.
* require_permission({string}, {string}) - Requires that a user has a permission before they can view content, otherwise they will be redirected to the passed-in URL.
* require_either_permission({string}....) - Requires that a user has a specified set of permissions before the can view content, otherwise they will be redirected.
* session() - Gets the current session storing a user's information.

Okay, that was a lot. Don't worry though, these will be talked about more in the future. For now, if you would like to see more in-depth documentation on these functions, check out: https://github.com/ThrDev/qmvc/blob/master/qmvc/app/controller.inc.php

***

In a controller, you can utilize two load functions called __onload, and __onready.  
These functions will allow you to call things every time a controller is loaded without having to call them within each function. We'll talk about this more when we discuss layouts.  

First, create a route called /contact, and set the controller name to "contact".

Next, let's create a controller with a view. We'll call our controller "ContactController" for an example "contact" page.  

```
//contact.controller.php
class ContactController extends Controller {
     public function index() {
          $this->set("title", "Contact Us");
     }
}
```

```
<?php
// views/ContactController/index.view.php
?>
<p><?php echo $title; ?></p>
```
However, this won't do anything until we define a layout.  
For now, we'll just put this in our layout:

```
<?php 
// layouts/default.layout.php
?>
<html>
<body>
<?php $this->get("content"); ?>
</body>
</html>
```

Now, if you load "http://YOURSITE.com/contact" in your web-browser, you should see the following:

```
Contact Us
```

Congratulations! You just made your first view!  
Next, we'll discuss how you can create a viewless controller (a controller without a view).  

Next Page: [Creating a viewless controller](https://github.com/ThrDev/qmvc/wiki/Creating-a-viewless-controller)