# Errores frecuentes señalados por la cátedra

Síntesis de los errores recurrentes marcados en las devoluciones del TP1 [D01] y del TP2 [D02] a los 14 grupos.

## Separación de capas y responsabilidades

- **Lógica de negocio en controllers** (orquestar creación de entidades relacionadas, decidir reglas de dominio, prefetch de entidades). Debe vivir en la capa de servicios, detrás de un Façade. Al menos 11 grupos en TP1 y varios siguen en TP2. Error conceptual grave. [D01, p. 3] [D01, p. 20] [D02, p. 14]
- **Orquestar varios services desde el controller.** Cada service abre su propia transacción y el conjunto pierde atomicidad ante fallo parcial; encapsular en un único método de servicio. Varios grupos. Error conceptual grave. [D01, p. 11] [D01, p. 17]
- **Controller que busca primero la entidad y después ejecuta la acción** (dos llamadas al service). Llamar directamente a la acción de negocio y que esta lance una excepción de dominio si no encuentra la entidad. Varios grupos en TP2. [D02, p. 10] [D02, p. 20]
- **Controllers que reconstruyen datos relacionados** con consultas aparte (mapas de imágenes, ratings por id). Esos datos deberían venir navegando la entidad. Varios grupos. [D02, p. 3] [D01, p. 6]
- **La capa web accede directamente a DAOs o a la base** (DAO usado desde la config de seguridad o un filtro, SQL en `WebConfig`, `spring-jdbc` en webapp). Respetar el modelo de capas jerárquicas. Varios grupos. Error conceptual grave. [D01, p. 9] [D01, p. 19] [D01, p. 28]
- **Services que inyectan DAOs de otras entidades.** Cada service usa solo el DAO de su entidad y depende de otros services para el resto. Al menos 6 grupos en TP1; persiste en TP2. [D01, p. 10] [D01, p. 23] [D02, p. 7]
- **El service decide a dónde redirigir.** La navegación es decisión del controller. Algunos grupos. [D01, p. 29]
- **Ubicación incorrecta de clases**: modelos de dominio definidos en el módulo de interfaces de servicios, recursos de mail repartidos o duplicados entre webapp y services. Algunos grupos. [D01, p. 19] [D01, p. 4] [D02, p. 3]
- **Logging de eventos de negocio en controllers.** Loguear acciones de negocio (creaciones, not found) en la capa de servicios. Algunos grupos en TP2. [D02, p. 12] [D02, p. 20]

## Seguridad: autorización declarativa

- **Chequeos manuales de rol, login o permisos en controllers** (`hasRole`, `isAdmin()`, redirigir a login a mano, `if` que devuelve 403). Todo control de acceso va en Spring Security. Al menos 11 grupos en TP1 y varios lo arrastran al TP2. Error conceptual grave / error grave. [D01, p. 13] [D01, p. 16] [D02, p. 2]
- **Validar ownership a mano dentro de services o DAOs** sin pasar por la capa de seguridad (`@PreAuthorize`/`PermissionEvaluator` o reglas en la config). La programación defensiva en el service es deseable, pero el acceso se restringe antes, a la entrada. Varios grupos. Error conceptual grave. [D01, p. 5] [D01, p. 21] [D02, p. 23]
- **Filter chain abierto (`anyRequest().permitAll()`) confiando en anotaciones por método**, o mezcla de `@PreAuthorize` con reglas en la config. Centralizar las reglas en la configuración de seguridad y seguir una sola convención. Varios grupos. [D01, p. 11] [D01, p. 29]
- **Reglas de acceso mal expresadas en la config**: parsear la URI a mano dentro de `access(...)` o pasar a `@PreAuthorize` creyendo que `access()` no soporta SpEL. Usar `WebExpressionAuthorizationManager` con SpEL y agrupar por regla, no por prefijo. Algunos grupos en TP2. [D02, p. 14] [D02, p. 23]
- **Seguridad repartida e inconsistente** (lógica de autorización duplicada entre capas, POST menos protegido que su GET). Una sola fuente de verdad. Algunos grupos. [D01, p. 26] [D02, p. 21]
- **Endpoints públicos que asumen un usuario autenticado** y fallan con error en vez de denegar. Algunos grupos. [D01, p. 14]
- **Obtener el usuario autenticado con casts o reflection repetidos en cada controller.** Usar `@AuthenticationPrincipal` o un `@ModelAttribute` en un `@ControllerAdvice` global. Varios grupos. [D01, p. 11] [D01, p. 26] [D01, p. 30]
- **Recursos estáticos con `permitAll()`** en lugar de excluirlos con `web.ignoring()`. Algunos grupos. [D01, p. 17] [D01, p. 29]

## Seguridad: vulnerabilidades y datos sensibles

- **Clave de remember-me hardcodeada, débil o ausente.** Debe venir de configuración externa y ser robusta; el remember-me es requisito. Al menos 7 grupos en TP1. Error grave. [D01, p. 5] [D01, p. 18] [D01, p. 26]
- **XSS por no escapar salida en JSP** (texto y atributos como `title` o `value`). Usar `<c:out>`/`fn:escapeXml` en todo valor del usuario. Varios grupos, también en TP2. Error conceptual grave. [D01, p. 11] [D01, p. 13] [D02, p. 9]
- **Búsquedas `LIKE` sin escapar `%` y `_`.** Al menos 6 grupos entre ambas entregas. [D01, p. 14] [D01, p. 28] [D02, p. 16]
- **URL base de los mails calculada desde el request** (riesgo de host header injection). Debe ser una property de la app. Varios grupos. [D01, p. 6] [D01, p. 14]
- **Password en `toString()` de `User`** (o Lombok sin excluir el campo); el hash termina en logs. Varios grupos. [D01, p. 7] [D01, p. 12]
- **Exponer información sensible**: mensaje crudo de excepción en la vista de error, registro que revela si un email existe. Algunos grupos. [D01, p. 12] [D02, p. 6]
- **Acciones que no validan al usuario autenticado** (tokens en links que ignoran la sesión, usar recursos ajenos conociendo el ID, ban que solo impide el login, roles que no se actualizan sin relogueo). Varios grupos. [D01, p. 2] [D01, p. 4] [D01, p. 16]
- **Login programático sin invalidar la sesión previa.** Algunos grupos. [D01, p. 5]

## Persistencia: consultas y rendimiento

- **Consultas N+1** (traer IDs y luego un `findById` por elemento, consultas dentro de loops). Resolver con una sola consulta con `JOIN`/`JOIN FETCH` o `WHERE id IN (...)`, o con bulk updates. Al menos 10 grupos en TP1 y 5 en TP2. Error conceptual grave. [D01, p. 2] [D01, p. 6] [D02, p. 18]
- **Filtrar u ordenar en memoria** lo que debería resolver la base (`WHERE`, `ORDER BY`), incluso trayendo listas de `Integer.MAX_VALUE` para un `anyMatch`. Varios grupos. Error conceptual grave / error grave. [D01, p. 2] [D01, p. 29] [D02, p. 3]
- **Paginar en memoria** (`subList`, overfetching, catálogo completo). Paginar en la base con `LIMIT`/`OFFSET` y el modelo de 1+1 queries visto en clase. Varios grupos en ambas entregas. Error conceptual grave / error grave. [D01, p. 17] [D01, p. 23] [D02, p. 14]
- **Contar trayendo la lista y llamando a `.size()`.** Usar `COUNT` (o `COUNT(DISTINCT ...)` en JPQL). Varios grupos. [D01, p. 25] [D02, p. 17] [D02, p. 22]
- **Métodos de DAO que devuelven listas de cardinalidad incierta sin paginar.** Algunos grupos. [D02, p. 18]
- **Romper la exclusividad de tabla por DAO** (un DAO escribe o borra en tablas de otra entidad). Cada tabla tiene un único DAO dueño. Al menos 6 grupos; en un caso se arrastró al TP2. Error conceptual grave. [D01, p. 3] [D01, p. 12] [D02, p. 2]
- **Escrituras redundantes o innecesarias** (actualizar el locale del usuario en cada request sin chequear cambios). Algunos grupos. [D01, p. 17]

## Persistencia: JPA e Hibernate

- **Migración a JPA solo de nombre**: queries nativas con parámetros posicionales y mapeo manual, o entidades mapeadas que nadie usa. Adoptar el modelo ORM (persistence context, JPQL, cascadas). Algunos grupos. [D02, p. 7] [D02, p. 8]
- **Relaciones modeladas como IDs opacos** (`Long`/`UUID`) en vez de `@ManyToOne`/`@OneToMany`. Obliga a re-buscar entidades y a hacer joins a mano. Varios grupos. Error grave. [D02, p. 5] [D02, p. 8] [D01, p. 6]
- **Fetch type sin decisión explícita** (`EAGER` por defecto en `@ManyToOne`/`@OneToOne` o explícito sin justificación). Declarar `LAZY` explícitamente. Varios grupos en TP2. [D02, p. 4] [D02, p. 8] [D02, p. 19]
- **Blobs `byte[]` dentro de entidades normales**, cargados junto con la entidad o vía `JOIN FETCH` en listados. Separar el binario para no traerlo cuando solo hace falta metadata. Algunos grupos. [D02, p. 3] [D02, p. 21]
- **Manipular colecciones `@ManyToMany` grandes** (`contains/add/remove`) para operaciones puntuales, cargándolas completas. Algunos grupos. [D02, p. 22]
- **Pasar entidades JPA a métodos `@Async`** y navegar relaciones lazy fuera de la transacción (riesgo de `LazyInitializationException`). Convertir a datos planos antes. Algunos grupos. [D02, p. 21]
- **Importar APIs propias de Hibernate** (`HibernateProxy`) acoplándose a la implementación; `@Formula` se tolera por no tener equivalente JPA. Algunos grupos. [D02, p. 1]
- **`show_sql`, `format_sql` mal prefijado o `mail.debug` activos en producción.** Varios grupos en TP2; un grupo tuvo que re-deployar. [D02, p. 11] [D02, p. 12] [D02, p. 21]

## Transacciones y concurrencia

- **Métodos de escritura sin `@Transactional`** (incluye borrados en cascada con varios `DELETE` sin transacción). Riesgo de dejar la base inconsistente. Varios grupos. Error grave en el caso de cascadas. [D01, p. 12] [D01, p. 23] [D01, p. 27]
- **Lecturas sin `@Transactional(readOnly = true)`.** Al menos 5 grupos en TP1 y varios en TP2. [D01, p. 6] [D01, p. 12] [D02, p. 17]
- **Combinar `readOnly` a nivel de clase con `@Transactional` por método** es válido, pero las llamadas internas ignoran la anotación. Advertencia menor. [D02, p. 20]
- **Sincronización manual** (`getSessionMutex`) o estructuras en memoria que crecen sin límite (rate limiter por IP). En una app web Java no se sincroniza a mano. Algunos grupos. Error conceptual grave. [D01, p. 10] [D01, p. 14]
- **Upsert como UPDATE-then-INSERT en la aplicación** (race condition TOCTOU). Usar `INSERT ... ON CONFLICT` o `SELECT ... FOR UPDATE`. Algunos grupos. [D01, p. 27]
- **`ThreadPoolTaskExecutor` sin `setWaitForTasksToCompleteOnShutdown` ni `setRejectedExecutionHandler`.** Varios grupos. [D01, p. 3] [D01, p. 29]

## Validación, forms y manejo de errores

- **Validaciones manuales en controllers** (trim, parseo de enums, comparación de contraseñas, límites de paginación). Usar forms con Bean Validation y custom validators; la normalización va en los getters del form. Al menos 8 grupos en TP1; persiste en TP2. Error conceptual grave. [D01, p. 3] [D01, p. 14] [D02, p. 14]
- **Parámetros recibidos como `String` y parseados a mano.** Declarar el tipo adecuado y dejar que Spring convierta; un valor inválido es un 400. Varios grupos, repetido en TP2. [D01, p. 9] [D01, p. 29] [D02, p. 23]
- **Forms de POST sin `@Valid`**, dejando sus constraints sin aplicar. Algunos grupos. [D02, p. 8]
- **Errores identificados por strings mágicos** en el mensaje de la excepción o en keys del request. Usar excepciones tipadas que lleven los datos necesarios. Varios grupos. Error conceptual grave. [D01, p. 10] [D01, p. 29] [D02, p. 18]
- **Usar `IllegalArgumentException`/`IllegalStateException` del JDK como excepciones de negocio** y decidir el status HTTP con `instanceof` en el controller. Lanzar excepciones de dominio y mapearlas en un handler central. Varios grupos. [D01, p. 6] [D01, p. 16]
- **Catches inconsistentes o genéricos que tragan excepciones** en el exception handler. Algunos grupos. [D01, p. 26]

## HTTP y semántica de respuestas

- **Status incorrectos**: número de página negativo que da 500 en vez de 400, placeholder con 200 en vez de 404. Varios grupos. [D01, p. 2] [D01, p. 6] [D01, p. 28]
- **Protocolos inventados** (`OK:/landing` con `@ResponseBody`) o `if` por request AJAX en vez de negociar contenido. Usar el protocolo HTTP. Algunos grupos. Error conceptual grave. [D01, p. 14] [D01, p. 19]
- **Navegación por query params en vez de paths** y `@RequestMapping` sin método declarado. Algunos grupos. [D01, p. 24] [D01, p. 20]
- **Query strings armados a mano con `StringBuilder`** (sin URL-encoding). Usar un `<form method="get">` o `<c:url>`/`<c:param>`. Algunos grupos. [D01, p. 7] [D01, p. 21]

## Internacionalización

- **Texto visible hardcodeado** en JSPs, `aria-label`, mensajes de error de controllers o enums sin traducir. Todo texto sale de `messages.properties`. Al menos 9 grupos en TP1 y varios en TP2. [D01, p. 14] [D01, p. 26] [D02, p. 5]
- **Mails en el locale del request y no del destinatario** (`LocaleContextHolder` en contexto async). Error conceptual grave. Varios grupos. [D01, p. 1] [D01, p. 3]
- **Locale elegido por query param** en lugar de `Accept-Language` (con override manual desde la UI si se quiere). Algunos grupos. [D01, p. 25] [D01, p. 28]
- **`messageSource.getMessage(...)` en controllers o services** para labels estáticos que deberían resolverse en la vista. Algunos grupos, repetido en TP2. [D01, p. 28] [D02, p. 24]
- **Formatos sin localizar** (pluralización, horas, precios, fechas). Varios grupos. [D01, p. 5] [D02, p. 17] [D02, p. 22]

## Testing

- **Tests no unitarios**: usar otros métodos de la misma clase bajo test (o de otros DAOs) para el setup o la verificación; tests de services que levantan persistencia. Al menos 6 grupos en TP1; varios en TP2. Error conceptual grave. [D01, p. 4] [D01, p. 8] [D02, p. 7]
- **Testear implementación en vez de comportamiento**: `Mockito.verify`, `doAnswer` o `AtomicReference`/`AtomicBoolean` para capturar invocaciones, reflection para chequear anotaciones. Al menos 7 grupos en TP1; varios en TP2. Error conceptual grave (a veces marcado como error grave o error conceptual). [D01, p. 25] [D01, p. 30] [D02, p. 12]
- **Tests de persistencia que no verifican el estado final de las tablas** (solo assertan el objeto devuelto). Algunos grupos. [D01, p. 23] [D02, p. 10]
- **Tests sin asserts reales** (`assertDoesNotThrow`) o con varios escenarios en un mismo test. Usar `@ParameterizedTest`. Algunos grupos. [D01, p. 13] [D01, p. 21]
- **Código productivo no cubierto por los tests** (consultas solo-Postgres probadas siempre con parámetros nulos en HSQLDB, DAOs bifurcados para tests). Error conceptual grave. Algunos grupos. [D01, p. 6] [D02, p. 7]
- **Cobertura insuficiente** en clases con mucha lógica, requerida por enunciado; una query rota llegó a producción por falta de test. Varios grupos. [D01, p. 4] [D01, p. 12] [D02, p. 2]
- **JUnit 4 y JUnit 5 mezclados.** Error conceptual grave. Algunos grupos. [D01, p. 11] [D01, p. 16]
- **Tests acoplados a la implementación** (tests de vistas que buscan texto, setups enormes en lugar de un mock). Algunos grupos. [D01, p. 30]

## Maven y dependencias

- **Versiones de dependencias o plugins declaradas en POMs hijos** en vez de `dependencyManagement`/`pluginManagement` del padre. Al menos 7 grupos; persiste en TP2. [D01, p. 20] [D01, p. 26] [D02, p. 21]
- **Scopes incorrectos** (`servlet-api` sin `provided`, `mockito` sin `test`, `spring-jdbc` en `compile` cuando solo lo usan los tests). Varios grupos. [D01, p. 5] [D01, p. 20] [D02, p. 11]
- **Dependencias en el módulo equivocado**: depender de la implementación `persistence` en vez de los contratos, `spring-webmvc` en `<dependencies>` del padre, `jackson` en models. Error conceptual. Varios grupos. [D01, p. 17] [D01, p. 26] [D01, p. 28]
- **Versión de Java inconsistente entre POM padre e hijos.** Algunos grupos. [D01, p. 24] [D01, p. 26]

## Repositorio, entrega y configuración

- **El commit entregado no coincide con lo deployado o no compila.** Requerido por enunciado. [D02, p. 2]
- **Deployar durante la demo de otros grupos o entregar tarde**: se penalizó tomando como hora de entrega la del último deploy. [D01, p. 22] [D02, p. 15]
- **Archivos de IDE versionados** (`.idea`, `.vscode`). Varios grupos. [D01, p. 22] [D02, p. 2]
- **Artefactos de build o datos pesados commiteados** (`.war`, `target/`, CSV de 31 MB de scraping). A lo sumo un `.sql` con inserts. Algunos grupos. [D01, p. 18] [D01, p. 28]
- **Código muerto o directorios legacy**; el código viejo está en la historia de git. Varios grupos. [D01, p. 19] [D02, p. 13]
- **Archivos ajenos al proyecto** (PDFs de clases, planes del agente, archivos vacíos). Algunos grupos. [D02, p. 16] [D01, p. 26]
- **Logging excesivo o en DEBUG en producción** (todo INFO a STDOUT, muchos archivos por appender). Error grave. Varios grupos. [D01, p. 10] [D01, p. 13] [D02, p. 10]
- **Migraciones de datos mezcladas con DDL** o ejecutadas desde la config de la app en cada arranque. Algunos grupos. [D01, p. 19] [D01, p. 25]

## Calidad de código (Effective Java)

- **Modelos sin `equals`/`hashCode` por ID.** Rompe `Set`, `Map` y `contains`. Varios grupos. [D01, p. 7] [D01, p. 12] [D01, p. 27]
- **Magic numbers y constantes no aplicadas consistentemente.** Varios grupos; repetido en TP2. [D01, p. 3] [D01, p. 8] [D02, p. 2]
- **Tipos poco precisos**: boxed primitives para columnas `NOT NULL`, campos que deberían ser `final`, nullables leídos con `getLong` que convierte `NULL` en 0. Algunos grupos. [D01, p. 4] [D01, p. 27]
- **Clases y métodos gigantes** (clases de más de 1000 líneas, métodos de más de 150, exception handler de 1379 líneas). Descomponer. Error grave. Varios grupos. [D01, p. 8] [D01, p. 16] [D02, p. 12]
- **Código duplicado o abstracciones innecesarias** (DAOs idénticos, reimplementar remember-me, DTOs que duplican los modelos, filtros y factories sin utilidad). Varios grupos. [D01, p. 10] [D01, p. 28] [D01, p. 30]
- **Nombres atados a detalles de implementación** (un `EmailVerificationTokenService` en vez de `VerificationTokenService`). Algunos grupos. [D01, p. 6]
- **`RowMapper` como lambdas de instancia o duplicados** en lugar de `private static final` reutilizables. Varios grupos. [D01, p. 6] [D01, p. 21]

## Uso de agentes y dominio del propio código

- **No saber explicar cómo funciona la aplicación** en la demo. El uso responsable de un agente exige que alguien entienda, valide y se haga responsable de cada cambio. Varios grupos en ambas entregas. [D01, p. 1] [D01, p. 13] [D02, p. 6]
- **Abuso de agentes sin control** (código innecesario, clases enormes, paquetes que mezclan responsabilidades). Error grave. Algunos grupos. [D01, p. 8] [D01, p. 9] [D02, p. 7]
- **Contexto de agente duplicado** (`CLAUDE.md` y `AGENTS.md`, a veces con contenido distinto). Debe haber uno solo, idealmente `AGENTS.md`. Al menos 4 grupos. [D01, p. 8] [D02, p. 16] [D02, p. 20]
- **`AGENTS.md` en `.gitignore`.** Impide que todo el equipo comparta reglas y contexto. Error grave. [D01, p. 3]
- **Contexto irrelevante, contradictorio o desactualizado** (bibliografía, schema copiado, detalles de UI puntuales, referencias a JDBC tras migrar a JPA). Debe contener reglas accionables y responsabilidades por módulo. Varios grupos. [D01, p. 9] [D02, p. 8] [D02, p. 14]

## UX y demo

- **Tras login o registro no se vuelve a la acción que el usuario intentaba.** Varios grupos. [D01, p. 10] [D01, p. 13] [D01, p. 18]
- **Verificar cuenta o resetear contraseña no deja al usuario logueado** (cuando lo hace, la cátedra lo destaca). Varios grupos. [D02, p. 2] [D02, p. 16] [D02, p. 21]
- **Estados vacíos sin call to action.** Varios grupos. [D01, p. 28] [D02, p. 6] [D02, p. 22]
- **Acciones terminales (eliminar, pausar, banear) sin confirmación.** Varios grupos. [D01, p. 2] [D02, p. 17]
- **Listados sin paginar o con paginación incompleta.** Varios grupos. [D01, p. 15] [D02, p. 7] [D02, p. 16]
- **Errores 500 o 405 durante la demo y funcionalidad a medias expuesta.** Varios grupos. [D01, p. 15] [D02, p. 7] [D02, p. 23]
- **Modales para formularios largos o multi-step.** Varios grupos. [D01, p. 15] [D01, p. 25] [D02, p. 11]
- **URLs rotas por no usar `<c:url>`** (falta el context path). Algunos grupos. [D01, p. 24] [D01, p. 28]
- **Exceso de texto o terminología inconsistente.** Varios grupos. [D01, p. 7] [D01, p. 10] [D02, p. 6]

## Checklist de auditoría para la entrega final

**Capas**
- [ ] Ningún controller o resource contiene lógica de negocio ni orquesta varios services; cada caso de uso es un único método de servicio transaccional. (Extender a los resources de Jersey: inferencia)
- [ ] Los controllers o resources llaman directo a la acción de negocio, que lanza una excepción de dominio si algo no existe.
- [ ] Cada service usa solo el DAO de su entidad; el resto, vía otros services.
- [ ] La capa web no importa DAOs, `spring-jdbc` ni ejecuta SQL.
- [ ] Logs de negocio en services, no en controllers ni resources.

**Seguridad**
- [ ] No hay chequeos de rol, login u ownership en controllers o resources: todo está en la configuración de Spring Security, con una sola convención.
- [ ] Reglas de ownership expresadas con SpEL (`WebExpressionAuthorizationManager`) o con un componente de seguridad único, no duplicadas entre capas.
- [ ] La cadena de filtros niega por defecto; ningún endpoint queda público por omisión.
- [ ] El usuario autenticado se obtiene con `@AuthenticationPrincipal` o un mecanismo central, sin casts ni reflection.
- [ ] Ningún secreto (remember-me key, credenciales, firma de tokens) hardcodeado en el repo. (Firma de tokens para la API REST: inferencia)
- [ ] Búsquedas `LIKE` escapan `%` y `_`.
- [ ] La salida con datos del usuario se escapa en todas las vistas. (En la SPA, evitar inyectar HTML sin sanitizar: inferencia)
- [ ] URL base de mails y links como property de la app, no desde el request.
- [ ] `toString()` no expone passwords ni hashes; los errores no exponen mensajes internos ni revelan si un email existe.

**Persistencia y JPA**
- [ ] No hay consultas dentro de loops: revisar cada `for`/`stream` que llame a un DAO o navegue una relación lazy.
- [ ] Filtros, orden, conteos y paginación se resuelven en la base (`WHERE`, `ORDER BY`, `COUNT`, 1+1 queries); no hay `subList`, `.size()` para contar ni `Integer.MAX_VALUE`.
- [ ] Todo método de DAO que devuelve listas de cardinalidad abierta está paginado.
- [ ] Cada tabla tiene un único DAO dueño.
- [ ] Relaciones mapeadas con `@ManyToOne`/`@OneToMany`, no como IDs sueltos.
- [ ] Cada asociación declara `fetch = FetchType.LAZY` explícitamente o tiene un motivo documentado para no hacerlo.
- [ ] Los binarios (imágenes, comprobantes) no se cargan junto con la entidad principal.
- [ ] Ninguna entidad JPA cruza a un método `@Async`.
- [ ] Sin imports de `org.hibernate.*` salvo `@Formula` justificado.
- [ ] `show_sql`, `format_sql` y `mail.debug` apagados en producción; logs sin DEBUG ni INFO masivo a STDOUT.

**Transacciones**
- [ ] Toda escritura es `@Transactional`; toda lectura es `@Transactional(readOnly = true)`; ojo con llamadas internas.
- [ ] Sin sincronización manual ni estructuras en memoria que crecen sin límite.

**Validación, errores y HTTP**
- [ ] Toda entrada se valida con Bean Validation (`@Valid` presente) y custom validators; sin `trim`/parseos a mano en controllers o resources.
- [ ] Parámetros con su tipo real (números, enums), no `String` parseado.
- [ ] Excepciones de dominio propias mapeadas en un handler central; sin `IllegalArgumentException` como regla de negocio ni strings mágicos.
- [ ] Status HTTP correctos (400 por entrada inválida, 404 por recurso inexistente, nunca 500 por input del usuario). (Aplicado a cada endpoint de la API REST: inferencia)
- [ ] Recursos identificados por path, no por query params; métodos HTTP declarados en cada endpoint. (inferencia, en el marco REST/HATEOAS del final)

**i18n**
- [ ] Ningún texto visible, `aria-label`, enum o mensaje de error hardcodeado.
- [ ] Mails en el idioma del destinatario.
- [ ] Locale tomado de `Accept-Language`. (La API REST debe respetarlo en las respuestas con texto: inferencia)
- [ ] Fechas, horas, precios y plurales formateados según el locale.

**Testing**
- [ ] Cada test prueba un solo método de la clase bajo test; el setup y la verificación de persistencia se hacen con SQL directo (p. ej. `JdbcTemplate` en scope test), no con otros métodos del DAO.
- [ ] Ningún `verify`, `doAnswer`, `ArgumentCaptor` usado para verificar, `AtomicReference`/`AtomicBoolean` ni reflection para chequear implementación.
- [ ] Los tests de persistencia verifican el estado de las tablas.
- [ ] Todo test tiene asserts sobre comportamiento; casos múltiples con `@ParameterizedTest`.
- [ ] Los tests ejecutan el código productivo real (sin ramas solo-HSQLDB).
- [ ] Clases con más lógica cubiertas, incluidas las queries de búsqueda.
- [ ] Una sola versión de JUnit.

**Maven**
- [ ] Todas las versiones y plugins centralizados en el POM padre; sin versiones en hijos.
- [ ] Scopes correctos (`provided`, `test`, `runtime`); cada módulo solo con las dependencias que usa; services depende de contratos de persistencia.
- [ ] Misma versión de Java en todos los módulos.

**Repositorio y entrega**
- [ ] El commit entregado compila y es exactamente el deployado.
- [ ] Sin `.idea`, `.vscode`, `target/`, `.war`, datos pesados, PDFs, planes del agente, archivos vacíos ni código muerto.
- [ ] Deploy final hecho dentro del plazo y nunca durante la demo de otros grupos.
- [ ] Commits con autoría real de cada integrante y aportes repartidos. (inferencia)

**Calidad de código**
- [ ] Modelos con `equals`/`hashCode` por ID; campos `final` y primitivos donde corresponda.
- [ ] Sin magic numbers; constantes aplicadas en todos los usos.
- [ ] Sin clases gigantes ni métodos largos; sin código duplicado ni abstracciones que no aporten.

**Agentes y defensa**
- [ ] Cada integrante puede explicar cualquier feature, su capa y sus decisiones. (Que la auditoría sea individual: inferencia)
- [ ] Un único `AGENTS.md` versionado, breve, con reglas accionables y actualizado al stack final.

**UX**
- [ ] Tras login o registro se vuelve a la acción pendiente; verificar o resetear deja logueado.
- [ ] Estados vacíos con CTA, acciones destructivas con confirmación, todos los listados paginados.
- [ ] Recorrer la demo completa en el entorno deployado sin errores 4xx/5xx inesperados.
