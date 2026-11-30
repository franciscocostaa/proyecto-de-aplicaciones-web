# API REST y HATEOAS

Fuentes: [P02] (ejemplo guía: Pet Store API), [T01, p. 1]. Que la API no siga estos lineamientos es un error no recuperable en la final [E03, p. 4].

## Principios REST

1. **URLs que nombran recursos, no acciones.** El verbo lo aporta el método HTTP: `GET /pets?status=available` en lugar de `GET /pet/findByStatus` [P02, p. 3].
2. **Colecciones en plural y jerarquía clara**: `/recurso/{id}/sub-recurso` expresa pertenencia y vuelve predecibles las URLs [P02, p. 5].
3. **Cada método con su semántica** [P02, p. 7]:

| Método | Uso | Respuesta típica |
|---|---|---|
| GET | lectura; safe, idempotente, cacheable | 200 |
| POST | crea; no idempotente | 201 + `Location` |
| PUT | reemplaza el recurso completo; idempotente | 200/204 |
| PATCH | actualización parcial | 200/204 |
| DELETE | elimina | 204 sin cuerpo |

Tunelizar todo por POST pierde caché, idempotencia y semántica [P02, p. 7].

4. **Códigos de estado semánticos.** Nada de `200 OK` con `{"success": false}`: un recurso inexistente es `404` con un body de error tipo `{"code": "PET_NOT_FOUND"}` [P02, p. 9].

Filtros como query params sobre la colección; el ID del recurso siempre en la URL [P02, p. 19].

## HATEOAS

El servidor indica qué puede hacer el cliente a continuación; el cliente no hardcodea URLs [P02, p. 10].

- Cada recurso expone `_links` (`self`, relaciones como `images`). Si la URL cambia, el cliente sigue funcionando porque solo navega links [P02, p. 12].
- `OPTIONS /pets/10` permite descubrir los métodos admitidos (`Allow: GET, PUT, PATCH, DELETE`) [P02, p. 12].
- Navegación encadenada: colección → recurso → sub-colección → link al padre o a recursos relacionados [P02, p. 15].
- Los archivos binarios se modelan como sub-recursos navegables (`GET /pets/{id}/images/{imageId}` devuelve `image/*`) en lugar de campos con URLs sueltas [P02, p. 19].

## Paginación

La paginación es metadata de transporte, no del dominio: el body es un array limpio y la navegación va en el header `Link` (RFC 8288), como en la API de GitHub [P02, p. 14].

```http
GET /pets?page=2 → 200 OK
Link: </pets?page=1>; rel="prev", </pets?page=3>; rel="next", </pets?page=5>; rel="last"
X-Total-Count: 98
```

Si no aparece `rel="next"`, no hay más páginas [P02, p. 14].

## Content types y versionado

En clase se recomendó definir y documentar content-types propios, lo que facilita versionar la API [T01, p. 1]. La API de GitHub se cita como referencia para todos estos problemas [T01, p. 1].

## Autenticación stateless

Una API REST debe ser stateless; autenticar con sesión o cookies no es válido [T01, p. 1]. Alternativas: token en header sobre HTTPS (JWT, recomendado para el TP; el servidor de la materia no tiene HTTPS y eso no afecta la evaluación) o firma HMAC del request [T01, p. 1].

Flujo propuesto en [P02, p. 17–18]:

1. Primer request con `Authorization: Basic base64(user:pass)` a cualquier endpoint. No existe una URL `/login`.
2. La respuesta trae `X-Access-Token` y `X-Refresh-Token` en headers; el body solo contiene el recurso.
3. Requests siguientes con `Authorization: Bearer <accessToken>`.
4. `401` (token vencido o inválido) → reintentar con `Bearer <refreshToken>`, que rota ambos tokens.
5. `403` → falta de permisos; refrescar no sirve.

En finales anteriores se penalizó:

- refrescar con un request dedicado en lugar de reintentar el request que falló;
- devolver el refresh token en todas las respuestas, lo que expone a replay (**error grave**);
- responder el login con el header `Authorization`, que es de request [X01] [X08].

> Conflicto: [P01, p. 26] menciona como opción que `/login` devuelva la información de login en el body, mientras [P02, p. 16–17] pide no tener `/login`. Ver [dudas y conflictos](../dudas-y-conflictos.md).

Header de autorización vs cookies: localStorage es vulnerable a XSS; las cookies agregan overhead porque viajan en todos los requests, incluidos los assets [P01, p. 26].

## Relacionado

- [Correcciones de finales anteriores](correcciones-finales-anteriores.md): lista de violaciones REST que ya se penalizaron.
- [Jersey](jersey.md)
- [TPE Final](tpe-final.md)
