QMVC comes with a handy saving function in models, so you can call a one-liner to either insert or update a row.

Here's a quick example on what inserting a row looks like:

```
$userdata = array(
     'email' => 'myemail@email.com',
     'username' => 'MyUserName',
);
$output = $this->users->save(array('values' => $userdata));

if(!$output) {
     // Failed to insert.
     echo $this->users->geterror();
}
```

This method of saving data allows for quickly saving output from a form, for instance:

```
// Registration handler in users.controller.php. Saves data directly from a form output, and redirects them to '/'.
public function register() {
     if($this->request->is_post()) {
          $this->users->save(array('values' => $this->request->data));
          $this->redirect('/');
     }
}
```

You can also update records in the database. To do this, you will need to do the following:

```
// This will update a record with `username`='myUserName' where the row containing `email`='test@email.com' is.
$this->users->save(array(
     'values' => array('username' => 'myUserName'),
     'conditions' => array('email' => 'test@email.com'),
));
```

Next: [Deleting a record](https://github.com/ThrDev/qmvc/wiki/Deleting-a-record)