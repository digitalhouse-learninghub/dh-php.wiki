### Callbacks
Son funciones normales, que se utilizan dentro de otra función en algún momento adecuado. Estas funciones se pasan como parámetro, por ejemplo:
* La función A recibe como parámetro una función B.
* La función B está definida para realizar ciertas operaciones.
* Cuando la función A es ejecutada, dentro de si misma ejecuta también B.

En un caso práctico se puede ver de la siguiente forma, por ejemplo una función que modifique todos los valores de un arreglo:
```php
function modifyArrayValues(&$array, $modifier) {
  foreach($array as $key => $value) {
    // llamamos a la funcion indicada en $modifier, pasando $array[$key] como unico parametro
    call_user_func($modifier, $array[$key]); 
  }
}
```
Esta función recorre el arreglo y para cada valor del mismo llama a la función contenida en `$modifier`.<br>
Luego podemos definir dicha función y hacer la llamada de `modifyArrayValues`:
```php
function incrementVariable(&$var) {
  $var++;
}

$numbers = [1,2,3,4,5];
modifyArrayValues($numbers, 'incrementVariable');
```
Este código modifica el arreglo de números y los incrementa a todos por 1, quedando de la siguiente forma `[2,3,4,5,6]`.

Otro ejemplo es llamar a la misma función `modifyArrayValues` pero con una función de callback distinta:
```php
function incrementVariable(&$var) {
  $var += 2;
}

$numbers = [1,2,3,4,5];
modifyArrayValues($numbers, 'incrementVariable');
```
Este código modifica el arreglo de números y los incrementa a todos por 2, quedando de la siguiente forma `[3,4,5,6,7]`.

Como se puede ver, uno de los usos de los callbacks es para encapsular funcionalidad e ir pasándola a través de distintos niveles de funciones.<br>
Para más información:
* <http://php.net/manual/en/language.types.callable.php>
* <http://php.net/manual/en/function.call-user-func.php>

