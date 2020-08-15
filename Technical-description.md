# Installation and setup
Before the installation of the project, you will need to set up **node.js** to have **npm** which is a package manager needed for this project. (_Will be used to install dependencies_). You can download the latest version of node [here](https://nodejs.org/en/)

* Download the latest version of the project from the GitHub repository or clone it on your machine with the command "_git clone https://github.com/FotieMConstant/Todo-list-app.git_".
* Once the files are on your local machine, go to the root directory and run **_npm install_** to install the dependencies needed for the project.
* Launch the **_index.html_** file which is located in the root directory.

## Overview
Before we get started we need to know what each file does in our project. Go to [Program specification](https://github.com/FotieMConstant/Todo-list-app/wiki/Program-specification) to get an overview of the files

## Todo
Set up a new Todo list
### Parameters
* `name`: **_string_** The name of the new to-do list.

## Controller
Takes a model and view and acts as the intermediate between them.

* _**Controller:**_ Creates a link between the model and the view.
* _**Controller.prototype.setView:**_ Loads and initializes the view.
* _**Controller.prototype.showAll:**_ Will get all items and display them in the todo-list.
* _**Controller.prototype.showActive:**_ Renders all active tasks.
* _**Controller.prototype.showCompleted:**_ Renders all completed tasks.
* _**Controller.prototype.addItem:**_ An event to call whenever you want to add an item. Pass in the event object and it'll handle the DOM insertion and saving of the new item (Todo).
* _**Controller.prototype.editItem:**_ Modifies the title of a todo.
* _**Controller.prototype.editItemSave:**_ Save a todo whose title has been modified.
* _**Controller.prototype.editItemCancel:**_ Cancels the modification of the title of a todo.
* _**Controller.prototype.removeItem:**_ By passing in an ID as param it'll find the DOM element matching that ID, remove it from the DOM and also remove it from storage.
* _**Controller.prototype.removeCompletedItems:**_ Removes all completed todos.
* _**Controller.prototype.toggleComplete:**_ Check or uncheck a particular todo.
* _**Controller.prototype.toggleAll:**_ Check or uncheck all todos.
* _**Controller.prototype._updateCount:**_ Updates the number of todos in the list.
* _**Controller.prototype._filter:**_ filters the todo items, based on the active route.
* _**Controller.prototype._updateFilterState:**_ updates the filter nav's selected states

## Model
This file Initialize the model
### Parameters
* `storage`: **_object_** A reference to the client side storage class

* _**Model:**_ Creates a new Model instance.
* _**Model.prototype.create:**_ Create a new todo model.
* _**Model.prototype.read:**_ Finds and returns existing storage models.
* _**Model.prototype.update:**_ Updates a model. by giving it an ID, data to be updated, and a callback to fire when the update is complete.
* _**Model.prototype.remove:**_ Removes a model from storage.
* _**Model.prototype.removeAll:**_ Removes all models from storage.
* _**Model.prototype.getCount:**_ Returns a count of all todos.

## Store
This file will create new objects which will act as the database of our app and stores in the client-storage

* _**Store:**_ Creates a new client-side storage object and will initialize to an empty collection if no collection exists.
* _**Store.prototype.find:**_ Used to finds items based on a query given as a JS object.
* _**Store.prototype.findAll:**_ Will retrieve all data from the collection.
* _**Store.prototype.save:**_ Save a new item, or update an already existing item in the collection.
* _**Store.prototype.remove:**_ Will remove an item from the Store based on the item's ID.
* _**Store.prototype.drop:**_ Will drop all storage.

## Template
Like its name says contains the template of our app. The HTML code is not managed in the view but in the _**template.js**_ file

* _**Template:**_ Provides a default template of our app.
* _**Template.prototype.show:**_ Creates an HTML string and returns it for placement in your app.
* _**Template.prototype.itemCounter:**_ Displays a counter of how many to-dos are left to complete.
* _**Template.prototype.clearCompletedButton:**_ Updates the text within the "Clear completed" button.

## View
View that abstracts away the browser's DOM completely. It has two simple entry points:
> * bind(eventName, handler) Takes a todo application event and registers the handler
> * render(command, parameterObject) Renders the given command with the options

* _**View:**_ Defines the template of the app.
* _**View.prototype._removeItem:**_ Remove a todo.
* _**View.prototype._clearCompletedButton:**_ Show or hide the "Clear completed" button.
* _**View.prototype._setFilter:**_ Visually "activates" the selected filter button.
* _**View.prototype._elementComplete:**_ Crosses or derails a todo.
* _**View.prototype._editItem:**_ Manage the display when editing the title of an existing todo.
* _**View.prototype._editItemDone:**_ Resets a normal display to the todo which has just been modified.
* _**View.prototype.render:**_ Will, depending on the parameters used, run one of the following functions.
* _**showEntries:**_ displays the todos.
* _**removeItem:**_ remove a todo.
* _**updateElementCount:**_ update the number of todos.
* _**clearCompletedButton:**_ update the Clear completed button.
* _**contentBlockVisibility:**_ show or hide the "footer" of the todo-list.
* _**toggleAll:**_ Check all items.
* _**setFilter:**_ Controls the display of filters.
* _**clearNewTodo:**_ Empty the main text field of the todo-list.
* _**elementComplete:**_ Manage the display of a completed todo.
* _**editItem:**_ Manage the display of a todo being edited.
* _**editItemDone:**_ Manage the display of a todo whose modification has just been done.
* _**View.prototype._itemId:**_ Get the ID of a todo.
* _**View.prototype._bindItemEditDone:**_ Manage the display when the focus of the todo being edited is lost.
* _**View.prototype._bindItemEditCancel:**_ Manage the display of the todo whose modification is canceled.
* _**View.prototype.bind:**_ Attach an event handler, with associated javascript events that will allow rendering.


