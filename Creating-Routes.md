**Note, as of the latest update, QMVC automatically recognizes URLs for dynamically created functions in the root controller.**

Creating routes in QMVC is easy.  
  
In the example config.inc.php file, you should see the following:  

```
$router->Connect("/", array("controller" => "index"));
$router->Connect("/404", array("controller" => "notfound", "error_page" => "404"));
$router->Connect('/submit', array('controller' => 'index', 'action' => 'submit'));
```

***

Let's break down the connect function.  

```
$router->Connect("/", array("controller" => "index"));
```

Connect() supports two parameters, one as a string, the next as an array.  

Possible array values include:  
* controller [required, string]  
* action [optional, string]  
* regex [optional, boolean, default = false]  
* error_page [optional, string, value needs to be 404]  

***

For example:
```
"controller" => "panel"
```
Will use panel.controller.php in the "controller" folder.

***

Actions are important to be able to pass a URL to a specified function right into your controller instead of it being assumed based on URL.  

For example, if you set
```
"action" => "doview"
```
This will run the doview function inside of your controller you specified.  

QMVC also assumes actions based on your URL. For instance:  
```
//inside of your controller
public function doview() {
}
```

```
//inside your config
$router->Connect("/admin", array("controller" => "admin"));
```
If you visit the URL:  
```
http://yoursite.com/admin/doview  
```
This will also run the doview function.  

With the current codebase, "/" will not automatically assume actions. You will need to manually create each action. This will be changed in the future.

***

QMVC also supports regex in route URLs.
```
$router->Connect("\/view\/([A-Za-z]{5,10})/i", array("controller" => "index", "regex" => true));
```
This will look for any URL matching the regex string passed as the route URL.
A URL that would match with this would look like: 
```
http://yoursite.com/view/AiJfPsQwRw
```

***

Lastly, we have error_page.  

This will change in the future, but for now, it's the main basis of defining your "404 Not Found" controller.

Next, we'll move on sections and discuss how you can create your first controller.

Next Page: [Creating your first controller with a view](https://github.com/ThrDev/qmvc/wiki/Creating-your-first-controller-with-a-view)