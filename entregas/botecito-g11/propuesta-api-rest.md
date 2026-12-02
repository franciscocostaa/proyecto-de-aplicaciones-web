# Botecito — Propuesta de migración a API REST (HATEOAS)

> Basada en `development` (`03675c4`), en las notas de la clase de REST, en el flujo de auth validado por la cátedra
> y en una revisión de lo que ya hay: `docs/API.md` (branch `api-rest-md`), `docs/openapi.yaml`
> (branch `api-rest-yaml`, ya mergeada en `development`) y las notas del equipo con preguntas abiertas.
> También sigue el **material de la cátedra**: el enunciado del TPE final, las slides "REST & HATEOAS" (Pet Store),
> las slides "Frontend + Spring", la clase 8 (SPA) y las clases 9 y 10 (Jersey).
>
> También se revisó contra la wiki del curso (`wiki/temas/*` y las correcciones de finales anteriores `material/externo/X01–X09`),
> para no repetir errores que ya se les marcaron a otros grupos. Las citas `[X0n]` remiten a esas correcciones y `[P02]` a las slides de REST.
>
> ⚠️ **Por qué importa tanto:** según el enunciado, una API que **no siga los lineamientos de REST / HATEOAS vistos en
> clase** es un **error no recuperable** (se reprueba el TP). También se penalizan las pérdidas de información (la
> migración no puede perder datos desde la segunda entrega) y la falta de tests de la lógica del cliente.

---

## Índice

1. [Reglas que guían el diseño](#1-reglas-que-guían-el-diseño)
2. [Revisión de las propuestas existentes](#2-revisión-de-las-propuestas-existentes)
3. [Convenciones globales](#3-convenciones-globales)
4. [Autenticación](#4-autenticación)
5. [Recursos y endpoints](#5-recursos-y-endpoints)
6. [Navegación HATEOAS: descubrir la API desde `/`](#6-navegación-hateoas-descubrir-la-api-desde-)
7. [Ejemplos de representaciones](#7-ejemplos-de-representaciones)
8. [Mapeo de endpoints actuales → nuevos](#8-mapeo-de-endpoints-actuales--nuevos)
9. [Plan de implementación (Jersey)](#9-plan-de-implementación-jersey)
10. [Decisiones abiertas](#10-decisiones-abiertas)

---

## 1. Reglas que guían el diseño

Cada endpoint de esta propuesta se chequeó contra estas reglas. Están sacadas de la clase:

| # | Regla | Chequeo rápido |
|---|---|---|
| R1 | **Sustantivos en la URL, verbos en el método.** | El path no tiene verbos ni adjetivos (`/dismiss`, `/create`, `/my-…`). |
| R2 | **Toda URL es una URN**: 1 URL ↔ 1 entidad. | No hay `/me`, `/my-boats`, `?owned=true` ni `?incoming`, que cambian según quién pregunta. Ninguna entidad vive en dos URLs. |
| R3 | **Las relaciones no duplican entidades.** | `/users/{id}/favourites` no devuelve items. Las colecciones canónicas se filtran con query params. |
| R4 | **El body trae solo lo que se pidió.** | Nada de `{data, page, total}`: la metadata va en headers. |
| R5 | **Paginación** con `?page=&pageSize=` de entrada y `Link` (`first`/`prev`/`next`/`last`) de salida. | Body = lista pelada. |
| R6 | **Hipervínculos obligatorios**, siempre con `self`, **absolutos**. En la API no se exponen IDs. | Las referencias entre entidades son URNs. |
| R7 | **Content types propios por entidad**: `application/vnd.botecito.<entidad>.v1+json`. | Nada de `application/json` pelado ni de un `vnd.botecito.v1+json` genérico. |
| R8 | **Versionado en el content type**, nunca en la URL. | No hay `/v1/`. |
| R9 | **Stateless**: no hay `/login` ni sesión. Se autentica con `Authorization` en cualquier request. | Tokens en headers. |
| R10 | **Endpoints triviales**: un verbo sobre una entidad = una operación de service. | Si un endpoint necesita lógica, el diseño está mal. |
| R11 | **Descubrible**: con conocer `/` alcanza para llegar a todo. | El cliente sigue links y nunca concatena URLs (§6). |

---

## 2. Revisión de las propuestas existentes

### 2.1 `docs/openapi.yaml` (api-rest-yaml, mergeado en development)

Es básicamente **la app actual de JSPs pasada a JSON**: cada pantalla se volvió un "recurso" y cada form, un DTO.
Por eso choca con casi todas las reglas.

| Problema | Ejemplos en el spec | Regla | Corrección |
|---|---|---|---|
| Verbos en el path | `POST /admin/reports/{id}/dismiss`, `POST /admin/reports/{id}/delete-publication`, `POST /items/{id}/report`, `POST /settings/password-recovery`, `GET /verify-email/{token}` | R1 | `DELETE /items/{id}/reports/{reportId}`, `DELETE /items/{id}`, `POST /items/{id}/reports`, `POST /users` (forgot), flujo de auth de la cátedra |
| URLs que dependen de quién pregunta | `/my-boats`, `/favourites`, `/settings`, `/bookings/outgoing`, `/bookings/incoming` | R2 | Filtros sobre colecciones canónicas: `/items?host=7`, `/items?favouritedBy=7`, `/users/7`, `/bookings?guest=7`, `/bookings?host=7` |
| La misma entidad en varias URLs | `/my-boats/{id}` ≡ `/items/{id}`; `/profiles/{id}` ≡ `/users/{id}`; `POST /bookings/{id}/payment` + `GET /bookings/{id}/payment-proof` | R2 | Una sola URN por entidad |
| Un ID que significa otra cosa | `/blocks/{id}` recibe el **id del item**, no el del bloqueo | R2 | `/items/{itemId}/blocks/{date}` (los bloqueos de un día) |
| Rol en la URL | `/admin/reports` | R2 | `/items?reported=true` y `/items/{id}/reports`, con autorización por rol |
| Paginación en el body | `ItemsPageDTO { items, pagination, links }`, `BookingsPageDTO`, `ReportsPageDTO`… | R4, R5 | Body = `[ … ]`, header `Link` y `X-Total-Count` |
| Links relativos | `href: /api/items/42` | R6 | `https://…/paw-2026a-11/api/items/42` (`uriInfo.getBaseUriBuilder()`) |
| IDs como referencia | `itemId`, `locationOptionId`, `itemTypeId`, `bookingId` en los bodies | R6 | `"item": "https://…/api/items/42"` |
| Content type genérico | casi todo usa `application/vnd.botecito.v1+json` | R7 | Un tipo por entidad |
| Representaciones que son *view models* | `ManageAvailabilityDTO` (`todayIso`, `maxDateIso`, `timeline…`), `ProfileListingsPageDTO` (`isSelf`, `isSubscribed`), `SettingsDTO` (`subscriptionsPage`), `EditItemFormDTO`, `ItemEditResultDTO { updated, item }` | R2, R10 | Cada entidad tiene **una** representación. La SPA compone la pantalla con varios GETs |
| Mini-lenguaje propio | `galleryOrder: "e:15,n:0,e:16"` | R6 | Las imágenes son un sub-recurso del item (`/items/{id}/images`), con su orden como atributo |
| `self` que no es la entidad | en `ReviewDTO`, `self` = `/api/profiles/7/reviews?page=1` | R6 | `self` = `/api/reviews/31` |
| Rels que son acciones | `rel: delete`, `rel: update`, `rel: dismiss`, que encima apuntan a `/my-boats/42` | R1 | La acción la da el método. Se linkea la entidad (`self`) |
| Login contra `GET /users` (devuelve `[]`) | descripción global | R9 + cátedra | No hay endpoint de login: cualquier request con Basic autentica |
| Recovery con Basic en `POST /users` | `BasicAuth` | cátedra | `GET /` con Basic `email:token`, después `PATCH /users/{id}` |

**Qué se puede rescatar:** la mayoría de las validaciones (`maxLength`, `minimum`, enums como `ReportEnum` y `BookingStatusEnum`), la tabla de transiciones de booking y la idea de que Basic funciona en cualquier endpoint.

### 2.2 `docs/API.md` (api-rest-md, no mergeado)

Es posterior al yaml, incorpora feedback de la clase y **está más cerca**: usa `/items`, `/bookings/{id}`,
`PUT/DELETE /users/{id}/favourites/{itemId}`, `PATCH` para estados y `Link` para paginar. Aun así tiene problemas:

- `POST /users` con `{email, password}` **es un login disfrazado** (R9). Además se pisa con el `POST /users` del registro.
- `GET /users/{id}/favourites` **devuelve items**. Es justo el contraejemplo de la clase (R3). Pasa lo mismo con `GET /users/{id}/items`, `GET /users/{id}/bookings` e `/items/{id}/reviews` + `/users/{id}/reviews`.
- `POST /items/{id}/bookings` crea algo que vive en `/bookings/{id}`: dos lugares para crear la misma entidad (R2).
- Body envuelto (`{ items: [...] }`, `{ reviews: [...], averageRating }`) e IDs expuestos (`id`, `typeId`, `locationOptionId`).
- `PATCH /reports/{id} { status }`: `Report` **no tiene estado** en el modelo. Hoy `dismissReport` borra el report y `deletePublicationForReport` borra el item.
- `GET /items/{id}/self-blocks` devuelve un view model (`dayTimeline`, `selectedDate`…).
- `/difficulty-options` y `/booking-statuses` exponen enums como si fueran entidades.

### 2.3 Notas del equipo: respuestas a las preguntas

| Nota / pregunta | Respuesta | Qué queda en esta propuesta |
|---|---|---|
| **¿`GET /items?owned=true` en vez de `?ownedByUser={id}`, sacando el user del JWT?** | **No.** `/items?owned=true` devolvería cosas distintas según quién pregunta. Es el mismo problema que `/me` (R2): la URL deja de identificar una entidad. Esto incluye caches y links compartidos. El JWT sirve para **autorizar** (¿podés ver esto?), no para **definir qué recurso es**. Y el cliente no necesita saber su id: el link ya viene armado en su usuario (`_links.items` = `…/items?host=7`, §6). | `GET /items?host={id}` |
| `GET /bookings` con `?incoming` / `?outgoing` | Mismo caso: dependen del caller. | `GET /bookings?host={id}` / `?guest={id}`, ambos linkeados desde el usuario |
| Edit y (en\|dis)able con `PATCH /items/{id}` y 2 mimetypes | No hacen falta 2 mimetypes. Las dos cosas son cambios parciales del item: un solo `PATCH` con `item.v1`, donde se manda solo lo que cambia (los datos editados o `{status}`). | `PATCH /items/{id}` (un solo media type) |
| `GET /images` → `[{self, imageLink}]` | Una colección global de imágenes no tiene sentido: cada imagen pertenece a un item. Las slides de la clase lo modelan como **sub-recurso** (`/pets/{id}/images`). | `GET/POST /items/{id}/images` · `GET/DELETE /items/{id}/images/{imageId}` |
| **¿Cómo obtengo todos los reports, independientemente de los items?** | Con las denuncias anidadas en el item (la opción que eligió el grupo, a confirmar con la cátedra), el panel de moderación no lista denuncias sueltas: lista los **items con denuncias pendientes** (`GET /items?reported=true`) y, de cada uno, sigue su link `reports`. | `GET /items?reported=true` · `GET /items/{id}/reports` |
| `POST /items/{id}/reports/{id}` con 2 mimetypes (dismiss / delete-publication) | Un POST sobre una entidad que ya existe, con el content type eligiendo la acción, es un verbo encubierto (R1). Hoy desestimar **borra** el report, y "eliminar la publicación" **borra el item**. | `DELETE /items/{id}/reports/{reportId}` · `DELETE /items/{id}` (admin) |
| `POST /bookings` con `boatLink` en el body | ✅ Correcto: la referencia es una URN. | `{ "item": "{api}/items/42", … }` |
| **¿Puedo meter el comprobante de pago en la respuesta del booking?** | **Los mensajes y la fecha sí, como datos de la reserva** (campos propios, no un objeto embebido: las entidades no se embeben). **El archivo no**: es binario y tiene su propio content type, así que se linkea. | Booking con `guestPaymentMessage`, `hostPaymentMessage`, `paymentProofUploadedAt` + `_links.paymentProof` → archivo |
| `PATCH /bookings/{id}` con `{status, msg, file}` | Mandar un archivo por PATCH obliga a usar multipart en un PATCH, y mezcla dos recursos. Subir el archivo es crear o reemplazar el comprobante. | `PATCH /bookings/{id} {status, hostMessage}` · `PUT /bookings/{id}/payment-proof` |
| **Self-blocks: ¿cuentan como `/bookings`?** | En la base sí (bookings con `guest == host`), pero en la API conviene separarlos. Un bloqueo no tiene guest, pago, reseña ni transiciones, y no debería aparecer en `GET /bookings?host=7`. Si fueran bookings, `POST /bookings` tendría dos comportamientos según quién llama. Internamente siguen siendo bookings. | `/items/{id}/blocks/{date}` (los bloqueos de un día, §5.3) |
| Reviews con `?target_type=&target_id=` | Funciona, pero expone ids "sueltos" y no se lee bien. Con un filtro por relación alcanza. | `GET /reviews?item=42` · `?host=7` · `?booking=99` |
| `GET /reviews/{id}` → `{self, revLink, user, booking}` | `self` **es** el link de la review: no hace falta un `revLink` aparte. Pasa lo mismo con `boatLink`, `fwLink` y `repLink` en las otras relaciones. | `_links: { self, author, booking, item }` |
| Favoritos: lista de relaciones `[{self, boatLink, user}]` + `POST` con `boatLink` | ✅ Correcto: es la opción "la relación es una entidad propia" de la clase. | Adoptado tal cual (§5.2) |
| Followers: `POST /users/{id}/followers` con `userLink` | La relación es correcta, pero conviene que viva **del lado del que se suscribe**: es quien la crea, la borra y la lista en settings. Si estuviera en los dos lados (`followers` y `subscriptions`), la misma relación tendría dos URNs. | `/users/{yo}/subscriptions` (POST con `user: URN`). Los seguidores son `GET /users?subscribedTo={id}` |
| Profiles: `GET /users/{id}` → `{self, userLink}` | `self` ya es el link del usuario. | `GET /users/{id}` devuelve el usuario |
| Selectors `/options/location`, `/options/item-type`, `/options/booking-status` | "options" es un concepto de la UI, no del dominio. Ubicación y tipo son entidades. El estado de booking es un enum. | `/locations`, `/item-types`. Sin booking-status |

### 2.4 Lo que ya hay implementado en `development`

- `web.xml` ya tiene el filtro de Jersey en `/*` con `forwardOn404`, conviviendo con el `DispatcherServlet`. Es la configuración del tutorial de las clases 9 y 10, y sirve mientras convivan las JSPs.
  Para la entrega final hay que pasar al ruteo de las slides "Frontend + Spring" (ver §3.1): con el SPA en `/*`, un `404` real de la API no puede terminar devolviendo el `index.html`.
- Hay un solo endpoint REST, `MarketplaceRestController` en `@Path("/api/marketplace")`, que produce `application/vnd.paw.marketplace.v1+json`.
  Habría que corregir:
  - `marketplace` no es una entidad → `@Path("items")` + `application/vnd.botecito.item.v1+json`.
  - Le falta `@Component`.
  - El DTO expone `id` y no tiene `self`; `hostName` debería ser un link `host`.
  - Usa `X-Total-Count` (bien), pero le faltan los `Link` de paginación.
  - Ignora todos los filtros salvo `searchQuery`.

---

## 3. Convenciones globales

### 3.1 Base URI

```
https://pawserver.it.itba.edu.ar/paw-2026a-11/api/
```

Las URNs se arman **siempre** con `uriInfo.getBaseUriBuilder()`, nunca concatenando strings ni con
`getAbsolutePathBuilder()`. En el resto del documento, `{api}` representa esta base.

Ruteo en `web.xml` para la entrega (slides "Frontend + Spring", adaptado a Jersey):

| URL | La atiende |
|---|---|
| `/api/*` | Jersey (solo la API). Va **después** de `OpenEntityManagerInViewFilter` y de Spring Security (clases 9 y 10) |
| `/assets/*`, `/static/*` | Servlet `default` (archivos estáticos del build del SPA) |
| `/*` | Servlet `index` con `<jsp-file>/index.html</jsp-file>` (rutas del SPA) |

Configuración de Jersey para ese ruteo:

```xml
<filter>
  <filter-name>jersey</filter-name>
  <filter-class>org.glassfish.jersey.servlet.ServletContainer</filter-class>
  <init-param>
    <param-name>jersey.config.server.provider.packages</param-name>
    <param-value>ar.edu.itba.paw.webapp.rest</param-value>
  </init-param>
  <!-- Los @Path se resuelven relativos a /api -->
  <init-param>
    <param-name>jersey.config.servlet.filter.contextPath</param-name>
    <param-value>/api</param-value>
  </init-param>
  <!-- Sin forwardOn404: un 404 de la API tiene que ser un 404 JSON, no el index.html del SPA -->
</filter>
<filter-mapping>
  <filter-name>jersey</filter-name>
  <url-pattern>/api/*</url-pattern>
</filter-mapping>
```

- **`contextPath=/api`** hace falta al mapear el filtro a `/api/*`; si no, los `@Path` no resuelven bien (wiki: build unificado). La alternativa equivalente es montar `ServletContainer` como **servlet** en `/api/*`.
- **Sin `forwardOn404`** en `/api/*`: si estuviera, un `GET /api/items/999` inexistente seguiría la cadena y terminaría en el servlet `index`, devolviendo HTML donde el cliente espera un `404` JSON. Las slides "Frontend + Spring" marcan exactamente ese problema.

El `base` de Vite tiene que coincidir con el context path (`/paw-2026a-11/`).

⚠️ **Sin `JSESSIONID` (indicado en clase):** el servlet `index` sirve `index.html` como si fuera una **JSP**
(`<jsp-file>`), y por defecto Tomcat crea una sesión para cada JSP y manda la cookie `JSESSIONID`. Eso rompe el
"stateless" aunque Spring Security esté en `STATELESS`. La solución es que la **primera línea** del `index.html`
empaquetado sea la directiva JSP que Tomcat lee para no crear la sesión:

```jsp
<%@ page session="false" %>
```

Como el `index.html` lo genera Vite, la directiva se agrega en el build. Por ejemplo, con un plugin en `vite.config.js` que solo corre en `build`:

```js
const jspNoSession = {
  name: "jsp-no-session",
  apply: "build",
  transformIndexHtml: {
    order: "post",
    handler: (html) => `<%@ page session="false" %>\n${html}`,
  },
};
// plugins: [react(), jspNoSession]
```

La alternativa es un script post-build que la anteponga a `dist/index.html`. Es lo que hace menumate:
`vite build && echo '<%@ page session="false" %>' | cat - ./dist/index.html > temp && mv temp ./dist/index.html`.
Para verificarlo, cargar la app deployada y confirmar que la respuesta **no** trae `Set-Cookie: JSESSIONID`.

### 3.2 Content types

| Media type | Entidad |
|---|---|
| `application/vnd.botecito.root.v1+json` | Raíz de la API (punto de entrada) |
| `application/vnd.botecito.user.v1+json` | Usuario (perfil público) |
| `application/vnd.botecito.user-private.v1+json` | Usuario pidiéndose a sí mismo (con datos privados) |
| `application/vnd.botecito.password-recovery.v1+json` | Pedido de recuperación de contraseña (solo request) |
| `application/vnd.botecito.item.v1+json` | Publicación (bote) |
| `application/vnd.botecito.item-version.v1+json` | Versión de una publicación (inmutable) |
| `application/vnd.botecito.availability.v1+json` | Disponibilidad calculada de un item |
| `application/vnd.botecito.blocked-day.v1+json` | Bloqueos del dueño en un día (sub-recurso del item) |
| `application/vnd.botecito.booking.v1+json` | Reserva (incluye la metadata del comprobante) |
| `application/vnd.botecito.review.v1+json` | Reseña |
| `application/vnd.botecito.report.v1+json` | Denuncia |
| `application/vnd.botecito.favourite.v1+json` | Relación usuario → item favorito |
| `application/vnd.botecito.subscription.v1+json` | Relación usuario → usuario seguido |
| `application/vnd.botecito.location.v1+json` | Ubicación |
| `application/vnd.botecito.item-type.v1+json` | Tipo de embarcación |
| `application/vnd.botecito.image.v1+json` | Metadata de una imagen del item (posición + links) |
| `application/vnd.botecito.error.v1+json` | Error |
| `image/jpeg`, `image/png` | Imágenes y archivo del comprobante |

- Una colección usa el mismo tipo que su entidad, y el body es un array.
  ⚠️ **Sin cerrar (duda 8):** una corrección de una final anterior marcó como mal uso que una lista y un recurso individual devuelvan el mismo tipo [X08]. Es un argumento para tener un tipo propio por colección (`item-list.v1+json`), pero el caso criticado mezclaba además entidades distintas, así que no alcanza para cerrarlo.
- **Un media type define el formato o la vista, nunca la operación** [X01]. Por eso el `PATCH` de un recurso usa siempre el mismo tipo, y las variantes (`user-private`) son vistas de la misma entidad.
  ⚠️ La excepción es `POST /users` con `password-recovery.v1+json`, que la cátedra aprobó este ciclo aunque elige la operación por el tipo (ver §4.2 y la duda correspondiente).
- Agregar un campo **no** requiere una versión nueva. Sacar un campo o cambiarle la estructura, sí (`v2`), y se hace entidad por entidad.
- Las constantes viven en `CustomMediaType` (ya existe).

### 3.3 Hipervínculos

Todas las entidades **y colecciones** llevan un objeto `_links`, como en las slides de la clase: cada relación es
`{ "href": … }`, `self` es obligatorio y las URLs son absolutas.

```json
"_links": {
  "self":    { "href": "{api}/items/42" },
  "host":    { "href": "{api}/users/7" },
  "reviews": { "href": "{api}/reviews?item=42" }
}
```

- **Formato: HAL** (lo que se ve en clase), sin mezclar con Siren. HAL usa solo `_links` (y `_embedded` si hiciera falta embeber).
  No hace falta describir "acciones" como en Siren: si una operación consulta o modifica estado lo dice el método HTTP, y con conocer los recursos alcanza. *(Indicado por el profesor en el feedback a `api-rest-md`.)*
- Si un `href` es una plantilla de URI, el link lleva `"templated": true`, como pide HAL. El profesor aclaró que las plantillas "en general no las cubrimos" en clase (ver la duda 7).
- En el resto del documento, `item._links.host` es una abreviatura de `item._links.host.href`.
- Las **relaciones con otros recursos van solo como link** (`_links.location`, `_links.host`), igual que el `pet` de una `order` en las slides. **No se embeben datos de otra entidad** (ni siquiera el nombre de la ubicación).
- **Sí se pueden embeber proyecciones**: valores calculados sobre la propia entidad, como `followerCount` o el resumen de reseñas. *(Validado en clase.)* Los valores relacionados van **agrupados en un objeto**, no como campos sueltos: `"rating": { "average": 4.3, "count": 12 }` [X01].
  ⚠️ **Sin cerrar:** otra corrección marcó como error conceptual grave que un DTO traiga datos agregados "que varían aunque la entidad no cambió" [X07]. Contradice lo que nos validaron en clase (proyecciones como `followerCount` sí), así que lo mantenemos, pero es un punto a defender.
- **Nunca se embebe una entidad completa en otra respuesta**: cada entidad vive en una única URN. Si alguna vez hiciera falta embeber, se usa la propiedad reservada de HAL **`_embedded`**, no un campo cualquiera. *(Feedback del profesor.)*
- Los **bodies de entrada** referencian entidades por URN: `"item": "{api}/items/42"`.
- **Query params** *(validado en clase)*:
  - Los filtros que dependen de una relación ("mis botes", "mis reservas", "mis favoritos") **los arma el server** y vienen completos en un link (`user._links.items` = `…/items?host=7`). El cliente usa ese link tal cual, sin armar `host={URN}`.
  - Los filtros de valores simples (ubicación, tipo, capacidad, fecha) el frontend los puede completar a mano, con el id o el slug.
- Los rels nombran **relaciones** (`host`, `reviews`, `availability`), no acciones (`delete`, `update`).
- **Los links no dependen de quién pregunta** *(validado en clase)*. El item siempre trae `blocks`, aunque solo el dueño pueda leerlos (al resto le da `403`). Para saber si puede editar, la SPA compara `item._links.host` con su propia URN (§6.4).

Hay tres formas en que la API le entrega links al cliente:

| Dónde | Cuándo | Ejemplo |
|---|---|---|
| `_links` en el body | En toda entidad | `item._links.host` |
| Header `Link` | Paginación | `Link: <…?page=3>; rel="next"` |
| Header `Location` | Respuesta `201` de un POST o PUT que crea | `Location: {api}/bookings/99` |

### 3.4 Paginación

```
GET {api}/items?location=tigre&page=2&pageSize=12

200 OK
Content-Type: application/vnd.botecito.item.v1+json
X-Total-Count: 58
Link: <{api}/items?location=tigre&page=1&pageSize=12>; rel="first",
      <{api}/items?location=tigre&page=1&pageSize=12>; rel="prev",
      <{api}/items?location=tigre&page=3&pageSize=12>; rel="next",
      <{api}/items?location=tigre&page=5&pageSize=12>; rel="last"

[ { …item… }, { …item… } ]
```

- Los links se arman con `uriInfo.getRequestUriBuilder().replaceQueryParam("page", n)`, así se conservan los filtros.
- No hay `prev` en la primera página ni `next` en la última. `last` necesita el total, que `PageModel.getTotalItems()` ya da.
- Una página vacía devuelve `200 []` (o `204`, a definir).

### 3.5 Errores

Hay un `ExceptionMapper` por excepción en el paquete `webapp.rest.mapper`, registrado en `web.xml`.
El body sigue el formato de las slides: un `code` estable que el cliente puede leer y un `message` localizado.

```json
{ "code": "BOOKING_COLLISION",
  "message": "El horario se superpone con otra reserva" }

```

Los errores de **validación** (`400`, bean validation) devuelven un array con un elemento por campo inválido *(formato elegido por el grupo)*:

```json
[
  { "message": "Debe ser múltiplo de 30 minutos", "path": "startTime" },
  { "message": "No puede estar vacío", "path": "title" }
]
```

`path` es solo el nombre del campo (`startTime`, no `create.arg0.startTime`), y `message` sale del `MessageSource` según `Accept-Language`.

Para la auth, como en las slides: `401 { "code": "TOKEN_EXPIRED" }` → el cliente refresca;
`403 { "code": "INSUFFICIENT_PERMISSIONS" }` → no se refresca.

| Excepción | Status |
|---|---|
| `ConstraintViolationException` (bean validation), `InvalidSlotException`, `PastSlotException`, `NoAnticipationException`, `OutsideAvailabilityException`, `InvalidPaymentProofException`, `MissingUserNamesException` | `400 Bad Request` |
| JWT ausente, vencido o inválido | `401 Unauthorized` + `WWW-Authenticate: Bearer` (**nunca** `Basic`: hace aparecer el popup nativo del browser, marcado como error grave [X07] [X08]) |
| `ForbiddenOperationException`, filtro sobre datos ajenos (`?guest=` con otro usuario) | `403 Forbidden` |
| `ItemNotFoundException`, `UserNotFoundException`, `ReportNotFoundException` | `404 Not Found` |
| `BookingCollisionException`, `SelfBlockCollisionException`, `IllegalBookingOperationException`, `EmailAlreadyExistsException`, `ReportAlreadyExistsException`, `InactiveItemException` | `409 Conflict` |
| `MaxUploadSizeExceededException` (o el equivalente en Jersey) | `413 Payload Too Large` |
| Método no permitido / `Accept` imposible / `Content-Type` no soportado | `405` / `406` / `415` (los resuelve Jersey) |
| Cualquier otra | `500` (se loguea, no se expone el stacktrace) |

Los mensajes salen del `MessageSource` de Spring, a través del `ContextResolver<ValidationConfig>`.

Un `400` siempre trae un mensaje que la SPA pueda mostrar: un `400` sin mensaje deja al usuario sin forma de seguir (error grave [X07]).

### 3.6 Status codes de éxito

| Operación | Respuesta |
|---|---|
| `GET` | `200` + entidad o lista |
| `POST` / `PUT` que crea | `201 Created` + `Location` + entidad |
| `PUT` / `PATCH` que modifica | `200` + entidad actualizada |
| `DELETE` / operaciones sin cuerpo | `204 No Content` |
| Crear una relación que ya existe | `409 Conflict` |
| `OPTIONS` sobre cualquier recurso | `Allow: GET, PATCH, DELETE…` (lo resuelve Jersey; las slides lo mencionan para descubrir métodos) |

### 3.7 Cache

El enunciado exige **cache busting + cache incondicional** y **cache condicional**, y el cache mal resuelto aparece en 8 de 10 correcciones de finales anteriores (wiki: correcciones de finales). Regla: lo que nunca cambia se cachea incondicionalmente; lo que puede cambiar en la misma URL usa cache condicional.

| Qué | Headers | Por qué |
|---|---|---|
| Assets del build (`/assets/*`, `/static/*`, con hash en el nombre) | `Cache-Control: public, max-age=31536000, immutable` | Cache busting + incondicional van **juntos**: sin el `Cache-Control` largo, el hash no sirve (error conceptual grave [X01] [X04]). Se setea con un filtro (`UnconditionalCacheFilter`, clase 8) |
| `index.html` | `Cache-Control: no-cache` | Es el único archivo sin hash: tiene que revalidarse para que el browser vea los assets nuevos |
| Imágenes de items (`/items/{id}/images/{imageId}`) y versiones (`/items/{id}/versions/{v}`) | `Cache-Control: public, max-age=31536000, immutable` | Nunca cambian: subir otra imagen o editar el item crea **otro id** |
| Comprobante de pago (`/bookings/{id}/payment-proof`) | `ETag` + `Cache-Control: private, no-cache` | Se **reemplaza en la misma URL**: con cache incondicional nunca se actualizaría (error conceptual grave [X06]). Es privado |
| Recursos JSON que cambian (`/items/{id}`, `/users/{id}`, `/bookings/{id}`, catálogos) | `ETag` (cache condicional) | Jersey lo resuelve con `Request.evaluatePreconditions(etag)` → `304 Not Modified` [X02] |

- La SPA **no** manda `Cache-Control: no-cache` ni `Pragma` en sus requests: el que decide qué se cachea es el servidor (error conceptual grave [X05]).
- Los assets no llevan `Expires: 0` ni `no-store` [X05].
- Cargar solo las tipografías y variantes que se usan [X01].

---

## 4. Autenticación

### 4.1 Mecánica

- **Stateless**: `SessionCreationPolicy.STATELESS`, sin cookies, sin remember-me y sin CSRF en `/api/**`. Además, `<%@ page session="false" %>` al principio del `index.html` empaquetado, para que Tomcat no mande `JSESSIONID` al servir el SPA (§3.1).
- **Cualquier endpoint** que reciba `Authorization` autentica el request y responde **el recurso pedido**:
  - `Authorization: Basic base64(email:secreto)` → **emite** access y refresh. El secreto puede ser la **contraseña** o un **token de mail** (verificación o recuperación), que ya existen en `Users.mailToken`. Las credenciales van **siempre en base64** (mandarlas crudas fue error conceptual grave [X05]).
  - `Authorization: Bearer <access>` → uso normal. **No emite tokens**: la respuesta no trae ni el access ni el refresh.
  - `Authorization: Bearer <refresh>` (claim `typ`) → **rota** el par: emite access y refresh nuevos e invalida el usado.
- **El refresh token viaja solo al loguearse o al rotarlo**, nunca en todas las respuestas: si no, queda expuesto a replay (error grave [X01]). El refresh se hace **reintentando el mismo request que falló** con `401`, no con un request dedicado [X01].
- Headers de respuesta cuando se emiten tokens (nunca en `Authorization`, que es un header de request [X01] [X02] [X08]):
  - `X-Access-Token: <jwt>`, que dura poco (minutos).
  - `X-Refresh-Token: <jwt>`, que dura días.
- **Quién soy** *(decidido en clase)*: el JWT lleva la **URN del usuario autenticado** como claim (`"user": "{api}/users/7"`). La SPA decodifica el payload (es base64) y obtiene su URN sin un `/me` (§6.2).
- Un usuario **no verificado** que manda su contraseña recibe `403`, sin tokens. Solo puede autenticarse con el token del mail.
  Por eso un JWT de un usuario no verificado prueba que es dueño del email.
- **Los tokens no se guardan en la base de datos** (ni el access ni el refresh). *(Indicado en clase.)*
- **Revocar los tokens cuando cambia el rol** (por ejemplo, al hacer admin a un usuario), porque cambian sus permisos. *(Indicado en clase.)*
  Como los tokens no se guardan, la revocación se hace con una versión en el usuario: una columna `tokenVersion` (o `credentialsChangedAt`) que se incrementa al cambiar el rol, y el JWT la lleva como claim. Si el claim no coincide con el valor actual, el token se rechaza con `401`.
  Conviene usar el mismo mecanismo al cambiar la contraseña.

### 4.2 Flujos (según lo validado por la cátedra)

> **No hay un "endpoint de login".** Cualquier request puede llevar `Authorization`: la autenticación es transversal a la
> API, y lo que se autentica es cada request individual, porque no hay sesión. *(Feedback del profesor: presentar
> `GET /` como "el endpoint de autenticación" es conceptualmente erróneo.)*
> En los flujos de abajo se usa `GET {api}/` solo porque es el primer request que hace la SPA. Podría ser cualquier otro.

```
"Login" (primer request con credenciales; cualquier endpoint sirve)
  GET {api}/                     Authorization: Basic base64(email:password)
  → 200 root + X-Access-Token + X-Refresh-Token

Registro
  POST {api}/users               Content-Type: application/vnd.botecito.user.v1+json
                                 { givenName, lastName, email, password, preferredLanguage, paymentAlias? }
  → 201 Location: {api}/users/7  body: user con verified=false
  (se envía el mail con el link a la SPA: /verify?email=…&token=777)

Verificar email
  GET {api}/                     Authorization: Basic base64(email:777)
  → 200 root + tokens
  PATCH {api}/users/7            Authorization: Bearer <access>
                                 { "verified": true }
  → 200 user con verified=true

Olvidé mi contraseña
  POST {api}/users               Content-Type: application/vnd.botecito.password-recovery.v1+json
                                 { "email": "mi@mail.com" }
  → 204 (siempre, exista o no el mail, para no permitir enumerar usuarios)
  (mail con /recover?email=…&token=333)
  GET {api}/                     Authorization: Basic base64(email:333)
  → 200 root + tokens
  PATCH {api}/users/7            Authorization: Bearer <access>   { "password": "nueva" }
  → 200 user

Cambiar contraseña estando logueado
  PATCH {api}/users/7            Authorization: Bearer <access>   { "password": "nueva" }
  → 200 user

Refresh
  (cualquier request)            Authorization: Bearer <refresh>
  → recurso pedido + X-Access-Token + X-Refresh-Token nuevos
```

> El token de mail **sirve una sola vez** (se consume al usarlo, como hoy en `verifyEmail` y `resetPassword`), pero es un **login completo**: emite access y refresh normales, no un permiso limitado a cambiar la contraseña. *(Indicado en clase.)*
> Además de que no se haya usado, se valida que **no esté vencido** (`Users.mailTokenEmittedAt` + TTL) [X03].
>
> ⚠️ **Riesgo conocido:** en una final anterior se criticó un reseteo de contraseña "con magic strings en la password + headers ad-hoc" y un `POST` que cambiaba de operación según el mime type [X01]. Nuestro flujo (`POST /users` con `password-recovery.v1+json` y Basic `email:token`) es el que **aprobó la cátedra este ciclo**, así que se mantiene, pero conviene confirmarlo y tener la justificación lista (ver dudas).
> Esto implica separar en `UserService` la parte de "validar token" de la parte de "aplicar cambio": hoy `resetPassword(token, pass)` hace las dos cosas juntas.

---

## 5. Recursos y endpoints

Leyenda de auth: 🌐 público · 🔑 autenticado · 👤 solo el dueño o participante · 🛡️ admin.

### 5.1 Raíz

| Método | URL | Auth | Descripción |
|---|---|---|---|
| `GET` | `/` | 🌐 | Punto de entrada: links a todas las colecciones (§6.1). No es un endpoint de login: como cualquier otro, si recibe `Authorization` autentica el request y devuelve tokens. |

### 5.2 Usuarios — `/users`

| Método | URL | Content-Type (req) | Auth | Descripción |
|---|---|---|---|---|
| `POST` | `/users` | `user.v1` | 🌐 | Registro → `201` + `Location`, `verified=false`. |
| `POST` | `/users` | `password-recovery.v1` | 🌐 | Pide el mail de recuperación → `204`. |
| `GET` | `/users/{id}` | `Accept: user.v1` | 🌐 | Perfil público: nombre, rating, seguidores y links. |
| `GET` | `/users/{id}` | `Accept: user-private.v1` | 👤 | El propio usuario pidiéndose a sí mismo: suma `email`, `phone`, `paymentAlias`, `preferredLanguage` y `verified`. Pedido por otro → `403`. *(Media type distinto para uno mismo vs. otros: validado en clase.)* |
| `PATCH` | `/users/{id}` | `user.v1` | 👤 | Actualización parcial: nombre, teléfono, alias, idioma, email, `password`, `verified: true`. |
| `GET` | `/users?subscribedTo={id}` | — | 🌐 | Seguidores de `{id}` (son usuarios). |

`GET /users` sin filtro → `400` (no hay directorio de usuarios).

**Favoritos** (la relación es una entidad propia, como en las notas del equipo):

| Método | URL | Content-Type (req) | Auth | Descripción |
|---|---|---|---|---|
| `GET` | `/users/{id}/favourites` | — | 👤 | Relaciones de favorito `[{createdAt, links:{self, user, item}}]`, paginadas. Admite `?item={URN}` para saber si un item puntual es favorito (0 o 1 resultados). |
| `POST` | `/users/{id}/favourites` | `favourite.v1` | 👤 | `{ "item": "{api}/items/42" }` → `201 Location: {api}/users/7/favourites/42`. |
| `GET` | `/users/{id}/favourites/{itemId}` | — | 👤 | Una relación → `200` / `404`. |
| `DELETE` | `/users/{id}/favourites/{itemId}` | — | 👤 | Quitar → `204`. |

Para la **pantalla** de favoritos, con búsqueda y orden sobre los datos del bote, se usa `/items?favouritedBy={id}`: son items y viven en `/items` (R3).

**Suscripciones** (del lado de quien se suscribe):

| Método | URL | Content-Type (req) | Auth | Descripción |
|---|---|---|---|---|
| `GET` | `/users/{id}/subscriptions` | — | 👤 | Relaciones `[{createdAt, links:{self, subscriber, user}}]`, paginadas. Es la lista de settings. Admite `?user={URN}` para saber si sigue a alguien puntual. |
| `POST` | `/users/{id}/subscriptions` | `subscription.v1` | 👤 | `{ "user": "{api}/users/12" }` → `201 Location: {api}/users/7/subscriptions/12`. |
| `GET` | `/users/{id}/subscriptions/{userId}` | — | 👤 | Una relación → `200` / `404`. |
| `DELETE` | `/users/{id}/subscriptions/{userId}` | — | 👤 | Dejar de seguir → `204`. |

> El último segmento de la URN de la relación (`/favourites/42`, `/subscriptions/12`) sale de la PK compuesta que ya
> existe (`FavouriteId`, `SubscriptionId`). El cliente nunca lo arma: lo recibe en `Location` o en `self`.

### 5.3 Items — `/items`

| Método | URL | Content-Type (req) | Auth | Descripción |
|---|---|---|---|---|
| `GET` | `/items` | — | 🌐 | Marketplace. Filtros: `q`, `date`, `startTime`, `endTime`, `capacity`, `weight`, `difficulty`, `minRating`, `location` (slug), `type` (slug), `host`, `favouritedBy`, `status`, `reported`, `sort`, `page`, `pageSize`. |
| `POST` | `/items` | `item.v1` | 🔑 | Publicar. El host es el usuario autenticado → `201` + `Location`. |
| `GET` | `/items/{id}` | — | 🌐 | Detalle (datos de la última versión, imágenes, rating, links). |
| `PATCH` | `/items/{id}` | `item.v1` | 👤 | Edición: solo los campos que cambian (internamente crea una versión nueva o sobrescribe, como `PublishService.edit`) → `200` + entidad. |
| `PATCH` | `/items/{id}` | `item.v1` | 👤 | También activar/desactivar: `{ "status": "ACTIVE" \| "INACTIVE" }` → `200` + entidad. |
| `DELETE` | `/items/{id}` | — | 👤🛡️ | El dueño borra su publicación. Un admin la borra por moderación: notifica a los denunciantes y al dueño, y borra los reports → `204`. |

Reglas de filtros:
- `status` solo se acepta junto con `host={yo}`. Si no, siempre es `ACTIVE`.
- `favouritedBy` solo se acepta con el propio usuario → si no, `403`.
- "Mis botes" = `GET /items?host=7&status=INACTIVE&q=…`. La SPA lo obtiene de `user._links.items`.
- `reported=true` solo lo puede usar un admin (`403` si no): son los items con denuncias pendientes (§5.7).

**Versiones** *(decidido por el grupo)*: cada edición del item crea una versión nueva, y cada reserva queda apuntando a la versión que se reservó. Las versiones se exponen como recurso de solo lectura, así la reserva **linkea** a lo pactado en vez de copiar el título y el precio.

| Método | URL | Auth | Descripción |
|---|---|---|---|
| `GET` | `/items/{id}/versions` | 🌐 | Historial de versiones, paginado (lista de links, la más nueva primero). |
| `GET` | `/items/{id}/versions/{v}` | 🌐 | Una versión: título, descripción, precio por hora, capacidad, peso, dificultad, disponibilidad semanal y links. **Inmutable**: `Cache-Control: public, max-age=31536000, immutable`. |

- No hay `POST`, `PATCH` ni `DELETE` sobre versiones: las crea el server cuando se hace `PATCH /items/{id}`.
- El item muestra los datos de su versión actual y la linkea (`_links.currentVersion`).

**Disponibilidad** (recurso derivado, de solo lectura):

| Método | URL | Auth | Descripción |
|---|---|---|---|
| `GET` | `/items/{id}/availability?from=&to=` | 🌐 | Días ofrecidos y franjas libres u ocupadas en el rango (reemplaza `offeredDates`, `occupiedDates` y `offeredTimesByDate`). |

**Bloqueos del dueño, por día** *(decidido por el grupo)*. En la base son bookings con `guest == host`; en la API, un recurso aparte (ver §2.3). El recurso es **el día**: los bloqueos de una fecha se leen y se reemplazan juntos.

| Método | URL | Content-Type (req) | Auth | Descripción |
|---|---|---|---|---|
| `GET` | `/items/{id}/blocks` | — | 👤 | Días próximos que tienen bloqueos, paginados (lista de links a cada día). |
| `GET` | `/items/{id}/blocks/{date}` | — | 👤 | Los bloqueos de ese día. Un día sin bloqueos devuelve `ranges: []`. |
| `PUT` | `/items/{id}/blocks/{date}` | `blocked-day.v1` | 👤 | Reemplaza **todos** los bloqueos del día → `200` + el día actualizado. |
| `DELETE` | `/items/{id}/blocks/{date}` | — | 👤 | Libera el día (equivale a un `PUT` con `ranges: []`) → `204`. |

```json
PUT {api}/items/42/blocks/2026-12-06
{
  "ranges": [
    { "startTime": "10:00", "endTime": "12:00" },
    { "startTime": "15:00", "endTime": "18:00" }
  ]
}
```

- **Por qué es REST y no una operación sobre una colección filtrada:** el día tiene su propia URL (`/blocks/2026-12-06`, no `/blocks?date=2026-12-06`), así que el `PUT` reemplaza un recurso completo, igual que el `PUT` de la galería (§5.4).
- **Todo o nada:** el día se valida completo (mínimo 2 h, separación de 30 min, sin solapamientos, dentro de la disponibilidad, sin chocar con reservas). Si algo falla, no se aplica nada (`400` o `409`). Es lo que hace hoy la pantalla, que guarda el día entero de una vez.
- **Los bloqueos sueltos no tienen URL propia** ni se expone su id interno: solo existen como rangos dentro de su día.
- **Implementación:** un método de service nuevo, `replaceSelfBlocks(itemId, ownerId, date, ranges)`, que calcula la diferencia contra lo guardado (altas, cambios y bajas) y reutiliza la lógica de `BookingService.saveSelfBlockChanges(...)`. Esa diferencia la calcula el service, no el recurso.
- La pantalla "gestionar disponibilidad" se arma con `availability` + `blockedDay` + `GET /bookings?item={id}`.

### 5.4 Imágenes — `/items/{id}/images`

Las imágenes pertenecen al item, así que son un **sub-recurso**, igual que `/pets/{id}/images` en las slides de la clase.

| Método | URL | Content-Type / Accept | Auth | Descripción |
|---|---|---|---|---|
| `GET` | `/items/{id}/images` | `image.v1+json` | 🌐 | Lista de imágenes **en orden**: `[{ _links: { self, item } }]`. El orden es el del array. |
| `POST` | `/items/{id}/images` | `image/jpeg`, `image/png` (body binario) | 👤 | Agrega una imagen al final → `201` + `Location: {api}/items/42/images/15`. |
| `GET` | `/items/{id}/images/{imageId}` | `Accept: image/*` | 🌐 | El binario. Inmutable (una imagen no cambia: subir otra crea otro id): `Cache-Control: public, max-age=31536000, immutable`. |
| `PUT` | `/items/{id}/images` | `image.v1+json` | 👤 | Reemplaza la galería completa con el **orden nuevo**: `[{ "image": "{api}/items/42/images/16" }, { "image": "…/15" }]` → `200`. |
| `DELETE` | `/items/{id}/images/{imageId}` | — | 👤 | Quita la imagen del item → `204`. |

- **Publicar (wizard de 3 pasos)** *(decidido por el grupo)*. Un bote sin imágenes es válido: usa el placeholder de "sin imagen".
  1. **Pasos 1 (datos) y 2 (disponibilidad):** se validan en el front y viven en **una sola entrada del historial** (`/publish/new`, avanzando con `replace`).
  2. **Al terminar el paso 2:** `POST /items` con datos + `availability` → `201`, el bote nace `INACTIVE` y ya es activable. Si falla, el `path` del error decide a qué paso volver: si es de `availability`, al paso 2; si es de otro campo, al paso 1.
  3. **Después del `201`:** `navigate("/publish/42/availability", { replace: true })` y push a `/publish/42/images`. Así el historial no tiene ninguna pantalla sin id: volver atrás nunca repite el `POST`.
  4. **Paso 3:** un `POST /items/42/images` por imagen.
  5. **"Publicar":** `PATCH /items/42 { "status": "ACTIVE" }`.
  - **Con id, los pasos 1 y 2 son edición:** `GET` + `PATCH /items/42`. Son los mismos componentes que "Editar", y el **modo lo da la ruta**: en `/publish/42/…` el botón final hace "Publicar" (`status: ACTIVE`), y en `/items/42/edit/…` hace "Guardar" sin tocar `status`. No se decide por el `status` del bote, porque un bote pausado también está `INACTIVE`.
  - **El id sale solo de la URL**, nunca de un estado global: "Publicar bote" siempre lleva a `/publish/new`, que arranca vacío.
  - **Bookmarks y refresh:** `/publish/new` sin los datos del paso 1 redirige al paso 1. `/publish/42/…` carga el bote; si ya está `ACTIVE` redirige a editar, y si no existe da `404` y si no es suyo `403`, cada uno con su mensaje.
  - Si el usuario abandona, el borrador queda `INACTIVE` en "mis botes" para retomarlo.
- **Reordenar con `PUT` a la colección, no con `PATCH` a una imagen** *(indicado en clase)*. Un `PATCH /items/{id}/images/{imageId} { position: 0 }` modifica también la posición de otras imágenes a las que no se le pegó. Por eso el orden se cambia reemplazando la colección entera (`PUT /items/{id}/images`).
- **Sin imágenes huérfanas:** cada imagen nace colgada de un item.
- Esto reemplaza el multipart con `galleryOrder: "e:15,n:0"`.
- ⚠️ Implementación: hoy las imágenes viven en `Media (version, index)` y editar crea una versión nueva. Agregar, quitar o reordenar una imagen tiene que pasar por el mismo mecanismo de versiones que `PublishService.edit` (método nuevo en el service, no lógica en el recurso).

### 5.5 Reservas — `/bookings`

| Método | URL | Content-Type (req) | Auth | Descripción |
|---|---|---|---|---|
| `GET` | `/bookings` | — | 🔑 | Requiere uno de `guest={yo}`, `host={yo}` o `item={id mío}`. Otros filtros: `status`, `date`, `q`, `sort`, `page`, `pageSize`. |
| `POST` | `/bookings` | `booking.v1` | 🔑 | `{ item: URN, date, startTime, endTime, message }` → `201`, `status=PENDING`. |
| `GET` | `/bookings/{id}` | — | 👤 | Detalle (solo guest y host). Linkea al item y a la versión reservada (`_links.itemVersion`). |
| `PATCH` | `/bookings/{id}` | `booking.v1` | 👤 | Transición de estado (tabla abajo) → `200`. |

| `status` pedido | Quién | Desde | Service |
|---|---|---|---|
| `ACCEPTED` | host | `PENDING` | `acceptBooking` |
| `REJECTED` | host | `PENDING` | `rejectBooking` |
| `CANCELLED` | guest | los que hoy permita `cancelBooking` | `cancelBooking` |
| `CONFIRMED` | host | `PAID` | `confirmPayment` |
| `REFUSED` (+ `hostMessage` obligatorio) | host | `PAID` | `rejectPayment` |
| `PAID` | — | — | No se pide por PATCH: lo produce subir el comprobante. |

Una transición inválida para el estado actual da `409`, y un rol incorrecto, `403`.

**Archivo del comprobante** (1 a 1 con la reserva; el service ya hace upsert):

| Método | URL | Content-Type (req) | Auth | Descripción |
|---|---|---|---|---|
| `PUT` | `/bookings/{id}/payment-proof` | `multipart/form-data` (`file`, `guestMessage`) | 👤 guest | Sube o reemplaza → `201` / `200`. El booking pasa a `PAID`. |
| `GET` | `/bookings/{id}/payment-proof` | — | 👤 | El archivo (`image/*`), con `ETag` (cache condicional, §3.7): se reemplaza en la misma URL. Antes de subirlo → `404`. |

Los mensajes del flujo de pago (`guestPaymentMessage`, `hostPaymentMessage`) y la fecha de subida son **datos de la reserva** (§7). No hace falta un media type propio para el comprobante.

### 5.6 Reseñas — `/reviews`

| Método | URL | Content-Type (req) | Auth | Descripción |
|---|---|---|---|---|
| `GET` | `/reviews` | — | 🌐 | Filtros: `item`, `host` (reseñas sobre el anfitrión), `booking`, `page`, `pageSize`. |
| `POST` | `/reviews` | `review.v1` | 🔑 guest | `{ booking: URN, target: "ITEM" \| "USER", rating, comment }` → `201`. |
| `GET` | `/reviews/{id}` | — | 🌐 | Una reseña. |

El promedio y la cantidad de reseñas son una **proyección** del item y del usuario, agrupada en un objeto (`rating: { average, count }`), no metadata de la lista.

### 5.7 Denuncias — `/items/{id}/reports`

> **Postura del grupo, a confirmar con la cátedra (duda 12):** las denuncias viven anidadas en el item denunciado.

| Método | URL | Content-Type (req) | Auth | Descripción |
|---|---|---|---|---|
| `POST` | `/items/{id}/reports` | `report.v1` | 🔑 | `{ reason, description }` → `201` + `Location`. Si ya lo denunció, `409`. |
| `GET` | `/items/{id}/reports` | — | 🛡️ / 🔑 | Admin: todas las denuncias del item (paginadas). Usuario común: solo con `?reporter={yo}` (para saber si ya lo denunció). |
| `GET` | `/items/{id}/reports/{reportId}` | — | 🛡️ | Una denuncia. |
| `DELETE` | `/items/{id}/reports/{reportId}` | — | 🛡️ | Desestimar (notifica al denunciante) → `204`. |
| `GET` | `/items?reported=true` | — | 🛡️ | Panel de moderación: items con denuncias pendientes, cada uno con su `_links.reports`. |

- "Eliminar la publicación denunciada" = `DELETE /items/{id}` hecho por un admin (§5.3): borra el item y sus denuncias, y avisa al dueño y a los denunciantes.
- Si la cátedra prefiere conservar el historial, la denuncia puede tener un estado y marcarse como resuelta con `PATCH /items/{id}/reports/{reportId}` en vez de borrarse.

### 5.8 Catálogos

| Método | URL | Auth | Descripción |
|---|---|---|---|
| `GET` | `/locations` | 🌐 | Ubicaciones `{name, slug, _links.self}`. |
| `GET` | `/locations/{id}` | 🌐 | Una ubicación. |
| `GET` | `/item-types` | 🌐 | Tipos de embarcación. |
| `GET` | `/item-types/{id}` | 🌐 | Un tipo. |

`/booking-status-options` **desaparece**: los estados son un enum documentado en `booking.v1`, y las etiquetas
traducidas viven en el i18n de la SPA. Lo mismo vale para la dificultad (entero 1–5).

---

## 6. Navegación HATEOAS: descubrir la API desde `/`

La idea de la clase: **a un cliente le alcanza con conocer una URL (`{api}/`) y los media types** para llegar a
cualquier recurso siguiendo links. El cliente nunca concatena paths (`"/items/" + id`). Solo:

1. sigue links (`_links.x` del body, `Link` y `Location` de los headers),
2. completa **plantillas de URI** con lo que tipeó el usuario (filtros de búsqueda), y
3. compara entidades por su `self`.

### 6.1 La raíz

```
GET {api}/
Accept: application/vnd.botecito.root.v1+json

200 OK
```
```json
{
  "_links": {
    "self":      { "href": "{api}/" },
    "items":     { "href": "{api}/items{?q,date,startTime,endTime,capacity,weight,difficulty,minRating,location,type,reported,sort,page,pageSize}", "templated": true },
    "users":     { "href": "{api}/users" },
    "bookings":  { "href": "{api}/bookings" },
    "reviews":   { "href": "{api}/reviews" },
    "locations": { "href": "{api}/locations" },
    "itemTypes": { "href": "{api}/item-types" }
  }
}
```

- `items` es una **plantilla de URI** ([RFC 6570](https://www.rfc-editor.org/rfc/rfc6570)): `{?q,location,…}` le dice al cliente qué filtros existen y cómo se llaman, sin leer documentación. En JS se expanden con una librería chica (`url-template`) o a mano con `URLSearchParams`.
- `users`, `bookings` y `reviews` también son las URLs **donde se crea** (`POST`). Las denuncias se crean en el link `reports` de cada item.
- La raíz es **igual para todos**. Lo único que cambia con la autenticación son los headers con los tokens.

### 6.2 Quién soy

El access token lleva la URN del usuario como claim *(decidido en clase)*:

```json
{ "sub": "john@mail.com", "typ": "access", "user": "{api}/users/7", "tokenVersion": 3, "exp": 1764000000 }
```

La SPA decodifica el payload al recibir los tokens y guarda esa URN. Desde ahí, **todo lo "mío" sale de links del usuario**, armados por el server:

```json
"_links": {
  "self":          { "href": "{api}/users/7" },
  "items":         { "href": "{api}/items?host=7" },
  "favourites":    { "href": "{api}/users/7/favourites" },
  "favouriteItems":{ "href": "{api}/items?favouritedBy=7" },
  "subscriptions": { "href": "{api}/users/7/subscriptions" },
  "followers":     { "href": "{api}/users?subscribedTo=7" },
  "bookings":      { "href": "{api}/bookings?guest=7" },
  "hostBookings":  { "href": "{api}/bookings?host=7" },
  "reviews":       { "href": "{api}/reviews?host=7" }
}
```

Esto responde la pregunta de `?owned=true`: el cliente **no necesita saber su id** ni armar `?host=7`, porque el link ya viene hecho.

### 6.3 Mapa de links

```
GET /  (root)
├── items ───────────► [item]
│                        ├── self
│                        ├── host ─────────► user
│                        ├── images ───────► [image] ──► binario
│                        ├── location ─────► location
│                        ├── type ─────────► item-type
│                        ├── reviews ──────► [review]
│                        ├── reports ──────► [report] (POST denunciar · GET admin)
│                        ├── versions ─────► [item-version] (currentVersion ─► la actual)
│                        ├── availability ─► availability
│                        └── blocks ───────► [día con bloqueos] (solo dueño; blockedDay ─► un día)
├── users  (POST registro / recovery)
│     claim "user" del JWT ─► user (yo)
│                        ├── items ────────► [item] (mis botes)
│                        ├── favourites ───► [favourite] ──► item
│                        ├── favouriteItems► [item]
│                        ├── subscriptions ► [subscription] ──► user
│                        ├── followers ────► [user]
│                        ├── bookings ─────► [booking] (como guest)
│                        ├── hostBookings ─► [booking] (como host)
│                        └── reviews ──────► [review]
├── bookings (POST reservar)
│                      booking
│                        ├── item ─────────► item
│                        ├── itemVersion ──► item-version (lo que se reservó)
│                        ├── guest / host ─► user
│                        ├── paymentProof ─► archivo (PUT para subir)
│                        └── reviews ──────► [review]
├── reviews  (POST reseñar)
│                      review ── author ─► user · booking ─► booking · item ─► item
├── locations ───────► [location]
└── itemTypes ───────► [item-type]
```

Cualquier lista paginada agrega `first`/`prev`/`next`/`last` en el header `Link`.

### 6.4 Recorridos de ejemplo

**Buscar y reservar un bote**

```
1. GET {api}/                                  → root
2. expandir root._links.items con {location: "tigre", capacity: 4}
   GET {api}/items?location=tigre&capacity=4   → [item, …] + Link rel="next"
3. GET item._links.self                         → item 42
4. GET item._links.availability?from=…&to=…     → horarios libres
5. POST root._links.bookings
   { "item": item._links.self, "date": "2026-12-06", "startTime": "10:00", "endTime": "13:00" }
   → 201 Location: {api}/bookings/99
6. GET Location                                → booking PENDING
```

**Pantalla de detalle: qué botones mostrar**

```
item._links.host == mi URN (claim "user" del JWT)   → mostrar Editar / Desactivar / Bloqueos
GET yo._links.favourites?item={item._links.self} → [] o [favourite]  → corazón vacío o lleno
  · marcar:    POST yo._links.favourites { "item": item._links.self } → Location
  · desmarcar: DELETE favourite._links.self
GET yo._links.subscriptions?user={item._links.host} → seguir / dejar de seguir (igual que favoritos)
```

**Mis botes → desactivar uno**

```
GET yo._links.items (+ &status=ACTIVE)          → [item, …]
PATCH item._links.self { "status": "INACTIVE" } → item actualizado
```

**Reserva aceptada → pagar → reseñar**

```
GET yo._links.bookings                          → [booking, …]
PUT booking._links.paymentProof (multipart)     → booking.status = PAID
… el host hace PATCH booking._links.self { "status": "CONFIRMED" } …
POST root._links.reviews { "booking": booking._links.self, "target": "ITEM", "rating": 5 }
```

**Moderación (admin)**

```
expandir root._links.items con {reported: true}  → [item, …] con denuncias pendientes
GET item._links.reports                         → [report, …] + Link rel="next"
DELETE report._links.self                       → desestimar
DELETE report._links.item                       → borrar la publicación
```

### 6.5 Reglas para la SPA

- Lo único hardcodeado es `{api}/`. Los links de la raíz se pueden cachear durante la sesión.
- Nunca se arma una URL concatenando un id. Si hace falta uno que no vino en un link, **falta un link en la API**.
- Se compara por `self` (por ejemplo, `item._links.host === myUserUrn`), nunca por ids.
- Para paginar se sigue `Link rel="next"`, sin calcular `page + 1`.
- **Un solo cliente HTTP central** (interceptor, por ejemplo de Axios o `fetch` envuelto) que agrega el `Authorization`, guarda los tokens y reintenta con el refresh ante un `401`. Nada de llamadas a la API mezcladas con los componentes (error grave de diseño [X05]).
- **La URL refleja el estado:** filtros, página y tabs en la URL, para que refrescar, compartir, bookmarkear y back/forward funcionen (error grave [X05] [X02]). Refrescar cualquier ruta no puede dar `404`.
- Un `401` se maneja en la SPA (refresh o pantalla de login), nunca con el popup nativo del browser [X07] [X08].
- El router de la SPA puede usar ids en sus propias rutas (`/boats/42`), pero al hablar con la API usa la URN.
  Una forma simple de cumplirlo: la ruta de la SPA guarda la URN codificada, o la SPA la reconstruye **solo** a partir de `root._links.items`.

---

## 7. Ejemplos de representaciones

### Item (`application/vnd.botecito.item.v1+json`)

```json
{
  "title": "Velero Bavaria 34",
  "description": "…",
  "pricePerHour": 3500,
  "capacity": 6,
  "weight": 800,
  "difficulty": 3,
  "status": "ACTIVE",
  "timezone": "America/Argentina/Buenos_Aires",
  "rating": { "average": 4.3, "count": 12 },
  "createdAt": "2026-05-02T14:10:00Z",
  "availability": [
    { "weekday": "SATURDAY", "startTime": "10:00", "endTime": "18:00" }
  ],
  "_links": {
    "self":         { "href": "{api}/items/42" },
    "images":       { "href": "{api}/items/42/images" },
    "host":         { "href": "{api}/users/7" },
    "location":     { "href": "{api}/locations/3" },
    "type":         { "href": "{api}/item-types/1" },
    "reviews":      { "href": "{api}/reviews?item=42" },
    "reports":      { "href": "{api}/items/42/reports" },
    "versions":     { "href": "{api}/items/42/versions" },
    "currentVersion": { "href": "{api}/items/42/versions/3" },
    "availability": { "href": "{api}/items/42/availability{?from,to}", "templated": true },
    "blocks":       { "href": "{api}/items/42/blocks" },
    "blockedDay":   { "href": "{api}/items/42/blocks/{date}", "templated": true }
  }
}
```

- `rating` es una **proyección** agrupada en un objeto [X01]. La ubicación y el tipo van **solo como link**: el nombre lo resuelve el cliente siguiendo el link (son catálogos chicos y cacheables).
- Para crear o editar (`POST /items`, `PATCH /items/42`) se manda la misma forma, con `location` y `type` como referencias, y sin `_links` ni rating. Las imágenes se agregan aparte (§5.4).

### Usuario pidiéndose a sí mismo (`application/vnd.botecito.user-private.v1+json`)

```json
{
  "givenName": "John",
  "lastName": "Doe",
  "email": "john@mail.com",
  "phone": "+54 11 1234-5678",
  "paymentAlias": "john.doe",
  "preferredLanguage": "es",
  "verified": true,
  "followerCount": 18,
  "rating": { "average": 4.6, "count": 31 },
  "_links": { "…": "ver §6.2" }
}
```

- La versión pública (`user.v1+json`) es la misma sin `email`, `phone`, `paymentAlias`, `preferredLanguage` ni `verified`.
- `followerCount` y `rating` son proyecciones.
- `password` **nunca** sale: se acepta en `POST` y `PATCH`, pero el getter del DTO devuelve `null` (o se usa un DTO de entrada separado).

### Reserva (`application/vnd.botecito.booking.v1+json`)

```json
{
  "status": "PAID",
  "start": "2026-12-06T10:00:00-03:00",
  "end":   "2026-12-06T13:00:00-03:00",
  "message": "Somos 4",
  "createdAt": "2026-11-20T18:00:00Z",
  "totalPrice": 10500,
  "guestPaymentMessage": "Transferido desde la cuenta de Juan",
  "hostPaymentMessage": null,
  "paymentProofUploadedAt": "2026-11-21T09:12:00Z",
  "_links": {
    "self":         { "href": "{api}/bookings/99" },
    "item":         { "href": "{api}/items/42" },
    "itemVersion":  { "href": "{api}/items/42/versions/3" },
    "guest":        { "href": "{api}/users/12" },
    "host":         { "href": "{api}/users/7" },
    "paymentProof": { "href": "{api}/bookings/99/payment-proof" },
    "reviews":      { "href": "{api}/reviews?booking=99" }
  }
}
```

- La reserva **no copia** el título ni el precio del bote: los linkea a través de la versión reservada (`_links.itemVersion`), que es inmutable. `_links.item` lleva al bote tal como está hoy. *(Decidido por el grupo: copiar esos datos sería embeber datos de otra entidad.)*
- `totalPrice` (horas × precio de la versión reservada) es una **proyección** de la reserva, así que sí puede ir como campo.
- `guestPaymentMessage`, `hostPaymentMessage` y `paymentProofUploadedAt` son **datos de la reserva** (los mensajes del flujo de pago), no un objeto embebido. Son `null` hasta que el guest sube el comprobante.
- **El comprobante se crea con `PUT` a `_links.paymentProof`** (§5.5): el link está siempre, y la reserva pasa a `PAID`. El mismo link con `GET` devuelve el archivo. *(El profesor marcó que en `api-rest-md` no se veía cómo se creaba.)*

### Versión de un item (`application/vnd.botecito.item-version.v1+json`)

```json
{
  "title": "Velero Bavaria 34",
  "description": "…",
  "pricePerHour": 3500,
  "capacity": 6,
  "weight": 800,
  "difficulty": 3,
  "timezone": "America/Argentina/Buenos_Aires",
  "createdAt": "2026-10-01T12:00:00Z",
  "availability": [
    { "weekday": "SATURDAY", "startTime": "10:00", "endTime": "18:00" }
  ],
  "_links": {
    "self":     { "href": "{api}/items/42/versions/3" },
    "item":     { "href": "{api}/items/42" },
    "location": { "href": "{api}/locations/3" },
    "type":     { "href": "{api}/item-types/1" }
  }
}
```

- Nunca cambia: editar el item crea la versión 4, y la 3 queda igual. Por eso puede servirse con cache incondicional.

### Favorito (`application/vnd.botecito.favourite.v1+json`)

```json
{
  "createdAt": "2026-11-02T20:00:00Z",
  "_links": {
    "self": { "href": "{api}/users/7/favourites/42" },
    "user": { "href": "{api}/users/7" },
    "item": { "href": "{api}/items/42" }
  }
}
```

---

## 8. Mapeo de endpoints actuales → nuevos

| Actual (Spring MVC) | Nuevo (Jersey) |
|---|---|
| `GET /` | SPA (no es API). `GET {api}/` es la raíz. |
| `GET /marketplace` | `GET /items?…` (plantilla `root._links.items`) |
| `GET /login` · `POST /login` · `POST /logout` | — (SPA) · cualquier request con Basic (la SPA usa el primero, `GET /`) · — (el cliente descarta los tokens) |
| `GET /register` · `POST /register` | — (SPA) · `POST /users` (`user.v1`) |
| `GET /verify-email/{token}` | `GET /` con Basic `email:token` + `PATCH /users/{id} {verified:true}` |
| `GET/POST /password-recovery` | `POST /users` (`password-recovery.v1`) |
| `GET/POST /password-recovery/{token}` | `GET /` con Basic `email:token` + `PATCH /users/{id} {password}` |
| `GET /item/{id}` | `GET /items/{id}` (+ `availability`, `reviews?item=`) |
| `POST /item/{id}` (pre-reserva) | `POST /bookings` |
| `POST /item/{id}/report` | `POST /items/{id}/reports` |
| `GET /image/{id}` | `GET /items/{id}/images/{imageId}` |
| `GET /favourites` | `GET /items?favouritedBy={yo}` (`yo._links.favouriteItems`) |
| `POST /favourites/items/{id}/favourite` · `POST /items/{id}/favourite` | `POST /users/{yo}/favourites { item: URN }` |
| `POST /favourites/items/{id}/unfavourite` · `POST /items/{id}/unfavourite` | `DELETE /users/{yo}/favourites/{id}` (`favourite._links.self`) |
| `GET/POST /publish`, `/publish/availability`, `/publish/images` | Wizard en la SPA + `POST /items` (inactivo) + `POST /items/{id}/images` (por imagen) + `PATCH /items/{id} {status: ACTIVE}` |
| `GET /edit/{id}`, `/edit/{id}/details`, `/availability`, `/images` (GET/POST) | `GET /items/{id}` + `PATCH /items/{id}` + `POST`/`PATCH`/`DELETE /items/{id}/images[/{imageId}]` |
| `GET /my-boats` | `GET /items?host={yo}&status=…` (`yo._links.items`) |
| `POST /my-boats/{id}/disable` · `/enable` | `PATCH /items/{id} {status}` |
| `POST /my-boats/{id}/delete` | `DELETE /items/{id}` |
| `GET /my-boats/{id}/availability` | `GET /items/{id}/availability` + `GET /items/{id}/blocks/{date}` + `GET /bookings?item={id}` |
| `POST /my-boats/{id}/availability/save` | `PUT /items/{id}/blocks/{date}` (el día completo) |
| `GET /requests` · `/requests/outgoing` · `/requests/incoming` | `GET /bookings?guest={yo}` · `GET /bookings?host={yo}` |
| `POST /requests/incoming/{b}/accept` · `/reject` | `PATCH /bookings/{b} {status: ACCEPTED \| REJECTED}` |
| `POST /requests/incoming/{b}/confirm-payment` · `/reject-payment` | `PATCH /bookings/{b} {status: CONFIRMED \| REFUSED, hostMessage}` |
| `POST /requests/outgoing/{b}/cancel` | `PATCH /bookings/{b} {status: CANCELLED}` |
| `POST /requests/outgoing/{b}/payment` | `PUT /bookings/{b}/payment-proof` |
| `GET /requests/bookings/{b}/payment-proof` | `GET /bookings/{b}/payment-proof` |
| `POST /requests/outgoing/{b}/review` | `POST /reviews` |
| `GET /profiles/{id}` · `/listings` · `/reviews` | `GET /users/{id}` · `user._links.items` · `user._links.reviews` |
| `POST /profiles/{id}/…/subscribe` · `POST /users/{id}/subscribe` | `POST /users/{yo}/subscriptions { user: URN }` |
| `POST …/unsubscribe` (×4, incluido `/settings/subscriptions/{id}/unsubscribe`) | `DELETE /users/{yo}/subscriptions/{id}` (`subscription._links.self`) |
| `GET /settings` · `POST /settings` | `GET /users/{yo}` + `GET /users/{yo}/subscriptions` · `PATCH /users/{yo}` |
| `POST /settings/password-recovery` | `POST /users` (`password-recovery.v1`) o `PATCH /users/{yo} {password}` |
| `GET /admin/reports` | `GET /items?reported=true` + `GET /items/{id}/reports` |
| `POST /admin/reports/{id}/dismiss` | `DELETE /items/{itemId}/reports/{id}` |
| `POST /admin/reports/{id}/delete-publication` | `DELETE /items/{itemId}` como admin (`report._links.item`) |
| `GET /location-options` · `/item-type-options` | `GET /locations` · `GET /item-types` |
| `GET /booking-status-options` | — (enum del media type) |
| `ANY /errors` | — (`ExceptionMapper`s) |

---

## 9. Plan de implementación (Jersey)

### Fase 0 — Infraestructura

- [ ] `web.xml`: el filtro de Jersey pasa a `/api/*` con `jersey.config.servlet.filter.contextPath=/api` y **sin** `forwardOn404` (§3.1), apuntando a los paquetes `webapp.rest.controller` y `webapp.rest.mapper` (los mappers **no** van en el package de seguridad [X07]). La SPA se sirve en `/*` (el bloque comentado que ya está).
- [ ] `WebAuthConfig` stateless:
  - filtro JWT (Basic con contraseña o token de mail, Bearer access y Bearer refresh)
  - emisión de `X-Access-Token` y `X-Refresh-Token`, con los claims `user` (URN) y `tokenVersion`
  - los tokens **no** se guardan en la base; se revocan subiendo `tokenVersion` al cambiar el rol (o la contraseña)
  - sin form login, remember-me ni CSRF
  - `401` y `403` en JSON (`AuthenticationEntryPoint` y `AccessDeniedHandler`), con `WWW-Authenticate: Bearer`, nunca `Basic`
  - endpoints públicos con `permitAll()`, **no** con `web.ignoring()`: si se ignoran, se saltean CORS y el refresh de tokens [X04]
  - credenciales validadas con `UserDetailsService`; nada de `BadCredentialsException` lanzadas a mano ni chequeos de permisos en los recursos [X04] [X05] [X07]
  - sin CORS abierto (el SPA se sirve desde el mismo WAR) y nunca `localhost` en producción [X01] [X08]
- [ ] `ContextResolver<ValidationConfig>` conectado al `MessageSource`, con `message = "{…}"` explícito en los DTOs.
- [ ] Un `ExceptionMapper` por excepción (tabla §3.5).
- [ ] Helpers:
  - factories `XDto.fromX(uriInfo, x)` con `getBaseUriBuilder()`
  - un helper de paginación (`Link` + `X-Total-Count`)
  - un parser de URN → id para los bodies y para los filtros `?item=` y `?user=`
- [ ] Verificar que MOXy serialice los `application/vnd.*+json`. Si no, registrar el provider para esos tipos o pasar a Jackson.
- [ ] Cache (§3.7): filtro de cache incondicional para `/assets/*` y `/static/*`, `immutable` en imágenes y versiones, y `ETag` con `Request.evaluatePreconditions` en los recursos que cambian y en el comprobante.
- [ ] Fechas en ISO 8601 (no arrays) y enums en vez de números mágicos en todos los DTOs [X01].

### Fase 1 — Lectura pública

- [ ] `GET /` (root con links), `/items`, `/items/{id}`, `/items/{id}/availability`, `/items/{id}/images[/{imageId}]`, `/items/{id}/versions[/{v}]`, `/locations`, `/item-types`, `/users/{id}`, `/reviews`.
- [ ] Rehacer `MarketplaceRestController` → `ItemController` (`@Component`, `@Path("items")`).

### Fase 2 — Auth y usuarios

- [ ] `POST /users` (registro y recovery), `PATCH /users/{id}`, flujo de tokens de mail. Separar validar/consumir token en `UserService`.

### Fase 3 — Escrituras

- [ ] Favoritos y suscripciones (relaciones).
- [ ] `POST/PATCH/DELETE /items` y `/items/{id}/images`.
- [ ] `/items/{id}/blocks` y `/items/{id}/blocks/{date}` (con `replaceSelfBlocks` en el service).
- [ ] `/bookings` (crear, listar con filtros, transiciones) y `payment-proof`.
- [ ] `POST /reviews`, `/items/{id}/reports`.

### Fase 4 — SPA

- [ ] El frontend (ya existe el módulo `frontend`) arranca en `GET {api}/` y navega solo por links (§6.5).
- [ ] Build según las slides "Frontend + Spring": módulo `frontend` con `frontend-maven-plugin`, `webapp` dependiendo de `frontend` (`scope=provided`, `type=pom`), el `dist/` en `webResources` del WAR, y el `base` de Vite igual al context path.
- [ ] Agregar `<%@ page session="false" %>` al `index.html` en el build (plugin de Vite o script post-build, §3.1) y verificar que no llegue `JSESSIONID`. **Hoy `development` no lo tiene:** el script `build` es solo `vite build`.
  ⚠️ **Corrección dicha en clase:** en `<modules>` del POM padre, **`webapp` va arriba de `frontend`**. Las slides lo muestran al revés (`frontend` antes de `webapp`), y eso está mal.
  ✅ **Estado en `development` (`03675c4`):** ya cumple todo esto.
  - `webapp` está declarado antes que `frontend` en el POM padre.
  - `webapp` depende de `frontend` (`type=pom`, `scope=provided`).
  - El WAR incluye `../frontend/dist` vía `webResources`.
  - `frontend-maven-plugin` instala bun y corre `bun install` + `bun run build`.
  - Vite usa `base: "/paw-2026a-11"` en producción.
- [ ] **Tests del frontend** (el enunciado penaliza con hasta 1 punto la falta de tests de la lógica del cliente). Hoy `development` no tiene ninguna librería de tests.
  - **Mockear la API con [MSW](https://mswjs.io/) (Mock Service Worker)**, recomendado por Alejo (ayudante, autor de menumate). Intercepta los requests HTTP reales, así que se testea el cliente tal como habla con la API, sin mockear `fetch` a mano.
    Alejo también mencionó "WxtMocking", pero no encontramos una librería con ese nombre. Puede ser un error de transcripción (¿WireMock?): conviene preguntarle.
  - **Stack de referencia (menumate):** Vitest + `@testing-library/react` + jsdom + `msw` 2.
    - `vite.config` con `test: { environment: "jsdom", setupFiles: [...] }`.
    - Un `setup.js` que levanta `setupServer(...)` de `msw/node` (`listen` / `resetHandlers` / `close`).
    - Un archivo de handlers por recurso (`ItemsApiMock`, `BookingsApiMock`…), **incluido uno para la raíz `GET /`**, que devuelve los links: así se testea también la navegación HATEOAS.
    - Tests de hooks o servicios (que llaman a la API) y de páginas.
  - Agregar `"test": "vitest run"` en `package.json`.

### Fase 5 — Limpieza (la miran)

- [ ] Borrar `controller/*`, `form/*`, `presentation/*`, `GlobalExceptionHandler`, `GlobalModelAdvice`, `ToastMessageCodesAdvice`, `ErrorsController`, JSPs y tags.
- [ ] Borrar el `ViewResolver`, `@EnableWebMvc`, el `DispatcherServlet` y los `error-page` del `web.xml`.
- [ ] Sacar las dependencias `spring-webmvc`, `jstl` y `spring-security-taglibs`.
- [ ] **Documentar la API completa** reemplazando `docs/openapi.yaml` y `docs/endpoints.md` por este diseño: todos los recursos, media types, query params de cada colección y links. Un catálogo sin query params o sin las entidades anidadas cuenta como incompleto [X09].
- [ ] Que no quede nada de Spring Web ni JSPs en el repo después de la migración [X04] [X05].

Los endpoints deberían quedar de pocas líneas: validar → llamar al service → `Response.ok/created/noContent`.
Si alguno necesita lógica, falta un método en el service.

---

## 10. Decisiones abiertas

1. **Plantillas de URI (RFC 6570) en la raíz.** Son la forma estándar de que los filtros de búsqueda sean descubribles. Conviene confirmar con la cátedra que las aceptan.
   Si no, los nombres de los filtros quedan documentados en el media type, y el cliente los agrega con `URLSearchParams` sobre `root._links.items`.
2. ~~**Filtros con URN como valor**~~ **Resuelto en clase:** los filtros de relación los arma el server y vienen completos en un link; los de valores simples los completa el frontend con el id (§3.3).
3. ~~**Datos privados en `GET /users/{id}`**~~ **Resuelto en clase:** media type distinto para el usuario pidiéndose a sí mismo (`user-private.v1`) vs. otros (`user.v1`).
   **Queda abierto:** el guest necesita el `paymentAlias` del host una vez aceptada la reserva, y con este esquema no lo ve en el perfil público. Opción: que la reserva lo incluya como dato propio (`hostPaymentAlias`) cuando está `ACCEPTED`.
4. ~~**Imágenes huérfanas** con `POST /images`.~~ **Resuelto:** las imágenes son sub-recurso del item (§5.4), como en las slides, así que no quedan huérfanas.
5. ~~**Bloqueos uno por uno vs. por día.**~~ **Decidido por el grupo:** por día. El día es un recurso con URL propia (`/items/{id}/blocks/{date}`) y se reemplaza con `PUT`, validando el día completo (§5.3). No es un `PUT` sobre una colección filtrada.
6. **Cambio de contraseña logueado**: ¿alcanza con un Bearer o se pide Basic con la contraseña actual? Un access token robado podría cambiarla.
7. **Cambio de email**: ¿se vuelve a `verified=false` y se manda mail? Hoy `updateProfile` refresca el principal sin re-verificar.
8. **Lista vacía**: `200 []` o `204`.
9. ~~**Registro: `201` vs `200`.**~~ **Decidido:** `201 Created` + `Location`, como pide la clase para una creación (`Response.created(uri)`). Las notas del flujo de auth decían `200`.

### Decididas por el grupo (reunión)

- **Suscripciones (duda 11):** la relación vive del lado del que se suscribe (§5.2).
- **Denuncias (duda 12):** anidadas en el item (§5.7). A confirmar con la cátedra.
- **Bloqueos (duda 13):** por día. `GET`/`PUT`/`DELETE /items/{id}/blocks/{date}` reemplaza todos los bloqueos de una fecha juntos (§5.3).
- **Reseñas (duda 14) y disponibilidad (duda 17):** se mantiene lo propuesto.
- **Publicar con imágenes (duda 18):** `POST` al terminar el paso 2 (bote `INACTIVE`), imágenes después, "Publicar" con `PATCH { status: ACTIVE }`; URL con id y `replace` para que volver atrás no repita el `POST` (§5.4).
- **Versiones (duda 16):** se exponen como recurso de solo lectura y la reserva las linkea (§5.3, §7).
- **Errores de validación (duda 19):** array de `{ message, path }` (§3.5).

> Las preguntas para validar en clase están en [`dudas-api-rest.md`](dudas-api-rest.md).
