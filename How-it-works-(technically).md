Our **todo-list-app** is an application using **MVC** architecture.  

**MVC** stands for **MODEL** - **VIEW** - **CONTROLLER**.  
- MVC separates an application into three components - Model, View, and Controller.
- It allows a coder to factor out the various components of an application and more easily update them. 
- The MVC allows the programmer to create barriers to organize the code allowing a programmer to compartmentalize functionality.

![](https://github.com/Empharez/Enhance-An-Existing-Project/blob/master/Performance_Audit_Images/mvc.png)

**MODEL** and **VIEW** never interact together. They can do it only through **CONTROLLER**.
**MODEL** and **VIEW** can interact only with **CONTROLLER**.
**CONTROLLER** is only one entity that can interact with the **MODEL** and **VIEW** and it acts like a connection between them.  


1. _**MODEL**_ : is what your application is (not how it is displayed). 
>  It is responsible for managing the data of the application, receiving user input from the controller and performing CRUD (create, read, update and delete) operations. 
>  Our model is using local storage to save our todos.

2.  _**VIEW**_ : The Controller’s minions, generic reusable interface objects that the Controller is using to do its job.
> The view is a presentation of the model in a particular format - in our case displaying All, Active, or Completed todos (**route**). 
> It also lets the user interact with displayed data.

3.  _**CONTROLLER**_ : How your Model is presented to the user (UI Logic); Platform-specific.
> Controller responds to the user input from View and performs interactions with Model.
> It also reads data from the Model and passes it to the view.  

By using MVC architecture our application works like Single Page Application (SPA) - that means the user can interact with todos without reloading the webpage.

***
## Files and methods

### .HTML FILES

_**index.html**_ - Our application starting file (in other words - It is the application entry point.)  

***

### .CSS FILES

_**index.css**_ - Defines our application CSS styles  


***

### .JS FILES

_**app.js**_ - Sets up a brand new Todo list.

_**model.js**_ - Creates a new Model instance and hooks up the storage.  

Methods:
 - create - Creates a new todo model
 - read - Finds and returns a model in storage
 - update - Updates a model
 - remove - Removes a model from storage
 - removeAll - Removs all data from storage
 - getCount - Returns a count of all todos

_**controller.js**_ - Takes a model and view and acts as the controller between them.

Methods:
 - setView - Loads and initialises the view.
 - showAll - Will get all items and display them in the todo-list.
 - showActive - Renders all active tasks.
 - showCompleted - Renders all completed tasks.
 - addItem - Adding new item to our todos list.
 - editItem - Triggers the item editing mode.
 - editItemSave - Finishes the item editing mode.
 - editItemCancel - Cancels the item editing mode.
 - removeItem - Remove item from the DOM and also remove it from storage.
 - removeCompletedItems - Will remove all completed items from the DOM and storage.
 - toggleComplete - Toggles item between completed and not completed (active).
 - toggleAll - Will take all todos and make them complete or incomplete.
 - _updateCount - Update number of todos remaining as incomplete (active).
 - _filter - Re-filters the todo items, based on the active route.
 - _updateFilterState - Simply updates the filter nav's selected states.

_**helpers.js**_ - It functions are:

 - Getting element by CSS selector and attaching an event listener to it.
 - Attaching a handler to an event for all elements that match the selector.
 - Finding the element's parent with the given tag name.
 - Allowing for looping on nodes by chaining forEach method.

_**store.js**_ - Creates a new client-side storage object.

Methods:
 - find - Finds items based on a query given as a JS object.
 - findAll - Will retrieve all data from the collection.
 - save -  Will save the given data to the DB.
 - remove - Will remove an item from the Store based on its ID.
 - drop - Will drop all storage and start fresh.

_**template.js**_ - Sets up defaults for all Template methods such as a default template.

Methods:
 - show - Creates an \<li> HTML string and returns it for placement in our app.
 - itemCounter - Displays a counter of how many to dos are left to complete.
 - clearCompletedButton - Updates the text within the "Clear completed" button.

_**view.js**_ - View that abstracts away the browser's DOM completely. It has two simple entry points:
 - bind(eventName, handler) - Takes a todo application event and registers the handler.
 - render(command, parameterObject) - Renders the given command with the options.

***
