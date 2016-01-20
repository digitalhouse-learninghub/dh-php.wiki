En PHP existe un modelo para tratar con las excepciones, es decir "partes del código que producen resultados o acciones inesperadas".

Un caso de ejemplo es el de una función que calcula la [inversa de un número](https://es.wikipedia.org/wiki/Inverso_multiplicativo), dividiendo 1 por dicho número. Sabemos que no es posible dividir por cero, así que tenemos que definir un caso en el cual mostremos un error en lugar de hacer que el intérprete de PHP falle al ejecutarlo:
```php
function inverse($x) {
  if (!$x) {
    echo "Division by zero.";
  } else return 1/$x;
}
```

¿Qué ocurre si queremos aislar la funcionalidad de imprimir el error, así cualquier otro código que utilice la función pueda encargarse de eso? De esta forma cada vez que se utilice la función de inversa, podemos decidir si queremos imprimir el error, escribir un archivo, mostrar un código HTML, o cualquier otra opción.<br>
Entonces podemos escribir lo siguiente:
```php
function inverse($x) {
  if (!$x) {
    throw new Exception('Division by zero.');
  }
  return 1/$x;
}

try {
  echo inverse(5) . "\n";
  echo inverse(0) . "\n";
} catch (Exception $e) {
  echo 'Caught exception: ',  $e->getMessage(), "\n";
}
```

Aparecen algunas partes de código nuevas, veámoslas en orden. Primero al definir la función, tenemos `throw new Exception('Division by zero.');`, esto hace que (si recibimos un número 0) lancemos una excepción dentro del interprete de PHP con el mensaje "Division by zero". Esto hace que le digamos al intérprete de PHP que algo salió mal, pero sin interrumpir la ejecución del código. Qué se hace con la excepción no nos importa en este momento.

La siguiente sentencia relevante a las excepciones es `try {`. Esto le indica a PHP que vamos a escribir código que puede fallar, y siempre luego de un bloque de `try` debe haber un bloque de `} catch (Exception $e) {`.<br>
Esta segunda parte indica que, si hay una excepción, debe ser guardada en una variable llamada `$e` y luego podemos definir el código a ejecutar si aparece alguna excepción: `echo 'Caught exception: ',  $e->getMessage(), "\n";`

De esta forma podemos definir excepciones, ejecutar código contemplándolas, y emitir mensajes de error, advertencia o tomar otras acciones correctivas si algo sale mal. Esta metodología se llama "manejo de excepciones".

Para más información: <http://php.net/manual/en/language.exceptions.php>