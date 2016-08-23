# Structuring the admin panel with VueJS components
## Utilities
Independent of our components, there are some useful functions that we will want to have on-hand. Functions that handle the AJAX queries for loading/saving the todos, and mapping/filtering them accordingly.

```javascript
// utils.js
// Some useful utility methods
define(["jquery", "config"], function($, config) {
  // Get a named <template>
  function template(name) {
    return document.querySelector("template[name='" + name + "']");
  }

  // Load the todos with AJAX
  function getTodos(success, error, complete) {
    $.ajax({
      dataType: "json",
      url: config.api_url,
      type: "GET",
      data: { get: true },
      success: success,
      error: handleError(error),
      complete: complete,
    });
  }

  // Save the todos with AJAX
  function saveTodos(todos, success, error, complete) {
    $.ajax({
      dataType: "json",
      url: config.api_url,
      type: "POST",
      data: { save: true, todos: todos},
      success: success,
      error: handleError(error),
      complete: complete,
    });
  }

  // Wrapper for AJAX error handling, so there is always a message to show
  function handleError(handler) {
    return function(err) {
      try {
        var response = JSON.parse(err.responseText);
        handler(response, err);
      } catch (e) {
        handler({ message: err.responseText }, err);
      }
    };
  }

  // Filter to show only an active todo
  function filterActiveTodos(todo) {
    return !todo.delete;
  }

  // Before a todo is saved, it must only send the completion status and description
  function mapBeforeSave(todo) {
    return {
      completed: todo.completed,
      desc: todo.desc
    };
  }

  // Before a todo is loaded, it must have an edit status and deleted status
  function mapBeforeLoad(todo) {
    todo.edit = false;
    todo.delete = false;
    return todo;
  }

  return {
    template:  template,
    getTodos:  getTodos,
    saveTodos: saveTodos,
    filter: {
      active: filterActiveTodos,
    },
    map: {
      beforeSave: mapBeforeSave,
      beforeLoad: mapBeforeLoad,
    }
  };
});
```

## `<todo>`
```html
<!--todo component-->
<style>
  .todo {
    overflow: hidden;
  }

  .todo .completed {
    text-decoration: line-through;
  }

  .todo .delete {
    float: right;
  }
</style>

<template name="todo">
  <!--if a todo is submitted, toggle away from the edit view-->
  <form class="todo" v-on:submit.prevent="toggleEdit">
    <!--description view (if double-clicked, switches to edit view)-->
    <div class="description" v-on:dblclick="toggleEdit" v-show="!todo.edit">
      <input type="checkbox" :checked="todo.completed" v-on:click="toggleComplete"/>

      <!--strike-through the todo if is completed-->
      <span v-bind:class="{ 'completed': todo.completed }">{{ todo.desc }}</span>
    </div>

    <!--edit view-->
    <div class="edit" v-show="todo.edit">
      <p>
        <input class="text" type="text" v-model="todo.desc">
      </p>
    </div>

    <!--delete button-->
    <a class="delete" v-on:click.prevent="deleteTodo">&times;</a>
  </form>
</template>

<script>
define("components/todo", [
  "vue",
  "config",
  "utils"
], function(Vue, config, utils) {
  // Export the component
  return Vue.extend({
    template: utils.template("todo"),

    props: ["todo"],

    data: function() {
      return { i18n: config.i18n };
    },

    methods: {
      toggleComplete: function() {
        this.todo.completed = !this.todo.completed;
      },

      toggleEdit: function() {
        this.todo.edit = !this.todo.edit;
      },

      deleteTodo: function() {
        // Pprompt the user, asking if they're sure they want to delete this todo
        var desc = this.todo.desc;
        var msg  = this.i18n.DELETE_TODO_SURE.replace("%s", desc);
        var sure = confirm(msg);

        if (sure) {
          // Mark todo as deleted
          this.todo.delete = true;
        }
      },
    },
  });
});
</script>
```

## `<status>`
```html
<!--status message (success/error) component-->
<style>
  /* close status button */
  .status .close {
    float: right;
    text-decoration: none !important;
  }
</style>

<template name="status">
  <div class="status {{ type }}" v-if="show">
    <slot></slot>
    <a class="close" v-on:click.prevent="closeMessage" href="#">&times;</a>
  </div>
</template>

<script>
define("components/status", [
  "vue",
  "config",
  "utils",
], function(Vue, config, utils) {
  // Export the component
  return Vue.extend({
    template: utils.template("status"),

    // Properties
    props: ["type", "show"],

    methods: {
      closeMessage: function() {
        this.show = false;
      },
    }
  });
});
</script>
```

## `<todolist>`
```html
<!--todolist main component-->
<template name="todolist">
  <!-- status update message -->
  <status :type="status.type" :show="status.show">{{ status.message }}</status>

  <h3>{{ i18n.PLUGIN_TITLE }}</h3>

  <!--form that adds a todo when submitted-->
  <form v-on:submit.prevent="addTodo">
    <p>
      <input class="text title" v-model="todo" :placeholder="i18n.TODO_PLACEHOLDER"/>
    </p>
  </form>

  <!--list the (active) todos-->
  <ul class="todos">
    <li v-for="item in todos | active">
      <!--.sync is used to allow 2-way binding between parent and child nodes-->
      <todo :todo.sync="item"></todo>
    </li>
  </ul>

  <!--loading message (shown only if the todos are loading)-->
  <div class="loading" v-if="loading">
    {{ loading_message }}
  </div>

  <!--form that saves a todo when submitted-->
  <form v-on:submit.prevent="saveTodos">
    <p>
      <input class="submit" type="submit" v-on:click.prevent="saveTodos" :value="i18n.SAVE_TODOS" />
    </p>
  </form>
</template>

<script>
define("components/todolist", [
  "vue",
  "config",
  "utils",
  "components/status",
  "components/todo",
],
function(Vue, config, utils, status, todo) {
  // Register a filter for Vue so we can list only the todos NOT marked as deleted
  Vue.filter("active", function(todos) {
    return todos.filter(utils.filter.active);
  });

  // Export the component
  return Vue.extend({
    template: utils.template("todolist"),

    data: function() {
      return {
        i18n: config.i18n,
        status: { show: false, type: "error", message: "" },
        loading: false,
        loading_message: "",
        todo: "",
        todos: [],
      };
    },

    ready: function() {
      // Component has loaded, so load the todos
      this.loadTodos();
    },

    methods: {
      addTodo: function() {
        var desc = this.todo;

        // If there is no message, don't continue
        if (!desc) {
          this.updateStatus("error", this.i18n.TODO_EMPTY_ERR);
          return;
        }

        // Add the new todo to the list
        this.todos.unshift({ desc: desc, edit: false, completed: false });

        // Empty the field
        this.todo = "";

        // Save the todo list!
        this.saveTodos();
      },

      saveTodos: function() {
        // Keep reference to this (when passed to AJAX callbacks)
        var self = this;

        // Preprocess the todos before sending them to the server
        var todos = this.todos
          .filter(utils.filter.active)    // Filter down to active todos (ones not deleted)
          .map(utils.map.beforeSave);     // Ensure they have no extra info sent to the server

        utils.saveTodos(todos, function(data) {
          // Success
          self.updateStatus("updated", self.i18n.SAVE_TODOS_SUCC);
        }, function(err) {
          // Error
          self.updateStatus("error", err.message);
        });
      },

      loadTodos: function() {
        var self = this;
        self.loading = true;
        self.loading_message = self.i18n.TODOS_LOADING;

        utils.getTodos(function(data) {
          // Success; preprocess the todos
          self.todos = data.todos.map(utils.map.beforeLoad);
        }, function(err) {
          // Error
          self.updateStatus("error", err.message);
        }, function() {
          // Finished loading
          self.loading = false;
        });
      },

      updateStatus: function(type, message) {
        this.status = { show: true, type: type, message: message };
      }
    },

    components: { status: status, todo: todo },
  });
});
</script>
```

Then we bring it all together in `app.js`

```javascript
// app.js
define(["vue", "components/todolist"], function(Vue, todolist) {
  // Start the application
  function init() {
    new Vue({
      el: "#todolist",
      components: { todolist: todolist },
    });
  }

  return {
    init: init,
  };
});
```