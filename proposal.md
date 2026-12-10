# Propuesta TP DSW

## Robiotics
### Integrantes
* 46924 - Alvarez, Sol Micaela.
* 47786 - Molinas, María del Rosario.


### Repositorios
* [FrontEnd](https://github.com/rosariomolinas/FrontEndRobiotics)
* [BackEnd](https://github.com/rosariomolinas/BackEndRobiotics)


## Tema
### Descripción
*Robiotics es una nueva tecnología para planificar intervenciones médicas hechas con un robot. 
Permite presupuestar y agendar exploraciones médicas en pacientes, reservar turnos en el quirófano y, después de cada intervención, registrar cómo salió.*

*El proyecto parte de un robot médico que recorre el cuerpo del paciente y trabaja sobre distintos órganos. 
Robiotics es la plataforma donde se prepara ese trabajo. El profesional carga la intervención y elige los órganos que el robot tiene que tratar y la medicación necesaria.
Si la intervención pasa por varios órganos, el sistema arma la ruta más eficiente entre ellos y calcula el costo total. 
El robot es la parte imaginaria del proyecto; el sistema maneja todo lo que lo rodea.
Una vez hecha la intervención, el profesional registra el resultado. También adjunta archivos que genera el robot. Así, cada intervención queda documentada de principio a fin.*

### Modelo
[imagen del modelo](https://docs.google.com/document/d/1kPtmHuKPDl1AJ-HF5IsDL41nN_Ue8IaDvfHYkuQvwCc/edit?usp=sharing)


## Alcance Funcional 

### Alcance Mínimo

Regularidad:
|Req|Detalle|
|:-|:-|
|CRUD simple|1. CRUD Paciente<br>2. CRUD Organo<br>|
|CRUD dependiente|1. CRUD Intervencion {depende de} CRUD Paciente, Organo y Doctor<br>|
|Listado<br>+<br>detalle| 1. Listado de pacientes, activos, inactivos y ambos. (ídem doctores y órganos) => detalle CRUD Paciente, Doctor y Organo<br> 2. Listado de intervenciones filtrado por doctor que la realiza, paciente intervenido, o fecha. => detalle muestra datos completos de la intervencion|
|CUU/Epic|1. Registrar intervención<br>|


Adicionales para Aprobación
|Req|Detalle|
|:-|:-|
|CRUD |1. CRUD Doctor|
|CUU/Epic|1. Registrar resultados de la intervención<br>|

