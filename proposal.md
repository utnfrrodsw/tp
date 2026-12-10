# Propuesta TP DSW

## Grupo

### Integrantes

- 49676 Mercanzini Gian Marco
- 50337 Certo José Emilio

### Repositorios

- [frontend app](https://github.com/GianMarcoMercanzini/frontend-dsw)
- [backend app](https://github.com/GianMarcoMercanzini/backend-dsw)

## Tema

### Descripción

Sistema de gestión de torneos en diferentes plataformas y juegos. La plataforma permite a los usuarios registrarse, crear equipos e inscribirse a torneos tanto de forma individual como por equipos. Los administradores gestionan torneos, juegos, plataformas, tipos de juego y tipos de torneo, mientras que los usuarios participan de las competencias.

El backend expone una API REST e incluye autenticación mediante JWT almacenado en cookie `httpOnly`, control de acceso basado en roles (`user` / `admin`), validación y sanitización de entradas, y pruebas automatizadas con Vitest.

### Modelo

![Gestión de torneos](https://raw.githubusercontent.com/GianMarcoMercanzini/backend-dsw/main/docs/assets/gestionTorneos.png)

## Alcance Funcional

### Alcance Mínimo

**Regularidad:**

| Req | Detalle |
|:-|:-|
| CRUD simple | 1. **CRUD Usuario** — registro público, login/logout, consulta de perfil, actualización (propia o por admin) y eliminación con reasignación de capitanía de equipos.<br>2. **CRUD TipoDeJuego** — Utilizado como clasificación de los juegos.<br>3. **CRUD TipoDeTorneo** — Determina si un torneo es individual o por equipos |
| CRUD dependiente | 1. **CRUD Juego** {depende de} CRUD TipoDeJuego y CRUD Plataforma.<br>2. **CRUD Torneo** {depende de} CRUD Usuario (creador), CRUD Juego, CRUD TipoDeTorneo y CRUD Plataforma. La creación se realiza en una transacción atómica que genera el torneo y su Inscripción asociada. |
| Listado + detalle | 1. Listado de torneos con relaciones populadas (tipo de torneo, juego, plataforma, creador, inscripción) y campo calculado `estadoInscripcion` (`Proximamente` / `Abierta` / `Cerrada`) según las fechas de inscripción => detalle de **CRUD Torneo**.<br>2. Listado de juegos con tipo de juego y plataformas, más endpoints específicos para obtener los torneos activos y finalizados de un juego => detalle de **CRUD Juego**. |
| CUU/Epic | 1. **Usuario se inscribe a un torneo.** Soporta inscripción individual y por equipos. Incluye validaciones de fechas de inscripción, tipo de torneo, cupo de equipos, cantidad de jugadores del equipo, duplicidad y permisos (solo el capitán o un admin pueden inscribir al equipo).<br>2. **Usuario crea un equipo.** El equipo requiere un capitán obligatorio y admite jugadores opcionales. El nombre es único. Solo el capitán o un admin pueden modificarlo o eliminarlo. |

**Adicionales para Aprobación:**

| Req | Detalle |
|:-|:-|
| CRUD | 1. **CRUD Juego** (con relaciones a TipoDeJuego y Plataforma, y cascada a Torneos)<br>2. **CRUD Plataforma** (con nombre y descripción únicos; relación ManyToMany con Juego)<br>3. **CRUD Torneo**<br>4. **CRUD Inscripcion** (con sub-entidades **InscripcionIndividual** e **InscripcionEquipo**; relación OneToOne con Torneo)<br>5. **CRUD Equipo** (con capitán ManyToOne a Usuario y jugadores ManyToMany a Usuario) |
| Autenticación y autorización | Login y registro con **JWT** en cookie httpOnly con duración de 1 hora. Roles user / admin y middlewares de autorización. Hash de contraseñas con **bcrypt**. |
| Inscripción a torneos | Servicio dedicado para el estado calculado por fechas. Servicio que crea el torneo y su inscripción en una transacción atómica, asignando automáticamente estado: "Pendiente", resultado: "Pendiente" e inscripción abierta. |
| Funcionalidades extra | Endpoints para obtener los equipos del usuario autenticado, para verificar inscripción, para usuarios sin equipo. Listado administrativo detallado de usuarios con equipos y torneos creados. |
| Testing | Tests unitarios de middlewares y validaciones. Test de integración de eliminación de usuario con reasignación de capitanía. |

