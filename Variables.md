##### ¿Qué es una variable y cómo se usan en PHP?
Es un "espacio" o "lugar" al que le damos un nombre específico, que sirve para guardar un dato.<br>
En PHP las variables se anteponen con el símbolo `$`. O sea que siempre que queramos declarar una variable debemos elegir un nombre para darle y escribir un `$` delante de ese nombre.<br>
Luego escribimos un `=` lo que indica que vamos a darle un valor a esa a variable. Y luego del símbolo `=` escribimos el valor que le queremos dar.<br>
Por ejemplo:
```php
$nombre = "Maria Esquivel Fernandez";
```

##### Tipos de variables
El tipo es una característica de una variable, y define como se la trata al momento de realizar operaciones sobre la misma.

Existen varios tipos de variable, acá los más comunes que usaremos en principio:
- Boolean (booleano): guardan valores verdadero o falso.
- Integer (enteros): guardan números enteros. 
- Floating point / double (punto flotante): guardan números reales. 
- String (cadena de texto): guardan texto variable (de cualquier longitud).
- Arrays (arreglos): guardan claves y valores de cualquiera de los tipos mencionados antes.
Más adelante daremos ejemplos de cada tipo de dato.

En PHP los tipos de variables se definen por su contenido.<br>
En el siguiente código...
```php
$mensaje = ‘hola’;
```
La variable `$mensaje` resulta en una variable de tipo string, porque se le asignó una cadena de texto.<br>
En este otro ejemplo...
```php
$numero = 3;
```
La variable `$numero` resulta en una variable de tipo integer, porque se le asignó un valor numérico entero.<br>

##### Nombres de variables
PHP no nos impone ninguna restricción al definir los nombres de nuestras variables, pero es una muy buena práctica usar nombres descriptivos que estén relacionados con el valor que se va a guardar en la variable. Siempre teniendo en cuenta que la variable, como su nombre lo indica, _es de contenido variable_.

Entonces, en base al siguiente código...
```php
$x = "Buenos Aires, Argentina";
$cityAndCountry = "Buenos Aires, Argentina";
```
Si luego, en otra porción de nuestro programa, nos encontramos con la variable `$x` vamos a tener que imprimir su valor para entender qué está guardando.<br>
En cambio si nos encontramos con `$cityAndCountry`, directamente por el nombre de la variable vamos a poder _inferir_ cual es su contenido.<br>
Otra buena práctica que se muestra en este ejemplo es escribir el código en inglés, para que desarrolladores de distintos países puedan entenderlo.

----
###### Referencia
Para más información y detalle podés referirte a la documentación oficial de PHP sobre este tema: <http://php.net/manual/es/language.variables.php>