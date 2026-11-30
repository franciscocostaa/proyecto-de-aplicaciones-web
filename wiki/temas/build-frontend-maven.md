# Build unificado: frontend + Spring con Maven

Fuente: [P03]. Requisito asociado: `mvn package` debe reproducir el WAR completo [E03, p. 1].

## Problema

En desarrollo hay dos procesos: dev server del frontend (puerto 3000/5173, con proxy `/api` → `:8080`) y Tomcat con la API [P03, p. 2]. En producción Tomcat sirve todo desde un único WAR [P03, p. 3]. Si el build del frontend es un paso manual, alguien lo va a olvidar y el WAR saldrá con JS viejo o sin JS [P03, p. 4].

## Pasos

1. **Frontend como módulo Maven:** `frontend/` con su propio `pom.xml`, hermano de `webapp/` y `models/` [P03, p. 5].
2. **`frontend-maven-plugin` (eirslett)** con tres executions: `install-node-and-npm` (versión exacta, reproducible en CI), `npm install` y `npm run build` [P03, p. 7]. Un módulo sin el plugin compila "con éxito" pero sin generar `dist/` [P03, p. 6].
3. **Declarar el módulo en el pom padre** (`<module>frontend</module>` antes de `webapp`) y fijar la versión del plugin en `pluginManagement` (1.15.0 en la clase) [P03, p. 8–9].
4. **Incluir el build en el WAR** con `maven-war-plugin` → `<webResources>` apuntando a la carpeta de salida: Angular `../frontend/dist/<app>/browser`, React CRA `../frontend/build`, Vite `../frontend/dist`. Verificar dónde queda el `index.html` [P03, p. 10–11].
5. **Orden de build:** declarar `frontend` como dependencia de `webapp` con `scope=provided` y `type=pom` [P03, p. 11].
6. **Routing del SPA en `web.xml`**, sin código Java [P03, p. 13]:
   - API → servlet de la API en `/api/*`;
   - estáticos → servlet `default` en `/assets/*` y `/static/*`;
   - todo lo demás → servlet `index` con `<jsp-file>/index.html</jsp-file>` en `/*`, y el router JS toma el control.

   Mapear todo 404 a `index.html` es un error: los 404 reales de la API devolverían HTML [P03, p. 12].
7. **Base path del bundler** igual al context path del WAR: `homepage` (React CRA), `base` (Vite), `baseHref` (Angular). Sin esto los assets piden `/static/...` y dan 404 bajo `/mi-app/` [P03, p. 14–15].

## Adaptación a Jersey

La clase muestra el `DispatcherServlet` en `/api/*` [P03, p. 13], pero en la final no puede haber controllers de Spring [E03, p. 1] y [T01, p. 2] monta Jersey como filtro en `/*` con `forwardOn404`. Opciones (inferencia, a validar con la cátedra):

- Jersey como filtro limitado a `/api/*` (fijando `jersey.config.servlet.filter.contextPath=/api`), con `default` para los estáticos e `index` para el resto; o
- Jersey como servlet (`ServletContainer`) mapeado a `/api/*`, reemplazando directamente al `DispatcherServlet` del ejemplo.

El resumen de [P03, p. 16] menciona además un "SpaFilter" como alternativa al servlet `index`.

## Checklist

- [ ] `<module>frontend</module>` en el pom padre [P03, p. 16]
- [ ] `frontend` como dependencia de `webapp` [P03, p. 16]
- [ ] `<directory>` correcto según bundler y nombre del proyecto [P03, p. 16]
- [ ] base path = context path del WAR en Tomcat [P03, p. 16]
- [ ] `node_modules/` y `dist/` fuera del repo [E03, p. 2]
- [ ] `mvn clean package` desde una copia limpia genera un WAR funcional [E03, p. 2]

## Relacionado

- [SPA y performance](spa-y-performance.md)
- [Jersey](jersey.md)
