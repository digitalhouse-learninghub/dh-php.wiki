Las estructuras de control nos permiten indicarle a la máquina que realice distintas acciones. Junto con las variables son los elementos básicos que hacen a un lenguaje de programación.

Esencialmente las estructuras de control nos permiten dos cosas:

1. Tomar decisiones
1. Repetir acciones

### Toma de decisiones: control de flujo y comparadores
Utilizando la sentencia `if` podemos indicar con nuestro código que se realice una acción u otra.
Por ejemplo:
```php
if($age > 18) {
  echo "Bienvenido";
} else {
  echo "Debes ser mayor de edad";
}
```
También aparecen otros nuevos elementos en este código:

- `>` sirve para comparar si el valor de la izquierda es mayor al de la izquierda. Otros que existen son `<` menor e igual `==`
- `{` y `}` sirven para definir un bloque de código. En este caso el primer bloque se ejecuta si la expresión es verdadera (es mayor de 18), y el segundo se ejecuta siguiendo la sentencia `else`.

Estas estructuras, como cualquier otra, son anidables. O sea que se pueden meter una adentro de otra sin límite:
```php
if($food == "hamburguesa") {
  echo "¿Querés agregar tomate y lechuga?";
} else {
  if($food == "pizza") {
    echo "¿De qué tamaño la querés?";
  } else {
    echo "¿Querés ponerle sal?";
  }
}
```

### Repetición de acciones: loops o bucles
Los bucles nos permiten repetir una acción una cierta cantidad de veces. Si imaginamos que tenemos que imprimir los números del 1 al 3 podríamos hacer:
```php
echo 1;
echo 2;
echo 3;
```
Y si quisiéramos imprimir los elementos de un arreglo podríamos hacer:
```php
$names = ["Maria", "Andrea", "Luis"];
echo $names[0];
echo $names[1];
echo $names[2];
```
¿Pero qué pasa si no sabemos cuántos elementos tiene el arreglo `$names` y queremos imprimirlos todos?
Para eso sirven los bucles, por ejemplo `foreach`:
```php
foreach($names as $name) {
  echo $name;
}
```
En el código de arriba el bucle `foreach` recorre todos los elementos del arreglo `$names`. Por cada elemento asigna su valor a la variable `$name` y ejecuta el bloque de código que sigue.

Si queremos tener disponible tanto la clave como el valor en cada vuelta del bucle, entonces debemos usar la siguiente sintaxis de `foreach`:
```php
$lastNames = [
  'Juan' => 'Perez',
  'Estela' => 'Martinez',
  'Gisela' => 'Ordo',
];

foreach($lastNames as $name => $lastName) {
  echo $name . " " . $lastName;
}
```
De esta forma se le indica a `foreach` que recorra `$lastNames` "partiendo" cada dupla clave/valor de la forma `$name => $lastName`. La clave queda en la primer variable, y el valor queda en la segunda.

----
###### Referencia
Para más información y detalle podés referirte a la documentación oficial de PHP sobre este tema: <http://php.net/manual/es/language.control-structures.php>