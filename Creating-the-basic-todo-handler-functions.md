# Creating the basic todo handler functions
With our boilerplate code done, we can discuss the basics of our todo PHP functions.

We will create a `todolist.json` file in the GetSimple installation's `/data/other/todolist` folder (which we also need to create). This `.json` file have an array of "todo" items. We will need a function that loads these todos from the file into a PHP array (`todolist_get()`), and another which will save an array of todos to the file (`todolist_save()`). We also want an initialization function (`todolist_init()`) which will create the folder/file with some dummy data (if the file doesn't exist), and we also want suitable error handling along the way (i.e. if the folder failed to be created, or the file failed to be created, or saving/getting the todos failed).

So the core functionality (PHP-wise) actually just boils down to 3 functions.

## `todolist_get()`
```php
// Get the todos
function todolist_get() {
  $content = @file_get_contents(TODOLIST_FILE); // get the file, suppressing errors/exceptions with @

  // If we failed to get the content, or couldn't parse the JSON, return an error
  if (!$content || !($content = @json_decode($content))) {
    return TODOLIST_GET_ERR;
  } else {
    return (array) $content; // cast to an array, because json_decode returns a StdClass object
  }
}
```

## `todolist_save(array $todos, bool $init)`
Given an array of todos, this will save them to the file. There is also an initialization mode, which allows us to overwrite the existing data entirely. In our case, this isn't too helpful. But if we want to have some data that is separate from the todos themselves (and don't want to overwrite this data every time we call todolist_save), it will be very useful.

```php
// Save the todos
function todolist_save($todos = array(), $init = false) {
  if ($init) {
    $data = array();
  } else {
    $data = todolist_get();

    if ($data === TODOLIST_GET_ERR) {
      return TODOLIST_GET_ERR; // couldn't get th etodos
    }
  }

  // Validate the todos
  // This will be helpful if we are being given data via AJAX that might be passed entirely as a string
  foreach ($todos as $i => $todo) {
    // "completed" status should always be a boolean
    $todos[$i]['completed'] = filter_var($todo['completed'], FILTER_VALIDATE_BOOLEAN);
  }

  // Save the todos
  $data['todos'] = $todos;
  $save = @file_put_contents(TODOLIST_FILE, json_encode($data));

  if (!$save) {
    return TODOLIST_SAVE_ERR; // couldn't save the todos
  } else {
    return $save; // todos were saved!
  }
}
```

## `todolist_init()`
With the getter and setter functions created, we can finally create the initializer.

```php
// Initialization (create necessary files)
function todolist_init() {
  // Create the directory if it doesn't exist
  $mkdir = true;
  if (!file_exists(TODOLIST_DATAPATH)) {
    $mkdir = mkdir(TODOLIST_DATAPATH, 0755);
  }

  if (!$mkdir) {
    return TODOLIST_MKDIR_ERR; // no folder, so halt here
  }

  // Create some sample todos if there is no existing todo file
  $init = true;
  if (!file_exists(TODOLIST_FILE)) {
    // Save some sample todos
    $todos = array(
      array('desc' => 'Read the sample code', 'completed' => false),
      array('desc' => 'Download the sample', 'completed' => false),
      array('desc' => 'Create a plugin', 'completed' => false),
    );

    // Setting the mode to overwrite (since there isn't an existing file to get todo data from)
    $init = todolist_save($todos, true);
  }

  if (!$init) {
    return TODOLIST_INITFILE_ERR; // no file, so halt here
  }

  return $mkdir && $init; // slightly superfluous, because if we hit this line it *has* to return true
}
```