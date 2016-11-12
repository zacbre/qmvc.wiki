Utilizing a viewless controller can be useful for creating API endpoints, or anything you don't really care about serving formatted content for.  

This can be done very simply.  

If your entire controller is dedicated to an API endpoint, you can declare the following in the __onload function, otherwise you can place this within your action function:

```
$this->setview(false);
```
This will stop the view from rendering. You can then echo any content out within your controller, for example, a json formatted string.

Next Page: [Forcing a controller to use a specific view](https://github.com/ThrDev/qmvc/wiki/Forcing-a-controller-to-use-a-specific-view)