``` php
<?php
error_reporting(~E_WARNING && ~E_STRICT && ~E_STANDARD);
define('PATH', dirname(dirname(__FILE__)).'/' );

/**
 * Autoload Composer
 */
require_once PATH.'vendor/autoload.php';

/**
 * Load KePHPik Framework
 */
require_once PATH.'kephpik.php';

/**
 * Whoops Error
 */
use Whoops\Handler\PrettyPageHandler;
use Whoops\Handler\JsonResponseHandler;
$whoops     = new Whoops\Run;
$whoops->pushHandler(new Whoops\Handler\PrettyPageHandler());
$whoops->register();
$kephpik = new Core();
```
