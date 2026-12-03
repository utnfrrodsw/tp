# Minuta 10

**Período de la Minuta:** Actualización técnica al 02/12/2026  
**Fecha de Generación de la Minuta:** 02/12/2026  
**Modalidad de Trabajo:** Relevamiento asincrónico de los repositorios; no corresponde a una reunión.

---

## 1. Asistentes / Participantes

No aplica. Este documento registra una actualización técnica y no una reunión.

---

## 2. Temas Tratados y Decisiones Clave

- **Relevamiento del estado actual del proyecto:**

  - **Tema:** Contraste del código actual de backend y frontend con la documentación de seguimiento.
  - **Decisión:** Agregar esta actualización sin modificar las minutas históricas ni atribuir acuerdos a reuniones no realizadas.
  - **Contexto:** La regularidad ya está aprobada y no se registra como pendiente.

---

## 3. Avances del Proyecto

### 3.1. Frontend

- La aplicación está implementada con React y Vite; incluye inicio de sesión, almacenamiento de token y rol, y pantallas para alumnos y docentes.
- La navegación y los elementos del menú se adaptan al rol, pero eso no constituye una restricción de acceso.
- Se agregó la gestión de avisos generales desde el dashboard docente y avisos asociados a dictados desde cada dictado. En el dashboard del alumno se muestran solo los avisos generales; los avisos de dictado se consultan en la página de la materia correspondiente.
- La página de asistencias del alumno indica que la funcionalidad aún no está desarrollada.
- `npm run lint` y `npm run build` finalizan correctamente; el build informa que un bundle supera los 500 kB.

### 3.2. Backend

- La aplicación está implementada con Express y TypeScript, y utiliza MikroORM con MySQL.
- Se encuentran rutas para los módulos de personas, cursos, materias, dictados, exámenes, evaluaciones, materiales y foro.
- Se agregó el módulo de Avisos con operaciones para crear, listar, obtener, actualizar y eliminar, asociado a la persona autora y, opcionalmente, a un dictado.
- Hay inicio de sesión con JWT. El middleware de autenticación está aplicado a algunas rutas de usuarios y a las rutas del foro.
- La autorización por rol todavía no está completada: no se observan validaciones de rol asociadas a las rutas y el tipo de persona se mantiene en la entidad `Persona`.
- El script local `db:setup` ejecuta la actualización del esquema y la carga de datos de demostración. La base MySQL `secundaria` debe existir antes de ejecutarlo.

---

## 4. Nuevas Tecnologías / Herramientas Exploradas o Integradas

- **Backend:** Node.js, Express, TypeScript, MikroORM y MySQL.
- **Frontend:** React y Vite.
- **Autenticación:** JWT para el inicio de sesión y autenticación de algunas rutas.

---

## 5. Obstáculos / Desafíos Identificados

- No se encontraron scripts de test en los `package.json` revisados ni archivos de pruebas con extensión `.test` o `.spec`; por el momento la comprobación funcional de avisos fue manual.

---

## 6. Próximos Pasos y Objetivos para la Siguiente Minuta

- Incorporar pruebas automatizadas y una forma documentada de ejecutarlas.

---

## 7. Anexos / Referencias

- [Repositorio backend](https://github.com/MartinianoLeonCorrea/backendapp_tpGS)
- [Repositorio frontend](https://github.com/MartinianoLeonCorrea/frontendapp_tpGS)
- [Repositorio de documentación del proyecto](https://github.com/MartinianoLeonCorrea/tpGestionSecundaria)

---
