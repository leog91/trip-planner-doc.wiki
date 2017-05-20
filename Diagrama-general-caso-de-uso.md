Carga de gasto

![login](https://raw.githubusercontent.com/leog91/trip-planner-doc/master/img/login.jpg)

LogIn por medio de google

![OAuth](https://raw.githubusercontent.com/leog91/trip-planner-doc/master/img/login2.jpg)

`$http logIn: function ()`

`public ResponseEntity<?> logIn(@PathVariable String email)`

Redirigido al home de la aplicación

![Home](https://raw.githubusercontent.com/leog91/trip-planner-doc/master/img/home.jpg)

=> Add Item

![AddItem 1](https://raw.githubusercontent.com/leog91/trip-planner-doc/master/img/addItem.jpg)

Selección de categoria(por defecto General), nombre, precio y fecha por medio del calendario (por defecto día actual).

![AddItem 2](https://raw.githubusercontent.com/leog91/trip-planner-doc/master/img/addItem2.jpg)

=> Add Item

`$http`
`saveItem: function (item, date)`

`public Item addItem()`

`return this.itemRepository.save(item);`

![AddItem3](https://raw.githubusercontent.com/leog91/trip-planner-doc/master/img/addItem3.jpg)

Se obtiene mensaje de Ok, o de error en caso del algun problema.