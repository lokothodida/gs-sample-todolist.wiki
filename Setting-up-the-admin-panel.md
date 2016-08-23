# Setting up the admin panel
Now we can talk about the admin panel.

Obviously it needs to initialize the plugin:

```php
// Admin panel
function todolist_admin() {
  // Initialize the necessary files
  $init = todolist_init();

  // ...
}
```

But what will the admin panel actually need to show? Well, let us create an `index.php` file in our plugin folder, and `require()` that:

```php
// Admin panel
function todolist_admin() {
  // Initialize the necessary files
  $init = todolist_init();

  // Load the page
  require(TODOLIST_PLUGINPATH . 'index.php');
}
```

This file will now have all of the logic for displaying the panel.

Consider what should be rendered onto the page:

* Page title/header (the plugin title in our case)
* A text field that lets the user enter a new todo
* A list of existing todos, with the option of setting their status to "complete"; to edit their descriptions and to delete them
* A button that saves the current todo-list when clicked
* A status message that tells us whether the last server-based action was successful.

So, imagine the following kind of markup:

```html
<div id="todolist">
  <todolist-status></todolist-status>
  <todolist-header></todolist-header>
  <todolist-newtodo></todolist-newtodo>
  <todolist></todolist>
  <todolist-savebutton></todolist-savebutton>
</div>
```

You can use any web component-building library of your choice; Vue, Polymer, Angular, React, Knockout, etc... The point is that we can create each of these pieces as components with their own logic, and pass data down to them so that they react accordingly. For this tutorial, I shall use Vue (as that is my current favourite), but the principles apply to any of the aforementioned libraries/frameworks.

We want to leverage the following things:

* Shared variables from PHP
* Script modularization
* Web components

## Shared variables from PHP
So there will be some strings that we'll want to echo onto the page that are known from the PHP-end of the plugin. We can directly echo them:

```php
echo $string
```

But this becomes problematic if we need to use that string in our JavaScript:

```javascript
var string = <?php echo $string; ?>;
```

But this can easily cause invalid JavaScript if it isn't escaped or cleaned correctly. We certainly don't want to do this in every place where we need to share variables, because it is an ugly and brittle solution. So, assume that we have a function called `todolist_js_config()`, which returns a JavaScript-save JSON object with all of the variables that we need.

```javascript
// Define the configuration object (passing on the PHP variables)
var config = <?php echo todolist_js_config(); ?>;
```

We can then just use the `config` object as we normally would in JavaScript:

```javascript
config.base_js_url;       // Base URL for the JavaScript folder for our plugin
config.i18n.PLUGIN_TITLE; // todolist_i18n("PLUGIN_TITLE")
```

So let's create that config function!

```php
// This function still goes in todolist.php
// Get the configuration object that we want to pass on to our JavaScript
function todolist_js_config($echo = false) {
  // Basic configuration to pass on
  $config = array(
    "api_url" => TODOLIST_APIURL,
    "js_base_url" => TODOLIST_JSURL,
    "i18n" => array(),
  );

  // Load all i18n hashes for current language  (using a language file we know exists)
  require(TODOLIST_PLUGINPATH . 'lang/en_US.php');

  foreach ($i18n as $hash => $string) {
    $config['i18n'][$hash] = todolist_i18n($hash);
  }

  if ($echo) {
    echo json_encode($config);
  } else {
    return $config;
  }
}
```

## Script modularization
Since we'll be loading JavaScript libraries and writing our own scripts, we want to avoid having one monolithic `.js` file. Even if we avoided Web components and just used a DOM library like jQuery, modularization is something we would still benefit from. But for development purposes, we also don't want to introduce a build-step and use something like Browserify, because then it becomes a bit harder to distribute our plugin (the distributed ZIP file would need to ignore the source files, but you still need the source files for development). So we can use our new `config` object and RequireJS to handle this rather smoothly:

```html
<!--index.php-->

<!--we will have our main markup here-->

<!--then load RequireJS-->
<script src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.2.0/require.js"></script>

<!--then configure RequireJS-->
<script>
// Protect the scope of your variables
(function(require) {
  // Define the configuration object (passing on the PHP variables)
  var config = <?php todolist_js_config(true); ?>;

  // Make config available to all other JS modules
  define("config", [], function() { return config; });

  // RequireJS config
  require.config({
    // Allow us to require() JS files from the plugin's /js directory
    baseUrl: config.js_base_url
  });

  // Initialize the application
  require([/* we will add the dependencies soon */], function() {
    // Initialize
  });
})(requirejs);
</script>
```

The result is that we can have our plain JavaScript files and libraries in the plugin's `/js` folder and load them as we need them using RequireJS.

## Web components
The idea behind web components is that we can bundle HTML, CSS and JavaScript together and create new, reusable chunks of HTML. So for example, I could create a `<todo>` component that neatly encapsulates all of the display-logic for rendering an individual todo.

VueJS's ideal way of building your components involves having your HTML, CSS and JavaScript together in one (`.vue`) file:

```html
<!--todo.vue-->
<style>
  /* CSS */
</style>

<template>
  <!--HTML-->
</template>

<script>
  // JavaScript
</script>
```

But this requires a build step (via `vueify`) to pull out the styles, templates and scripts and parse them accordingly. However, we can leverage our server-side PHP and the `define()` method that comes with RequireJS to have quite an elegant solution.

Assume that we save our components to a `/components` folder in our plugin. Create a PHP function that echos the contents of a component file:

```php
// Load a (.vue) component
function todolist_component($name) {
  $content = @file_get_contents(TODOLIST_PLUGINPATH . 'components/' . $name . '.vue');
  echo $content;
}
```

Then, in our index.php file, we can load these components:

```html
<!--load components-->
<?php todolist_component('todo'); ?>

...

<script>
// Protect the scope of your variables
(function(require) {
  // Define the configuration object (passing on the PHP variables)
  var config = <?php todolist_js_config(true); ?>;

  // Make config available to all other JS modules
  define("config", [], function() { return config; });

  // RequireJS config
  require.config({
    // Allow us to require() JS files from the plugin's /js directory
    baseUrl: config.js_base_url,

    // Load vue from a CDN
    paths: {
      "vue": "https://cdnjs.cloudflare.com/ajax/libs/vue/1.0.26/vue",
    },
  });

  // Initialize the application
  require(["vue", "components/todo", /* ... */], function(Vue, todoComponent) {
    // Initialize app using Vue
  });
})(requirejs);
</script>
```

And in the component files themselves, the JavaScript can be wrapped in a `define` module, which will protect its scope, and allow us not to worry about the order that the modules are loaded:

```html
<!--todo.vue-->
<style>
  /* CSS */
</style>

<template>
  <!--HTML-->
</template>

<script>
define("components/todo", ["vue"], function(Vue) {
  // Use Vue to define the component...
  var component = { /* */ };

  // Export the module
  return component;
});
</script>
```

```html
<!-- app root -->
<div id="todolist">
  <app></app>
</div>

<!--web components library (vuejs)-->
<script src="https://cdnjs.cloudflare.com/ajax/libs/vue/1.0.26/vue.js"></script>

<!--module loader (requirejs) - using this, we won't need to worry about the order that the components are loaded -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.2.0/require.js"></script>

<!--load the components-->
<?php todolist_component("app"); ?>
<?php todolist_component("status"); ?>
<?php todolist_component("todo"); ?>

<!--main script-->
<script>
// Protect the scope of your variables
(function(require) {
  // Define the configuration object (passing on the PHP variables)
  var config = <?php todolist_js_config(true); ?>;

  // Make config available to all other JS modules
  define("config", [], function() { return config; });

  // Allow us to require() JS files from the plugin's /js directory
  require.config({ baseUrl: config.js_base_url });

  // Initialize the application
  require(["components/app"], function(app) {
    new Vue({
      el: "#todolist",
      components: { app: app },
    });
  });
})(requirejs);
</script>
```