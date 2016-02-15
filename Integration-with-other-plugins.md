THIS PAGE IS A DRAFT

Since release 1.2.1, it's now possible to uninstall objects provided by plugins.
To integration your plugin with _uninstall_ you need to modify your plugin's setup.php and add in the init function :

```php
$plugin = new Plugin;
if ($plugin->isInstalled('uninstall') && $plugin->isActivated('uninstall')) {
   $infos = plugin_version_uninstall();
   if (
   usePlugin("uninstall");
   $UNINSTALL_TYPES[] = $typeID;
}
```