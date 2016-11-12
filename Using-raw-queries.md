QMVC obviously doesn't have the best database abstraction layer. To get around this, you can also write raw queries. This is pure SQL, except it is still a prepared statement.

Here's a quick example of what one looks like:

```
// Query the users table for a username containing '_test'

$output = $this->users->rawquery('SELECT * FROM `users` WHERE `username` LIKE ?', array('_test'), true);
```

This will still output your data in the same way that find(...) does. The last argument in rawquery(...) is named $return, and can be specified as true or false to either return data or just return true if the query succeeded. This can be used to not return any data when updating or saving a row.

Next: [What are Modules?](https://github.com/ThrDev/qmvc/wiki/What-are-Modules%3F)