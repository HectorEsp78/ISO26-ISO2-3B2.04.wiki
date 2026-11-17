# Planificación

## Restricciones del proyecto
https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/blob/f1fe3393d97f6bdbf5d34a79922f4b7074e0255b/docs/Restricciones_del_proyecto.pdf
- Coste It0: 1000€
- Coste ItN: 2000€
- Dedicación: 40 (Horas/Semana)
- Trabajo de Teoría 1: 13/11
- Fecha de terminación: 15/12
- Equipo: 6 personas · Precio por hora: 25€

Horas Reales en el siguiente enlace:

https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/alberto_calvo3_alu_uclm_es/Documents/Horas%20ISO%202026.xlsx?d=w1392022da95c494abfb75d0cf707a035&csf=1&web=1&e=5XB2wJ

## Fases e iteraciones

| It. | Fase | Caso de uso (prioridad) | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|---|---|---|---|---|---|---|---|
| 0 | Inicio | Visión, casos de uso y plan | — | — | — | — | — |
| 1 | Elaboración | CU12 (1) | 2 | 4 | 4 | 7 | 3 |
| 2 | Elaboración | CU13 (1) | 2 | 5 | 5 | 10 | 3 |
| 3 | Elaboración | CU06 (1) | 4 | 6 | 8 | 8 | 3 |
| 4 | Elaboración | CU10 (1) | 2 | 3 | 5 | 8 | 3 |
| 5 | Elaboración | CU09 (1) | 3 | 5 | 8 | 14 | 5 |
| 6 | Construcción | CU01 (2) | 1 | 2 | 3 | 5 | 1 |
| 7 | Construcción | CU02 (2) | 1 | 3 | 4 | 6 | 2 |
| 8 | Construcción | CU03 (2) | 1 | 1 | 2 | 3 | 1 |
| 9 | Construcción | CU08 (2) | 3 | 4 | 7 | 12 | 4 |
| 10 | Construcción | CU14 (2) | 2 | 4 | 5 | 8 | 3 |
| 11 | Construcción | CU15 (2) | 2 | 5 | 5 | 9 | 3 |
| 12 | Construcción | CU22 (2) | 3 | 6 | 6 | 12 | 4 |
| 13 | Construcción | CU04 (3) | 1 | 2 | 1 | 4 | 2 |
| 14 | Construcción | CU05 (3) | 1 | 3 | 6 | 3 | 1 |
| 15 | Construcción | CU07 (3) | 3 | 5 | 7 | 8 | 1 |
| 16 | Construcción | CU11 (3) | 2 | 4 | 6 | 10 | 4 |
| 17 | Construcción | CU16 (3) | 1 | 6 | 6 | 9 | 2 |
| 18 | Construcción | CU21 (3) | 4 | 10 | 15 | 17 | 10 |
| 19 | Construcción | CU17 (3) | 5 | 11 | 24 | 50 | 12 |
| 20 | Construcción | CU18 (3) | 3 | 8 | 18 | 32 | 9 |
| 21 | Construcción | CU19 (4) | 3 | 8 | 16 | 30 | 8 |
| 22 | Construcción | CU20 (4) | 5 | 8 | 10 | 7 | 5 |
| 23 | Construcción | CU23 (4) | 2 | 3 | 5 | 3 | 3 |
| 24 | Construcción | CU24 (4) | 2 | 4 | 7 | 4 | 3 |
| N | Transición | Integración, despliegue y manual | — | — | — | — | — |

---

## Detalle por iteración

### It0: Inicio
**Días:** 5  · **Coste:** 1000€

### It1: CU12
R 2 · A 4 · D 4 · I 7 · P 3

Constituye la base del sistema, ya que el resto de funcionalidades requieren disponer de pacientes registrados.
* A moderado: requiere identificar la información clínica y administrativa que debe almacenarse.
* D moderado: diseño de formularios, validaciones y acceso a la base de datos.
* I baja: se compone principalmente de operaciones CRUD y persistencia de datos.
* P moderada: es necesario verificar la integridad y consistencia de la información gestionada.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa | 1 | 0 | 1 | 1 | 0 |  
| Carla Dacuña | 1 | 0 | 1 | 1 | 0 |  
| Pablo Pardo | 0 | 1 | 1 | 1 | 0 |  
| Álvaro Braojos | 0 | 1 | 1 | 1 | 1 | 
| Óscar Carrasco | 0 | 1 | 0 | 1 | 1 |  
| Alberto Calvo de Mora | 0 | 1 | 0 | 2 | 1 |  


**Horas:** 20h  · **Días:** 6/8= 1d  · **Coste:** 500€

### It2: CU13 
R 2 · A 5 · D 5 · I 10 · P 3

Implementa la funcionalidad principal del sistema al permitir asignar, modificar y cancelar citas.
* A alto: requiere definir reglas de negocio relacionadas con disponibilidad y conflictos de horarios.
* D alto: debe coordinar la interacción entre pacientes, agendas y citas médicas.
* I alta: incorpora una mayor cantidad de lógica de negocio que el resto de iteraciones.
* P moderada: es necesario validar escenarios alternativos y evitar solapamientos de citas.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa | 1 | 0 | 0 | 1 | 1 |  
| Carla Dacuña | 1 | 1 | 1 | 1 | 1 |  
| Pablo Pardo | 0 | 1 | 1 | 2 | 1 |  
| Álvaro Braojos | 0 | 1 | 1 | 2 | 0 | 
| Óscar Carrasco | 0 | 1 | 1 | 2 | 0 |  
| Alberto Calvo de Mora | 0 | 1 | 1 | 2 | 0 |  


**Horas:** 25h  · **Días:** 6/8= 1d  · **Coste:** 625€

### It3: CU06
R 4 · A 6 · D 8 · I 8 · P 3

Crea la entidad central Solicitud, de la que dependen el estado de las solicitudes (CU08), las agendas (CU14) y la lista de espera (CU15). Por eso es de Elaboración.
* R: cerrar los datos de la solicitud (indicación clínica, justificación y prioridad urgente, preferente u ordinario) y qué requisitos del catálogo se muestran al médico.
* A y D: modelo de Solicitud, su estado inicial (pendiente de citar) y el contrato cliente/servidor para crearla, pensado para que lo reutilicen los CU posteriores.
* I: formulario, validaciones, persistencia y API del servidor.
* P: campos obligatorios, prioridad válida y tipo de prueba inactivo.
* Riesgo: la configuración del catálogo de pruebas llega en una iteración posterior, así que hasta entonces se usa un catálogo de ejemplo.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |1 |1 |2 |0 | 
| Carla Dacuña |1 |1 |1 |2 |0 | 
| Pablo Pardo |1 |1 |1 |1 |0 | 
| Álvaro Braojos |1 |1 |1 |1 |1 | 
| Óscar Carrasco |0 |1 |2 |1 |1 | 
| Alberto Calvo de Mora |0 |1 |2 |1 |1 | 

**Horas:** 29h · **Días:** 7/8= 1d · **Coste:** 725€

### It4: CU10

R 2 · A 3 · D 5 · I 8 · P 3

Este caso de uso permite registrar la realización de las pruebas diagnósticas y las incidencias ocurridas durante las mismas.
* R es bajo porque los datos básicos de una prueba y de una solicitud ya proceden de CU06 y están definidos previamente.
* A y D se dedican principalmente a decidir qué información debe quedar registrada tras la realización de la prueba (fecha, estado, incidencias y observaciones) y cómo se relaciona con las solicitudes existentes.
* I es la parte principal, ya que incluye las pantallas de registro, persistencia de los resultados y actualización automática del estado de la solicitud diagnóstica.
* P contempla la comprobación de pruebas realizadas correctamente, pruebas canceladas e incidencias registradas por el médico.
* Riesgo: cualquier cambio posterior en la estructura de las solicitudes o los informes podría obligar a modificar este módulo.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa | 1 | 0 | 1 | 1 | 1 |  
| Carla Dacuña | 1 | 0 | 1 | 1 | 1 |  
| Pablo Pardo | 0 | 0 | 1 | 1 | 1 |  
| Álvaro Braojos | 0 | 1 | 1 | 1 | 0 |  
| Óscar Carrasco | 0 | 1 | 1 | 2 | 0 |  
| Alberto Calvo de Mora | 0 | 1 | 0 | 2 | 0 |  


**Horas:** 21h · **Días:** 6/8= 1d · **Coste:** 525€

### It5: CU09 

R 3 · A 5 · D 8 · I 14 · P 5 
Este caso de uso permite al médico crear informes y consultar los informes e imágenes diagnósticas asociadas a sus pacientes.
* R es superior al de otros casos porque es necesario determinar qué información clínica debe incluirse en los informes y qué datos pueden visualizar los diferentes usuarios.
* A y D tienen un peso importante porque hay que definir la estructura de los informes diagnósticos, la relación con las pruebas realizadas y el modelo de acceso a imágenes asociadas.
* I es la actividad principal, ya que incluye la creación, edición y consulta de informes, además de los mecanismos de almacenamiento y recuperación de la información.
* P contempla la validación de la asociación entre pacientes, pruebas e informes, así como la correcta visualización de las imágenes vinculadas.
* Riesgo: futuras integraciones con sistemas externos de imagen médica pueden requerir ajustes en el diseño inicial.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |2 |2 |1 | 
| Carla Dacuña |1 |1 |2 |2 |1 | 
| Pablo Pardo |1 |1 |1 |2 |1 | 
| Álvaro Braojos |0 |1 |1 |2 |1 | 
| Óscar Carrasco |0 |1 |1 |3 |1 | 
| Alberto Calvo de Mora |0 |1 |1 |3 |0 | 


**Horas:**35h · **Días:**8/8= 1d · **Coste:** 875€

### It6: CU01

R 1 · A 2 · D 3 · I 5 · P 1 
Este caso de uso permite al paciente consultar sus citas programadas y realizar acciones sobre ellas, incluyendo la confirmación, la solicitud de cambio o la cancelación de una cita.
* R es reducido porque los requisitos del proceso de gestión de citas están claramente definidos en el requisito funcional.
* A se dedica a identificar las validaciones necesarias para cada acción (confirmación, modificación y cancelación) y las restricciones de agenda asociadas.
* D se centra en diseñar las pantallas de consulta y gestión de citas, así como las interacciones con el sistema de planificación.
* I constituye la mayor parte del esfuerzo al requerir el desarrollo de operaciones de consulta, actualización del estado de las citas y comunicación con los módulos de agenda.
* P consiste en verificar que las modificaciones realizadas por el paciente se registran correctamente y que las agendas mantienen la coherencia.
* Riesgo: posibles conflictos de disponibilidad y sincronización cuando varios usuarios o administrativos intentan modificar una misma cita.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |1 |0 |1 | 
| Carla Dacuña |0 |0 |1 |1 |0 | 
| Pablo Pardo |0 |0 |1 |1 |0 | 
| Álvaro Braojos |0 |0 |0 |1 |0 | 
| Óscar Carrasco |0 |1 |0 |1 |0 | 
| Alberto Calvo de Mora |0 |1 |0 |1 |0 | 


**Horas:** 12h · **Días:** 5/8= 1d · **Coste:** 300€

### It7: CU02

R 1 · A 3 · D 4 · I 6 · P 2 
Este caso de uso permite al paciente recibir y consultar notificaciones relacionadas con próximas citas, preparación previa de pruebas y disponibilidad de informes médicos.
* R es bajo porque los tipos de notificaciones requeridos están definidos desde el inicio.
* A se destina a determinar los eventos que generan avisos y las reglas de envío y visualización.
* D incluye el diseño del mecanismo de notificaciones y la presentación de avisos dentro de la aplicación.
* I representa la mayor carga de trabajo al requerir la generación automática de recordatorios y su integración con citas, pruebas e informes.
* P verifica que las notificaciones se generan en los momentos adecuados y contienen la información correcta.
* Riesgo: dependencias con otros módulos del sistema, ya que cualquier cambio en citas o informes puede afectar al funcionamiento de los avisos.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa | 1|0 |1 |1 |0 | 
| Carla Dacuña | 0|0 |1 |1 |0 | 
| Pablo Pardo | 0|0 |1 |1 |0 | 
| Álvaro Braojos | 0|1 |1 |1 |0 | 
| Óscar Carrasco | 0|1 |0 |1 |1 | 
| Alberto Calvo de Mora | 0|1 |0 |1 |1 | 


**Horas:** 16h · **Días:**5/8= 1d · **Coste:**400€

### It8: CU03

R 1 · A 1 · D 2 · I 3 · P 1
Este caso de uso permite al paciente consultar el historial de pruebas diagnósticas realizadas y la información asociada a cada una de ellas.
* R es mínimo porque la funcionalidad está claramente definida y tiene poco impacto sobre otros módulos.
* A se centra en determinar qué información debe mostrarse y los criterios de filtrado o consulta.
* D consiste en diseñar la interfaz de visualización y la estructura de acceso a los datos históricos.
* I requiere desarrollar las consultas necesarias para recuperar la información almacenada y presentarla al usuario.
* P incluye la validación de la información mostrada y la comprobación de la integridad de los datos recuperados.
* Riesgo: acceso a información incompleta o inconsistente debido a errores de registro en sistemas anteriores.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |1 |0 |1 | 
| Carla Dacuña |0 |0 |1 |0 |0 | 
| Pablo Pardo |0 |0 |0 |0 |0 | 
| Álvaro Braojos |0 |0 |0 |1 |0 | 
| Óscar Carrasco |0 |0 |0 |1 |0 | 
| Alberto Calvo de Mora |0 |1 |0 |1 |0 | 


**Horas:** 8h · **Días:**5/8= 1d · **Coste:** 200€

### It9: CU08

R 3 · A 4 · D 7 · I 12 · P 4 
Este caso de uso permite al médico consultar y gestionar el estado de las solicitudes de pruebas diagnósticas y acceder a las agendas disponibles.
* R se dedica a definir los estados que puede adoptar una solicitud y las operaciones permitidas sobre cada uno de ellos.
* A y D se centran en el flujo de estados de las solicitudes y en la definición de los servicios necesarios para consultar y actualizar la información.
* I concentra la mayor parte del esfuerzo porque es necesario implementar búsquedas, filtros, cambios de estado y la consulta de agendas relacionadas.
* P verifica que las transiciones entre estados sean correctas y que las solicitudes mostradas correspondan realmente al médico que las consulta.
* Riesgo: depende directamente del modelo de solicitudes definido en CU06; cualquier cambio en este podría afectar al funcionamiento del caso de uso.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |2 |2 |0 | 
| Carla Dacuña |1 |0 |1 |2 |0 | 
| Pablo Pardo |1 |1 |1 |2 |1 | 
| Álvaro Braojos |0 |1 |1 |2 |1 | 
| Óscar Carrasco |0 |1 |1 |2 |1 | 
| Alberto Calvo de Mora |0 |1 |1 |2 |1 | 


**Horas:** 30h · **Días:**7/8= 1d · **Coste:** 750€

### It10: CU14

R 2 · A 4 · D 5 · I 8 · P 3
- Reutiliza el modelo de citas de CU13 (ya resuelto en Elaboración), por eso R y A son bajos.
- I: vista de la agenda diaria de cada médico y gestión de huecos de disponibilidad (alta, modificación y bloqueo).
- P: comprobar que no se solapan huecos con citas ya asignadas.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |1 |1 |1 | 
| Carla Dacuña |1 |0 |1 |1 |1 | 
| Pablo Pardo |0 |1 |1 |1 |1 | 
| Álvaro Braojos |0 |1 |1 |1 |0 | 
| Óscar Carrasco |0 |1 |1 |2 |0 | 
| Alberto Calvo de Mora |0 |1 |0 |2 |0 | 


**Horas:** 22h · **Días:**6/8= 1d · **Coste:** 550€

### It11: CU15 

R 2 · A 5 · D 5 · I 9 · P 3
- Algo más que CU14 porque, además de la lista de espera, hay que ordenar por prioridad (urgente, preferente, ordinario, de CU06).
- I: gestión de la lista, cambio de prioridad y asignación de huecos libres de la agenda (CU14) a pacientes.
- P: orden correcto por prioridad y que un hueco no se asigne dos veces.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |1 |1 |1 | 
| Carla Dacuña |1 |1 |1 |1 |1 | 
| Pablo Pardo |0 |1 |1 |1 |1 | 
| Álvaro Braojos |0 |1 |1 |2 |0 | 
| Óscar Carrasco |0 |1 |1 |2 |0 | 
| Alberto Calvo de Mora |0 |1 |0 |2 |0 | 


**Horas:** 24h · **Días:**6/8= 1d · **Coste:** 600€

### It12: CU22

R 3 · A 6 · D 6 · I 12 · P 4
- R y A: decidir qué operaciones se consideran complejas (por ejemplo, reprogramar varias citas o asignar huecos de la lista de espera) y qué pasa si se abandona (caducidad, recuperación).
- D: cómo se guarda el estado intermedio y cómo se aplica o se revierte al confirmar.
- I: persistencia del estado temporal, confirmación, cancelación y recuperación.
- P: probar confirmar, cancelar y recuperar tras un fallo.
- Riesgo: si hay que aplicarlo a muchas operaciones distintas, las horas suben.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |1 |1 |2 |1 | 
| Carla Dacuña |1 |1 |1 |2 |1 | 
| Pablo Pardo |1 |1 |1 |2 |1 | 
| Álvaro Braojos |0 |1 |1 |2 |1 | 
| Óscar Carrasco |0 |1 |1 |2 |0 | 
| Alberto Calvo de Mora |0 |1 |1 |2 |0 | 


**Horas:** 31h · **Días:** 6/8= 1d · **Coste:** 775€

### It13: CU04

R 1 · A 2 · D 1 · I 4 · P 2
Este caso de uso permite al paciente registrar incidencias relacionadas con el servicio y cumplimentar encuestas de satisfacción sobre la atención recibida.
* R es reducido porque las funcionalidades de incidencias y encuestas están claramente definidas.
* A se dedica a identificar los datos que deben almacenarse y el flujo de comunicación de incidencias.
* D tiene un esfuerzo moderado al tratarse de formularios sencillos y procesos de registro básicos.
* I representa la mayor carga al requerir el desarrollo de formularios, almacenamiento de respuestas y gestión de incidencias.
* P consiste en verificar el correcto registro de la información y el tratamiento adecuado de las respuestas enviadas.
* Riesgo: crecimiento del volumen de incidencias o respuestas que obligue a revisar los mecanismos de almacenamiento y gestión.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |1 |0 |1 | 
| Carla Dacuña |0 |0 |0 |0 |1 | 
| Pablo Pardo |0 |0 |0 |1 |0 | 
| Álvaro Braojos |0 |0 |0 |1 |0 | 
| Óscar Carrasco |0 |1 |0 |1 |0 | 
| Alberto Calvo de Mora |0 |1 |0 |1 |0 | 


**Horas:** 10h · **Días:** 5/8= 1d · **Coste:** 250€

### It14: CU05
R 1 · A 3 · D 6 · I 3 · P 1

* Es de solo lectura y el requisito está claro (periodicidad y próxima revisión), por eso R e I son bajos.
* A y D: qué se muestra de cada seguimiento (tipo de prueba, periodicidad, última realización, próxima revisión y si tiene cita) y cómo se calcula el estado "pendiente de cita" cruzando seguimientos y citas. D es lo más alto porque define el contrato de consulta entre cliente y servidor.
* I: listado y detalle, sin lógica de escritura.
* P: paciente con y sin seguimientos, y revisión vencida sin cita.
* Riesgo: se implementa antes que CU07, que es el que crea las prescripciones, así que se prueba con prescripciones simuladas.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |1 |1 |1 |
| Carla Dacuña |0 |0 |1 |1 |0 | 
| Pablo Pardo |0 |0 |1 |1 |0 | 
| Álvaro Braojos |0 |1 |1 |0 |0 | 
| Óscar Carrasco |0 |1 |1 |0 |0 | 
| Alberto Calvo de Mora |0 |1 |1 |0 |0 | 

**Horas:** 14h · **Días:** 5/8= 1d · **Coste:** 350€

### It15: CU07
R 3 · A 5 · D 7 · I 8 · P 1

* Parte de la solicitud de CU06 y añade la periodicidad: qué intervalos se admiten, cuándo termina un seguimiento y qué pasa si se finaliza antes de tiempo.
* A y D: modelo del seguimiento activo y cómo se generan automáticamente las siguientes necesidades de cita según la periodicidad (apoyado en el temporizador del sistema).
* I: prescripción del seguimiento, cálculo de las próximas fechas y generación de las necesidades de cita.
* P: periodicidad válida y fechas generadas correctamente.
* Riesgo: P es bajo para lógica de fechas; si aparecen errores de cálculo, las horas suben.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |2 |1 |1 | 
| Carla Dacuña |1 |1 |1 |1 |0 | 
| Pablo Pardo |1 |1 |1 |1 |0 |
| Álvaro Braojos |0 |1 |1 |1 |0 | 
| Óscar Carrasco |0 |1 |1 |2 |0 | 
| Alberto Calvo de Mora |0 |1 |1 |2 |0 | 

**Horas:** 24h · **Días:** 7/8= 1d · **Coste:** 600€

### It16: CU11 

R 2 · A 4 · D 6 · I 10 · P 4 
Este caso de uso permite al médico consultar estadísticas relacionadas con sus solicitudes diagnósticas, tiempos de espera, utilización de recursos y seguimiento de pacientes.
* R es relativamente bajo porque los indicadores generales vienen definidos en el requisito funcional.
* A y D se destinan principalmente a determinar qué métricas deben calcularse, cómo se obtienen a partir de los datos existentes y cómo presentarlas al usuario.
* I es la parte principal al requerir consultas agregadas sobre diferentes módulos del sistema y la generación de paneles de información estadística.
* P incluye la validación de los cálculos obtenidos y la comprobación de que los valores mostrados coinciden con los datos almacenados.
* Riesgo: las modificaciones futuras en los módulos de citas, solicitudes o seguimientos pueden obligar a revisar los algoritmos de cálculo de las estadísticas.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |1 |2 |0 | 
| Carla Dacuña |1 |0 |1 |2 |0 | 
| Pablo Pardo |0 |1 |1 |2 |1 | 
| Álvaro Braojos |0 |1 |1 |2 |1 | 
| Óscar Carrasco |0 |1 |1 |1 |1 | 
| Alberto Calvo de Mora |0 |1 |1 |1 |1 | 


**Horas:** 26h · **Días:** 6/8= 1d · **Coste:** 650€

### It17: CU16

R 1 · A 6 · D 6 · I 9 · P 2
- El requisito está claro (ocupación, tiempos de espera y cancelaciones), por eso R es mínimo.
- A y D: definir cómo se calcula cada indicador a partir de los datos de citas (CU13), agendas (CU14) y lista de espera (CU15).
- I: consultas agregadas y pantalla del informe. P bajo porque es una funcionalidad de solo lectura.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |1 |1 |1 |1 | 
| Carla Dacuña |0 |1 |1 |1 |1 | 
| Pablo Pardo |0 |1 |1 |1 |0 | 
| Álvaro Braojos |0 |1 |1 |2 |0 | 
| Óscar Carrasco |0 |1 |1 |2 |0 | 
| Alberto Calvo de Mora |0 |1 |1 |2 |0 | 


**Horas:** 24h · **Días:**6/8= 1d · **Coste:** 600€

### It18: CU21 

R 4 · A 10 · D 15 · I 17 · P 10
- Generaliza los informes de CU11 y CU16 a **todo el sistema**, así que depende de los datos de casi todos los CU anteriores.
- D alto: diseñar consultas agregadas eficientes sobre todos los módulos y un formato común de reportes.
- P alto: verificar que los cálculos son correctos con muchos datos y distintos filtros (fechas, servicio, médico).
- Es la iteración de prioridad 3 más costosa tras CU17 y CU18, de ahí los 2 días.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |1 |3 |2 |2 | 
| Carla Dacuña |1 |1 |3 |3 |2 | 
| Pablo Pardo |1 |2 |3 |3 |2 | 
| Álvaro Braojos |1 |2 |2 |3 |2 | 
| Óscar Carrasco |0 |2 |2 |3 |1 | 
| Alberto Calvo de Mora |0 |2 |2 |3 |1 | 


**Horas:**56h · **Días:**11/8= 2d · **Coste:** 1400€

### It19: CU17 

R 5 · A 11 · D 24 · I 50 · P 12
- Es la base de otros CU (citas, listas de espera, pruebas), así que hay que modelarla bien y definir cómo lo usan los demás.
- Implementación: unas 10 h por parámetro (modelo, persistencia, API del servidor y pantalla del cliente), de ahí las 50 h de I.
- Pruebas: reglas de validación y combinaciones (por ejemplo, horarios que se solapan).

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa | 1| 1| 4| 9| 2| 
| Carla Dacuña | 1| 2| 4| 9| 2| 
| Pablo Pardo | 1| 2| 4| 8| 2| 
| Álvaro Braojos | 1| 2| 4| 8| 2| 
| Óscar Carrasco | 1| 2| 4| 8| 2| 
| Alberto Calvo de Mora | 0| 2| 4| 8| 2| 


**Horas:** 102h · **Días:** 18/8= 3d · **Coste:** 2550€

### It20: CU18 

R 3 · A 8 · D 18 · I 32 · P 9
- Hay que definir los roles (paciente, médico, personal administrativo, administrador) y lo qué puede hacer cada uno.
- Es **transversal**: el diseño debe decidir cómo cada operación del servidor comprueba los permisos. Eso explica que D sea alto.
- Implementación: unas 16 h para usuarios, roles y permisos con sus pantallas, y otras 16 h para aplicar las comprobaciones en el resto del sistema.
- Pruebas: acceso permitido y denegado por rol en las operaciones principales.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa | 1| 1| 3| 5| 2| 
| Carla Dacuña | 1| 1| 3| 5| 2| 
| Pablo Pardo | 1| 1| 3| 5| 2|
| Álvaro Braojos | 0| 1| 3| 5| 1| 
| Óscar Carrasco | 0| 2| 3| 6| 1| 
| Alberto Calvo de Mora | 0| 2| 3| 6| 1| 


**Horas:** 70h · **Días:**14/8= 2d · **Coste:** 1750€

### It21: CU19 

R 3 · A 8 · D 16 · I 30 · P 8
- Hay que decidir qué eventos se registran (quién, qué, cuándo y sobre qué paciente) y cómo se registran **sin tocar cada CU a mano**.
- Implementación: unas 15 h para el registro automático de eventos y otras 15 h para la consulta con filtros y su pantalla.
- Algo menor que roles porque el modelo es más simple, pero depende de engancharse a las operaciones de los demás CU.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa | 1| 1| 3| 5| 1| 
| Carla Dacuña | 1| 1| 3| 5| 1| 
| Pablo Pardo | 1| 1| 3| 5| 1| 
| Álvaro Braojos | 0| 1| 3| 5| 1| 
| Óscar Carrasco | 0| 2| 2| 5| 2| 
| Alberto Calvo de Mora | 0| 2| 2| 5| 2| 


**Horas:** 65h · **Días:**13/8= 2d · **Coste:** 1625€

### It22: CU20 

R 5 · A 8 · D 10 · I 7 · P 5
- R y A altos por **incertidumbre**: los sistemas hospitalarios externos no están definidos y hay que acordar qué datos se intercambian y con qué formato.
- D: interfaz de integración desacoplada (adaptador) para no atar el sistema a un proveedor concreto.
- I baja respecto al diseño: solo se implementa el punto de integración genérico, no cada sistema externo.
- P: pruebas contra un sistema externo simulado. Riesgo: si se exige integrar un sistema real, las horas suben.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |1 |2 |1 |1 | 
| Carla Dacuña |1 |1 |2 |1 |1 | 
| Pablo Pardo |1 |1 |2 |1 |1 | 
| Álvaro Braojos |1 |1 |2 |1 |1 | 
| Óscar Carrasco |1 |2 |1 |1 |1 | 
| Alberto Calvo de Mora |0 |2 |1 |2 |0 | 


**Horas:** 35h · **Días:**8/8= 1d · **Coste:** 875€

### It23: CU23

**R 2 · A 3 · D 5 · I 3 · P 3**

* R baja porque el requisito está muy acotado: todo acceso pasa por un login previo con credenciales.
* A: decidir dónde se valida la autenticación (cliente o servidor) y cómo se controla la sesión antes de permitir el acceso a las funcionalidades.
* D es la parte principal. Hay que definir cómo se almacenan las credenciales de forma segura (hash con sal), qué pasa cuando el login falla o se bloquea la cuenta, y cómo se impide entrar a cualquier pantalla sin estar autenticado.
* I se queda contenida porque se usan librerías estándar de hashing y de gestión de sesión.
* P: comprobar que con credenciales válidas se entra, que con credenciales inválidas se rechaza el acceso y que no se puede llegar a ningún dato clínico sin autenticarse.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |1 |0 |1 | 
| Carla Dacuña |1 |0 |0 |1 |0 | 
| Pablo Pardo |0 |1 |1 |0 |0 | 
| Álvaro Braojos |0 |1 |1 |0 |1 | 
| Óscar Carrasco |0 |1 |1 |1 |0 | 
| Alberto Calvo de Mora |0 |0 |1 |1 |1 | 


**Horas:** 16h · **Días:**5/8= 1d · **Coste:** 400€

### It24: CU24

R 2 · A 4 · D 7 · I 4 · P 3
- I baja porque el volcado se apoya en las herramientas del propio gestor de base de datos.
- D es la parte principal: dónde y con qué nombre se guarda la copia, cómo se lanza desde el cliente y cómo garantizar que sea consistente sin parar el servidor.
- P: comprobar que la copia generada se puede restaurar correctamente.

| Integrante | R | A | D | I | P | 
|---|---|---|---|---|---|
| Héctor Espinosa |1 |0 |2 |0 |1 | 
| Carla Dacuña |1 |0 |1 |0 |0 | 
| Pablo Pardo |0 |1 |1 |1 |0 | 
| Álvaro Braojos |0 |1 |1 |1 |1 | 
| Óscar Carrasco |0 |1 |1 |1 |0 | 
| Alberto Calvo de Mora |0 |1 |1 |1 |1 | 


**Horas:** 20h · **Días:**6/8= 1d · **Coste:** 500€

### ItN: Transición
**Días:** 10 · **Coste:** 2.000 €

---

## Total del proyecto
- **Total días** = Σ días de los CU + Fase Inicio (5) + Fase Transición (10)= 29 + 5 + 10= 44 dias
- **Total horas:** 735 horas 
- **Total coste:** 18375€ + 1000€ (Inicio) + 2000€ (Transicion) = 21375€


## Calendario y versiones