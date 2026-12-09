# Documentación de la API

API REST del backend ([repositorio](https://github.com/Evenaut7/TP_DSW_BackendApp)), expuesta bajo el prefijo `/api`. Las peticiones y respuestas usan JSON, salvo la subida de imágenes (`multipart/form-data`).

## Convenciones generales

**Autenticación.** El login establece dos cookies `HttpOnly`: `access_token` y `refresh_token`. Las rutas protegidas leen el access token de la cookie. Cuando vence, `POST /api/usuarios/refresh-token` lo renueva a partir del refresh token. Por eso el cliente debe enviar las peticiones con credenciales (`credentials: 'include'`).

**Validación.** El `body` de cada alta o modificación se valida con Zod antes de llegar al controlador. Si no cumple el esquema, la respuesta es `400`. En las modificaciones (`PUT` y `PATCH`) todos los campos son opcionales.

**Formato de respuesta.** Las respuestas exitosas tienen la forma `{ "message": "...", "data": ... }`. Los errores devuelven `{ "message": "..." }`.

**Códigos de estado.**

| Código | Significado |
|:-|:-|
| `200` / `201` | Operación exitosa / recurso creado |
| `400` | Datos inválidos o regla de negocio incumplida |
| `401` | Sin sesión o token inválido |
| `403` | Sesión válida pero sin permiso para la operación |
| `404` | Recurso inexistente |
| `409` | Conflicto: dato duplicado o recurso con dependencias |
| `500` | Error interno |

## Niveles de acceso

| Nivel | Descripción |
|:-|:-|
| Público | No requiere sesión. |
| Sesión | Cualquier usuario autenticado. |
| Creador | Usuario de tipo `creador` (privado o municipal). |
| Dueño | Creador dueño del punto de interés, evento o historia involucrado. |
| Admin | Usuario de tipo `admin`. Puede realizar todas las operaciones. |

---

## Usuarios · `/api/usuarios`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| `POST` | `/register` | Público (ver nota) | Registra un usuario. |
| `POST` | `/login` | Público | Inicia sesión. |
| `POST` | `/logout` | Público | Cierra la sesión. |
| `POST` | `/refresh-token` | Cookie `refresh_token` | Renueva el access token. |
| `GET` | `/currentUser` | Sesión | Datos del usuario autenticado. |
| `GET` | `/is-admin` | Sesión | Indica si el usuario es admin. |
| `GET` | `/is-creator` | Sesión | Indica si el usuario es creador. |
| `GET` | `/is-pdiOwner/:pdi` | Sesión | Indica si es dueño del punto de interés. |
| `GET` | `/` | Admin | Lista todos los usuarios. |
| `GET` | `/:id` | Admin o el propio usuario | Detalle de un usuario. |
| `PUT` | `/:id` | Admin o el propio usuario | Modifica un usuario. |
| `DELETE` | `/:id` | Admin | Elimina un usuario. |

**Body de registro** (`POST /register`)

| Campo | Tipo | Obligatorio | Restricciones |
|:-|:-|:-|:-|
| `nombre` | string | Sí | 1 a 255 caracteres |
| `tipo` | `admin`, `usuario` o `creador` | Sí | |
| `tipoCreador` | `privado` o `municipal` | No | Solo para `creador`. Si falta, es privado. |
| `gmail` | string | Sí | Formato de email, hasta 255 caracteres |
| `password` | string | Sí | 6 a 255 caracteres |
| `cuit` | string | No | Exactamente 11 caracteres |
| `localidad` | number | Sí | Id de una localidad existente |
| `imagen` | string | No | Hasta 255 caracteres |

Reglas de permisos:

* El registro es público para `usuario` y para `creador` privado. Solo un admin puede crear un admin o un creador municipal (`403` en otro caso).
* Cada localidad admite un único creador municipal (`409`).
* Cambiar el `tipo` de un usuario requiere admin. Un creador con puntos de interés o eventos próximos no puede pasar a `usuario` ni a `admin` (`409`).
* Un usuario con puntos de interés o eventos próximos a su cargo no puede eliminarse (`409`).

**Body de login** (`POST /login`)

```json
{ "gmail": "creador.rosario@dswdiscover.com", "password": "123456" }
```

| Caso | Respuesta |
|:-|:-|
| Credenciales correctas | `200`, cookies de sesión y `{ "message": "Login successful", "user": { ... } }` |
| Faltan campos | `400` |
| Credenciales incorrectas | `401` `Invalid credentials` |

---

## Puntos de interés · `/api/puntosDeInteres`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| `GET` | `/` | Público | Lista los puntos de interés. |
| `GET` | `/:id` | Público | Detalle de un punto de interés. |
| `POST` | `/filtro` | Público | Filtra por localidad, tags y texto. |
| `GET` | `/usuarioPdis` | Creador | Puntos de interés del creador autenticado. |
| `GET` | `/recomendados` | Sesión | Hasta 6 recomendaciones para el usuario. |
| `GET` | `/favoritos` | Sesión | Favoritos del usuario. |
| `GET` | `/favorito/:id` | Sesión | Indica si el punto es favorito. |
| `POST` | `/favorito` | Sesión | Agrega a favoritos. Body: `{ "id": number }`. |
| `DELETE` | `/favorito` | Sesión | Quita de favoritos. Body: `{ "id": number }`. |
| `POST` | `/` | Admin o creador | Crea un punto de interés. |
| `GET` | `/canEdit/:id` | Admin o dueño | Verifica permiso de edición. |
| `PUT` | `/:id` | Admin o dueño | Modifica un punto de interés. |
| `DELETE` | `/:id` | Admin o dueño | Elimina un punto de interés. |

**Body de alta** (`POST /`)

| Campo | Tipo | Obligatorio | Restricciones |
|:-|:-|:-|:-|
| `nombre` | string | Sí | 1 a 255 caracteres |
| `descripcion` | string | Sí | 1 a 1024 caracteres |
| `calle` | string | Sí | 1 a 255 caracteres |
| `altura` | integer | Sí | Positivo |
| `lat` | number | No | Entre -90 y 90 |
| `lng` | number | No | Entre -180 y 180 |
| `privado` | boolean | Sí | |
| `tags` | number[] | No | Ids de tags |
| `localidad` | integer | Sí | Id de localidad |
| `usuario` | integer | Sí | Id del creador dueño. Debe ser un usuario creador (`400`). |
| `imagen` | string | Sí | 1 a 255 caracteres |

**Body de filtro** (`POST /filtro`): `{ "localidad": number, "tags": number[], "busqueda": string }`.

**Recomendados.** Devuelve los puntos de la localidad del usuario que comparten tags con sus favoritos y eventos agendados, ordenados por afinidad y luego por promedio de valoración. Excluye los favoritos y los puntos propios. Si la lista está vacía, `motivo` indica la causa: `SIN_LOCALIDAD`, `SIN_INTERESES` o `SIN_COINCIDENCIAS`.

---

## Eventos · `/api/eventos`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| `GET` | `/` | Público | Lista los eventos. |
| `GET` | `/:id` | Público | Detalle de un evento. |
| `POST` | `/filtro` | Público | Filtra por punto de interés, tags y texto. |
| `GET` | `/getAgenda` | Sesión | Agenda del usuario. |
| `GET` | `/estaAgendado/:id` | Sesión | Indica si el evento está en la agenda. |
| `POST` | `/addToAgenda` | Sesión | Agrega a la agenda. Body: `{ "id": number }`. |
| `POST` | `/sacarDeAgenda` | Sesión | Quita de la agenda. Body: `{ "id": number }`. |
| `POST` | `/` | Admin o creador | Crea un evento y notifica por correo a quienes tienen el punto en favoritos. |
| `GET` | `/canEdit/:id` | Admin o dueño | Verifica permiso de edición. |
| `PUT`, `PATCH` | `/:id` | Admin o dueño | Modifica un evento. |
| `DELETE` | `/:id` | Admin o dueño | Elimina un evento. |

**Body de alta** (`POST /`)

| Campo | Tipo | Obligatorio | Restricciones |
|:-|:-|:-|:-|
| `titulo` | string | Sí | 1 a 255 caracteres |
| `descripcion` | string | Sí | 1 a 255 caracteres |
| `horaDesde` | string (fecha y hora) | Sí | Formato de fecha válido |
| `horaHasta` | string (fecha y hora) | Sí | Formato de fecha válido |
| `estado` | `Disponible` o `Cancelado` | Sí | |
| `puntoDeInteres` | integer | Sí | Id del punto. No se puede cambiar luego (`400`). |
| `tags` | number[] | No | Ids de tags |
| `tipo` | `noPeriodico`, `periodico` o `festividad` | No | No se puede cambiar luego |
| `dias` | integer[] | No | Solo periódicos. Valores de 1 (lunes) a 7 (domingo), sin repetidos. |
| `abreFeriado` | boolean | No | Solo periódicos. Informativo. |
| `repiteHasta` | string `AAAA-MM-DD` | No | Solo periódicos. Última fecha de repetición. |
| `imagen` | string | No | Solo festividades |
| `creador` | integer | No | Lo define el servidor al crear. Solo un admin lo modifica. |

**Permisos de creación.** Un admin puede crear eventos en cualquier punto. Un creador, en puntos públicos o propios (`403` en otro caso; `404` si el punto no existe). Las festividades las gestiona el creador municipal de la localidad del punto, o un admin.

**Tipos de evento.** Los periódicos se repiten en los días indicados en `dias` y cada ocurrencia dura como máximo 24 horas. Las festividades se repiten cada año en la misma fecha y duran menos de un año. Cada evento devuelve `proxima` (`{ desde, hasta }` de la ocurrencia en curso o la siguiente; `null` si ya es historial).

---

## Valoraciones · `/api/valoraciones`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| `GET` | `/` | Público | Lista valoraciones. Filtro opcional `?puntoDeInteres=:id`. |
| `GET` | `/:id` | Público | Detalle de una valoración. |
| `POST` | `/` | Sesión | Crea una valoración. |
| `PUT` | `/:id` | Admin o autor | Modifica estrellas y comentario. |
| `DELETE` | `/:id` | Admin o autor | Elimina una valoración. |

**Body de alta** (`POST /`)

| Campo | Tipo | Obligatorio | Restricciones |
|:-|:-|:-|:-|
| `puntoDeInteres` | integer | Sí | Id del punto |
| `cantEstrellas` | integer | Sí | De 1 a 5 |
| `comentario` | string | Sí | 1 a 255 caracteres, sin contar espacios de los extremos |

El autor y la fecha los define el servidor. De cada autor solo se exponen `id` y `nombre`.

| Caso | Respuesta |
|:-|:-|
| Sin sesión | `401` |
| Datos fuera de rango o comentario vacío | `400` |
| Punto de interés inexistente | `404` |
| El usuario ya valoró ese punto | `409` |
| Editar o borrar una valoración ajena | `403` |

---

## Historias · `/api/historias`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| `GET` | `/` | Público | Lista las historias. |
| `GET` | `/:id` | Público | Detalle de una historia. |
| `POST` | `/` | Admin o creador | Crea una historia. |
| `GET` | `/canEdit/:id` | Admin o dueño | Verifica permiso de edición. |
| `PUT` | `/:id` | Admin o dueño | Modifica una historia. |
| `DELETE` | `/:id` | Admin o dueño | Elimina una historia. |

**Body de alta** (`POST /`)

| Campo | Tipo | Obligatorio | Restricciones |
|:-|:-|:-|:-|
| `titulo` | string | Sí | 1 a 255 caracteres |
| `descripcion` | string | Sí | 1 a 255 caracteres |
| `fechaDesde` | string (fecha) | Sí | Formato de fecha válido |
| `fechaHasta` | string (fecha) | No | `null` en una modificación la quita |
| `imagen` | string | No | 1 a 255 caracteres |
| `puntoDeInteres` | integer | Sí | Id del punto. No se puede cambiar luego (`400`). |

---

## Localidades · `/api/localidades`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| `GET` | `/` | Público | Lista las localidades. |
| `GET` | `/:id` | Público | Detalle de una localidad. |
| `POST` | `/filtro` | Público | Filtra por provincia y texto. Body: `{ "provincia": number, "busqueda": string }`. |
| `POST` | `/` | Admin | Crea una localidad. |
| `PUT` | `/:id` | Admin | Modifica una localidad. |
| `DELETE` | `/:id` | Admin | Elimina una localidad. |

**Body de alta**: `nombre` (string, 1 a 255), `provincia` (integer, id), `descripcion` (string, hasta 1024, opcional), `imagen` (string, hasta 255, opcional), `lat` (number, -90 a 90) y `lng` (number, -180 a 180). No puede haber dos localidades con el mismo nombre en una provincia (`409`).

---

## Provincias · `/api/provincias`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| `GET` | `/` | Público | Lista las provincias. |
| `GET` | `/:id` | Público | Detalle de una provincia. |
| `POST` | `/` | Admin | Crea una provincia. |
| `PUT` | `/:id` | Admin | Modifica una provincia. |
| `DELETE` | `/:id` | Admin | Elimina una provincia. |

**Body de alta**: `nombre` (string, 1 a 255) y `localidades` (number[], opcional).

---

## Tags · `/api/tags`

| Método | Ruta | Acceso | Descripción |
|:-|:-|:-|:-|
| `GET` | `/` | Público | Lista los tags. |
| `GET` | `/:id` | Público | Detalle de un tag. |
| `POST` | `/` | Admin | Crea un tag. |
| `PUT`, `PATCH` | `/:id` | Admin | Modifica un tag. |
| `DELETE` | `/:id` | Admin | Elimina un tag. |

**Body de alta**: `nombre` (string, no vacío) y `tipo` (string, no vacío).

---

## Imágenes · `/api/imagenes`

Se envían como `multipart/form-data`, con el archivo en el campo `imagen`. En desarrollo se guardan en el servidor y en producción en Cloudinary.

| Método | Ruta | Descripción |
|:-|:-|:-|
| `POST` | `/` | Sube una imagen. Responde `201` con `{ mensaje, nombreArchivo, url }`. |
| `PUT` | `/:id` | Reemplaza una imagen existente. |
| `DELETE` | `/:id` | Elimina una imagen. |

Si la petición no incluye archivo, la respuesta es `400`.

---

## Ejemplo completo: crear un evento

1. Iniciar sesión como creador:

```http
POST /api/usuarios/login
Content-Type: application/json

{ "gmail": "creador.rosario@dswdiscover.com", "password": "123456" }
```

2. Crear el evento, enviando las cookies recibidas:

```http
POST /api/eventos
Content-Type: application/json

{
  "titulo": "Feria de artesanos",
  "descripcion": "Feria mensual en el parque.",
  "horaDesde": "2026-12-20T10:00:00",
  "horaHasta": "2026-12-20T18:00:00",
  "estado": "Disponible",
  "puntoDeInteres": 1,
  "tipo": "noPeriodico"
}
```

| Caso | Respuesta |
|:-|:-|
| Evento creado | `201` |
| Datos inválidos | `400` |
| Sin sesión | `401` |
| Punto de interés ajeno y privado | `403` |
| Punto de interés inexistente | `404` |
| Ya existe un evento con ese título en el punto | `409` |
