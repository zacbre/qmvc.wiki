Ajaxer is a module that allows you to ajaxify any form on your site. It is used within PHP, but injects code into any page of your specification to allow you to easily make use of ajax's beautiful animations and no-reload page logins.

To use ajaxer, you will need to utilize elements. In your current layout, I would suggest that you place something like the following within your <head> block:

```
// default.layout.php
<html>
<head>
     <?php $this->fetch('head'); ?>
</head>
<body>
     __<?php $this->get('content'); ?>__
</body>
</html>
```

```
// views/elements/head.element.php
<!-- Head Element -->
```

First, let's create a function in our example controller.

```
// controller/index.controller.php
...
public function __onload() {
     $this->uses(array('ajaxer'));
}
...
public function login() {

}
```

$this->uses(...) allows you to dynamically load a module into a controller. Second, we are going to put a form in our view.

```
// views/login.view.php
...
<?php 
     $this->form->create('loginform', array('action' => $this->getURL('/login'));
     $this->form->input('email', array('placeholder' => 'Email Address'));
     $this->form->input('password', array('placeholder' => 'Password'));
     $this->form->submit('Submit');
     $this->form->end();
?>
```

Next, in our controller, we are going to setup our ajaxer handler as well as a POST handler.

```
// controller/index.controller.php
...
public function login() {
     // Post Handler.
     if($this->request->is_post()) {
          if($this->request->data['email'] == 'test@email.com')
               exit(json_encode(array('error' => false, 'msg' => 'Successfully logged in.')));
          else
               exit(json_encode(array('error' => true, 'msg' => 'Failed to login.')));
     }

     // Ajaxer handler.
     $this->append('head', $this->ajaxer->setup(array(
          'url' => $this->getURL('/login'), // The URL to POST to.
          'redirect' => $this->getURL('/'), // The URL to redirect to on success.
          'form' => 'loginform', // The ID of the form we created.
          'required' => array('email', 'password'), // Check required fields.
          'failed' => 'field.attr("style", "border: 1px solid red");', // Set field borders to red when they aren't filled out
          'onerror' => 'form.find("input").val("");', // Clear input fields when incorrect login
          'success' => 'alert alert-success', // Class to apply to the success alert box.
          'error' => 'alert alert-danger', // Class to apply to the error alert box.
     )));
}
```

Now, you should be able to go to the form and test it out! Congratulations, you've learned how to ajaxify all of your forms.

Here's an example of what this would look like when it is styled out:

[Example](https://shotr.io/g2zXwWmhi.mp4)

Next: [Using Forms](#)