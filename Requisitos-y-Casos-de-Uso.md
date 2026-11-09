# Requisitos y casos de uso

## Actores

## Tabla de requisitos funcionales
| RF | Descripción | Actor |
|---|---|---|
| RF01 | El sistema permitirá al paciente consultar sus citas programadas y realizar acciones sobre ellas: Confirmar una cita, solicitar un cambio de fecha u hora o cancelar una cita. | Pacientes |
| RF02 | El sistema enviará al paciente notificaciones y recordatorios relacionados con: Próximas citas, instrucciones de preparación previa para las pruebas o disponibilidad de informes médicos asociados a las pruebas realizadas. | Pacientes |
| RF03 | El sistema permitirá al paciente consultar el historial de pruebas diagnósticas realizadas, incluyendo la información asociada a cada una de ellas. | Pacientes |
| RF04 | El sistema permitirá al paciente: Registrar incidencias relacionadas con el servicio y cumplimentar encuestas de satisfacción sobre la atención recibida y las pruebas realizadas. | Pacientes |
| RF05 | El sistema permitirá al paciente acceder a la información de sus pruebas de seguimiento y revisiones periódicas, incluyendo su periodicidad y la fecha prevista de la próxima revisión. | Pacientes |
| RF06 | El sistema permitirá al médico solicitar o prescribir pruebas diagnósticas, indicando la indicación clínica, la justificación y el nivel de prioridad (urgente, preferente u ordinario). | Médicos |
| RF07 | El sistema permitirá al médico prescribir pruebas de seguimiento con una periodicidad determinada (por ejemplo, control de nódulos, revisiones oncológicas o cribados), generando automáticamente la necesidad de nuevas citas. | Médicos |
| RF08 | El sistema permitirá al médico consultar y gestionar el estado de sus solicitudes de pruebas diagnósticas, así como consultar las agendas de realización disponibles. | Médicos |
| RF09 | El sistema ofrecerá al médico la creación de informes y la consulta de los informes y las imágenes diagnósticas asociadas a las pruebas de sus pacientes. | Médicos |
| RF10 | El sistema registrará la realización de las pruebas diagnósticas y las incidencias ocurridas durante las mismas, a partir de los datos introducidos por el médico. | Médicos |
| RF11 | El sistema mostrará al médico estadísticas de sus solicitudes, incluyendo: tiempos de espera, uso de recursos y adherencia al seguimiento. | Médicos |
| RF12 | El sistema permitirá al personal administrativo registrar, modificar y dar de baja pacientes. | Personal Administrativo |
| RF13 | El sistema permitirá al personal administrativo asignar, reprogramar y cancelar citas médicas. | Personal Administrativo |
| RF14 | El sistema permitirá al personal administrativo consultar y administrar las agendas diarias de los médicos, incluyendo la gestión de la disponibilidad horaria. | Personal Administrativo |
| RF15 | El sistema permitirá al personal administrativo administrar listas de espera, establecer prioridades y asignar huecos disponibles a los pacientes correspondientes. | Personal Administrativo |
| RF16 | El sistema permitirá al personal administrativo generar informes operativos de ocupación de las agendas, tiempos de espera y cancelaciones. | Personal Administrativo |
| RF19 | El sistema permitirá a los administradores configurar los parámetros del sistema, incluyendo los tipos de prueba, los protocolos, los horarios y las políticas de citación y prioridades. | Administradores del Sistema |
| RF20 | El sistema permitirá a los administradores gestionar los roles y permisos de los usuarios. | Administradores del Sistema |
| RF21 | El sistema permitirá a los administradores auditar las actividades realizadas en el sistema y los accesos a datos clínicos. | Administradores del Sistema |
| RF17 | El sistema permitirá a los administradores integrar otros sistemas hospitalarios. | Administradores del Sistema |
| RF18 | El sistema permitirá a los administradores generar estadísticas globales y reportes de uso. | Administradores del Sistema |

## Diagrama general de casos de uso – Cliente
## Diagrama general de casos de uso – Servidor
## Casos de uso priorizados

| CU | RF | Prioridad | Fase | Duración estimada | Fase PUD |
|---|---|---|---|---|---|
| CU01 | RF12 | Alta | 1 | 20 | Elaboración |
| CU02 | RF13 | Alta | 1 | 25 | Elaboración |
| CU03 | RF06 | Alta | 1 | 29 | Elaboración |
| CU04 | RF10 | Alta | 1 | 21 | Elaboración |
| CU05 | RF09 | Alta | 1 | 35 | Elaboración |
| CU06 | RF01 | Alta | 2 | 12 | Construcción |
| CU07 | RF02 | Alta | 2 | 16 | Construcción |
| CU08 | RF03 | Alta | 2 | 8 | Construcción |
| CU09 | RF08 | Media | 2 | 30 | Construcción |
| CU10 | RF14 | Media | 2 | 22 | Construcción |
| CU11 | RF15 | Media | 2 | 24 | Construcción |
| CU12 | RF04 | Media | 3 | 10 | Construcción |
| CU13 | RF05 | Media | 3 | 14 | Construcción |
| CU14 | RF07 | Media | 3 | 24 | Construcción |
| CU15 | RF11 | Baja | 3 | 26 | Construcción |
| CU16 | RF16 | Baja | 3 | 21 | Construcción |
| CU17 | RF18 | Baja | 3 |56| Construcción|
| CU18 | RF19 | Baja | 3 | 102 | Elaboración |
| CU19 | RF20 | Baja | 3 | 70 | Elaboración |
| CU20 | RF21 | Baja | 4 | 65 | Construcción |
| CU21 | RF17 | Baja | 4 | 31|Construcción|

![alt](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/blob/feature/diagrama-CdU/docs/diagramas/Diagrama%20CdU.jpg)