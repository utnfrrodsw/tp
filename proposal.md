# Propuesta TP DSW

## Grupo
### Integrantes
* 52242 - Finelli, Constantino
* 51499 - Lier, Lautaro


### Repositorios
* [frontend app](https://github.com/Alberto-ll/frontend)
* [backend app](https://github.com/ConstanFinelli/back-dsw)

## Tema
### Descripción
Un dueño de una o más canchas de fútbol se da de alta en el sistema y es habilitado por un administrador según la legitimidad del negocio. Una vez habilitado, registra sus canchas disponibles. El usuario se registra, consulta los negocios y sus canchas, y reserva la preferida abonanando una seña (porcentaje configurable por el negocio) mediante Mercado Pago. El resto del precio se abona también por Mercado Pago antes de comenzar a jugar. Finalizado el turno, el usuario puede calificar la cancha.

### Tecnologías
* **Backend:** Node.js, Express, MikroORM, PostgreSQL (Neon)
* **Frontend:** React, Vite, Tailwind CSS
* **Pagos:** Mercado Pago Checkout Pro
* **Infraestructura:** Docker, Vercel (frontend), Render (backend)

### Modelo

![imagen del modelo](modelo.svg)

### Estructura de Business.schedule
El campo `schedule` es un array JSON con la disponibilidad horaria del negocio:
```json
[
  { "day": "lunes", "open": "08:00", "close": "23:00" },
  { "day": "martes", "open": "08:00", "close": "23:00" },
  ...
]
```

## Alcance Funcional 

### Alcance Mínimo

Regularidad:
|Req|Detalle|
|:-|:-|
|CRUD simple|1. CRUD Cupón<br>2. CRUD Categoría<br>3. CRUD Localidad|
|CRUD dependiente|1. CRUD Cancha {depende de} CRUD Negocio<br>2. CRUD Reserva {depende de} CRUD Usuario, CRUD Cancha y CRUD Cupón|
|Listado<br>+<br>detalle| 1. Listado de canchas filtrado por características (tamaño, techo, tipo de césped, precio) => detalle CRUD Cancha<br> 2. Listado de negocios filtrado por calificación promedio => detalle CRUD Negocio|
|CUU/Epic|1. Reservar una cancha para jugar<br>2. Habilitar negocio|


Adicionales para Aprobación
|Req|Detalle|
|:-|:-|
|CRUD |1. CRUD Usuario<br>2. CRUD Negocio<br>3. CRUD Categoría<br>4. CRUD Cancha<br> 5. CRUD Localidad<br> 6. CRUD Reserva<br> 7. CRUD Cupón<br> 8. CRUD Cupón de Usuario (asignación de cupones a usuarios)|
|CUU/Epic|1. Reservar una cancha<br>2. Habilitar negocio<br>3. Realizar pago de la reserva (seña al reservar + resto antes de jugar, ambos por Mercado Pago)|


### Alcance Adicional Voluntario

|Req|Detalle|
|:-|:-|
|Listados |1. Listado de reservas de un negocio en un rango de tiempo|
|CUU/Epic|1. Aplicar un cupón de descuento a una reserva<br>2. Cancelar una reserva|
|Otros|1. Envío de recordatorio de reserva por email<br>2. Cupones de bienvenida automáticos para nuevos usuarios<br>3. Cupones template para creación masiva|

---

## Flujos de Usuario Principales

### Flujo 1: Registro y Login
1. Usuario se registra con email, nombre, apellido y contraseña (teléfono opcional)
2. Sistema crea `User` con `Category.usertype = "user"` (ignora cualquier categoría enviada en el body)
3. Si existe un cupón template de bienvenida activo, sistema asigna `UserCoupon` al nuevo usuario y envía email de bienvenida con el cupón
4. Usuario hace login → recibe JWT (expires en 1h)
5. Usuario accede a dashboard de cliente

### Flujo 2: Habilitación de Negocio
1. Cualquier usuario registrado (rol `user`) crea un negocio indicando el `owner` en el body (completa nombre, dirección, localidad, horarios, % seña)
2. Negocio queda en estado `active: false`, `activatedAt: null`
3. Admin revisa legitimidad del negocio (puede listar negocios inactivos con `GET /api/business/findInactive`)
4. Admin ejecuta endpoint `PUT /api/business/activate/:id`
5. Sistema actualiza `active: true`, `activatedAt: now()`
6. Sistema promueve dueño a `Category.usertype = "business_owner"` (excepto si el dueño ya es admin)

### Flujo 3: Reserva Completa
1. Usuario busca canchas de negocios activos (filtros: tamaño, césped, techo, precio, rating)
2. Usuario selecciona cancha y elige fecha/hora (se valida disponibilidad y horario del negocio)
3. Sistema crea `Reservation` con estado `pendiente_pago` y `paymentExpiresAt = now + 10 min`
4. Sistema calcula montos: `originalAmount`, `discountPercent`, `totalAmount`, `depositAmount` (seña = % del total con descuento)
5. Usuario solicita preferencia de pago: `POST /api/payments/deposit/:reservationId`
6. Sistema crea `Payment` tipo `deposit` y devuelve `init_point` de Mercado Pago Checkout Pro
7. Usuario paga seña por Mercado Pago
8. Sistema hace polling a Mercado Pago (`GET /api/payments/check/:reservationId`) para verificar el pago
9. Cuando `Payment.status = "approved"`, sistema actualiza `Reservation.status = "confirmada"`
10. Sistema envía email de confirmación (sin código QR)
11. Cron job ejecuta cada 5 minutos: cuando faltan ≤1h para el turno, actualiza `Reservation.status = "listo_pagar"`
12. Usuario solicita preferencia de pago del resto: `POST /api/payments/balance/:reservationId`
13. Sistema crea `Payment` tipo `balance` (monto = `totalAmount - depositAmount`)
14. Usuario paga resto por Mercado Pago
15. Sistema hace polling (`GET /api/payments/check/:reservationId`) para verificar el pago
16. Cuando `Payment.status = "approved"`, sistema actualiza `Reservation.status = "en curso"`
17. Usuario juega
18. Admin o dueño del negocio completan la reserva: `PUT /api/reservations/update/:id` con `status = "completada"`
19. Usuario puede calificar cancha (1-5 estrellas) con `PUT /api/reservations/rate/:id` (una sola vez, solo desde `completada`)

> **Nota sobre ratings:** El `pitchRating` se ingresa al calificar una reserva completada (solo una vez por reserva). El `Pitch.rating` y `Business.averageRating` se recalculan automáticamente como promedio de todos los `pitchRating` de las reservas completadas de esa cancha/negocio.

### Flujo 4: Cancelación
1. Usuario (o dueño del negocio, o admin) cancela reserva: `PUT /api/reservations/cancel/:id`
2. Solo se puede cancelar desde estados `pendiente_pago`, `confirmada` o `listo_pagar` (no desde `en curso` ni estados terminales)
3. Sistema actualiza `Reservation.status = "cancelada"`
4. Sistema cancela todos los `Payment` en estado `pending` (actualiza `date_of_expiration` en Mercado Pago)
5. Si había un cupón vinculado, sistema lo libera (vuelve a estado `active`)
6. **No hay reembolso automático** para pagos ya aprobados (la seña cobrada no se devuelve automáticamente)

### Flujo 5: Expiración
1. Reserva en estado `pendiente_pago` con `paymentExpiresAt = now + 10 min`
2. Cron job `reservationExpiryJob` ejecuta cada 2 minutos
3. Sistema detecta reservas con `paymentExpiresAt < now()`, **pero solo expira si no existe ningún `Payment` en estado `pending` o `approved`**
4. Sistema actualiza `Reservation.status = "expirada"` y libera el cupón vinculado (si existía)
5. Otro cron job `paymentPendingExpiryJob` cancela los `Payment` pending abandonados después de 1 hora (`status = "cancelled"`, `statusDetail = "Payment expired (timeout 1h)"`)
6. El slot de la cancha queda disponible para otros usuarios una vez que la reserva pasa a `expirada` (índice único parcial excluye estados `cancelada`, `expirada`, `pago_rechazado`)
