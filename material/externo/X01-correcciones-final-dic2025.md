
# Grupo 1:

Aunque implementan cache busting para recursos estáticos, no configuran el cache no condicional. Esto era pedido por enunciado
Incluyen headers de CORS autorizando a localhost:3000 en producción. Esto no tiene sentido y suma overhead.

Las imágenes de base de datos tienen ids únicos, pero no usan cache no condicional.

Al loguearse la respuesta tiene un header Authorization: Bearer. Esto es inconsistente, este es un header de request, y el access token ya se envía en un header Access-Token.

La API no es RESTful. Esto es un error conceptual grave. La siguiente es una lista no exhaustiva de errores encontrados:
Los recursos no son URNs. El mismo recurso /api/orders/{id} puede traer una orden particular por id o todas las ordenes de un userid dado. Aún más, el mismo endpoint también retorna ordenes vendidas por un chef si se provee un chefid.

Las entidades no están hipervinculadas, por ejemplo, user no tiene referencia a donde obtener sus ordenes.

La API no es semántica. El mismo endpoint, como POST /api/orders/{id} hace cosas distintas según el mime type enviado, siendo completamente responsabilidad del cliente conocer estos mime types, que son de sólo escritura. En REST la urn define al recurso y el verbo la operación, el mime type sólo define el formato de la data. En su caso, el mime type define también la operación a realizar.

El recurso chef incluye un link a sales que coincide con el de self.
Cambiar la cantidad de platos recarga la imágen del mismo.

La API retorna fechas como arrays de componentes, en lugar de usar el formato standard ISO 8601.

La API hace uso de magic numbers hardcodeados, por ejemplo para mapear estados, existiendo enums apropiados para los mismos.

Los controllers tienen lógica de negocio que debiera estar en la capa de servicios. Esto es un error conceptual grave

El controller inicializa instancias de modelos, que debieran venir desde la capa de persistencia. Esto es un error conceptual grave

No hay un sólo test de frontend. Esto era pedido por enunciado

El refresh del token se hace en un request independiente y no directamente en el retry. Esto genera un roundtrip adicional innecesario y mayor latencia.

Los tests de persistencia sólo validan los escenarios de lectura, no los escritura. Esto ya había sido indicado en la última entrega

# Grupo 2:

Alumnos, hago devolución de su trabajo:

Al refrescar la sesión hacen un request dedicado para esto en lugar de simplemente hacerlo sobre el mismo request que falló. Esto genera un roundtrip adicional con la latencia que esto implica.

Toda la gestión de reseteo de contraseñas con magic strings en la password + headers ad-hoc no es correcta. Si esto no viola abiertamente los principios de REST, esta implementación es compleja y requiere que el cliente sepa demasiadas cosas para poder consumir la API.

Hacen cosas raras en el controller, como recibir en un objeto un productId, con el mismo construir el path (no la URN) del recurso, y luego ir al servicio para recuperar el id de nuevo… Lo correcto sería que la API hable siempre en términos de URNs de recursos en los bodies de requests.

El PATCH a /notifications para marcar todas las notficiaciones como leidas es semanticamente incorrecto, ya que los tipos de los recursos no matchean.

Siguen usando boxed primitives en casos donde el valor nulo no tiene sentido ni es manejado. Esto ya había sido marcado en la entrega anterior

Su nota de final es un 8

# Grupo 3:

Alumnos, hago devolución de la corrección de su trabajo:

Cargan muchísimas tipografías que no necesitan, por ejemplo, Roboto para cirícilo, vietnamita, griego entre otros, en todas sus variantes.

Aunque hacen uso de cache busting, los recursos estáticos no usan cache no condicional.
Los productos tienen propiedades sueltas oneStar, twoStar, etc. todo esto debiera estar mejor modelado en un objeto embebido ratings o similar.

Todo request trae en el response un header x-grupi-refresh-token, esta es información sensible, no debiera viajar en cada request, ya que permite ataques de tipo replay. El refresh token debe regenerarse al usarse el anterior / loguearse, no en cada request. Esto es un error grave

Al querer refrescar el token se hace un request adicional dedicado, en vez de simplemente reintentar el request fallido con el refresh token. Esto agrega un roundtrip innecesario y latencia.

Hacen uso y abuso de magic strings. El controller setea con magic strings claves en objetos QueryArguments, para peor, estos magic strings se concatenan en forma directa para construir una native query; por lo que el controller termina teniendo que conocer los nombres de las columnas de la tabla sobre la que se va a terminar ejecutando la query 2 capas más abajo. Esto es una violación absoluta al modelo de capas jerárquicas, y la encapsulación y abstracción propuesta por el paradigma de Programación Orientada a Objetos. Esto es un error conceptual grave.

El código es tan malo que hasta se encuentran casos donde estos magic strings contienen el nombre del alias que tendrá una tabla en un join.

La lógica que convierte nombre de condiciones a nombres de parámetros está duplicada en 2 lugares distintas, y necesita ser idéntica o el sistema no funciona.

Calculan la cantidad de páginas haciendo un SELECT de todos los elementos de la tabla en lugar de usar una proyección COUNT. Esto es un error grave que ya se había marcado en entregas anteriores

La API no es RESTful. Esto es un error conceptual grave. La siguiente es una lista no exhaustiva de violaciones encontradas:

Existen múltiples operaciones distintas que surgen de hacer un PATCH /users/{userId}. En REST, la URN define al recurso (el usuario) y el verbo la operación (actualizar parcial). Pero su implementación requiere además un mime type para decidir “que parte” del usuario se actualiza. Esto requiere que un cliente conozca a priori todos estos mime types, que no son expuestos por la API en ningún lugar. Este uso de mime types es incorrecto. Un mime type sólo define el como se codifica un modelo (ie: que “vista” del usuario quiero recuperar, o en qué formato), no deja nunca de ser un usuario.

Esta misma práctica se observa en otras entidades, y en general siempre en torno del verbo PATCH.

El subir un comprobante de pago termina haciendo un PATCH al request con documentId: xxx, pero este atributo no existe en el objeto request. El mismo ni siquiera referencia al documento por URN (que sería lo correcto y no usar ids sueltos). La API sólo es usable si el cliente conoce en detalle como funciona.

La API genera urls inválidas como http://pawserver.it.itba.edu.ar/paw-2024a-07/api/documents/null cuando un campo es nulo.

La API hace público el mail de todos los usuarios y si es o no admin, facilitando enormemente cualquier ataque de ingeniería social y vulnerando la seguridad de datos personales. Esto es un error grave

Los tests no son unitarios. Se usa la misma class under test para validar el estado luego de ejercitarla. Esto es un error conceptual grave

Hay relaciones entre entidades que no están correctamente mapeadas. Se mantienen referencias por id. Esto es un error conceptual que ya ha sido marcado en entregas anteriores

Su nota es un 2