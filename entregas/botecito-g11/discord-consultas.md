# Consultas para Discord — API REST (Botecito)

> Mensajes listos para copiar y pegar en Discord, siguiendo las pautas de la cátedra: presentarse con grupo y proyecto,
> dar todo el contexto, el código en bloques con lenguaje y el link al repo.
>
> - **Cada bloque es un mensaje.** Copiá solo lo que está **dentro** del bloque (sin las cuatro comillas de afuera).
> - Cada mensaje tiene menos de 2000 caracteres (el límite de Discord sin Nitro).
> - El mensaje 0 va primero. Después conviene mandar cada consulta en un mensaje aparte, o en un hilo por consulta.
> - Equivalencia con [`dudas-api-rest.md`](dudas-api-rest.md): consulta 1 = duda 7 · 2 = 10 · 3 = 12 · 4 = 15 · 5 = 8 · 6 = 2.
> - Las dudas 11, 13, 14, 16, 17, 18 y 19 no se preguntan: las decidió el grupo.

---

## Mensaje 0 — Presentación y contexto

````markdown
Hola! Somos el **grupo 11 (paw-2026a-11)**, proyecto **Botecito** (alquiler de botes por hora). Estamos diseñando la API REST y nos surgió una duda.
````

---

## Consulta 1 — Raíz de la API y plantillas de URI

````markdown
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

¿Cuál es la correcta?
````

---

## Consulta 3 — Moderación: resolver una denuncia

````markdown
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

Las denuncias son sub-recursos del bote: al borrarlo, desaparecen con él (como sus imágenes).

Nuestra duda: el **dueño** también puede borrar su propio bote con el mismo `DELETE {api}/items/42`. Para el recurso, el efecto es igual en los dos casos: el bote deja de existir. Lo que cambia son los **efectos colaterales** que dispara el server:
- si lo borra un **admin**, se avisa por mail al dueño y a los denunciantes;
- si lo borra el **dueño**, no se manda ningún mail.

Lo vemos como una regla de negocio del service, que no cambia la semántica del `DELETE`. (Igual que el borrado suave o duro que hacemos según si el bote tiene reservas: desde afuera, ambos son un borrado.)

¿Es correcto que el mismo `DELETE` dispare mails distintos según quién lo ejecute? ¿O prefieren que la denuncia tenga un estado y se resuelva con `PATCH {api}/items/42/reports/5 { "status": "ITEM_REMOVED" }`?

Esa alternativa no nos convence: con un estado, todas las denuncias quedan en la base, y queremos que las resueltas desaparezcan.
````

---

## Consulta 4 — Comprobante de pago

````markdown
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
Usamos `application/vnd.botecito.<entidad>.v1+json` (por ejemplo, `vnd.botecito.item.v1+json`) y en clase validamos tener uno distinto para el usuario pidiéndose a sí mismo (`user-private.v1+json`). Nos quedan estas dudas:

1. **Colecciones:** ¿usan el mismo media type que la entidad (el body es un array de items) o uno propio (`vnd.botecito.item-list.v1+json`)?
2. **Otras variantes de representación** sobre la misma URN, por ejemplo una versión resumida para los listados (`item-summary.v1+json`). ¿Se aceptan, o solo tiene sentido la variante privada?
3. **Un media type por operación:** entendemos que el media type define la representación y no la operación, así que no pensamos usarlo (por ejemplo, un `item-status.v1+json` para activar o desactivar). La única excepción sería el flujo de recuperación de contraseña que validamos en clase: `POST {api}/users` con `password-recovery.v1+json` y `{ "email": "..." }`. ¿Ese caso está bien, o conviene otra forma (por ejemplo, `PATCH {api}/users/7` blanqueando la contraseña)?
4. **Raíz:** ¿le damos un media type propio (`vnd.botecito.root.v1+json`) o alcanza con `application/json`?
````

---

## Consulta 6 — Cambiar la contraseña estando logueado

````markdown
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
