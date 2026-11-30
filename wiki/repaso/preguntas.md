# Preguntas de repaso

Preguntas recuperables por tema. Mantener las respuestas separadas o plegadas cuando eso ayude a practicar recuperación activa.

## API REST y HATEOAS

1. ¿Qué devuelve un `POST` exitoso que crea un recurso, y en qué header va la URL nueva?
   <details><summary>Respuesta</summary>`201 Created` con `Location: /recurso/{id}` [P02, p. 7].</details>
2. ¿Por qué la cátedra prefiere el header `Link` sobre un objeto `pagination` en el body?
   <details><summary>Respuesta</summary>La paginación es metadata de transporte; el body queda como un array limpio del recurso y se usa un estándar (RFC 8288) [P02, p. 14].</details>
3. Un request con token válido recibe `403`. ¿Conviene refrescar el token?
   <details><summary>Respuesta</summary>No: `403` es un problema de autorización. Solo `401` se resuelve con el refresh token [P02, p. 18].</details>
4. ¿Por qué no se puede autenticar la API con la sesión de Spring?
   <details><summary>Respuesta</summary>Una API REST debe ser stateless [T01, p. 1].</details>

## Jersey

5. ¿En qué posición del `web.xml` va el `filter-mapping` de Jersey y por qué?
   <details><summary>Respuesta</summary>Último, detrás de `OpenEntityManagerInView` y Spring Security, para que estos se apliquen primero [T01, p. 3].</details>

## SPA y performance

6. ¿Qué cuatro técnicas de carga exige la final?
   <details><summary>Respuesta</summary>Lazy loading, minificación, cache busting + cache incondicional y cache condicional [E03, p. 2].</details>
7. ¿Por qué el cache incondicional necesita file revving?
   <details><summary>Respuesta</summary>Sin cambiar el nombre del archivo, el browser nunca pediría la versión nueva; el hash en el nombre fuerza la descarga cuando cambia el contenido [P01, p. 24].</details>

## Build

8. ¿Qué problema aparece si mapeás todo 404 a `index.html` para soportar el routing del SPA?
   <details><summary>Respuesta</summary>Los 404 reales de la API también devuelven HTML en lugar de JSON [P03, p. 12].</details>
9. ¿Cómo se garantiza que Maven construya el frontend antes que `webapp`?
   <details><summary>Respuesta</summary>Declarando `frontend` como dependencia de `webapp` con `scope=provided` y `type=pom` [P03, p. 11].</details>

## Entrega

10. Nombrá tres causas de reprobación sin recuperatorio en la final.
    <details><summary>Respuesta</summary>No presentarse a la demo, un hash posterior al inicio del examen o inconsistente, incumplir los requerimientos técnicos, o una API que no sigue REST/HATEOAS [E03, p. 3–4].</details>

## Finales anteriores

11. ¿Por qué `/books/bestRated` no es un recurso válido?
    <details><summary>Respuesta</summary>Es un filtro u orden sobre la colección `/books`; va como query param. Si fuera un recurso, tendría sentido un `POST /books/bestRated` [X07].</details>
12. Un access token vence. ¿Qué hace la SPA para no sumar latencia?
    <details><summary>Respuesta</summary>Reintenta el mismo request con el refresh token, en lugar de hacer un request dedicado de refresh [X01].</details>
13. ¿Qué cache corresponde a una imagen de usuario editable servida desde la base con URL fija?
    <details><summary>Respuesta</summary>Cache condicional con `ETag`, o cambiar la URL cuando cambia el contenido; el cache incondicional impediría ver la versión nueva [X06] [X02].</details>
