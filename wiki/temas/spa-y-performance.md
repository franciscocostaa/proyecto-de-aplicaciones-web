# SPA y optimización de carga

Fuente: [P01]. Las cuatro técnicas de optimización son obligatorias en la final [E03, p. 2].

## Qué es una SPA

Un cliente que maneja dinámicamente el input del usuario y minimiza la interacción con el backend: se pasa de thin client a thick client [P01, p. 2].

| Ventajas [P01, p. 3] | Desventajas [P01, p. 4] |
|---|---|
| Sin recarga de pantalla | Mucha más lógica en el cliente (validación duplicada cliente/servidor) |
| Separación de responsabilidades | Hay que descargar el framework antes de la primera impresión |
| Lógica en el cliente sin ir al backend | Muchos archivos en paralelo pueden chocar con el límite de descargas del browser |

## Ecosistema JavaScript

- **Módulos:** RequireJS/AMD (carga asíncrona, dependencias resueltas en runtime) [P01, p. 6] vs ES Modules (`import`/`export` estáticos, habilitan tree-shaking) [P01, p. 7–8].
- **Runtimes:** Node.js; Deno y Bun como alternativas [P01, p. 11].
- **Package managers:** npm, yarn, pnpm, deno, bun; registries como npm o JSR [P01, p. 13].
- **Bundlers:** Webpack históricamente; hoy esbuild y Vite orquestan transpilación, minificación y tree-shaking [P01, p. 15].

## React vs Angular

| | React | Angular |
|---|---|---|
| Filosofía | no opinionado, solo vista | muy opinionado, estilo enterprise |
| Router | React Router | Angular Router |
| Build | Vite / Next.js | esbuild |
| UI | Tailwind / shadcn | Angular Material |
| Estado | Remix / Zustand | RxJS |
| Tests | Jest / Vitest | Karma / Vitest |
| i18n | react-i18next | @angular/localize |

Fuente: [P01, p. 17, 20–21]. La clase muestra un gráfico de uso (State of JS) donde React lidera [P01, p. 18]. El enunciado acepta "AngularJS o framework equivalente" [E03, p. 1].

## Routing, i18n y testing

- La URL importa (bookmarks, compartir, refrescar). Los 404 y 403 se manejan mayormente en el cliente; los cambios de vista no hacen requests nuevos al servidor [P01, p. 19].
- i18n: pluralización, interpolación y formatos de fecha, hora y moneda según locale [P01, p. 20].
- Testing: React con Jest + React Testing Library; Angular con Jasmine + Karma o Jest. No hay librería obligatoria [P01, p. 21]. En la final, la lógica client-side debe estar testeada [E03, p. 3].

## Técnicas de carga

### Minificación

Reduce el peso de JS y CSS acortando variables, eliminando comentarios y saltos de línea, y omitiendo `;` cuando se puede. Como efecto secundario ofusca levemente el código [P01, p. 25]. Los bundlers modernos la hacen en el build de producción [P01, p. 15].

### Cache incondicional + cache busting (file revving)

- Cache incondicional: el browser reutiliza el recurso sin consultar al servidor. En Spring se configura con `registry.setCachePeriod()` en los resource handlers o con el header `Cache-Control: public, max-age=<N>, immutable` [P01, p. 27].
- Para aplicarlo a todas las respuestas se puede implementar un filtro propio (`UnconditionalCacheFilter`) registrado en `web.xml` [P01, p. 27].
- File revving (revisión + versionado) agrega un hash al nombre del archivo: si cambia el contenido, cambia el nombre y el browser lo descarga. Es lo que hace seguro el cache incondicional [P01, p. 24]. Los bundlers ya generan nombres como `main.abc123.js` [P03, p. 10].
- El `index.html` no lleva hash, así que no puede tener cache incondicional (inferencia).
- En finales anteriores, file revving sin cache incondicional fue el error más repetido (**error conceptual grave**). También penalizaron que la SPA mande `Cache-Control: no-cache` en sus requests [X07] [X05]. Ver [correcciones de finales anteriores](correcciones-finales-anteriores.md).

### Cache condicional

La clase solo enuncia "condicional vs no condicional" y enlaza material externo [P01, p. 23]. Conocimiento general (no está en el material): el servidor responde con `ETag` o `Last-Modified`; el cliente revalida con `If-None-Match` o `If-Modified-Since` y recibe `304 Not Modified` si nada cambió. En Jersey se resuelve con `Request.evaluatePreconditions(EntityTag)`; en servlets, con `ShallowEtagHeaderFilter` de Spring. Aplica a respuestas de la API y al `index.html`.

Correcciones de finales anteriores piden cache condicional con `ETag` para las imágenes guardadas en la base, y recuerdan que Jersey lo soporta de forma nativa [X02]. Una imagen editable con cache incondicional y URL fija no se actualiza nunca (**error conceptual grave**) [X06].

### Lazy loading

Exigido por [E03, p. 2]; el material incorporado no lo desarrolla. Conocimiento general: dividir el bundle por ruta con `import()` dinámico (React `lazy` + `Suspense`, rutas `loadComponent` en Angular), y cargar imágenes con `loading="lazy"`.

## Relacionado

- [Correcciones de finales anteriores](correcciones-finales-anteriores.md)
- [Build unificado](build-frontend-maven.md)
- [API REST y HATEOAS](api-rest-hateoas.md): autenticación por header en una SPA
