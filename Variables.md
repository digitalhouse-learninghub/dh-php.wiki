##### ¿Qué es una variable y cómo se usan en PHP?
Es un "espacio" o "lugar" al que le damos un nombre específico, que sirve para guardar un dato.<br>
En PHP las variables se anteponen con el símbolo `$`. O sea que siempre que queramos declarar una variable debemos elegir un nombre para darle y escribir un `$` delante de ese nombre.<br>
Luego escribimos un `=` lo que indica que vamos a darle un valor a esa a variable. Y luego del símbolo `=` escribimos el valor que le queremos dar.<br>
Por ejemplo:
```php
$nombre = "Maria Esquivel Fernandez";
```

##### Conceptos de variables y estructuras
Los booleanos guardan valores verdadero y falso.
Los enteros números enteros. Los de punto flotante, números reales. A estos dos últimos se los llama numéricos.<br>
Las cadenas de caracteres guardan texto.
Los arreglos guardan claves y valores de cualquiera de los tipos disponibles.

En PHP los tipos de variables se definen por su contenido.<br>
Entonces si yo ejecuto: `$a = ‘hola’;`<br>
`$a` resulta en una variable de tipo string.<br>
Si yo ejecuto: `$a = 3;`<br>
`$a` resulta en una variable de tipo integer.<br>
Según el nivel de errores con el que se ejecute PHP una variable indefinida tira una advertencia o pasa desapercibida. Siempre es mejor declarar las variables.
[Para ver si una variable está definida se puede usar isset](#existencia-variables).
