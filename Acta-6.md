# Acta 6 - Reunión de Reorganización de la Planificación y Reparto de Casos de Uso

## Datos de la reunión

- **Fecha:** 24 de noviembre de 2026
- **Asistentes:**
  - Óscar Carrasco Ramírez
  - Carla Dacuña Fernández
  - Alberto Calvo de Mora Riballo
  - Pablo Pardo Sánchez
  - Álvaro Braojos Martín
  - *(Ausente: Héctor Espinosa Navarro)*

- **Objetivo de la reunión:** reorganizar la asignación de los casos de uso para evitar bloqueos entre fases, revisar la actualización del Plan de Desarrollo del Proyecto (PUD), concretar el alcance de la fase de análisis, establecer los hitos previos a la implementación y coordinar la organización del trabajo teórico en parejas.

---

## Orden del día

1. Reorganización del flujo de trabajo y asignación individual de casos de uso.
2. Actualización del documento de Planificación del PUD.
3. Alcance de las fases de requisitos, análisis y diseño.
4. Planificación de la implementación, pruebas y gestión de versiones.
5. Organización del trabajo teórico en parejas.

---

## Desarrollo de la reunión

### 1. Reorganización del flujo de trabajo y reparto de casos de uso

Para evitar dependencias y tiempos de espera entre miembros del equipo al avanzar por las distintas fases, se acordó que cada integrante desarrollará de forma completa los casos de uso que le sean asignados.

Al haber un total de 24 casos de uso divididos en cuatro niveles de prioridad, el equipo decidió repartirlos a razón de **4 casos de uso por persona** (uno de cada prioridad), permitiendo así que todos puedan trabajar en paralelo sin solaparse durante las fases iniciales. Asimismo, se recordó que cada miembro debe abrir sus propias incidencias (*issues*) y *Pull Requests* para reflejar individualmente su trabajo en el repositorio.

Durante la sesión se revisó una propuesta de reparto ya preparada por Héctor en el repositorio (pendiente de aceptar la *Pull Request* correspondiente), validando la asignación realizada y aclarando el ajuste necesario en el caso de uso 13, cuya incidencia ya había sido abierta previamente por Carla.

### 2. Actualización del Plan de Desarrollo del Proyecto (PUD)

Se abordó la necesidad de reflejar este cambio organizativo en el documento del Plan de Desarrollo del Proyecto (PUD) subido en la wiki.

El equipo acordó:

- Conservar la planificación original sin eliminarla.
- Incorporar una nueva versión o anexo justificando el cambio de criterio por motivos de tiempo y coordinación.
- Sustituir en las tablas de la nueva planificación el reparto conjunto por el nombre del responsable individual de cada caso de uso.

Alberto asumió la responsabilidad de actualizar el documento e incorporar el nuevo PDF en la wiki.

### 3. Alcance de requisitos, análisis y diseño

Tras las indicaciones recibidas de la profesora en la sesión anterior, se confirmó que en la **fase de análisis no es necesario elaborar diagramas individuales** por cada caso de uso, siendo suficiente con los diagramas generales del proyecto.

Ante la duda sobre qué contenido debe documentarse exactamente en la fase de análisis al prescindir de los diagramas, se planteó revisar qué documentación explicativa corresponde incluir y consultar con la profesora si fuera necesario.

Se fijó como objetivo completar las fases de **requisitos, análisis y diseño** de todos los casos de uso antes del próximo lunes.

### 4. Implementación, pruebas y gestión de versiones

El equipo acordó que, una vez finalizadas las fases de requisitos, análisis y diseño, se coordinará el inicio de la fase de implementación. No obstante, se señaló la conveniencia de comenzar a implementar alguna funcionalidad antes del lunes para poder mostrar avances de código a la profesora.

Respecto a las pruebas y el desarrollo, se destacaron dos criterios clave:

- **Pruebas cruzadas:** los integrantes se turnarán para ejecutar las pruebas de los casos de uso implementados por otros compañeros, evitando que cada desarrollador valide únicamente su propio código.
- **Estandarización con IA:** se utilizará un *prompt* común para mantener la coherencia en el desarrollo asistido.

Por su parte, Óscar se ofreció a encargarse de gestionar la *release* de la primera versión.

### 5. Organización del trabajo teórico

Finalmente, se trató la organización del segundo trabajo de la parte teórica (cuya entrega coincide con la de prácticas, prevista para el 15 de diciembre).

El trabajo consta de 3 problemas que deben resolverse dividiendo al equipo de 6 personas en **3 parejas**, de modo que cada pareja trabaje de forma rotativa en un paso de cada problema, siguiendo la misma dinámica de repositorio e incidencias utilizada en prácticas.

Dado que Héctor no estuvo presente en la reunión, se acordó realizar el reparto definitivo de las parejas a través del grupo de comunicación del equipo.

---

## Acuerdos adoptados

1. Asignar los 24 casos de uso de forma individual (4 por integrante, uno de cada prioridad) para evitar bloqueos entre fases.
2. Mantener la planificación original del PUD en la wiki y añadir una nueva planificación actualizada con los responsables individuales y la justificación del cambio.
3. No elaborar diagramas individuales en la fase de análisis, utilizando únicamente los diagramas generales del sistema.
4. Finalizar las fases de requisitos, análisis y diseño de todos los casos de uso antes del lunes siguiente, intentando adelantar parte de la implementación.
5. Realizar las pruebas de forma cruzada entre los miembros del equipo y emplear un *prompt* común durante la implementación.
6. Que cada integrante gestione sus propias incidencias (*issues*) y *Pull Requests* en GitHub.
7. Dividir el equipo en 3 parejas para abordar los 3 problemas del trabajo teórico utilizando el mismo flujo de trabajo con repositorio e incidencias.

---

## Tareas pendientes

| Tarea | Responsable | Fecha límite |
| :--- | :--- | :--- |
| Completar requisitos, análisis y diseño de los 4 casos de uso asignados | Todos los miembros del equipo | Lunes siguiente |
| Adelantar la implementación inicial de algún caso de uso para mostrar código | Equipo completo | Antes del lunes |
| Definir qué documentación exacta incluir en la fase de análisis sin diagramas (y consultar a la profesora si persisten dudas) | Equipo completo | Antes del lunes |
| Gestionar la *release* de la primera versión del sistema | Óscar Carrasco Ramírez | Cuando esté lista la v1 |
| Acordar las 3 parejas y el orden de rotación para el trabajo teórico a través del grupo | Equipo completo | Lo antes posible |

---

## Dudas y cuestiones pendientes

- Confirmar con exactitud qué contenido textual o descriptivo debe incluirse en la fase de análisis al no requerirse diagramas individuales.
- Acordar el *prompt* común que utilizará el equipo para mantener homogeneidad en la fase de implementación.
- Definir el reparto cruzado para la ejecución de pruebas una vez finalice el diseño.
- Cerrar la formación de las 3 parejas y el reparto de turnos para los problemas del trabajo teórico (entrega el 15 de diciembre).

---

## Próxima reunión

No se fijó una fecha concreta durante la sesión. El equipo acordó coordinar el reparto de parejas del trabajo teórico por el grupo de mensajería y volver a reunirse tras completar el diseño de los casos de uso para organizar la fase de implementación y el reparto de pruebas cruzadas.

---

**Fin del Acta 6**