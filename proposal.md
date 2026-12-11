# Propuesta TP DSW

## Grupo
### Integrantes
* 50204 - Duran, Facundo Nicolás

La propuesta original (2023) era grupal, con Leandro Gianotto (49853) y Santino Simbel (49438), que dejaron la materia. El trabajo se terminó en forma individual.

### Repositorios
* [frontend app](https://github.com/facuduran31/frontend-tpdsw)
* [backend app](https://github.com/facuduran31/backend-tpdsw)

App publicada: https://tpdsw.duransystems.com · Documentación: [docs del backend](https://github.com/facuduran31/backend-tpdsw/blob/main/docs/README.md)

## Tema
### Descripción
Sala de Encargados. Los docentes reservan laboratorios para un día, un cuatrimestre o el año, con recursos adicionales (proyector, cables HDMI y VGA, mouse, zapatilla), o hacen otros pedidos a la sala. Los encargados revisan cada requerimiento, asignan un laboratorio, cambian su estado y el docente recibe un mail. Los encargados también mantienen el inventario de laboratorios, computadoras y máquinas virtuales.

### Modelo
[DER completo con la descripción de cada clase](https://github.com/facuduran31/backend-tpdsw/blob/main/docs/der.md)

```mermaid
erDiagram
    USUARIO ||--o{ REQUERIMIENTO : "pide o atiende"
    LABORATORIO |o--o{ REQUERIMIENTO : "se asigna a"
    LABORATORIO ||--o{ COMPUTADORA : "tiene"
    COMPUTADORA }o--o{ MAQUINAVIRTUAL : "tiene instalada"
```

## Alcance Funcional

### Alcance Mínimo

Regularidad:
|Req|Detalle|
|:-|:-|
|CRUD simple|1. CRUD Laboratorio<br>2. CRUD Máquina Virtual<br>3. CRUD Usuario (docentes y encargados)|
|CRUD dependiente|1. CRUD Computadora {depende de} CRUD Laboratorio<br>2. CRUD Requerimiento {depende de} CRUD Usuario y CRUD Laboratorio|
|Listado<br>+<br>detalle| 1. Listado de requerimientos filtrado por estado, muestra docente, tipo, materia, fechas, laboratorio y estado => detalle muestra los datos del requerimiento, del docente y del laboratorio asignado|
|CUU/Epic|1. Registrar requerimiento|

Adicionales para Aprobación
|Req|Detalle|
|:-|:-|
|CRUD |1. CRUD Usuario<br>2. CRUD Laboratorio<br>3. CRUD Computadora<br>4. CRUD Máquina Virtual<br>5. CRUD Requerimiento|
|CUU/Epic|1. Registrar requerimiento (docente)<br>2. Atender requerimiento (encargado): toma el requerimiento registrado, le asigna un laboratorio y le cambia el estado<br>3. Cancelar requerimiento (docente)|

### Alcance Adicional Voluntario

|Req|Detalle|
|:-|:-|
|Listados |1. Mis requerimientos del docente, filtrados en curso (pendientes y atendidos) o historial (finalizados y cancelados)<br>2. Computadoras de un laboratorio, con su imagen|
|Otros|1. Mail al docente cuando cambia el estado de su requerimiento<br>2. Subida de imágenes de las computadoras<br>3. Docker compose y despliegue público|
