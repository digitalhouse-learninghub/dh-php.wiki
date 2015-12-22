### Requests de HTTP
Un "request" es la definición en inglés de un "pedido". En este caso el pedido es el que hace la **máquina cliente** a la **máquina servidor**.<br>

> **Máquina cliente**: La utiliza un usuario en su escritorio, casa, trabajo, etc. Está orientada a recibir comandos mediante teclado y mouse, y devolver resultados visuales en el monitor. En el caso de uso de internet, la máquina cliente interactúa con el servidor a través de un browser o explorador.

> **Máquina servidor**: La administra un técnico y contiene los archivos, código y servicios que responden a los pedidos de la máquina cliente. Generalmente se accede de forma remota para administrarla.

En la siguiente imagen se ilustra cómo fluye la comunicación entre cliente y servidor, mediante el protocolo HTTP. El mismo es simplemente un estándar de comunicación que indica cómo se establece el intercambio de datos.<br>
![Request de HTTP básico](https://mdn.mozillademos.org/files/4291/client-server.png)

En nuestro universo de PHP, el servidor puede procesar y devolver dos tipos de archivos:

1. Archivos estáticos: imágenes, video, html. Son archivos que no cambian a menos que se editen, y cada vez que se pidan se verán iguales en el cliente.
1. Archivos dinámicos: son scripts de php que tienen variables y por lo tanto pueden cambiar con cada pedido del cliente.

En ambos casos se devuelve un archivo estático al cliente. Pero en el caso del dinámico, el archivo es pre procesado por PHP y luego devuelto al cliente.

#### Interpretando un pedido de HTTP dentro de PHP
Cuando recibimos un pedido de http a una página nuestra que está escrita en php, tenemos a disposición variables especiales que nos permiten leer la información que el cliente nos mandó.<br>
Estás variables están siempre presentes, se pueden acceder desde cualquier lugar de nuestro código y son ``$_GET`` y ``$_POST``. En ambos casos lo que recibimos es un arreglo con la combinación clave/valor de todos los parámetros que se enviaron a nuestra página.

Por ejemplo, el cliente pide la página ``http://localhost/prueba.php?nombre=Maria&email=maria@gmail.com``<br>
Del lado del servidor nuestro script ``prueba.php`` recibe y puede acceder a las variables de la siguiente forma:
```php
echo $_GET['nombre']; // imprime "Maria"
echo $_GET['email']; // imprime "maria@gmail.com"
```

#### Formularios

Para enviar datos en forma de variables a una página de PHP se puede utilizar el método mencionado arriba: incluir las claves y valores en la URL. Otra forma de enviar datos es mediante un formulario.<br>
Por ejemplo tenemos un documento de HTML que define el siguiente formulario:
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>
  <body>
    <form method="POST" action="getform.php">
      <input type="email" name="email" />
      <input type="submit" value="Enviar" />
    </form>
  </body>
</html>
```

Al hacer click en el botón "Enviar", se hace un request por POST (indicado en el atributo "method" del formulario) a la página `getform.php` (indicado en el atributo "action" del formulario).<br>
A partir de ahí, en nuestro documento `getform.php` tenemos acceso a las variables de la siguiente forma:
```php
// imprime el email que ingreso el usuario
echo $_POST['email'];
```

### Embed de PHP dentro de HTML
La palabra "embed" en castellano no tiene buena traducción, pero podría definirse como "incrustar" o "insertar". A lo que se refiere es cómo convive el código HTML con el código PHP, de forma que se genere un resultado HTML en base a las variables y sentencias dinámicas de PHP.

Para esto utilizamos las sentencias reservadas de PHP que indican donde empieza y termina nuestro código dinámico. Estas son:

1. ``<?=`` para imprimir directamente un valor e insertarlo en el HTML.
1. ``<?php`` y su cierre correspondiente ``?>`` para sentencias más largas de PHP que resulten en HTML.

#### Ejemplos
**Una variable dentro de un párrafo**: en este ejemplo asignamos un valor a una variable y luego lo insertamos dentro de un párrafo de HTML que contiene texto.

```php
<?php
  $email = "info@digitalhouse.com";
?>
<p>
  Para contactarnos podés enviar un mail a <?=$email?>.
</p>
```

**Valores dentro de una tabla**: en el siguiente ejemplo declaramos un arreglo con varios datos, y luego los imprimimos para generar una tabla de HTML.

```php
<?php
  $workingDays = ['Lunes', 'Martes', 'Miercoles', 'Jueves', 'Viernes'];
?>
<table>
  <?php foreach($workingDays as $day) { ?>
  <tr>
    <td><?=$day?></td>
  </tr>
  <?php } ?>
</table>
```