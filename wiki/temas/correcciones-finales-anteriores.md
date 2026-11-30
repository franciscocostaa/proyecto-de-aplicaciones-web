# Correcciones de finales anteriores

Fuentes: devoluciones de la cátedra a finales de otros cuatrimestres [X01]–[X08] y un checklist que las compila [X09]. Son material **externo**: el texto es de la cátedra, pero de otros ciclos y transcrito por alumnos. Ante un conflicto prevalecen [E03] y las clases de este ciclo.

## Qué muestran

- Son 10 correcciones (X01 agrupa a 3 grupos). De las 8 que muestran nota, 4 terminaron en 2, una en 4, dos en 6 y una en 8 [X01] [X03] [X04] [X05] [X06] [X07] [X08]. Las notas bajas combinan una API no RESTful (siempre marcada como **error conceptual grave**) con cache mal resuelto y tests de frontend faltantes o pobres.
- El error más repetido es el **cache**: aparece en 8 de las 10 correcciones.
- Se arrastran puntos de entregas anteriores ("esto ya había sido marcado"), y cada uno descuenta [E03, p. 3].

## Cache y recursos estáticos

| Error | Lo que espera la cátedra | Fuente |
|---|---|---|
| File revving sin cache incondicional | Servir los assets con hash usando `Cache-Control` de larga duración. Sin eso, el cache busting no sirve. Lo marcaron como **error conceptual grave** | [X01] [X04] [X05] [X06] [X07] [X02] |
| Cache incondicional sin cache busting (imágenes, SVG) | Si el nombre no cambia, nunca se actualizan | [X03] [X06] [X02] |
| Headers `Expires: 0` o `no-store` en estáticos | Lo opuesto a lo pedido | [X05] |
| La SPA manda `Cache-Control: no-cache` / `Pragma` en los requests | El que decide qué se cachea es el servidor. **Error conceptual grave** | [X05] |
| Imágenes editables de la base con cache incondicional | Cambiar la URL cuando cambia el contenido o usar cache condicional. **Error conceptual grave** | [X06] |
| Imágenes de la base sin cache condicional | `ETag`; Jersey lo soporta de forma nativa. **Error grave** | [X02] |
| Imágenes en JSON base64 | Devolver el binario con su `Content-Type`; base64 agrega ~50 % de peso e impide un buen cacheo | [X04] [X05] |
| Tipografías de más (todos los alfabetos y variantes) | Cargar solo lo necesario | [X01] |
| `CORS` a `localhost:3000` en producción | No tiene sentido y agrega overhead | [X01] |

## API REST y HATEOAS

Una API no RESTful es **error conceptual grave** en todas las correcciones que la mencionan, y en la final de este ciclo es causal de reprobación [E03, p. 4].

- **Un recurso, una URN.** Mal ejemplo: el mismo recurso bajo varios paths (`/books` y `/users/77/books`; `/users/{id}` y `/users/email/{email}`; shows bajo `/users/{id}/followed-shows` y `/shows`) [X08] [X07] [X06].
- **No convertir filtros u órdenes en recursos**: `/books/bestRated`, `/users/top-rated`. Van como query params de la colección [X07] [X04].
- **No a las URLs que dependen de quién pregunta**: `/api/user` como "usuario actual" o un `DELETE` sobre `/shows/{id}/follows` sin id [X04] [X06].
- **Un endpoint no puede elegir varias operaciones según el endpoint, un query param o el mime type.** El mime type solo define formato o vista, nunca la operación [X01] [X08].
- **Mime types propios bien usados.** Uno por tipo de recurso, no uno solo para todo, y sin directivas inventadas como `version` en `Content-Type` [X04] [X08] [X07].
- **Hipervínculos reales.** Las entidades enlazan a sus relaciones (`user` → órdenes, imagen), y los links de los DTOs tienen que estar poblados. Un campo de URL que nunca se llena es **error grave** [X01] [X04] [X05] [X02].
- **En los bodies, referenciar otros recursos por URN**, no por ids sueltos [X01].
- **Paginación en headers `Link`**, no en el body [X06].
- **Verbos:**
  - `POST` de creación → `201` + `Location` [X06].
  - Crear o reemplazar en una URN conocida (`/users/{id}/favorites/{rid}`) → `PUT` [X02].
  - `PATCH` recibe el JSON del objeto con solo los campos a cambiar [X02].
  - `PUT` no se usa para actualizaciones parciales [X06].
  - El `PATCH` a una colección para "marcar todo como leído" es incorrecto [X01].
- **Nada de `/login`** ni otros endpoints con verbo [X06].
  - Si el login va a un endpoint dedicado, `HEAD` es más correcto que `OPTIONS` [X02].
  - Recupero de contraseña: no crear entidades ficticias como `/users/password-recovery-token`. Una opción que dio la cátedra es un `PUT`/`PATCH` a `/users/{id}` que blanquea la contraseña [X03].
- **Datos de dominio bien modelados:**
  - fechas en ISO 8601, no como arrays [X01];
  - enums en lugar de magic numbers [X01];
  - ratings agrupados en un objeto [X01];
  - DTOs sin datos agregados de otras entidades que no se pueden editar por esa misma URN (**error conceptual grave**) [X07];
  - colecciones grandes paginadas (mensajes de un chat) [X05].
- **URLs válidas:** nunca generar `/documents/null` [X01].
- **Documentar la API completa.** Un catálogo sin query params o sin las entidades anidadas cuenta como incompleto [X09].

## Autenticación y seguridad

- **Tokens:**
  - Ante un `401`, reintentar el mismo request con el refresh token. Hacer un request dedicado para refrescar suma un roundtrip y lo marcaron en 3 grupos [X01].
  - El refresh token no viaja en cada respuesta, solo al loguearse o al rotarlo; si no, se expone a replay (**error grave**) [X01].
  - No responder el login con el header `Authorization`, que es un header de request [X01] [X08] [X02].
  - Implementar refresh tokens [X06].
- **Basic auth bien implementado:** credenciales en base64 (**error conceptual grave**) [X05].
- **Tokens inválidos:**
  - Devolver `401` y manejarlo en la SPA, sin `200` vacío [X05] [X08] [X02].
  - No dejar que aparezca el popup nativo del browser por `WWW-Authenticate` (**error grave**) [X07] [X08].
- **Stateless de verdad:** no generar `JSESSIONID` [X04].
- **Configuración de Spring Security:**
  - Endpoints públicos con `permitAll()`, no con `web.ignoring()`. Si se ignoran, se saltean CORS y el refresh de tokens [X04].
  - Con `UserDetailsService` alcanza para cargar y validar al usuario [X04].
  - Nada de chequeos de permisos a mano en controllers ni `BadCredentialsException` lanzadas manualmente [X05] [X07].
  - CORS abierto a todos los dominios facilita ataques [X08].
- **Datos personales:** no exponer mails de todos los usuarios ni su rol (**error grave**) [X01] [X07].
- Recupero de contraseña: validar vencimiento del token, no solo si se usó [X03].

## SPA y UX

- **La URL refleja el estado.** Filtros, páginas y tabs en la URL; refrescar, compartir y bookmarkear tienen que funcionar (**error grave**) [X05] [X02] [X04]. Back y forward deben actualizar filtros y resultados [X09].
- **Refrescar en cualquier ruta no da 404**, ni de Tomcat ni de la SPA [X07] [X08]. Ver [build unificado](build-frontend-maven.md).
- **Navegación sin bucles:** no redirigir a un 404 del que no se puede volver [X08].
- **Detalles de navegación:** cambiar el `title` en cada vista [X08], no recargar al perder el foco [X06] y no disparar requests en loop (**error grave**) [X06].
- **Errores visibles:** un `400` sin mensaje deja al usuario sin forma de seguir (**error grave**) [X07].
- **Formularios:** con labels, y textos sin typos [X07] [X06].
- **Separación de concerns en el frontend:** nada de llamadas a la API mezcladas con templates (**error grave de diseño**) [X05]. Centralizar con interceptors (por ejemplo, de Axios) [X06].

## Backend y arquitectura

- **Controllers:**
  - Lógica de negocio fuera de los controllers (**error conceptual grave**) [X01] [X09].
  - No instanciar modelos en el controller (**error conceptual grave**) [X01].
  - Si el modelo ya trae los datos, no volver al servicio a buscarlos [X07].
- **Magic strings con nombres de columnas armados en el controller:** violan las capas (**error conceptual grave**) [X01].
- **Manejo de errores:**
  - Usar `ExceptionMapper` de Jersey en vez de `catch (Exception)` en cada método [X05].
  - Los mappers no van en el package de seguridad [X07].
  - Nada de `IllegalAccessError` en código de aplicación [X05].
  - Nada de `BadRequestException` en services [X07].
- **Transacciones** en services o persistencia, no en la capa web [X05].
- **Sin Spring Web** ni JSPs que queden en el repo después de la migración [X05] [X04].
- **Modelos y DTOs** sin tipos de `java.sql` [X05].
- **JPA:**
  - Relaciones mapeadas como relaciones, no ids sueltos [X01].
  - Colecciones `toMany` no eager si no hacen falta [X09].
  - Contar con `COUNT`, sin traer todo a memoria [X01] [X06].
  - Nada de mezclar `Optional.empty()` con `id = -1` [X09].
- **Effective Java:**
  - Boxed primitives solo donde el `null` tiene sentido [X01].
  - Modificadores de acceso explícitos [X07].
  - Sin clases comentadas [X07].
  - Sin complejidad que Spring o Jersey ya resuelven (parsers JSON propios, `MessageBodyWriter` innecesarios) [X06].
- **Archivos en disco:** una webapp no crea archivos, y `File.deleteOnExit` filtra memoria (**error conceptual grave**) [X07].

## Tests y build

- **Tests de frontend.** Faltaban o eran pobres en 6 correcciones; los pide el enunciado [X01] [X03] [X05] [X06] [X07] [X02].
- **Tests unitarios de verdad:**
  - No usar la class under test para el setup ni para verificar (**error conceptual grave**) [X01] [X06].
  - Cubrir las escrituras de persistencia [X01].
  - No escribir a STDOUT [X03].
  - Asegurarse de que cada test corre contra la clase que dice testear [X07].
- **Build:**
  - `mvn clean package` tiene que funcionar (**error grave**) [X02].
  - La SPA es un módulo Maven y `webapp` depende de él [X04] [X08].
  - Sin scripts ajenos a la SPA dentro del frontend [X06].
- **Entrega:** a horario y con la app deployada funcionando [X02].

## Relacionado

- [TPE Final](tpe-final.md)
- [Errores frecuentes del TP1 y TP2](errores-frecuentes-catedra.md)
- [API REST y HATEOAS](api-rest-hateoas.md)
- [SPA y optimización de carga](spa-y-performance.md)
