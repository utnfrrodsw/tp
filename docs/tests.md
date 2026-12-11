# Evidencia de ejecución de tests automáticos

## Backend (Mocha, Chai, Sinon, Supertest)

Comando: `pnpm test`

Resultado: **247 tests pasando**, 0 fallidos.

- Salida completa: [evidencia/backend-test.txt](evidencia/backend-test.txt)
- Fecha de ejecución y commit: indicados en el encabezado del archivo.

Las pruebas se ubican en `src/tests/` e incluyen tests unitarios con mocks de la base de datos y tests de integración sobre los routers de Express. Cubren, entre otros: permisos por rol, reglas de eventos (periódicos y festividades), valoraciones, historias, recomendaciones y el envío de notificaciones.

## Frontend

### Test unitario de componentes (Vitest y Testing Library)

Comando: `pnpm test`

Resultado: **11 tests pasando**, 0 fallidos.

* Salida completa: [evidencia/frontend-unit-test.txt](evidencia/frontend-unit-test.txt)

| Componente | Archivo | Qué verifica |
|:-|:-|:-|
| `ConfirmDialog` | `src/components/modals/ConfirmDialog.test.tsx` | Textos por defecto y personalizados, `onConfirm` y `onCancel` ante el click, cierre con Escape, foco inicial en "Cancelar" y que el segundo click de un doble click no confirme. |
| `StarRating` | `src/components/ui/Estrellas.test.tsx` | Cantidad de estrellas totales y rellenas según las props, máximo personalizado y plural o singular de "reseña". |

### Test end-to-end (Cypress)

Comando: `pnpm e2e` (levanta el backend sobre la base `travel_e2e`, el frontend y ejecuta Cypress).

Spec: `cypress/e2e/evento-agenda-mapa.cy.ts`

Resultado: **2 tests pasando**, 0 fallidos.

* Salida completa: [evidencia/frontend-e2e.txt](evidencia/frontend-e2e.txt)

| Caso | Descripción |
|:-|:-|
| Caso de uso de evento | Un creador inicia sesión, publica un evento, lo encuentra entre los próximos y lo agrega a su agenda. |
| Mapa | Se muestran los puntos de interés en el mapa y se abre uno desde su popup. |

Capturas de la ejecución:

![Inicio de sesión del creador durante el primer test](evidencia/screenshot1.png)

![Carga del mapa durante el segundo test](evidencia/screenshot2.png)

![Resultado final con los 2 tests aprobados](evidencia/screenshot3.png)
