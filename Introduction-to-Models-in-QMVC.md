Models are essentially your database connection to your code.

With models, you have both an abstracted as well as raw access to the database. This allows for quickly creating queries in code, without having to escape your queries.

With each controller you create, a model is automatically allocated and created on the fly, or manually loaded through loadModel(..).

For instance, a controller with the name "index.controller.php" will load a model called 'index' with the database table of 'index'. This only happens when there are no models physically pre-created for the controller. If you would like to override the default model created, you can utilize the models folder and class.

Here's a quick example of creating a model:

```
class UsersModel extends Model {
    
    /* Database table name */
    public $name = 'users';
    
    /* Runs before a find query */
    public function beforeFind($array) {
        return $array;
    }
    
    /* Runs after a find query */
    public function afterFind($array) {
        return $this->toobject($array);
    }
    
    /* Runs before a save query */
    public function beforeSave($array) {
        return $array;
    }
}
```

When this is saved as models/users.model.php, it will be loaded by a controller named 'users.controller.php'. Dynamic and overridden models are accessible by calling the following:

```
// Access the users model from the example above:
$this->users->...
```

If you would like to load this same model from a different controller, you can do the following:

```
public function __onload() {
     $this->users = $this->loadModel('users');
}
```

I would personally add this to the __onload function, although you can utilize it anywhere within a controller.

Next: [Querying a table](https://github.com/ThrDev/qmvc/wiki/Querying-a-table)