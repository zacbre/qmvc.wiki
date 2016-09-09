Here you'll learn how to configure QMVC.

For starters, you will need to configure your webserver. I will provide rules for both nginx and apache.

To configure nginx, use these rules inside of a server block:

```
# Set this path to your local qmvc installation folder, appending it with /public.
root /var/www/html/public;
location / {
  try_files $uri /index.php?uri=$uri&$args;
}
```

To configure apache, use the following in a .htaccess file inside of your local qmvc folder:

```
Coming Soon
```

***

In your app/config folder, there will be a file called config.inc.php. Inside of this file you will see the following:

```
// Database Configuration
define("DB_USERNAME", "thrdev");
define("DB_PASSWORD", "");
define("DB_HOST", "");
define("DB_NAME", "qmvc");

// Required for Google's Recaptcha, Uncomment if needed
/*
define("RECAPTCHA_SITE_KEY", "");
define("RECAPTCHA_PRIVATE_KEY", "");
define("RECAPTCHA_URL", "https://www.google.com/recaptcha");
*/

// Set to the root URL of your website.
define("SITE_URL", "");

// Change to something random.
define("SESSION_NAME", "qmvc");

// Use memcached? Must have php-memcached and memcached installed.
define("USE_MEMCACHED", false);

/* Homepage Routes */
$router->Connect("/", array("controller" => "index"));
$router->Connect("/404", array("controller" => "notfound", "error_page" => "404"));

$router->Connect('/submit', array('controller' => 'index', 'action' => 'submit'));
```

Inside of this file is where you will be putting your configuration. Let's see a breakdown of what these things are:

```
define("DB_USERNAME", "thrdev");
define("DB_PASSWORD", "");
define("DB_HOST", "");
define("DB_NAME", "qmvc");
```

This is your database configuration. You'll need to place your MySQL credentials in these fields.

***

```
// Required for Google's Recaptcha, Uncomment if needed
/*
define("RECAPTCHA_SITE_KEY", "");
define("RECAPTCHA_PRIVATE_KEY", "");
define("RECAPTCHA_URL", "https://www.google.com/recaptcha");
*/
```

If you decide to use the recaptcha module, define your public and private keys here. More will be covered on the recaptcha module later on.

***

```
// Set to the root URL of your website.
define("SITE_URL", "");
```

This will be the URL where you would access the QMVC installation. For instance, if your site is myawesomesite.com, you'll want to place http://myawesomesite.com/ in here. If you have an SSL certificate, you'll want to use https:// instead of http://. Lastly, in the case that your QMVC installation is in a subfolder, let's say myawesomesite.com/forum, you'll want to use http://myawesomesite.com/forum. The same SSL rules apply.

***

```
// Change to something random.
define("SESSION_NAME", "qmvc");
```

This is your session name. Change this to something random without spaces.

***

```
// Use memcached? Must have php-memcached and memcached installed.
define("USE_MEMCACHED", false);
```

If you would like to utilize memcached, you will want to set this to true. You'll need php-memcached and memcached though.  
To find out how to install memcached, check out this page: http://php.net/manual/en/memcached.installation.php

***

```
$router->Connect("/", array("controller" => "index"));
$router->Connect("/404", array("controller" => "notfound", "error_page" => "404"));

$router->Connect('/submit', array('controller' => 'index', 'action' => 'submit'));
```

These are routes. These will be covered in the next section.  

Next Page: [Creating Routes](https://github.com/ThrDev/qmvc/wiki/Creating-Routes)