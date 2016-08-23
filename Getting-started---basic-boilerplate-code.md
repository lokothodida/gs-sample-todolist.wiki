# Getting started - basic boilerplate code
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

## Languages
Since we want our plugin to be i18n friendly, we should also create a plugin folder with a `/lang` directory. This directory will house our language files. These files will have arrays (hashes) mapping labels to sentences. Create one for your language of choice (in our case, `en_US`), and provide some basic hashes (`PLUGIN_TITLE`, `PLUGIN_DESC`, `PLUGIN_SIDEBAR`). These will then be called via the `i18n` function (which we will create a small wrapper for). We will not be hard-coding any sentences into our plugin's user interface - they will all be stored in these language files. We will add more sentences to our language files as we need them.

```php
// /lang/en_US.php
$i18n = array();
$i18n['PLUGIN_TITLE'] = 'Todo-list sample plugin';
$i18n['PLUGIN_SIDEBAR'] = 'Todo-list sample';
$i18n['PLUGIN_DESC'] = 'Sample todo-list plugin, demonstrating how to build a RESTful API and use VueJS web components.';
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
// == Load the language file (en_US by default) ==
// If we don't do this prior to calling our i18n function, then we won't get our hashes correctly
i18n_merge(TODOLIST_ID) || i18n_merge(TODOLIST_ID, 'en_US');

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