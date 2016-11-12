Elements are reusable pieces of code or html blocks, maybe even blocks of javascript or styles, that you can reuse anywhere in your code.

To use an element, simply call the following within a layout or a view:

```
// This will fetch views/elements/elementname.element.php
$this->fetch('elementname');
```

Your element will automatically execute when the view/layout is loaded.

Next: [Appending dynamic content to an element](https://github.com/ThrDev/qmvc/wiki/Appending-dynamic-content-to-an-element)