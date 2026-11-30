---
area: "[[University - ITBA|ITBA]]"
project: "[[72.38 - Proyecto de Aplicaciones Web|PAW]]"
---
Alumnos, les paso feedback de su entrega:

- Los filtros o páginas no se impactan sobre la url. Es imposible refrescar, guardar en favoritos o compartir una búsqueda. **Esto es un error grave**
- Esto mismo se ve reflejado en toda la aplicación con todos los tabs y filtros existentes. No respetan la best practice de que cada cambio de estado en la aplicación debe impactar en la historia del browser.
- Al no poder adoptar por perfil incompleto, debiera mostrarse un único mensaje de error, no dos. Adicionalmente, ninguno de los dos parece clickeable. Sin haber visto la demo nunca hubiese accedido por ahí al perfil.
- No optimizan correctamente la distribución de recursos estáticos. Si bien usan file-revving, los archivos no se sirven con cache no-condicional, por el contrario, llevan headers como `Expires: 0` o `Cache-Control: no-cache, no-store, max-age=0`. **Esto era requerido por enunciado.**
- La SPA está enviando en los requests headers que no corresponden, como `Pragma: no-cache` (inválido) o `Cache-Control: no-cache`. Esto le indica al browser que ignore el cache, en lugar de honrar lo que indique el server, que es quien mejor conoce que datos mutan o no y cuando. **Esto es un error conceptual grave.**
- La API no es RESTful, **lo que denota un error conceptual grave.** Se denotan los siguientes problemas (lista no exhaustiva):
    - Las entidades no están hipervinculadas. Es conocimiento del cliente el saber que urls existen y como construirlas.
    - Las imágenes retornadas por la API no son retornadas como tales, sino que son un json base64 (50% de overhead) con el content type como parte del body y no via headers. Una vez más, se obliga al cliente a saber interpretar los recursos, cuando el estandard HTTP alcanza y sobra para resolver la necesidad. Adicionalmente, estás imágenes no son cacheadas, por el mal uso del header `Cache-Control` / `Pragma` en estos requests.
    - Entidades como los chats no están bien modelados. Si `/messages` retorna una lista de conversaciones (`ChatsDto`), `/messages/{id}` debiera retornar un chat individual, no una lista de mensajes (`MessageDto`).
- Implementan incorrectamente la `Authentication: Basic`, enviando user y password sin encodear en base64. **Esto es un error conceptual grave.**
- La aplicación no maneja correctamente los tokens. Al enviar un token inválido la app retorna un 200 ok con respuesta vacía.
- El frontend no hace una correcta separación de concerns. Se encuentran mezclados en el mismo archivo templates de UI con API calls, y las mismas se encuentran multiplicadas y repetidas a lo largo de todo el proyecto. **Esto es un error grave de diseño.**
- Los tests de frontend son pobres y poco abarcativos, pese a ser pedidos por enunciado.
- El manejo de errores en la API es pobre. Desde tener un genérico `catch (Exception …)` en todos los métodos (que nunca debiera hacerse, e igual el envío de un 500 en estos casos es el default de Jersey), hasta capturar y manejar excepciones como `IllegalArgumentException` en cada lugar (para lo que en todo caso es más apropiado tener un mapper registrado).
- La aplicación hace múltiples chequeos de permisos a mano lanzando `BadCredentialsException`, cuando todo esto debiera estar delegado en Spring Security.
- Se encuentran `@Transactional` en la capa web, la transaccionalidad debiera estar gestionada desde service o persistencia, y ser consistente a lo largo de toda la aplicación.
- Aún persisten referencias a Spring web, pese a que no debiera estar más en uso.
- El uso de una base de datos SQL en la capa de persistencia es un detalle de implementación. Ni los modelos ni los DTOs debieran referenciar a tipos de datos de `java.sql`.
- Los mensajes de una conversación debieran estar paginados. Lo esperable es que haya muchos más mensajes que conversaciones incluso.
- Lanzan errores como `IllegalAccessError`. Estos están reservados para situaciones irrecuperables (ie: out of memory), no debieran ser usados por código de aplicación.

Por todo esto, se considera que su nota de final es un 2.

Saludos