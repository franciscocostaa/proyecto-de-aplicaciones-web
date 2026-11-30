---
area: "[[University - ITBA|ITBA]]"
project: "[[72.38 - Proyecto de Aplicaciones Web|PAW]]"
---
Alumnos, les paso mis correcciones de su entrega:

- Al producirse un 401 no se maneja apropiadamente y se ve un modal nativo.
- No manejan bien el tener tokens inválidos.
- Al ver un perfil de usuario podemos ver las reseñas que hizo, pero no sabemos a qué libro se las hizo, por lo que es info inútil.
- Al loguearse se responde con un header Authorization. Están tomando un header standard y dandole una aplicación no standard.
- No cambian el title, todas las entradas del history dicen “BookFinder”
- Al entrar a ciertos libros te redirige a un 404… es imposible hacer back y salir de ahí, inmediatamente te redirige de nuevo al 404. El botón “Regresar” tampoco sirve.
- Estando en un perfil de usuario en el tab de libros, el refresh produce un 404.
- El código de la SPA está al mismo nivel que todos los módulos de Maven, pero no es un módulo.
- La configuración de CORS permite requests desde todos los dominios, lo que abre la puerta a ataques CSRF.
- La API no es completamente RESTful / no implementa correctamente HATEOAS. **Estos son errores conceptuales graves**. A continuación se da una lista no exhaustiva de problemas encontrados:
    - No todo recurso vive bajo su URN única. Por ejemplo, los libros viven tanto bajo `/books` como bajo `/users/77/books`
    - La creación de un review no es enviando un json con el contenido del mismo en un `POST /reviews`, sino que requiere un query param `reviewFor`. Esto no es standard, y es imposible que un cliente lo sepa sin conocer la implementación de la API.
    - Usan mime types propios, pero los usan mal. Aparentemente, tanto `/users` ( que retorna una lista de usuarios), como `/users/{id}` (que retorna un único usuario, como `/users{id}/books` (que retorna una lista de libros) retornan un `application/vnd.user.v1+json`

Su nota de final es un 6