### ¿Qué es un encabezado o header?
Dentro de un request de HTTP existen al menos dos partes relevantes que tenemos que considerar para el funcionamiento de nuestras apliciones:

1. El contenido de nuestro request / response (pedido y respuesta).
1. Los encabezados que se envían con nuestro request / response.

El contenido es la información esencial que estamos pasando entre cliente y servidor. En el caso del request pueden ser variables como un nombre de usuario, una contraseña, etc.<br>
En el caso de un response el contenido suele ser el código HTML que debe ser representado visualmente en el explorador. En ambos casos, el contenido es llamado *"payload"* en inglés.

Entonces los encabezados (o headers) contienen información adicional al request/response. Por ejemplo pueden indicar cuánto tiempo se debe guardar la página localmente hasta pedirla de nuevo, si la página generó un error, si debe redirigirse a otra página en su lugar, qué tipos de archivos podemos aceptar como respuesta; y muchas cosas más.

### Un ejemplo práctico
Si pedimos por ejemplo la página de Digital House y abrimos las Herramientas de Desarrollador de Chrome, podemos ver que existe una información general, y luego un detalle de encabezados de request y otros de response.

![Encabezados en las Herramientas de Desarrollador de Chrome](https://raw.githubusercontent.com/digitalhouse-learninghub/dh-php/master/03-encabezados/headers-dev-tools.png)

Lo que vemos como "Status code" es un indicador de cómo resultó la transferencia. Existen varios códigos para indicar esto, se pueden ver en detalle en <http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html>

### Encabezados de respuesta en PHP
En nuestro código, para devolver un encabezado específico a nuestro cliente tenemos que usar la función `header`.<br>
Los casos más comunes de encabezados, que vamos a detallar aquí, son:
1. Una página no encontrada.
1. Una redirección a otra página: indica al explorador que cargue otra página en lugar de la pedida.

En la documentación de la función `header` podemos encontrar más detalle sobre su funcionamiento: <http://php.net/manual/es/function.header.php>

#### Una página no encontrada
Para indicar al cliente que la página que busca no existe, debemos devolver un encabezado con código 404, de la siguiente forma:
```php
<?php
header("HTTP/1.0 404 Not Found");
echo "No existe lo que estas buscando :(";
?>
```

**Es importante notar que los encabezados deben enviarse antes que cualquier otro contenido de la página, ya sea texto en HTML o cualquier otro dato que pueda ser considerado *payload*.**

En el ejemplo anterior veremos una página con el texto "No existe lo que estas buscando :(", y el browser interpretará un encabezado con código 404 (correspondiente a una página no encontrada).

#### Una redirección a otra página
En este caso queremos que el explorador lleve al usuario a otra página que le indiquemos. Esto es útil en muchos casos, por ejemplo cuando un usuario intenta loguearse y según el resultado lo llevamos a la página principal, o a una pantalla de error donde puede intentarlo nuevamente.

Tomado de la documentación de php:
```php
<?php
header("Location: http://www.example.com/"); /* Redirección del navegador */

/* Asegurándonos de que el código interior no será ejecutado cuando se realiza la redirección. */
exit;
?>
```

En este ejemplo el explorador recibe el encabezado de redirección y nos lleva a la página www.example.com. Con el comando `exit` nos aseguramos de que no se ejecute ningún código debajo de la llamada a `header`.