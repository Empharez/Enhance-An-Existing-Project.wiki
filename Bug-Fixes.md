# 5 bugs were found in the codebase:
### 1. Two while loops
Location: **Controller.js**, _line 127-133_ 

`	

        while (title[0] === " ") {
		title = title.slice(1);
	 }

	while (title[title.length-1] === " ") {
		title = title.slice(0, -1);
	}
`
replaced with

`
   title = title.trim();
`

### 2. Console log displays a message when a user deletes a task (console.log and unnecessary code)
Location: **Controller.js**, _line 169-178_ 
`

    var items;
    self.model.read(function(data) {
	items = data;
    });
    items.forEach(function(item) {
	if (item.id === id) {
	     console.log("Element with ID: " + id + " has been removed.");
	}
     });
`
The lines of code were commented out.

### 3. Missing id in input tag for toggle-all label (label is binded together with an id of a HTML element) which prevents toggle all todos to complete from working properly.
Location: **index.html**, _line 16_
`
   
    <input class="toggle-all" type="checkbox">
`

Added id

`
   
    <input id="toggle-all" class="toggle-all" type="checkbox">
`
### 4. Bug prevents user from adding a new task due to typo error
Location **controller.js**, _line 96_
`

    Controller.prototype.adddItem = function (title) {

`

changed to

`

    Controller.prototype.addItem = function (title) {

`

### 5. Bug which may lead to ID generation conflict (duplicated IDs).
Location **controller.js**, _line 110-115_

`
      
      var newId = ""; 
      var charset = "0123456789";

      for (var i = 0; i < 6; i++) {
     	  newId += charset.charAt(Math.floor(Math.random() * charset.length));
	 }
`

replaced with

`
  var newId = Date.now();
`