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

### Funciones anónimas
Existe una forma aún más simple de utilizar callbacks; con funciones anónimas. De esta forma no necesitamos declarar nuestra función de callback y si no la vamos a utilizar más de una vez, nos ahorramos en declaraciones y ganamos en legibilidad de código.

Retomando el ejemplo anterior, podemos reescribir el código para incrementar los valores del arreglo de la siguiente forma:
```php
$numbers = [1,2,3,4,5];
modifyArrayValues($numbers, function(&$var) {
  $var += 2;
});
```
Como vemos, ahí mismo dentro de la llamada a `modifyArrayValues` se declara nuestra función callback que se debe utilizar para cada elemento del arreglo. Esta función no tiene nombre, por lo tanto se la denomina función anónima.

Para más información: <http://php.net/manual/en/functions.anonymous.php>
