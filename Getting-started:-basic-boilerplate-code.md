# Getting started: basic boilerplate code
All GetSimple plugins require a file that registers information about the plugin. This is kept in the `/plugins` folder, with the plugin ID usually given by the name of the registration file (e.g. `todolist.php`).

So in our `todolist.php` file, we will create some useful constants and define some utility functions (that will be used in various parts of the plugin), and then register our plugin, so that it can properly be installed.

## Constants
```php
// ID, version and plugin folder
define('TODOLIST_ID', basename(__FILE__, '.php'));
define('TODOLIST_VERSION', '1.0.0');
define('TODOLIST_PLUGINPATH', GSPLUGINPATH . TODOLIST_ID . '/');

// Path for saving the plugin's data
define('TODOLIST_DATAPATH', GSDATAOTHERPATH . TODOLIST_ID . '/');
define('TODOLIST_FILE', TODOLIST_DATAPATH . 'todolist.json');

// Front-end plugin-specific URLs
define('TODOLIST_PLUGINURL', $SITEURL . '/plugins/' . TODOLIST_ID . '/');
define('TODOLIST_JSURL', TODOLIST_PLUGINURL . 'js/');
define('TODOLIST_CSSURL', TODOLIST_PLUGINURL . 'css/');
define('TODOLIST_APIURL', $SITEURL . '/?api=' . TODOLIST_ID);

// Error statuses (codes)
// The numbers themselves don't matter; we just want to distinguish errors from each other
define('TODOLIST_MKDIR_ERR', -1);       // failed to create the folder
define('TODOLIST_INITFILE_ERR', -2);    // failed to create the file
define('TODOLIST_SAVE_ERR', -3);        // failed to save todos
define('TODOLIST_GET_ERR', -4);         // failed to get todos
```

## Functions
```php
// i18n alias function
function todolist_i18n($hash, $echo = false) {
  return i18n(TODOLIST_ID . '/' . $hash, $echo);
}

// Admin panel
function todolist_admin() {
  // we will fill this in later...
}
```

## Registration
```php
// == Register plugin ==
register_plugin(
  TODOLIST_ID,                        // plugin id 
  todolist_i18n('PLUGIN_TITLE'),      // plugin name
  TODOLIST_VERSION,                   // version
  'Lawrence Okoth-Odida',             // author
  'https://github.com/lokothodida/',  // author url
  todolist_i18n('PLUGIN_DESC'),       // description
  'plugins',                          // plugin page
  'todolist_admin'                    // admin panel
);

// == Register actions and filters ==
// Add sidebar link
add_action('plugins-sidebar', 'createSideMenu', array(TODOLIST_ID, todolist_i18n('PLUGIN_SIDEBAR')));
```