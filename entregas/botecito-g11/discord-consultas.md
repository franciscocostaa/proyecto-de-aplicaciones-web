# Consultas para Discord — API REST (Botecito)

> Mensajes listos para copiar y pegar en Discord, siguiendo las pautas de la cátedra: presentarse con grupo y proyecto,
> dar todo el contexto, el código en bloques con lenguaje y el link al repo.
>
> - **Cada bloque es un mensaje.** Copiá solo lo que está **dentro** del bloque (sin las cuatro comillas de afuera).
> - Cada mensaje tiene menos de 2000 caracteres (el límite de Discord sin Nitro).
> - El mensaje 0 va primero. Después conviene mandar cada consulta en un mensaje aparte, o en un hilo por consulta.
> - Equivalencia con [`dudas-api-rest.md`](dudas-api-rest.md): consulta 1 = duda 7 · 2 = 10 · 3 = 12 · 4 = 15 · 5 = 8 · 6 = 18 · 7 = 2.
> - Las dudas 11, 13, 14, 16, 17 y 19 no se preguntan: las decidió el grupo.

---

## Mensaje 0 — Presentación y contexto

````markdown
Hola! Somos el **grupo 11 (paw-2026a-11)**, proyecto **Botecito**: un marketplace de alquiler de embarcaciones por hora (los dueños publican botes con disponibilidad semanal, los usuarios reservan, suben el comprobante de pago, dejan reseñas, y hay favoritos, suscripciones a usuarios y denuncias moderadas por un admin).

Estamos diseñando la migración a API REST con Jersey + SPA (React + Vite). Ya tenemos resuelto con el material de clase y las consultas presenciales: HAL con `_links`, paginación con `Link` + `X-Total-Count`, auth con Basic en cualquier request y tokens en `X-Access-Token` / `X-Refresh-Token`, la URN del usuario como claim del JWT, links que no dependen de quién pregunta, solo links a otras entidades (con proyecciones como `followerCount`), y media type distinto para el usuario pidiéndose a sí mismo.

Nos quedaron algunas dudas de modelado que no encontramos cubiertas en el material. Las mandamos en mensajes separados (una por mensaje) para que sea más fácil responderlas. En todos los ejemplos `{api}` es `/paw-2026a-11/api`.

Repo: https://bitbucket.org/itba/paw-2026a-11 (branch `development`)

Gracias!
````

---

## Consulta 1 — Raíz de la API y plantillas de URI

````markdown
**[Grupo 11 – Botecito] Consulta 1: raíz de la API y plantillas de URI**

Para que la API sea navegable desde un único punto de entrada, pensamos que `GET {api}/` devuelva links a las colecciones. Para que los filtros de búsqueda también sean descubribles, usaríamos plantillas RFC 6570 marcadas como `templated`, como define HAL:

```json
{
  "_links": {
    "self":      { "href": "{api}/" },
    "items":     { "href": "{api}/items{?q,date,capacity,location,type,sort,page,pageSize}", "templated": true },
    "bookings":  { "href": "{api}/bookings" },
    "reviews":   { "href": "{api}/reviews" },
    "locations": { "href": "{api}/locations" }
  }
}
```

En un feedback anterior nos comentaron que las plantillas "en general no las cubren" en clase. Nuestras preguntas:
1. ¿Suman las plantillas para los filtros, o alcanza con links simples a las colecciones (y los nombres de los filtros documentados en el media type)?
2. ¿Es necesaria una raíz, o el cliente puede arrancar directamente desde las colecciones principales (como `/pets` en el ejemplo de clase)?
````

---

## Consulta 2 — Favoritos: crear y borrar la relación

````markdown
**[Grupo 11 – Botecito] Consulta 2: favoritos (crear y borrar la relación)**

En la clase validamos que `GET /users/{id}/favourites` tiene que devolver **relaciones** (no botes). Cada relación es así:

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

La relación no tiene id propio en la base (PK compuesta usuario + item), por eso la URN usa el id del item. Para crearla y borrarla dudamos entre:

**Opción A (la que proponemos):**
```http
POST   {api}/users/7/favourites      { "item": "{api}/items/42" }   → 201 + Location: {api}/users/7/favourites/42
DELETE {api}/users/7/favourites/42                                 → 204
```

**Opción B:** idempotente, sin body
```http
PUT    {api}/users/7/favourites/42   → 201 (o 204 si ya existía)
DELETE {api}/users/7/favourites/42   → 204
```

¿Cuál es la correcta? Y aparte: para la pantalla de favoritos (con búsqueda y orden sobre los datos del bote), ¿está bien tener también `GET {api}/items?favouritedBy=7` como filtro de la colección de items, o eso sería duplicar?
````

---

## Consulta 3 — Moderación: resolver una denuncia

````markdown
**[Grupo 11 – Botecito] Consulta 3: denuncias (dónde viven y cómo se resuelven)**

Los usuarios denuncian publicaciones. Un admin puede:
- **Desestimar** una denuncia: se borra y se avisa por mail al que denunció.
- **Eliminar la publicación denunciada:** se borra el bote y todas sus denuncias, y se avisa por mail al dueño y a los denunciantes.

**Opción que elegimos:** las denuncias anidadas en el bote denunciado
```http
POST   {api}/items/42/reports         { "reason": "SPAM", "description": "..." }  → 201 + Location: {api}/items/42/reports/5
GET    {api}/items/42/reports                                                      → denuncias del bote (admin)
DELETE {api}/items/42/reports/5                                                    → desestimar (204)
DELETE {api}/items/42                                                              → hecho por un admin: eliminar la publicación (204)
GET    {api}/items?reported=true                                                   → panel de moderación: botes con denuncias pendientes
```

Dudas sobre esta opción:
1. ¿Está bien que `DELETE {api}/items/42` tenga efectos distintos (mails, borrar las denuncias) según lo haga el dueño o un admin?
2. ¿O conviene que la denuncia tenga un estado y se resuelva con `PATCH {api}/items/42/reports/5 { "status": "DISMISSED" | "ITEM_REMOVED" }`?

La otra opción que evaluamos era una colección propia (`{api}/reports/5`), con las mismas acciones.
````

---

## Consulta 4 — Comprobante de pago

````markdown
**[Grupo 11 – Botecito] Consulta 4: comprobante de pago (¿sub-recurso o atributo?)**

Cuando una reserva está `ACCEPTED`, el huésped sube un comprobante de pago (imagen JPEG/PNG) y un mensaje opcional. Eso pasa la reserva a `PAID`. Hay un único comprobante por reserva (si lo sube de nuevo, se reemplaza). Dudamos entre dos opciones:

**Opción A:** sub-recurso 1 a 1 de la reserva
```http
PUT {api}/bookings/99/payment-proof     (multipart: file + guestMessage)   → 201 / 200, la reserva pasa a PAID
GET {api}/bookings/99/payment-proof     (Accept: image/*)                   → el archivo
```
La reserva trae `_links.paymentProof` y los mensajes como datos propios (`guestPaymentMessage`, `paymentProofUploadedAt`).

**Opción B:** el comprobante como atributo de la reserva. Primero se sube el archivo y después se referencia:
```http
POST  {api}/images            (multipart)                                                      → 201 + Location: {api}/images/80
PATCH {api}/bookings/99       { "paymentProof": "{api}/images/80", "guestPaymentMessage": "..." }  → 200, la reserva pasa a PAID
```

¿Cuál es la esperada? En la A, ¿está bien usar multipart en un `PUT` y que subir el archivo cambie el estado de la reserva?
````

---

## Consulta 5 — Media types

````markdown
**[Grupo 11 – Botecito] Consulta 5: media types**

Usamos `application/vnd.botecito.<entidad>.v1+json` (por ejemplo, `vnd.botecito.item.v1+json`) y en clase validamos tener uno distinto para el usuario pidiéndose a sí mismo (`user-private.v1+json`). Nos quedan estas dudas:

1. **Colecciones:** ¿usan el mismo media type que la entidad (el body es un array de items) o uno propio (`vnd.botecito.item-list.v1+json`)?
2. **Otras variantes de representación** sobre la misma URN, por ejemplo una versión resumida para los listados (`item-summary.v1+json`). ¿Se aceptan, o solo tiene sentido la variante privada?
3. **Un media type por operación:** entendemos que el media type define la representación y no la operación, así que no pensamos usarlo (por ejemplo, un `item-status.v1+json` para activar o desactivar). La única excepción sería el flujo de recuperación de contraseña que validamos en clase: `POST {api}/users` con `password-recovery.v1+json` y `{ "email": "..." }`. ¿Ese caso está bien, o conviene otra forma (por ejemplo, `PATCH {api}/users/7` blanqueando la contraseña)?
4. **Raíz:** ¿le damos un media type propio (`vnd.botecito.root.v1+json`) o alcanza con `application/json`?
````

---

## Consulta 6 — Publicar un bote con imágenes

````markdown
**[Grupo 11 – Botecito] Consulta 6: publicar un bote con sus imágenes**

Siguiendo el ejemplo de `/pets/{id}/images` de clase, las imágenes son un sub-recurso del bote, y la galería se reordena con `PUT {api}/items/42/images`. Un bote necesita al menos una imagen para estar publicado, pero las imágenes solo se pueden crear con el bote ya existente.

**Opción A (la que proponemos):**
```http
POST  {api}/items                       { ...datos del bote... }   → 201, el bote se crea INACTIVE
POST  {api}/items/42/images             (image/jpeg)                → 201, una vez por imagen
PATCH {api}/items/42                    { "status": "ACTIVE" }      → 200 (409 si no tiene imágenes)
```

**Opción B:** un único `POST {api}/items` multipart, con el JSON y las imágenes juntos.

**Opción C:** subir primero las imágenes a un recurso propio (`POST {api}/images` → 201 + id) y crear el bote ya con sus referencias:
```json
{ "title": "...", "images": ["{api}/images/15", "{api}/images/16"] }
```

¿Cuál conviene?
````

---

## Consulta 7 — Cambiar la contraseña estando logueado

````markdown
**[Grupo 11 – Botecito] Consulta 7: cambiar la contraseña estando logueado**

Para recuperar la contraseña seguimos el flujo visto en clase: Basic `email:token` con el token del mail (de un solo uso, login completo) y después `PATCH {api}/users/7 { "password": "..." }`.

Para el usuario **ya logueado** que quiere cambiar su contraseña, la duda es si alcanza con el Bearer:
```http
PATCH {api}/users/7      Authorization: Bearer <access>
{ "password": "nueva" }
```
o si debería pedirse también la contraseña actual, para que un access token robado no alcance para cambiarla:
```http
PATCH {api}/users/7      Authorization: Bearer <access>
{ "currentPassword": "actual", "password": "nueva" }
```
Otra opción que vimos es no permitir el cambio directo, y que el usuario logueado pida el mail de recuperación (es lo que hace hoy la app).

¿Cuál esperan?
````
