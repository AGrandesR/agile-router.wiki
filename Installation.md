You need to require the package to your project.

```bash
composer require agrandesr/agile-router
```

Next, you can use in your code. We encourage to use in the root file _index.php_. It is important to write under the autoload require.

```php
<?php

require './vendor/autoload.php';

use AgrandesR\Router;

$router = new Router();

$router->run();

```

Finally, you need to create a _routes.json_ file to start to create your API.

There is a easy example to test!

```json
{
    "routes": {
        "hi": {
            "GET": {
                "render":{
                    "type":"json",
                    "content":{
                        "Obi-wan":"Hello there!",
                        "Grievous": "General Kenobi"
                    }
                }
            }
        }
    }
}
```

With this you will have a operative endpoint "hi" with the content:

```json
{
    "Obi-wan":"Hello there!",
    "Grievous": "General Kenobi"
}
```

Or if you prefer, can use the example in the vendor package with the next commands:
``` bash
cp -r vendor/agrandesr/agile-router/src/example/routes.json ./
cp -r vendor/agrandesr/agile-router/src/example/index.php ./
php -S localhost:9000
```

Now you can start to use the router json file following the documentation. We recommend to read quickly all the documentation at least one time before start. Yes, yes, it is boring, but trust me it will be very usefull.