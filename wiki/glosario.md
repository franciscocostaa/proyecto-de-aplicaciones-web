# Glosario

Definiciones breves y enlaces al apunte donde se desarrolla cada término. Toda definición específica de la materia debe incluir una cita trazable.

| Término | Definición | Apunte |
|---|---|---|
| Cache busting / file revving | Agregar un hash al nombre del archivo para que cada versión nueva se descargue y las anteriores puedan cachearse sin límite [P01, p. 24]. | [SPA y performance](temas/spa-y-performance.md) |
| Cache incondicional | El browser reutiliza el recurso sin consultar al servidor (`Cache-Control: public, max-age=N, immutable`) [P01, p. 27]. | [SPA y performance](temas/spa-y-performance.md) |
| Cache condicional | El browser revalida con el servidor antes de reutilizar el recurso [P01, p. 23]. Mecánica (ETag/304): conocimiento general. | [SPA y performance](temas/spa-y-performance.md) |
| ES Modules | Módulos estándar de JS (`import`/`export`) con estructura estática que habilita tree-shaking [P01, p. 7]. | [SPA y performance](temas/spa-y-performance.md) |
| `forwardOn404` | Parámetro del filtro de Jersey que pasa al siguiente filtro lo que Jersey no resuelve [T01, p. 2]. | [Jersey](temas/jersey.md) |
| `frontend-maven-plugin` | Plugin de Maven que instala Node/npm y corre el build del frontend dentro de `mvn package` [P03, p. 7]. | [Build](temas/build-frontend-maven.md) |
| HATEOAS | Hypermedia as the Engine of Application State: el servidor incluye links a las acciones y recursos relacionados, y el cliente no hardcodea URLs [P02, p. 10]. | [API REST y HATEOAS](temas/api-rest-hateoas.md) |
| Header `Link` | Header estándar (RFC 8288) que lleva los links de paginación (`prev`, `next`, `last`) fuera del body [P02, p. 14]. | [API REST y HATEOAS](temas/api-rest-hateoas.md) |
| Jersey | Implementación de JAX-RS que reemplaza a Spring Web MVC en la capa de controllers de la final [T01, p. 1]. | [Jersey](temas/jersey.md) |
| JWT | Token firmado enviado por header; el esquema recomendado para autenticar la API stateless del TP [T01, p. 1]. | [API REST y HATEOAS](temas/api-rest-hateoas.md) |
| URN (uso de la cátedra) | Identificador único y estable de un recurso. Cada recurso vive en un solo path, que no depende de quién hace el request [X04] [X08]. | [Correcciones de finales anteriores](temas/correcciones-finales-anteriores.md) |
| Minificación | Reducir JS y CSS eliminando comentarios y espacios y acortando identificadores [P01, p. 25]. | [SPA y performance](temas/spa-y-performance.md) |
| Refresh token | Token que se usa ante un `401` para obtener un nuevo par de tokens [P02, p. 18]. | [API REST y HATEOAS](temas/api-rest-hateoas.md) |
| SPA | Single Page Application: cliente grueso que maneja la interacción sin recargar la página [P01, p. 2]. | [SPA y performance](temas/spa-y-performance.md) |
