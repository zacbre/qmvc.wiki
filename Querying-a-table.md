To query a database table in QMVC, you can utilize the find(...) function to locate records.

Here's a quick example of what that looks like:

```
$output = $this->users->find('all', array('conditions' => array(
     'id' => 2,
)));
if(!$output) {
     // Query failed.
}

foreach($output as $record) {
     echo $record['id'];
}
```

So now you know how to create simple queries. Lets move on to some more advanced queries.

```
// Echoes the number of rows in the `users` table.

$output = $this->users->find('count');
echo $output[0]['COUNT(*)'];
```

```
// Output all records in the `users` table, but limit it to 50 records, and start from the last record.
$output = $this->users->find('all', array('options' => array(
     'ORDER BY' => '`id` DESC',
     'LIMIT' => '50',
)));
```

```
// Output all records in the `users` table where the `status` field is equal to 1, but only return the fields `email` and `firstname`.

$output = $this->users->find('list', array(
     'conditions' => array('status' => 1),
     'fields' => array('email', 'firstname'),
));
```

Now that you know some more advanced queries, lets take a look at a simple way to find out if a record exists or not, to, for exmaple, see if a username already exists.

```
if($this->users->exists(array('username' => 'MyUserName'))) {
     // This username already exists.
}
```

Lastly, QMVC comes with an awesome feature for returning your queries as objects instead of arrays. To access this feature, you will need to declare your model's afterFind override with the following:

```
public function afterFind($array) {
     return $this->toobject($array);
}
```

When you run a find(...) query, your data can be accessed like the following:

```
// Outputs the username from the query output.
echo $output[0]->username;
```

Next: [Saving your data](https://github.com/ThrDev/qmvc/wiki/Saving-your-data)