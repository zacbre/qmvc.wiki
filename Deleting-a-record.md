In QMVC, you can delete a record just like you can with finding one. For instance:

```
// Delete a record where the email is equal to 'test@email.com'

$this->users->delete(array('conditions' => array(
     'email' => 'test@email.com',
)));
```

Next: [Using raw queries](https://github.com/ThrDev/qmvc/wiki/Using-raw-queries)