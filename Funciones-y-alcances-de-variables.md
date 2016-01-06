### Funciones
La mayoria de los lenguajes de programación modernos provee la posibilidad de declarar funciones para ayudarnos a ordenar nuestro código. PHP tiene funciones ya definidas, por ejemplo cada vez que llamamos a `echo` estamos utilizando una función que ya viene con el lenguaje.<br>
Cada función del lenguaje está documentada y se puede conocer su uso, por ejemplo: http://php.net/echo

En resumen las funciones existen para encapsular líneas de código y así hacer el código:
* Más fácil de mantener.
* Más fácil de leer.
* Más fácil de compartir.

Las partes más importantes de las funciones son:
* Su nombre: a través del cual se la puede llamar en otra parte del código.
* Sus parámetros: valores de entrada que puede recibir para utilizar en las operaciones.
* Su devolución: un valor de salida que puede devolver al finalizar la ejecución.

Podés ver más documentación sobre cómo definir tus propias funciones en <http://php.net/manual/es/functions.user-defined.php>

Para declarar una función tenemos que usar la palabra reservada `function` seguida del nombre de nuestra función, seguido de los parámetros (si los hay) entre paréntesis. Luego escribimos el código de nuestra función dentro de llaves.

Por ejemplo, a continuación vamos a definir una función que imprima valores de cero hasta un número indicado, separados por coma.
```php
function printSequence($limit) {
  for($i=0 ; $i <= $limit ; $i++) {
    echo "$i, ";
  }
}
```
En este caso nuestra función se llama `printSequence`, recibe un solo parámetro asignado a la variable `$limit` que indica hasta qué número se debe imprimir la secuencia. Dentro de la función se ejecuta un `for` que recorre los números de cero hasta `$limit` y los imprime en pantalla.

Si quisieramos llamar a nuestra función lo haríamos de la siguiente manera, por ejemplo para imprimir números del cero al 72:
```php
printSequence(72);
```

### Alcances de variables
Para que las funciones puedan ejecutarse sin ambigüedades, se define lo que se llama "alcance de variables". Esto significa que cada variable posee un valor que es relativo a su ubicación dentro del código.<br>
Dicho en otras palabras (en un mismo archivo de PHP) una variable con nombre `$age` puede tener un valor fuera de una función, y otro valor dentro de una función.

Veamos un caso práctico, con la definición anterior de nuestra función que imprime números:
```php
function printSequence($limit) {
  for($i=0 ; $i <= $limit ; $i++) {
    echo "$i, ";
  }
}
```

¿Qué ocurre si luego de definir esta función la utilizamosde esta forma?
```php
$limit = 10;
printSequence(5);
echo $limit;
```

Lo que vamos a obtener es primero la impresión de la secuencia de números del 0 al 10, que es exactamente lo que ocurre dentro de nuestra función `printSequence`.<br>
Luego imprimimos la variable `$limit`, pero al haber declarado esta instancia de la variable fuera de la función `printSequence`, tiene su propio valor.<br>

O sea, `$limit` está declarada dos veces:
1. Una vez fuera de la función, con un valor de 10.
1. Otra vez dentro de la función, con el valor asignado por parámetro de 5.

Cuando se utiliza la variable fuera de la función, va a tener el valor de su alcance o "scope". Este valor es 10.<br>
Cuando se utiliza la variable dentro de la función, va a tener el valor de su alcance o "scope". Este valor es 5.