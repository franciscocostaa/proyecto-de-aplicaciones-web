# Jersey (JAX-RS)

Fuente: [T01].

## Por qué

Una SPA obliga a tener una API, lo que también habilita integraciones de terceros y clientes móviles. Achica lo transferido por request, a costa de una descarga inicial más pesada [T01, p. 1]. Jersey reemplaza a Spring Web MVC en los controllers; Spring se sigue usando para todo lo demás (seguridad, persistencia, DI) [T01, p. 1].

## Dependencias

En el pom padre, con `<jersey.version>2.43</jersey.version>` [T01, p. 1–2]:

- `jersey-container-servlet-core`
- `jersey-spring5` (integra los recursos con el contexto de Spring)
- `jersey-server` (excluyendo `javax.validation:validation-api`)
- `jersey-media-moxy` y `jersey-media-jaxb` (JSON)

En `webapp/pom.xml` se declaran las mismas sin versión [T01, p. 2].

> El texto también habla de "3.0-SNAPSHOT compatible con Spring 4", pero las dependencias usan 2.43 + `jersey-spring5`. Registrado en [dudas y conflictos](../dudas-y-conflictos.md). Tu proyecto usa Spring 5.3 y `javax.*`, consistente con la línea 2.x (inferencia).

## web.xml

Se elimina el `DispatcherServlet` y su mapeo, y se agrega Jersey como **filtro** [T01, p. 2–3]:

```xml
<filter>
  <filter-name>jersey</filter-name>
  <filter-class>org.glassfish.jersey.servlet.ServletContainer</filter-class>
  <init-param>
    <param-name>jersey.config.server.provider.packages</param-name>
    <param-value>ar.edu.itba.paw.webapp.controller</param-value>
  </init-param>
  <init-param>
    <param-name>jersey.config.servlet.filter.forwardOn404</param-name>
    <param-value>true</param-value>
  </init-param>
</filter>
<filter-mapping>
  <filter-name>jersey</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
```

- `forwardOn404` deja pasar al siguiente filtro lo que Jersey no resuelve, por ejemplo assets estáticos [T01, p. 2].
- El `filter-mapping` de Jersey va **último**, detrás de `OpenEntityManagerInView` y Spring Security, para que estos apliquen primero [T01, p. 3].

## Recurso de ejemplo

Clase anotada con `@Path("users")` y `@Component`, con el servicio inyectado por `@Autowired` y `@Context UriInfo` [T01, p. 3–4]:

- `GET` lista → `Response.ok(new GenericEntity<List<User>>(all) {})`.
- `POST` crea a partir de un DTO → `Response.created(uri)` con la URI construida desde `uriInfo.getAbsolutePathBuilder()`.
- `GET /{id}` → `200` con DTO o `404`.
- `DELETE /{id}` → `204` (`Response.noContent()`).

Los recursos exponen DTOs, no entidades de dominio (el ejemplo devuelve `new UserDTO(user)`) [T01, p. 4]. El listado del ejemplo devuelve entidades directamente; para la final conviene mapear siempre a DTO con `_links` (inferencia a partir de [P02, p. 12]).

## Relacionado

- [API REST y HATEOAS](api-rest-hateoas.md)
- [Build unificado](build-frontend-maven.md): cómo conviven el filtro de Jersey y el servido del `index.html`.
