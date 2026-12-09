# Instalación y ejecución

La aplicación se compone de dos repositorios independientes que se comunican por API. Ambos usan `pnpm` como gestor de paquetes.

## Requisitos previos

- Node.js (versión LTS)
- pnpm
- MySQL en ejecución, con un usuario `dsw` y una base `traveldb` (ver `DATABASE_URL` más abajo)

## 1. Backend

```bash
git clone https://github.com/Evenaut7/TP_DSW_BackendApp.git
cd TP_DSW_BackendApp
pnpm install
```

Crear un archivo `.env` en la raíz del backend:

```env
PORT=3000
NODE_ENV=development
BACKEND_URL=http://localhost:3000
FRONTEND_URL=http://localhost:5173

DB_NAME=traveldb
DATABASE_URL="mysql://dsw:dsw@localhost:3306/traveldb"

ACCESS_TOKEN_SECRET=<secreto_access>
REFRESH_TOKEN_SECRET=<secreto_refresh>
```

Las variables de Cloudinary (`CLOUDINARY_*`) y de correo (`SMTP_*` o `BREVO_*`) solo son necesarias para producción y para el aviso por mail de eventos nuevos. Si faltan, el resto de la aplicación funciona con normalidad. El detalle completo está en el [README del backend](https://github.com/Evenaut7/TP_DSW_BackendApp#readme).

Iniciar el servidor en modo desarrollo:

```bash
pnpm start:dev
```

Para cargar datos de ejemplo sobre una base vacía:

```bash
pnpm seed
```

## 2. Frontend

```bash
git clone https://github.com/Evenaut7/TP_DSW_FrontendApp.git
cd TP_DSW_FrontendApp
pnpm install
pnpm dev
```

La aplicación queda disponible en `http://localhost:5173`. El backend debe estar corriendo en el puerto 3000. Las variables de entorno del frontend se definen en un `.env` a partir de `.env.example`.

## Usuarios de prueba

Luego de ejecutar `pnpm seed`, todos los usuarios tienen la contraseña `123456`. Algunos ejemplos:

| Rol               | Email                               |
| :---------------- | :---------------------------------- |
| Creador           | `pp@dswdiscorver.com`               |
| Creador municipal | `municipal.rosario@dswdiscover.com` |

## Scripts útiles

| Repositorio | Comando          | Descripción                                             |
| :---------- | :--------------- | :------------------------------------------------------ |
| Backend     | `pnpm test`      | Ejecuta la suite de tests con Mocha                     |
| Backend     | `pnpm build`     | Compila TypeScript a `dist/`                            |
| Backend     | `pnpm e2e:reset` | Reinicia la base `travel_e2e` para los tests end-to-end |
| Frontend    | `pnpm test`      | Tests unitarios de componentes con Vitest               |
| Frontend    | `pnpm lint`      | Análisis estático con ESLint                            |
| Frontend    | `pnpm build`     | Genera el build de producción                           |
| Frontend    | `pnpm e2e`       | Levanta ambos servicios y corre Cypress                 |

Para los tests end-to-end, la base `travel_e2e` se crea una única vez con el script `crear-base-e2e.sh`. Más detalles en [tests.md](tests.md).
