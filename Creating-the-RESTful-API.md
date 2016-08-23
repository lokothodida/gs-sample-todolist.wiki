# Creating the RESTful API
## Motivation
Firstly, why would we want to have a RESTful API for our GetSimple plugin?

* It allows us to use HTTP requests to GET and POST data (as well as PUT and DELETE them, but we won't be looking at those types in this plugin)
* The logic of how our plugin *displays data* can be kept relatively separate from the PHP side, allowing us to leverage modern JavaScript MVC and MVVM libraries and frameworks
* By leveraging JavaScript in this way, our PHP code is kept relatively clean and simple (very little, if any, inline PHP templating or concatenating strings to build HTML structures)
* This separation also allows us to expose our API to the public in a controlled way, letting others call data from our site without loading entire HTML-formatted pages (e.g. we could use this API to build a web-app for the site)
* Without a RESTful API, if we wanted to use AJAX to load dynamic pages for our plugin, this would be considerably more difficult (and ultimately rely on loading full HTML pages and manually parsing the DOM).

## Outline
So in our case, what we want is a URL, like say `SITEURL/?api=todolist`, which gives us the option of loading and saving todos, and returning the results as a JSON. For example:

### Load todos
```javascript
// GET ?api=todolist&get
// Successful response:
{
  "success": true,
  "message": "Successfully loaded todos"
  "todos": [
    // ...
  ]
}
```

### Save todos
```javascript
// POST ?api=todolist
// Data sent:
{
  "save": true,
  "todos": [
    // ...
  ]
}

// Successful response:
{
  "success": true,
  "message": "Successfully saved todos"
}
```

### Server error
Importantly, we also want to have some kind of error handling if something goes wrong:

```javascript
// HTTP status 500 server error
// Response:
{
  "success": false,
  "message": "Failed to do action"
}
```

## Building the API
To achieve this, we will create 3 functions. `in_todolist_api()` will verify that the current URL corresponds to the desired API. `todolist_api()` will check the `data` parameter sent, execute the corresponding action, and return the result. `todolist_api_entrypoint` will be a hook attached to the `index-pretemplate` event, which will call `todolist_api()` to get the data, set the page headers and HTTP status code correctly, and output the data as a valid JSON.

### `in_todolist_api()`
```php
function in_todolist_api() {
  // Check URL is of the form $SITEURL...?...api=TODOLIST_ID...
  return isset($_GET['api']) && $_GET['api'] === TODOLIST_ID;
}
```

### `todolist_api()`
```php
// Route to the correct action and get the result
function todolist_api() {
  $result = array(); // store our results in this array (success status, error message, ...)

  // cookie_check() is a GetSimple function that tests if the user is logged in
  // We can use this to ensure that non-admins can't abuse the "save" function of the API
  if (cookie_check() && isset($_POST['save']) && isset($_POST['todos'])) {
    // Save todos, only if the user is logged in as an admin
    $save = todolist_save($_POST['todos']);

    if ($save === TODOLIST_SAVE_ERR) {
      $message = todolist_i18n('TODOLIST_SAVE_ERR');
    } else if ($save === TODOLIST_GET_ERR) {
      $message = todolist_i18n('TODOLIST_GET_ERR');
    } else {
      $message = todolist_i18n('TODOLIST_SAVE_SUCC');
    }

    $result['success'] = $save;
    $result['message'] = $message;
  } elseif (isset($_GET['get'])) {
    // Get todos
    $get = todolist_get();

    if ($get === TODOLIST_GET_ERR) {
      $message = todolist_i18n('TODOLIST_GET_ERR');
    } else {
      $message = todolist_i18n('TODOLIST_GET_SUCC');
      $result['todos'] = $get['todos'];
    }

    $result['success'] = $get;
    $result['message'] = $message;
  } else {
    // API error
    $result['success'] = false;
    $result['message'] = todolist_i18n('API_ERR');
  }

  return $result;
}
```

### `todolist_api_entrypoint()`
```php
function todolist_api_entrypoint() {
  // If a call to the API is made, execute thta API call
  if (in_todolist_api()) {
    header('Content-Type: application/json');
    $result = todolist_api();

    // Set the server response code if there was a problem
    if (!$result['success']) {
      http_response_code(500);
    }

    exit(json_encode($result));
  }
}
```

Finally, we register the entrypoint function as a hook:

```php
// API entry point (before the template is rendered)
add_action('index-pretemplate', 'todolist_api_entrypoint');
```

And that is our API built!