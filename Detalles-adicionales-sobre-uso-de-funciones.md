### Variables por referencia
Cada función definida en nuestro código puede recibir un número de parámetros de entrada a utilizar en las operaciones que realice. [Como vimos en la explicación de alcances](Funciones-y-alcances-de-variables#alcances-de-variables), una variable que llega como parámetro contiene el valor que se envió en la llamada, pero dentro de la función es simplemente una copia de la variable original y su modificación no afecta a la original.

En cambio, si queremos poder modificar la variable que existe fuera de la función, podemos indicar que la variable que recibimos será pasada por referencia. Esto quiere decir que la variable interna a la función apunta a la variable externa, y si la modificamos dentro de la función será modificada fuera de la función también.

Esto puede parece confuso, veamos un ejemplo:
```php
function incrementByOne(&$number) {
  $number++;
}
```
En esta función el parámetro `$number` está indicado con un ampersand (`&`) definiendo este parámetro como "pasado por referencia". Dentro de la función se incrementa el número en 1. No es necesario hacer nada más, ya que al haber pasado el parámetro por referencia la variable original fue modificada.

Veamos un ejemplo de uso de esta función:
```php
$var = 10;
incrementByOne($var);
echo $var;
```
El ejemplo hace que se imprima el valor `11` en pantalla.

Para más usos y ejemplos de las referencias podés referirte a la documentación de php: <http://php.net/manual/es/language.references.php>