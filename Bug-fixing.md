## Bug fixing
Below is a list of bugs and how they were Fixed:
* in **controller.js**
Bug found:

```sh
Controller.prototype.adddItem
```

fixed to:

```sh
Controller.prototype.addItem
```

* in **index.html**

Bug found:

```sh
<input class="toggle-all" type="checkbox">
```

fixed to:

```sh 
<input class="toggle-all" id="toggle-all" type="checkbox">
```

* in **store.js**

Bug found:

```sh  
for (var i = 0; i < 6; i++) {
    newId += charset.charAt(Math.floor(Math.random() * charset.length));
  }
```

fixed to:

```sh
   var uniqueId = false;
   while(!uniqueId){
	for (var i = 0; i < 6; i++) {
             newId += charset.charAt(Math.floor(Math.random() * charset.length));
		}
	uniqueId = true;
	for (var i = 0; i < todos.length; i++) {
		if (todos[i].id == newId) {
			uniqueId = false;
		}
	}
   }

```



