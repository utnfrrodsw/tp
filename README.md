# Robiotics

Robiotics es una nueva tecnología para planificar intervenciones médicas hechas con un robot.

## Integrantes

| Legajo | Nombre |
| --- | --- |
| 46924 | Alvarez, Sol Micaela |
| 47786 | Molinas, María del Rosario |

## Links

| | |
| --- | --- |
| App publicada | https://front-end-robiotics.vercel.app |
| API publicada | https://backendrobiotics.onrender.com/robiotics (documentación en [`API.md`](https://github.com/rosariomolinas/BackEndRobiotics/blob/main/API.md)) |
| Credenciales de prueba | Usuario: `luke` / `luk` · Administrador: `admin` / `admin4321` |
| Video de la app funcionando | [Ver en YouTube](https://youtu.be/pRr55tnaI6o) |
| Pull request de la propuesta | [Pull Request](https://github.com/utnfrrodsw/tp/pull/276) |
| Propuesta | [proposal.md](proposal.md) |


## Repositorios

El back y el front están en repositorios separados, independientes entre sí, que se comunican por una API REST:

- [`BackEndRobiotics`](https://github.com/rosariomolinas/BackEndRobiotics): API con Express, TypeScript y MongoDB
- [`FrontEndRobiotics`](https://github.com/rosariomolinas/FrontEndRobiotics): app web con React

## Tema

Robiotics es una nueva tecnología para planificar intervenciones médicas hechas con un robot.
Permite presupuestar y agendar exploraciones médicas en pacientes, reservar turnos en el quirófano y, después de cada intervención, registrar cómo salió.
El proyecto parte de un robot médico que recorre el cuerpo del paciente y trabaja sobre distintos órganos. Robiotics es la plataforma donde se prepara ese trabajo. El profesional carga la intervención y elige los órganos que el robot tiene que tratar y la medicación necesaria. Si la intervención pasa por varios órganos, el sistema arma la ruta más eficiente entre ellos y calcula el costo total. El robot es la parte imaginaria del proyecto; el sistema maneja todo lo que lo rodea.
Una vez hecha la intervención, el profesional registra el resultado. También adjunta archivos que genera el robot. Así, cada intervención queda documentada de principio a fin.


## Modelo de dominio

[Modelo de dominio](https://docs.google.com/document/d/1kPtmHuKPDl1AJ-HF5IsDL41nN_Ue8IaDvfHYkuQvwCc/edit?usp=sharing)

## Alcance funcional

### Regularidad

| Req | Detalle |
| :--- | :--- |
| **CRUD simple** | 1. CRUD Paciente<br>2. CRUD Órgano |
| **CRUD dependiente** | 1. CRUD Intervención {depende de} CRUD Paciente, Órgano y Doctor |
| **Listado + detalle** | 1. Listado de pacientes activos, inactivos y ambos (ídem doctores y órganos) => detalle CRUD Paciente, Doctor y Órgano<br>2. Listado de intervenciones filtrado por doctor, paciente o fecha => detalle con los datos completos de la intervención |
| **CUU/Epic** | 1. Registrar intervención |

### Adicionales para Aprobación

| Req | Detalle |
| :--- | :--- |
| **CRUD** | 1. CRUD Doctor |
| **CUU/Epic** | 1. Registrar resultados de la intervención |


## Tecnologías

- **Back:** Node.js, Express, TypeScript, Mongoose (MongoDB Atlas), Jest y Supertest. Se instala con **npm**.
- **Front:** React 18, Create React App, React Bootstrap y React Router. Se instala con **npm**.
- **Deploy:** backend en Render, frontend en Vercel, base de datos en MongoDB Atlas.

# Instalación y ejecución

| Parte | Repositorio | Tecnología | Puerto |
| --- | --- | --- | --- |
| Backend (API) | `BackEndRobiotics` | Express + TypeScript + Mongoose | 8080 |
| Frontend | `FrontEndRobiotics` | React + Create React App + React Bootstrap | 3000 |

## Requisitos

- [Node.js](https://nodejs.org) 18 o superior (incluye `npm`).
- [Git](https://git-scm.com).
- Una base de datos en [MongoDB Atlas](https://www.mongodb.com/atlas). Solicitar los datos de acceso a la base del proyecto al equipo.

## 1. Backend

```bash
git clone https://github.com/rosariomolinas/BackEndRobiotics.git
cd BackEndRobiotics
npm install
cp .env.example .env      # en Windows: copy .env.example .env
```

Completar el `.env` (cada variable está explicada en el
[README del backend](https://github.com/rosariomolinas/BackEndRobiotics#readme)).

```bash
npm run dev               # API en http://localhost:8080 (se reinicia al guardar cambios)
```

## 2. Frontend

Con el backend en ejecución, en **otra terminal**:

```bash
git clone https://github.com/rosariomolinas/FrontEndRobiotics.git
cd FrontEndRobiotics
npm install
cp .env.example .env      # en Windows: copy .env.example .env
npm start                 # http://localhost:3000
```

## 3. Tests

| Comando | Dónde | Qué corre |
| --- | --- | --- |
| `npm test` | `BackEndRobiotics` | Tests de login y de integración (Jest + Supertest) |

[Tests](https://docs.google.com/document/d/1DGlPUWye-fKnC-8c8pknaDIIA-Ew84JMkbjNUU3d9qE/edit?usp=sharing)

## 4. Build de producción

```bash
cd BackEndRobiotics && npm run build && npm start     # node dist/index.js
cd FrontEndRobiotics && npm run build                 # genera build/ (archivos estáticos)
```

## Documentación

- [README del backend](https://github.com/rosariomolinas/BackEndRobiotics#readme)
- [README del frontend](https://github.com/rosariomolinas/FrontEndRobiotics#readme)
- [Documentación de la API](https://github.com/rosariomolinas/BackEndRobiotics/blob/main/API.md)
