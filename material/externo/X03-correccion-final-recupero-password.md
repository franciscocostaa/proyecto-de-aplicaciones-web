---
project: "[[72.38 - Proyecto de Aplicaciones Web|PAW]]"
---
Alumnos, les hago devolución de su entrega:

- No hay tests de frontend pese a ser pedidos por enunciado.
- Las imágenes estáticas tienen cache no condicional, pero no usan cache busting
- El recover password es un POST a `/users/password-recovery-token`, aunque esta no es una entidad de dominio.
- El recuperar contraseña no me deja logueado
- Los tests escriben a STDOUT en forma directa. **Esto ya se había marcado en entregas anteriores**
- Los tests son pobres, especialmente (aunque no exclusivamente) en persistencia. **Esto ya se había marcado en entregas anteriores**
- Al usar un token de recupero sólo se chequea que no haya sido usado, no su vencimiento.

Nota 6

---
Hola Juan,

  

Muchas gracias por tus correcciones. A modo informativo, nos quedó la duda de cuál sería la forma correcta de pedirle al servidor la generación de un token de password recovery. ¿Habría que hacer un put a /users/{id} indicando eso? ¿O qué implementación sugerirías?

  

Desde ya muchas gracias nuevamente. Saludos y buen año,

  

Grupo 10 - 2022a

---

Una opción (no la única) es hacer un PUT / PATCH a /users/{id} pidiendo blanquea la contraseña (literalmente, setearla en null).

Saludos

