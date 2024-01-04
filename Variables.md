### declaration of variables

`variable_string = "palabra"`

`variable_numero = 4`

`variable_decimal = 4.5`

`variable_complex = 5j`

`variable_boolean = True`



### Check content in terminal with function print ()

`print (variable_string)` -> **palabra**

`print (variable_numero)` -> **4**

`print (variable_decimal)` -> **4.5**

`print (variable_complex)` -> **5j**

`print (variable_boolean)` -> **True**

### concatenation

`print (variable_numero, variable_string)` -> **4 palabra**

`print (variable_numero, "y", variable_string)` -> **4 y palabra**

### Check type of var in terminal with function type()

`print (type(variable_string))` -> **<class 'str'>**

`print (type(variable_numero))` -> **<class 'int'>**

`print (type (variable_decimal))` - **><class 'float'>**

`print(type (variable_complex))` -> **<class 'complex'>**

`print (type(variable_boolean))` -> **<class 'bool'>**


### function len () for strings

`print(len(variable_string))` -> **7**

### function len () for other type forced with str()

`print(len(str(variable_numero)))`-> **1**

`print(len(str(variable_boolean)))` -> **4**

`print(len(str(variable_decimal)))` -> **3**


### function input ()

`nombre = input("¿cual es tu nombre?:\n")`

`edad = input("¿cual es tu edad?:\n")`

`print ( "tu nombre es: " , nombre)`

`print ( "tu edad es: " , edad)`


