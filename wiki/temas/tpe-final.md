# TPE Final: Jersey + SPA

Fuente principal: [E03]. Contexto de iteraciones previas: [E01], [E02].

## Evolución del trabajo práctico

| Entrega | Capa web | Persistencia | Fuente |
|---|---|---|---|
| TPE1 | Spring Web MVC + JSP/JSTL (sin código Java en vistas) | JDBC | [E01, p. 1] |
| TPE2 | Spring Web MVC + JSP/JSTL | JPA + Hibernate, sin pérdida de datos | [E02, p. 1] |
| Final | SPA (AngularJS o equivalente) contra API REST con Jersey | Hibernate como proveedor JPA | [E03, p. 1] |

El TPE1 exigía además niveles de acceso, internacionalización, logging, mailing, queries no triviales y manejo de imágenes [E01, p. 1–2]. Esa funcionalidad sigue existiendo: la final reemplaza la capa web "sin pérdida de funcionalidad ni información" [E03, p. 2].

## Objetivo

Iterar sobre la misma aplicación y dejarla productiva en el servidor de la cátedra sin pérdida de datos desde la segunda entrega [E03, p. 1]. No se pide funcionalidad nueva salvo que la corrección del TP2 haya marcado faltantes [E03, p. 2].

## Requisitos técnicos

- Arquitectura según Domain Driven Design, con inyección de dependencias vía Spring [E03, p. 1].
- Tests unitarios con cobertura suficiente en backend **y** frontend [E03, p. 1].
- Frontend exclusivamente SPA contra una API REST hecha con Jersey; **prohibido** usar vistas o controllers de Spring [E03, p. 1].
- Seguridad con Spring Security [E03, p. 1].
- Hibernate como proveedor de JPA y PostgreSQL como base [E03, p. 1].
- Maven: `mvn package` alcanza para reproducir el WAR completo [E03, p. 1]; ver [build unificado](build-frontend-maven.md).
- Versionado en el repositorio git provisto por la cátedra [E03, p. 1].

## Optimización de carga obligatoria

La aplicación debe usar las técnicas vistas en clase [E03, p. 2]:

- lazy loading
- minificación
- cache busting + cache incondicional
- cache condicional

Detalle en [SPA y performance](spa-y-performance.md).

## Entrega

- Todo el código en el repo de la cátedra, sin archivos innecesarios (configuración de IDE, dependencias, artefactos generados por Maven) [E03, p. 2].
- `mvn clean package` produce un WAR que, deployado con una base PostgreSQL con permisos, genera todas las tablas necesarias [E03, p. 2].
- La aplicación funcionando en el servidor de la cátedra [E03, p. 2].
- Si hay autenticación: `README.md` con credenciales de al menos un usuario por cada nivel de acceso [E03, p. 2].
- Email a la cátedra con el hash del commit deployado antes del horario del final, más una demo online [E03, p. 3].

## Evaluación

| Criterio | Penalización máxima | Fuente |
|---|---|---|
| Unit testing (incluida la lógica client-side) | 1 punto | [E03, p. 3] |
| Forma de entrega | 1 punto | [E03, p. 3] |
| Funcionalidad y usabilidad | 4 puntos | [E03, p. 3] |
| Arquitectura e implementación (DDD, capas, Effective Java) | 4 puntos | [E03, p. 3] |
| Pérdida de información | 2 puntos | [E03, p. 3] |
| Cada corrección de entregas anteriores no resuelta | 1 punto | [E03, p. 3] |

La cátedra audita código, commits y contribuciones individuales, y puede evaluar individualmente [E03, p. 3].

## Errores no recuperables

Reprobación sin recuperatorio si [E03, p. 3–4]:

- no se presentan a la demo;
- el hash es de un commit posterior al inicio del examen;
- el hash es inconsistente;
- no se cumplen los requerimientos técnicos;
- la API no sigue los lineamientos REST / HATEOAS vistos en clase ([API REST y HATEOAS](api-rest-hateoas.md)).

## Bibliografía recomendada

*Effective Java* (3.ª ed., Bloch) y *Domain Driven Design* (Evans) [E03, p. 4].

## Relacionado

- [Correcciones de finales anteriores](correcciones-finales-anteriores.md)
- [Feedback del grupo 9](feedback-grupo-9.md)
- [Errores frecuentes señalados por la cátedra](errores-frecuentes-catedra.md)
- [Jersey](jersey.md)
