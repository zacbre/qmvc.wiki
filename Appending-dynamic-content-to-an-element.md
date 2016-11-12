With QMVC, you can prepend or append dynamic content to an element. For instance, if you need to insert a piece of javascript into a single page through a controller action, or if you just simply need something dynamic to be added.

To do this, you can use the following code:

```
// This will append a loaded element located at views/elements/elementname.element.php with 'Content'
$this->append('elementname', 'Content');

// This will prepend a loaded element located at views/elements/elementname.element.php with 'Content'
$this->append('elementname', 'Content');
```

The difference between prepend and append is that prepend will apply content to the beginning of the element, whereas append will apply content at the end of an element.

Next: [Introduction to Models in QMVC](https://github.com/ThrDev/qmvc/wiki/Introduction-to-Models-in-QMVC)