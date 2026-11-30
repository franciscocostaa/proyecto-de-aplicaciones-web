---
area: "[[University - ITBA|ITBA]]"
project: "[[72.38 - Proyecto de Aplicaciones Web|PAW]]"
---
Alumnos, les paso mis comentarios de su entrega:

- No hay cache no condicional, por lo que el cache busting no tiene efecto. Esta optimización era requerida por enunciado. Al ser consultados por esto, denotan no saber que es / como funciona cache busting pese a su uso.
- La API tiene errores conceptuales, no siendo REST. Por ejemplo, exponen recursos como `/api/users/top-rated` o `/api/users/most-requested`, que no son otra cosa que filtros sobre users, y no son recursos independientes.
- Las entidades no están hipervinculadas. Un usuario no tiene link a su imágen, el cliente sabe pedir el `/image` de ese usuario y eso trae un json con un link a la imágen encadenada en base64. Las clases sí tienen hipervinculos, pero sólo de algunas propiedades (ie: files), pero otras como student / teacher están embebidas.
- El uso de base64 para encodear imágenes es un error. En primer lugar es ineficiente (50% de overhead) y en segundo lugar dificulta una gestión apropiada del cache.
- Al refrescar el search se pierden todos los filtros seleccionados.
- La aplicación sigue generando cookies `JSESSIONID` pese a que debiera ser stateless.
- Definen un mimetype `application/vnd.getaproff.api.v1+json`, pero lo usan para todo… no tiene nada de tipos, no siendo por tanto superior al uso de `application/json`.
- El módulo webapp no tiene una dependencia explícita sobre el módulo con la SPA, por lo que no está garantizado el obtener un build correcto y completo.
- El repositorio mantiene todos los archivos jsp pese a no usarse más los mismos.
- La API expone un endpoint `/api/user` que retorna el usuario actual logueado. Esto implica que una misma URL retorna entidades distintas a distintos usuarios, lo que implica que no es un URN.
- Configuran mal las reglas de seguridad. Por un lado, abusan de web ignoring para los endpoints públicos (en lugar de usar un `permitAll()`) lo que implica que si bien no se aplican reglas de control de acceso a estos endpoints, tampoco se aplica el filtro de CORS o la posibilidad de renovar tokens sobre los mismos. Por otro lado, algunos endpoints como `/user-files/{fileId}` aparecen simultaneamente como ignorados y con un voter de control de acceso.
- El `BasicAuthenticationProvider` primero valida las credenciales del usuario a mano contra el `UserService` y recién entonces pide al `UserDetailsService` que cargue al usuario. El uso de solamente el `UserDetailsService` debiera bastar.

Su nota de final es un 4.

Saludos