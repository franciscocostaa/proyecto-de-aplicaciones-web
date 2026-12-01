# Endpoints — paw-2026a-11 (main @ c849daf)

## Home / Marketplace
- `GET /` — Landing page.
- `GET /marketplace` — Búsqueda paginada de botes (texto, fecha/horario, capacidad, peso, dificultad, rating, ubicación, tipo, orden).

## Autenticación
- `GET /login` — Formulario de login.
- `POST /login` — Procesa el login (Spring Security).
- `POST /logout` — Cierra sesión y redirige a `/login?logout=true` (Spring Security).
- `GET /register` — Formulario de registro.
- `POST /register` — Crea la cuenta.
- `GET /verify-email/{token}` — Verifica el email con el token enviado.
- `GET /password-recovery` — Formulario para pedir recuperación de contraseña.
- `POST /password-recovery` — Envía el mail de recuperación.
- `GET /password-recovery/{token}` — Formulario para setear la nueva contraseña.
- `POST /password-recovery/{token}` — Guarda la nueva contraseña.

## Detalle de publicación
- `GET /item/{id}` — Detalle de una publicación.
- `POST /item/{id}` — Crea una solicitud de reserva (fecha, horario y mensaje).
- `POST /item/{id}/report` — Denuncia la publicación.
- `GET /image/{id}` — Devuelve los bytes de una imagen.

## Favoritos
- `GET /favourites` — Lista los favoritos del usuario.
- `POST /favourites/items/{id}/favourite` — Agrega a favoritos (desde la vista de favoritos).
- `POST /favourites/items/{id}/unfavourite` — Quita de favoritos (desde la vista de favoritos).
- `POST /items/{id}/favourite` — Agrega a favoritos (desde el detalle).
- `POST /items/{id}/unfavourite` — Quita de favoritos (desde el detalle).

## Publicar (wizard de 3 pasos)
- `GET /publish` — Paso 1: datos de la embarcación.
- `POST /publish` — Valida el paso 1 y pasa al siguiente.
- `GET /publish/availability` — Paso 2: disponibilidad.
- `POST /publish/availability` — Valida el paso 2 y pasa al siguiente.
- `GET /publish/images` — Paso 3: imágenes.
- `POST /publish/images` — Envía el paso 3 y crea la publicación.

## Editar publicación
- `GET /edit/{itemId}` — Redirige al paso 1 de la edición.
- `GET /edit/{itemId}/details` — Edita los datos (paso 1).
- `POST /edit/{itemId}/details` — Valida los datos y pasa al paso 2.
- `GET /edit/{itemId}/availability` — Edita la disponibilidad (paso 2).
- `POST /edit/{itemId}/availability` — Valida la disponibilidad y pasa al paso 3.
- `GET /edit/{itemId}/images` — Edita las imágenes (paso 3).
- `POST /edit/{itemId}/images` — Valida todo y guarda los cambios de la publicación.

## Mis botes
- `GET /my-boats` — Lista paginada de mis publicaciones (búsqueda, estado, orden).
- `POST /my-boats/{id}/disable` — Desactiva una publicación.
- `POST /my-boats/{id}/enable` — Reactiva una publicación.
- `POST /my-boats/{id}/delete` — Borra la publicación definitivamente.
- `GET /my-boats/{id}/availability` — Calendario para bloquear horarios del bote.
- `POST /my-boats/{id}/availability/save` — Crea, edita o borra los bloqueos de un día.

## Solicitudes / Reservas
- `GET /requests` — Redirige a las solicitudes salientes.
- `GET /requests/outgoing` — Reservas que hice yo.
- `GET /requests/incoming` — Reservas que recibí en mis botes.
- `POST /requests/outgoing/{bookingId}/cancel` — Cancela una reserva propia.
- `POST /requests/outgoing/{bookingId}/payment` — Sube el comprobante de pago (multipart).
- `POST /requests/outgoing/{bookingId}/review` — Deja una reseña de la reserva.
- `GET /requests/bookings/{bookingId}/payment-proof` — Descarga el comprobante de pago.
- `POST /requests/incoming/{bookingId}/accept` — Acepta una solicitud.
- `POST /requests/incoming/{bookingId}/reject` — Rechaza una solicitud.
- `POST /requests/incoming/{bookingId}/confirm-payment` — Confirma el pago recibido.
- `POST /requests/incoming/{bookingId}/reject-payment` — Rechaza el comprobante de pago.

## Perfiles
- `GET /profiles/{id}` — Redirige a las publicaciones del perfil.
- `GET /profiles/{id}/listings` — Publicaciones de un usuario, con sus seguidores y si lo sigo.
- `GET /profiles/{id}/reviews` — Reseñas recibidas por un usuario y su rating promedio.

## Suscripciones
- `POST /profiles/{id}/listings/subscribe` — Se suscribe al usuario (desde sus publicaciones).
- `POST /profiles/{id}/listings/unsubscribe` — Se desuscribe (desde sus publicaciones).
- `POST /profiles/{id}/reviews/subscribe` — Se suscribe al usuario (desde sus reseñas).
- `POST /profiles/{id}/reviews/unsubscribe` — Se desuscribe (desde sus reseñas).
- `POST /users/{id}/subscribe` — Se suscribe al dueño (desde el detalle).
- `POST /users/{id}/unsubscribe` — Se desuscribe del dueño (desde el detalle).
- `POST /settings/subscriptions/{id}/unsubscribe` — Se desuscribe (desde la configuración).

## Configuración
- `GET /settings` — Datos de la cuenta y lista de suscripciones.
- `POST /settings` — Actualiza nombre, email, teléfono, alias de pago e idioma.
- `POST /settings/password-recovery` — Envía un mail para cambiar la contraseña.

## Admin
- `GET /admin/reports` — Lista las denuncias.
- `POST /admin/reports/{id}/dismiss` — Descarta una denuncia.
- `POST /admin/reports/{id}/delete-publication` — Borra la publicación denunciada.

## Selectores (JSON)
- `GET /location-options` — Lista de ubicaciones.
- `GET /item-type-options` — Lista de tipos de embarcación.
- `GET /booking-status-options` — Lista de estados de reserva.

## Errores
- `ANY /errors` — Página de error según el código HTTP.
