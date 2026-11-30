---
area: "[[University - ITBA|ITBA]]"
project: "[[72.38 - Proyecto de Aplicaciones Web|PAW]]"
---
> Alumnos, les paso mi feedback de su entrega:
> 
> - Si bien hacen uso de file-revving en el nombrado de los archivos estáticos, los mismos se sirven sin cache no-condicional, por lo que la técnica de cache busting no tiene sentido y las optimizaciones pretendidas no son logradas. **Esto es un error conceptual grave.**
>     - Las imágenes estáticas ni siquiera llevan el hash del contenido como parte del nombre.
> - El uso del texto “LOADIIIIING” para la carga de contenido no es apropiado.
> - La API no es RESTFul, a continuación se citan algunos ejemplos (lista no exhaustiva):
>     - Endpoints como `/books/bestRated` o `/books/recentlyCreated` no debieran existir. Lo que definen no son nuevas entidades, sino ordenes y/o filtros sobre la lista de libros. El que existan como recursos independientes signifcaría que, debiera ser posible crear un nuevo libro como “best rated” con un `POST /books/bestRated` por ejemplo. Existen múltiples ejemplo más de este estilo de “recursos” mal definidos. **Esto es un error conceptual grave.**
>     - Se exponen endpoints como `/books/recommendedBooks`, que más allá de repetir el error anterior, devuelve un 400 si no recibe query params, lo que denota que el schema de paths usado para la url no es apropiado.
>     - Los usuarios no tienen una URN, la misma entidad vive tanto bajo `/users/{id}` como bajo `/users/email/{email}`. **Esto es un error conceptual grave**
>     - Los DTOs retornan entidades agregadas. Un book por ejemplo incluye data de una review, pero no es posible incluirla al crear un book o editarla con un PUT. Por otro lado, esta data varía incluso cuando el libro en sí mismo no ha variado en absoluto. **Esto es un error conceptual grave**
> - La aplicación hace un request a un recurso `/paw-2022a-08/user-img.png` inexistente.
> - El header `Content-Type` del endpoint `/images/{id}` incluye una directiva `version` que no es standard y está fuera del protocolo HTTP. **Esto es un error conceptual grave**.
> - La API expone los correos electrónicos de todos los usuarios, esto es un problema de seguridad.
> - La SPA no funciona como tal. Intentar refrescar la página en una url distinta al índice como `/paw-2022a-08/book/7233890700` produce un 404 y una pantalla de error de Tomcat. Esto es autoinducido hasta por la propia aplicación, ya que leer un libro lo abre en el mismo tab y querer volver atrás resulta imposible.
> - Navegar a `/search` sin estar logueado presenta un login form nativo del browser, producto de un 401 mal manejado. **Esto es un error grave**
>     - Al margen de esto, no parece tener sentido que el search requiera una sesión activa.
>     - Haciendo una búsqueda con un usuario logueado con un perfil READER se obtiene un 403.
> - El formulario de login muestra dos inputs sin labels o placeholders. El usuario debe adivinar que colocar en cada uno.
> - El default del registro es para autores… es este el tipo de datos que esperamos que sean la mayoría?
> - El formulario de registro muestra el label de Nombre fuera de pantalla, y el ojo para mostrar la contraseña fuera de lugar.
> - Intentar registrarme como lector devuelve un 400 bad request sin contenido, el frontend no muestra errores. Es imposible proceder. **Esto es un error grave**
> - Un perfil de usuario reader no debiera tener una sección para “libros publicados” o donaciones.
> - No hay ni un sólo tests de frontend pese a tener mucha lógica allí y estar pedido por enunciado. **Esto es un error grave**
> - No se entiende por qué los exception mappers de Jersey están dentro del package de security.
> - Omiten modificadores de acceso y no parece ser por diseño.
> - Hacen uso de `File.deleteOnExit`. Esto hookea contra el shutdown de la JVM. Un application container por defecto no se reinicia nunca. Están lekeando memoria directo en la JVM y llenando el disco de archivos temporales. Una aplicación web nunca debiera crear archivos en disco. **Esto es un error conceptual grave.**
> - El código incluye clases enteras comentadas.
> - Si bien el modelo de `Author` contiene como atributo los donation methods, los controllers elijen ir nuevamente a la capa de servicios para recuperar esta data. Lo mismo aplica a pending donations.
> - Los controllers hacen chequeos de permisos en lugar de delegar a Spring Security.
> - Mantienen un `ReviewJdbcDaoTest`, pero dada la inyección de dependencias (y que no referencia explícitamente a la class under test) este test parece estar corriendo contra `ReviewDaoJpa`. **Esto ya había sido indicado en la entrega anterior**
> - El módulo de interfaces declara una `BadRequestException`, pero en un contexto no web (capas de servicios y persistencias), no queda claro que sería un “bad request” y parece indicar un problema de separación de capas. **Esto ya había sido indicado en la entrega anterior**
> 
> Por todo esto, se considera que su nota de final es un 2.