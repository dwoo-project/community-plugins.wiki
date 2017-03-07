```php
<?php
require 'vendor/autoload.php';


$dwoo = new Dwoo\Core();
new \Dwoo\CommunityPlugins\Functions\PluginGravatar($dwoo);
$dwoo->addPlugin('gravatar', 'PluginGravatar', true);
echo $dwoo->get('./gravatar.html');
```