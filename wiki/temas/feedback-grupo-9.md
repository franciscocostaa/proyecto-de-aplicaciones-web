# Feedback del grupo 9

Devoluciones de la cátedra al grupo 9 (`paw-2026a-09`). Notas: TP1 = 3 [D01, p. 20]; TP2 = 5, promedio 4 [D02, p. 17].

En la final, cada corrección no resuelta descuenta hasta 1 punto [E03, p. 3], y se espera resolver todo lo relevado en la primera entrega [E03, p. 2]. La cátedra consideró corregidos todos los comentarios del TP1 al evaluar el TP2 [D02, p. 16].

## Pendientes del TP2 (prioridad para la final)

### Demo y UX

- [ ] El link del mail de verificación no autocompleta el código [D02, p. 15].
- [ ] Se ofrecen fechas y horarios sin opción de compra [D02, p. 15].
- [ ] El botón de comprar está habilitado aunque la obra no tenga link de compra; el error aparece recién al hacer click [D02, p. 15].
- [ ] "Compartir por mail" pide el nombre aunque el usuario ya está logueado [D02, p. 16].
- [ ] Superposición entre botones y texto de la reseña [D02, p. 16].
- [ ] Modal translúcido en los filtros de la barra de búsqueda [D02, p. 16].
- [ ] `%` sin escapar en las búsquedas de carteleras y obras [D02, p. 16].
- [ ] Error 500 al aprobar una productora desde el panel admin [D02, p. 16].
- [ ] La lista de denuncias rompe la UI con textos largos [D02, p. 16].
- [ ] "Mis peticiones" sin paginación ni orden; no se encuentran fácilmente las que tienen cambios pendientes [D02, p. 16].
- [ ] Template de mail dice "contrasena" en lugar de "contraseña" [D02, p. 16].
- [ ] Cambiar la contraseña desloguea al usuario [D02, p. 16].
- [ ] Se muestra "quitar miembro" en el panel de productora sin permisos para usarlo [D02, p. 16].

### Código

- [ ] `spring-jdbc` en scope `compile`; solo se usa en tests, debe ser `test` [D02, p. 16].
- [ ] PDFs de clases y planes del agente en la raíz del repo [D02, p. 16].
- [ ] `CLAUDE.md` y `AGENTS.md` duplicados y con contenido distinto [D02, p. 16].
- [ ] Falta `@Transactional(readOnly = true)` en `GenreServiceImpl` [D02, p. 17].
- [ ] `countSearch` cuenta trayendo todos los IDs a memoria; usar `COUNT` en la base [D02, p. 17].
- [ ] `countSearchTheaters` trae todos los nombres y hace `.size()`; usar `COUNT(DISTINCT p.theater)` en JPQL [D02, p. 17].

Positivo: explicaron bien sus features; marcar la obra como vista al reseñar fue bien recibido [D02, p. 15–16]. La entrega fue tardía (19:02) [D02, p. 15].

## Observaciones del TP1 (verificar que no reaparezcan con Jersey)

Corregidas según [D02, p. 16], pero la migración a Jersey + SPA puede reintroducirlas.

### Demo

- Botón de crear cuenta mal estilado en el modal de login/register; no se puede pegar el código de verificación; después de registrarse por interceptación vuelve a la home en lugar de a la acción original; mensajes inconsistentes para obras sin link de compra [D01, p. 18].

### Arquitectura y capas

- Validaciones de acceso manuales en controllers en lugar de seguridad declarativa: **error conceptual grave** [D01, p. 18].
- Lógica de negocio en controllers: **error conceptual grave** [D01, p. 18].
- Validación de formularios en controllers en vez de Bean Validation: **error grave** [D01, p. 18]. Con Jersey, aplica a los DTOs de entrada (inferencia).
- Sanitización de inputs (`trim()`, `normalize()`) en controllers; debe ir en los forms [D01, p. 18].
- Procesamiento de imágenes y bits en `PlayPetitionController` [D01, p. 18].
- Bifurcaciones AJAX/no AJAX con headers en lugar de negociación de contenido HTTP correcta [D01, p. 19]. Con Jersey se resuelve con `@Produces` y media types (inferencia).
- Servicios que llaman a varios DAOs; un servicio debe depender del DAO de su entidad y de otros servicios [D01, p. 19].
- `new User(...)` en el servicio en lugar de usar lo que devuelve el DAO [D01, p. 19].
- Modelos de dominio definidos en la capa de interfaces de servicios; packages que no coinciden con el path [D01, p. 19].
- Código muerto [D01, p. 19].

### Persistencia

- Consultas N+1 (`searchSourceObras`, `loadDetails`) [D01, p. 19].
- `searchUsers` sin escapar `%` y `_` [D01, p. 19].
- DAOs que modifican tablas de otras entidades (`ObraDaoImpl.deleteById`) [D01, p. 19].
- Listas armadas como string para `IN` en lugar de parámetros [D01, p. 19].
- SQL y migraciones manuales en `WebConfig`: **error conceptual grave** [D01, p. 19].

### Seguridad

- Faltaba `rememberMe()` en `WebSecurityConfig` [D01, p. 18]. En la final, con API stateless, la sesión persistente se resuelve con refresh token (inferencia a partir de [P02, p. 18]).
- Ruta de 403 configurada en `WebConfig` en lugar de `WebSecurityConfig`; `failureHandler` con lógica de negocio [D01, p. 19].
- "Migración" de contraseñas a BCrypt errónea (`$2a$hola` quedaba en texto plano) [D01, p. 19].

### Tests

- Tests de persistencia no unitarios (validaban una función usando otras del mismo DAO): **error conceptual grave** [D01, p. 19].
- `AtomicBoolean` simulando `Mockito.verify`: **error conceptual grave** [D01, p. 19].

### i18n y repo

- Textos hardcodeados (mensaje de `ResourceNotFoundException`, "Compartir por mail" en `detail.jsp`) [D01, p. 18–19].
- Repo de 32 MB por `scraping/images.csv`; los datos de scraping no van en el código (como mucho, un `.sql`) [D01, p. 18].

## Relacionado

- [Errores frecuentes señalados por la cátedra](errores-frecuentes-catedra.md)
- [TPE Final](tpe-final.md)
