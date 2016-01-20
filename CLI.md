CLI significa "Command Line Interface" o "interfaz de línea de comandos". Es lo que se conoce como un medio para enviar comandos a la computadora; generalmente utilizamos un medio visual (ventanas, botones, puntero del mouse), pero el CLI es un medio textual (escribimos comandos y recibimos texto como resultado).

Para ejecutar código PHP desde la línea de comandos tenemos un ejecutable que se llama `php` y lo utilizamos de la siguiente forma indicándole qué script debe interpretar:
```bash
php runtasks.php
```

Así podemos ejecutar tareas del lado del servidor sin tener en cuenta un browser consumiendo el resultado, ni nun servidor web generando páginas HTML. Estos scripts "server-side" suelen utilizarse para tareas de mantenimiento, inicialización o testeo.

Cuando ejecutamos PHP desde el CLI podemos indicar parámetros para nuestro script en el momento de la llamada. Por ejemplo, teniendo el siguiente script de PHP:
```php
<?php
echo $argv[1]
```

Lo podemos ejecutar desde la consola llamando por ejemplo a `php script.php hola`, y deberíamos ver un mensaje de salida que dice "hola". Lo que hicimos fue enviar un parámetro en la llamada (el texto "hola") y dentro del script lo accedimos con la variable reservada `$argv`.
