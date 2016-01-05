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