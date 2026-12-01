# Botecito — Dudas para validar en clase (API REST HATEOAS)

> Acompaña a [`propuesta-api-rest.md`](propuesta-api-rest.md). Solo incluye lo que **no** resuelve el material
> de la cátedra. Cada duda trae **lo que proponemos**, las **alternativas** que evaluamos y un espacio para anotar la respuesta. Las ⭐ cambian mucho el diseño: preguntarlas primero.
>
> Entre corchetes, de dónde sale cada alternativa (por ejemplo, **[GTG, MNM]**). Las abreviaturas están en [`fuentes-dudas.md`](fuentes-dudas.md).
>
> Las dudas mantienen su número original. Abiertas (para preguntar): 2, 7, 8, 10, 12, 15 y 18. Al final están las **decididas por el grupo** y las **resueltas en clase**.

---

## ⭐ Prioridad alta (si hay poco tiempo)

| # | Duda | Lo que proponemos |
|---|---|---|
| [10](#10--favoritos-cómo-se-modela-la-relación) | ¿Cómo se modela favoritos? | `POST {item}` + `DELETE …/{itemId}` |
| [7](#7--raíz-de-la-api-y-plantillas-de-uri) | ¿Raíz con plantillas de URI? | Sí |
| [15](#15--comprobante-de-pago-sub-recurso-o-atributo) | Comprobante de pago: ¿sub-recurso o atributo? | Sub-recurso con `PUT` |
| [12](#12--moderación-resolver-una-denuncia) | ¿Cómo se resuelve una denuncia? | Anidadas en el item **[MNM]** |

---

## Confirmar rápido

- [ ] **Nada de operaciones sobre colecciones filtradas** (`PATCH /x?filtro=`): varios cambios = N operaciones individuales.

> **Notas:**

---

## A. Autenticación

### 2. Cambiar la contraseña estando logueado
El flujo del token por mail ya está resuelto (ver **Resueltas en clase**). Queda un detalle:
- **Propuesta:** alcanza con el Bearer: `PATCH /users/{id} { "password": "nueva" }`, permitido solo para el propio usuario.
- **Alternativas:**
  - **[GTG]** Lo mismo que la propuesta: el `PATCH` del usuario acepta `password` solo si es uno mismo, sin pedir la actual.
  - **[APU, RYD, RTS]** **Pedir la contraseña actual en el body** del mismo `PATCH` y validarla contra el hash guardado: `{ "password", "oldPassword" }` **[APU]**, `{ "password", "passwordConfirm", "currentPassword" }` **[RYD]**, `{ "currentPassword", "newPassword" }` **[RTS]**.
  - **[YML]** No cambiarla directamente: el usuario logueado pide el mail de recuperación y sigue el mismo flujo del token (es lo que hace hoy la app desde la configuración).

> **Respuesta:**

---

## B. URNs, filtros y representaciones

### 7. ⭐ Raíz de la API y plantillas de URI
- **Propuesta:** `GET /` devuelve `_links` a las colecciones, con plantillas RFC 6570 para los filtros (`{api}/items{?q,location,capacity,…,page,pageSize}`, con `"templated": true` como pide HAL).
- **Contexto:** en su feedback a `api-rest-md`, el profesor dijo que HAL "es más que suficiente", y que las plantillas "en general no las cubrimos". No las prohibió, pero conviene preguntar si suman o si alcanza con links simples a las colecciones.
- **Alternativas:**
  - **[GTG, RYD]** Agregar también plantillas para cada item (`{api}/users/{id}`) y para las relaciones (`…/favourites/{itemId}`).
  - **[RYD]** Un descriptor por recurso: `{ href, itemTemplate, queryParams[] }`.
  - **[APU]** Sin raíz: el cliente conoce las colecciones principales, y los nombres de los filtros quedan documentados en el media type.

> **Respuesta:**

### 8. Media types
- **Propuesta:** `application/vnd.botecito.<entidad>.v1+json`, con el mismo tipo para la entidad y para su colección.
- **Alternativas:**
  - **[APU, GTG, YML]** Un tipo aparte para la colección (`item-list.v1+json`).
  - **[RYD, GTG]** **Variantes de representación** sobre la misma URN: `summary` para listados, `private` para el dueño o el admin. *(La variante `private` para uno mismo ya se validó en clase, ver duda 4. Queda saber si se aceptan otras, como `summary`.)*
  - **[GTG]** Usar `application/json` donde no aporta versionar (por ejemplo, la raíz).
  - **[MNM, EQU]** **Un media type por operación** sobre la misma URN: por ejemplo, `PATCH /items/{id}` con `item-status.v1+json` para activar o desactivar, distinto del de edición, o `GET /items` con un tipo propio para "items con denuncias pendientes". Choca con "un media type define la representación, no la operación", así que conviene confirmar si se acepta.

> **Respuesta:**


---

## C. Relaciones

### 10. ⭐ Favoritos: cómo se modela la relación
- **Propuesta:** `POST /users/7/favourites { item }` → `201 Location: …/favourites/42`. `DELETE /users/7/favourites/42` borra la conexión. `GET /users/7/favourites` devuelve la lista de relaciones (paginada, con `_links` al item).
- **Alternativas:**
  - **[RYD, AMD]** **`PUT` / `DELETE` / `GET /users/7/favourites/{itemId}`**: idempotente, `204`/`404`, con una plantilla `…/favourites/{itemId}` en el usuario para no armar la URL.
  - **[APU, GTG]** Colgar la relación del item: `POST /items/42/favourites` **sin body**, tomando el usuario del JWT. Lo descartamos, porque la URL dependería de quién llama.
- ✅ **Validado en clase:** `GET /users/{id}/favourites` **no puede devolver botes**; devolver **relaciones** (como proponemos) está bien. Queda abierto cómo se crea y se borra.
- **Duda relacionada:** además de la lista de relaciones, ¿podemos tener `GET /items?favouritedBy=7` para la pantalla con búsqueda y orden? ¿O es duplicar?

> **Respuesta:**

### 12. ⭐ Moderación: resolver una denuncia
- **Propuesta (postura del grupo) [MNM]:** **denuncias anidadas en el item.** `POST /items/{id}/reports` para denunciar, `DELETE /items/{id}/reports/{reportId}` para desestimar, y `DELETE /items/{id}` (como admin) para eliminar la publicación. El admin lista los items con denuncias pendientes con un filtro (`GET /items?reported=true`). Si se quiere conservar el historial, `PATCH /items/{id}/reports/{reportId}` para marcarla como resuelta en vez de borrarla.
- **Alternativas:**
  - **[PRO]** Colección propia: desestimar = `DELETE /reports/{id}`; borrar la publicación = `DELETE /items/{id}` como admin.
  - **[RTS, GTG, AMD]** **Agregar un estado al report** (`PENDING` / `DISMISSED` / `ITEM_REMOVED`) y resolverlo con **`PATCH /reports/{id}`**. Los mails quedan disparados por el cambio de estado y no por el rol de quien borra.
  - **[APU]** Un "borrado con motivo" vía `POST` sobre la entidad con un body `delete-reason`. Lo descartamos por ser un verbo encubierto.

> **Respuesta:**


---

## D. Archivos y versiones

### 15. ⭐ Comprobante de pago: ¿sub-recurso o atributo?
El grupo duda entre estas dos opciones:
- **Propuesta:** sub-recurso 1 a 1: `PUT /bookings/{id}/payment-proof` (multipart con `file` + `guestMessage`) → la reserva pasa a `PAID`. `GET` de la misma URL devuelve el archivo, y los mensajes van como datos de la reserva.
- **Alternativa:**
  - **[RTS, MNM]** **Atributo:** se sube el binario a un recurso de archivos (`POST /images` multipart → `201` + `Location` + el id) y después se hace `PATCH /bookings/{id} { paymentProof, guestMessage }` con esa referencia.

> **Respuesta:**

### 18. Publicar un item con imágenes
El item tiene que existir antes que sus imágenes (`/items/{id}/images`).
- **Propuesta:** `POST /items` lo crea `INACTIVE` → `POST /items/{id}/images` por cada imagen → `PATCH /items/{id} { "status": "ACTIVE" }`. Activar un item sin imágenes da `409`.
- **Alternativas:**
  - **[APU, RYD, YML, AMD]** Un `POST /items` multipart con el JSON y las imágenes juntos.
  - **[MNM, RTS]** **Subir primero las imágenes a un recurso propio** (`POST /images` → `201` + id) y crear el item ya con sus referencias (`POST /items { …, images: [15, 16] }`), sin el paso inactivo. Es distinto del sub-recurso que muestran las slides, así que conviene preguntar si también se acepta.

> **Respuesta:**

---

## 👥 Decididas por el grupo (reunión)

Estas no se preguntan: las resolvimos entre nosotros. Entre corchetes, la opción elegida.

### 11. Suscripciones (seguir usuarios) → **propuesta**
La relación vive **del lado del que se suscribe**: `POST /users/7/subscriptions { user }`, `DELETE /users/7/subscriptions/12`. Los seguidores se listan como `/users?subscribedTo=12`.

### 13. Bloqueos horarios del dueño → **propuesta**
Sub-recurso `/items/{id}/blocks/{blockId}` con `POST` / `PATCH` / `DELETE` individuales, aunque internamente sean bookings.

### 14. Reseñas → **propuesta**
Colección propia: `POST /reviews { booking, target, rating, comment }` y `GET /reviews?item=&host=&booking=`.

### 16. Versiones del item y datos de la reserva → **[PRO]**
**Se exponen las versiones** como recurso de solo lectura (`/items/{id}/versions/{v}`, inmutable), y la reserva las linkea (`_links.itemVersion`) en vez de copiar el título y el precio: copiarlos sería embeber datos de otra entidad. La reserva solo agrega una proyección propia, `totalPrice`.

### 17. Disponibilidad calculada → **propuesta**
Recurso de solo lectura calculado: `GET /items/{id}/availability?from=&to=`.

### 19. Errores de validación → **[MNM]**
Array con un elemento por campo inválido: `[ { "message": "…", "path": "startTime" } ]`, con `path` solo el nombre del campo.

---

## ✅ Resueltas en clase

Entre corchetes, la opción que aprobaron los profesores.

### 1. ¿Cómo sabe el cliente cuál es su usuario (sin `/me`)? → **[GTG]**
La **URN del usuario va como claim dentro del JWT** (`"user": "{api}/users/7"`). La SPA decodifica el payload y obtiene su URN. Reemplaza al header `Link rel="authenticated-user"` que proponíamos.

### 2. Alcance del token que llega por mail (parte resuelta)
El Basic `email:token` del mail **sirve una sola vez** (el token se consume), pero es un **login completo**: emite access y refresh token normales, no un permiso limitado a cambiar la contraseña. Descartada la alternativa del rol temporal **[APU]**.

### 3. Referencias a otras entidades: ¿id o URN?
- Los filtros que dependen de una relación ("mis botes" y similares) los arma el server, y el cliente **usa el link completo tal cual**, sin armar `atributo={URN}`.
- Los filtros de valores simples (por ejemplo, `color=5`; en Botecito, ubicación o tipo) **el frontend los puede completar a mano con el id**.

### 4. Datos privados en la misma URN → **[APU]**
**Media type distinto** para el usuario pidiéndose a sí mismo (`user-private.v1+json`) vs. el resto (`user.v1+json`), sobre la misma URN `GET /users/{id}`.

### 5. ¿Links fijos o condicionales?
**Fijos: los links no dependen de quién pregunta** (lo que proponíamos). Los permisos se resuelven con `403`, y la SPA decide qué mostrar comparando `item._links.host` con su propia URN.

### 6. Embeber datos de otra entidad o solo links → **[RTS]**
**Solo links** para las relaciones con otros recursos. **Sí vale embeber proyecciones**, como `followerCount`.

### 9. Valores calculados (`averageRating`, `reviewCount`, `followerCount`)
Se resuelve con la respuesta a la duda 6: son **proyecciones**, así que pueden ir como campos de la entidad (lo que proponíamos).

### Feedback del profesor a la propuesta vieja (`api-rest-md`)
- **Usar HAL, no mezclarlo con Siren.** Las acciones de Siren son redundantes en una API REST: si una operación consulta o modifica estado lo dice el método HTTP.
- **Nada de paginación en el body.** El recurso es "la lista de favoritos de un usuario", no "una página" de esa lista. Se pagina con el header `Link`.
- **No hay "endpoint de autenticación".** Decir que el login es `GET /` es conceptualmente erróneo: cualquier endpoint autentica, porque la autenticación va por headers y se autentica cada request.
- **No embeber entidades completas** en otras respuestas, porque cada entidad vive en una única URN. Si hiciera falta, se usa la propiedad reservada de HAL `_embedded`.
- **Documentar cómo se crea cada recurso.** En `api-rest-md` no estaba cómo se creaba el comprobante de pago. En nuestra propuesta es `PUT /bookings/{id}/payment-proof`.

### Otras indicaciones de la clase (no eran dudas)
- **Reordenar imágenes:** no con `PATCH /items/{id}/images/{imageId} { position }`, porque mover una a la posición 0 modifica otras a las que no se les pegó. Se hace con **`PUT /items/{id}/images`** (la colección entera, en el orden nuevo).
- **No guardar ni el access ni el refresh token en la base de datos.**
- **Revocar el access y el refresh token al cambiar el rol**, porque cambian los permisos.
- En el POM padre, **`webapp` va arriba de `frontend`** (las slides lo muestran al revés).
- **`<%@ page session="false" %>`** en el `index.html` servido como JSP, para que Tomcat no mande `JSESSIONID`.

---

## Notas de la clase

> (espacio libre)
