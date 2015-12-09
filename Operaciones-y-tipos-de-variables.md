### Operaciones
**Definición y acceso de dato**<br>
Una variable tiene dos operaciones básicas que podemos utilizar: definir y acceder al dato que contiene.<br>
Para definir el dato que contendrá usamos el `=` de la siguiente forma:
```php
$email = "info@digitalhouse.com";
```
De la misma forma se puede asignar el valor de una variable a otra variable nueva. Aquí estamos accediendo al valor de `$email` y asignándolo a la variable `$emailCopy`:
```php
$emailCopy = $email;
```

Otra forma común de acceder al valor de una variable es imprimirla en pantalla, para esto usamos la función `echo`:
```php
$email = "info@digitalhouse.com";
echo $email;
```
Desde nuestra línea de comando entonces ejecutamos, por ejemplo `php script.php` y deberíamos ver en pantalla el resultado del comando `echo` que nos muestra el contenido de la variable `$email`: info@digitalhouse.com

**Operaciones algebraicas y concatenado**<br>
Con las variables que contienen números podemos realizar cualquier operación que conozcamos: suma, resta, multiplicación, división, etc.
Cada una tiene su operador y funciona como lo esperaríamos:
```php
$aNumber = 10;
$anotherNumber = 5;
echo $aNumber + $anotherNumber;
```
El código de arriba imprime el resultado de la suma entre 10 y 5: 15.

Con las variables numéricas y de texto podemos concatenarlas, esto significa "pegarlas" una atrás de la otra. Esto lo hacemos con el operador `.`.<br>
Por ejemplo:
```php
$firstName = "Daniel";
$lastName = "Lerner";
echo $firstName . " " . $lastName; 
```
Entre medio de las dos variables estamos concatenando una cadena de texto que representa un espacio, así el nombre se imprime separado del apellido.

### Tipos de datos
**Strings: cadenas de texto**<br>
Este tipo corresponde a las variables que guardan texto: un nombre, dirección, dirección de mail, el capítulo de un libro, etc.

**Integer & double: numéricas**<br>
Pueden contener datos de números enteros, reales u otros. Se pueden realizar operaciones algebraicas sobre ellas.

**Boolean: booleanos**<br>
Guardan un valor que solo puede ser verdadero o falso, representado por las palabras en inglés `true` y `false`.

**Array: arreglos**<br>
Es el tipo de dato más complejo que vimos hasta ahora, es más que un tipo de dato: es una estructura.<br>
Un arreglo es una colección de claves y valores de múltiples niveles. Nos sirve para guardar varios items de la misma característica, o items que contengan distintos valores pero que queramos mantener agrupados bajo una variable. Por ejemplo, abajo de se define un arreglo...
```php
$user = [
  'name' => 'Jane',
  'lastName' => 'Doe',
  'email' => 'jane.doe@gmail.com',
];
```
Ahora dentro de la variable `$user` tenemos todos los datos del usuario bajo cada clave correspondiente.
Podemos de la misma forma imprimir alguna clave accediendo a ella:
```php
echo $user['email'];
```

Otro uso común de los arreglos es guardar varios items de las mismas características. Por ejemplo:
```php
$emails = [
  'juan@mail.com',
  'rafaela@hotmail.com',  
  'maria@mail.com',
];
```
Si imprimimos el valor de `$emails[1]` por ejemplo, vemos el dato de rafaela@hotmail.com. Esto es porque PHP asigna automáticamente una clave numérica a cada item, y empieza a contarlas desde el número cero.

----
###### Referencia
Para más información y detalle podés referirte a la documentación oficial de PHP sobre este tema: <http://php.net/manual/es/language.operators.php><br>
<http://php.net/manual/es/language.types.php>