# Requisitos y casos de uso

## Actores

| Actor | Descripción | Nº de RF |
|---|---|---|
| Pacientes | Personas que se someten a pruebas de radiodiagnóstico y consultan sus citas, notificaciones, historial y seguimientos. | 5 |
| Médicos | Facultativos que solicitan y prescriben pruebas, registran su realización, elaboran informes y consultan estadísticas. | 6 |
| Personal Administrativo | Personal de admisión que gestiona pacientes, citas, agendas, listas de espera e informes operativos. | 6 |
| Administradores del Sistema | Responsables técnicos de la configuración, seguridad, auditoría, integración y copias de seguridad. | 6 |
| Todos los usuarios | Requisitos transversales que afectan a cualquier usuario del sistema (por ejemplo, la autenticación). | 1 |

Actor abstracto y actores secundarios del diagrama general:

| Actor | Descripción |
|---|---|
| Usuario | Actor abstracto del que heredan Paciente, Médico, Personal Administrativo y Administrador. Es quien se autentica (CU23). |
| SSO | Sistema externo de inicio de sesión único que valida las credenciales (CU23). |
| Servicio de Notificaciones | Sistema externo que hace llegar al paciente las notificaciones y recordatorios (CU02). |
| Sistema hospitalario externo | Historia clínica electrónica, admisión y RIS/PACS con los que se integra el sistema (CU20). Se simulan mediante interfaces. |

Fuente: apartado 2 de la [Especificación de requisitos](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/blob/develop/docs/planificacion/Especificacion_de_Requisitos.pdf).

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
| RF17 | El sistema permitirá a los administradores configurar los parámetros del sistema, incluyendo los tipos de prueba, los protocolos, los horarios y las políticas de citación y prioridades. | Administradores del Sistema |
| RF18 | El sistema permitirá a los administradores gestionar los roles y permisos de los usuarios. | Administradores del Sistema |
| RF19 | El sistema permitirá a los administradores auditar las actividades realizadas en el sistema y los accesos a datos clínicos. | Administradores del Sistema |
| RF20 | El sistema permitirá a los administradores integrar otros sistemas hospitalarios. | Administradores del Sistema |
| RF21 | El sistema permitirá a los administradores generar estadísticas globales y reportes de uso. | Administradores del Sistema |
| RF22 | El sistema guardará copias temporales o estados en progreso de operaciones complejas antes de confirmar | Personal Administrativo |
| RF23 | El sistema exigirá a los usuarios autenticarse de forma segura mediante credenciales antes de acceder a cualquier funcionalidad, de modo que los datos clínicos solo sean accesibles por usuarios autorizados. | Todos los usuarios |
| RF24 | El sistema permitirá a los Administradores del Sistema crear una copia de seguridad de la base de datos en cualquier momento | Administradores del Sistema |

## Diagrama general de casos de uso

![Diagrama general de casos de uso](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/blob/develop/docs/diagramas/Diagrama%20CdU.jpg?raw=true)

## Casos de uso priorizados

| CU | RF | Prioridad | Fase | It. | Horas estimadas | Fase PUD | Responsable |
|---|---|---|---|---|---|---|---|
| CU01 | RF01 | Alta | 2 | 6 | 12 | Construcción | Óscar Carrasco Ramírez |
| CU02 | RF02 | Alta | 2 | 7 | 16 | Construcción | Carla Dacuña Fernández |
| CU03 | RF03 | Alta | 2 | 8 | 8 | Construcción | Álvaro Braojos Martín |
| CU04 | RF04 | Media | 3 | 13 | 10 | Construcción | Alberto Calvo de Mora Riballo |
| CU05 | RF05 | Media | 3 | 14 | 14 | Construcción | Pablo Pardo Sánchez |
| CU06 | RF06 | Alta | 1 | 3 | 29 | Elaboración | Pablo Pardo Sánchez |
| CU07 | RF07 | Media | 3 | 15 | 24 | Construcción | Óscar Carrasco Ramírez |
| CU08 | RF08 | Media | 2 | 9 | 30 | Construcción | Héctor Espinosa Navarro |
| CU09 | RF09 | Alta | 1 | 5 | 35 | Elaboración | Carla Dacuña Fernández |
| CU10 | RF10 | Alta | 1 | 4 | 21 | Elaboración | Alberto Calvo de Mora Riballo |
| CU11 | RF11 | Baja | 3 | 16 | 26 | Construcción | Álvaro Braojos Martín |
| CU12 | RF12 | Alta | 1 | 1 | 20 | Elaboración | Héctor Espinosa Navarro |
| CU13 | RF13 | Alta | 1 | 2 | 25 | Elaboración | Álvaro Braojos Martín |
| CU14 | RF14 | Media | 2 | 10 | 22 | Construcción | Pablo Pardo Sánchez |
| CU15 | RF15 | Media | 2 | 11 | 24 | Construcción | Óscar Carrasco Ramírez |
| CU16 | RF16 | Baja | 3 | 17 | 24 | Construcción | Héctor Espinosa Navarro |
| CU17 | RF17 | Baja | 3 | 19 | 32 | Construcción | Alberto Calvo de Mora Riballo |
| CU18 | RF18 | Baja | 3 | 20 | 34 | Construcción | Óscar Carrasco Ramírez |
| CU19 | RF19 | Baja | 4 | 21 | 30 | Construcción | Pablo Pardo Sánchez |
| CU20 | RF20 | Baja | 4 | 22 | 35 | Construcción | Álvaro Braojos Martín |
| CU21 | RF21 | Baja | 3 | 18 | 28 | Construcción | Carla Dacuña Fernández |
| CU22 | RF22 | Media | 2 | 12 | 31 | Construcción | Alberto Calvo de Mora Riballo |
| CU23 | RF23 | Baja | 4 | 23 | 16 | Construcción | Carla Dacuña Fernández |
| CU24 | RF24 | Baja | 4 | 24 | 20 | Construcción | Héctor Espinosa Navarro |

[← Volver al inicio](Home)
