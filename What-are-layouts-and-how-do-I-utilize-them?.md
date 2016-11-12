Layouts are essentially a page wrapper with all of your re-used resources/layouts/code.

This is a simple way to re-use a page layout, hence the name "layouts".

For starters, let's create a default.layout.php file in your layouts folder.

```
<?php
// layouts/default.layout.php
?>
<html>
<head>
</head>
<body>
<?php $this->get("content"); ?>
</body>
</html>
```

The function, get({string}) will load the content from your view straight into the area where you placed it. Again, this makes it easier to re-use outer page wrappers.

Next Page: [Force your controller to use a layout](https://github.com/ThrDev/qmvc/wiki/Force-your-controller-to-use-a-layout)