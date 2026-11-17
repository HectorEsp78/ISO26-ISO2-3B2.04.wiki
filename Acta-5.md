# Acta 5 - Reunión de Planificación de la Implementación y Revisión de la Documentación

## Datos de la reunión

- **Fecha:** 17 de noviembre de 2026
- **Asistentes:**
  - Héctor Espinosa Navarro
  - Óscar Carrasco Ramírez
  - Carla Dacuña Fernández
  - Pablo Pardo Sánchez
  - Álvaro Braojos Martín
  - Alberto Calvo de Mora Riballo

- **Objetivo de la reunión:** revisar la planificación del proyecto, preparar el inicio de la implementación, corregir inconsistencias detectadas en la documentación y acordar el flujo de trabajo para el desarrollo de los casos de uso.

---

## Orden del día

1. Revisión del estado actual del proyecto.
2. Análisis de la planificación del PUD.
3. Definición de la arquitectura técnica.
4. Organización del desarrollo de los casos de uso.
5. Revisión de la gestión de calidad y configuración.
6. Corrección de documentación y planificación.
7. Asignación de responsabilidades.
8. Planificación de la primera versión funcional.

---

## Desarrollo de la reunión

### 1. Estado actual del proyecto

Se confirmó que la documentación correspondiente a la primera entrega se encuentra finalizada y que el proyecto dispone de:

- Documentación inicial aprobada.
- Estructura Maven generada en las sesiones prácticas.
- Configuración básica de integración continua.
- Repositorio y herramientas de trabajo operativas.

Se destacó la necesidad de comenzar cuanto antes el desarrollo de los casos de uso prioritarios.

### 2. Revisión de la planificación del PUD

Durante la revisión de la planificación se detectó una discrepancia entre los tiempos estimados y el calendario real disponible.

Según la planificación actual, la implementación y transición requerirían aproximadamente 39 días de trabajo, mientras que el tiempo restante hasta la entrega final es sensiblemente inferior.

Se debatieron posibles alternativas para ajustar la planificación sin comprometer la metodología de trabajo establecida.

No se acordó una modificación inmediata del PUD, quedando pendiente consultar a la profesora si es posible ajustar las estimaciones respecto a las entregadas anteriormente.

### 3. Arquitectura técnica

Se revisó la información proporcionada por la profesora respecto a las tecnologías obligatorias del proyecto.

El equipo concluyó que deberá utilizar:

- JavaFX para la interfaz de usuario.
- MySQL como sistema de gestión de bases de datos.
- Maven para la gestión del proyecto.
- Arquitectura cliente-servidor.

Asimismo, se recordó la necesidad de incluir en el repositorio un script SQL para la creación de la base de datos y la carga de datos iniciales.

### 4. Organización del desarrollo

Se acordó comenzar la implementación por los casos de uso priorizados para la primera versión del sistema.

Se revisó el flujo de trabajo que deberá seguir cada integrante:

1. Crear una incidencia principal para el caso de uso asignado.
2. Crear subincidencias de cliente y servidor.
3. Crear las ramas correspondientes.
4. Implementar la funcionalidad en su rama de trabajo.
5. Ejecutar pruebas y verificaciones.
6. Abrir una Pull Request.
7. Realizar la revisión y posterior integración en la rama `develop`.

También se recordó la importancia de sincronizar periódicamente las ramas locales con el repositorio principal antes de comenzar nuevas tareas.

### 5. Gestión de calidad

Se abordaron varios aspectos del plan de calidad.

Se comentó que:

- Debe alcanzarse el porcentaje mínimo de cobertura de pruebas exigido por la asignatura.
- Será necesario ejecutar las verificaciones automáticas antes de integrar cambios.
- Deben conservarse los prompts utilizados durante el desarrollo asistido por herramientas de IA.

Como propuesta organizativa se planteó crear una estructura específica para almacenar dichos prompts asociados a cada caso de uso.

### 6. Revisión de documentación y correcciones

Se revisaron diversos elementos de la wiki y de la documentación del proyecto.

Entre las correcciones identificadas destacan:

- Ajustes en la planificación del PUD.
- Corrección de inconsistencias detectadas en las tablas de planificación.
- Sustitución de identificadores genéricos del tipo "Persona 1", "Persona 2", etc., por responsables reales.
- Actualización del diagrama de casos de uso.
- Revisión de determinados elementos del plan de configuración.

Se acordó corregir estos aspectos durante los próximos días.

### 7. Organización documental

Se discutió la conveniencia de mantener ciertos documentos directamente en la wiki o gestionarlos mediante documentos externos.

Tras valorar ambas opciones, el equipo mostró consenso en utilizar documentos editables externos para facilitar el mantenimiento y posteriormente incorporar la documentación consolidada al repositorio.

Asimismo, se informó de la preparación de documentación complementaria en formato Word, PDF y hojas de cálculo para facilitar el seguimiento de la planificación y del esfuerzo realizado.

### 8. Planificación de la primera versión

Se acordó que durante la semana siguiente se trabajará prioritariamente en los primeros casos de uso de la versión inicial.

El objetivo es disponer de una primera implementación funcional sobre la que continuar iterando en las siguientes versiones.

También se destacó la importancia de mantener la coordinación entre los integrantes que compartan tareas de una misma fase para asegurar coherencia en los resultados obtenidos.

---

## Acuerdos adoptados

1. Iniciar inmediatamente el desarrollo de los casos de uso correspondientes a la primera versión del sistema.
2. Utilizar JavaFX, MySQL y Maven como tecnologías principales del proyecto.
3. Seguir un flujo de trabajo basado en incidencias, ramas independientes y Pull Requests.
4. Mantener una estructura diferenciada entre cliente y servidor para cada caso de uso.
5. Registrar y conservar los prompts utilizados durante el desarrollo asistido por IA.
6. Actualizar y corregir la documentación detectada como inconsistente.
7. Mantener actualizado el diagrama de casos de uso conforme avance la implementación.
8. Coordinar el trabajo por fases entre los miembros responsables de tareas similares.

---

## Tareas pendientes

| Tarea | Responsable | Fecha límite |
|---------|---------|---------|
| Consultar a la profesora las dudas sobre versionado, planificación y proceso de implementación | Héctor Espinosa Navarro | Lo antes posible |
| Revisar y actualizar la planificación del PUD en función de las aclaraciones recibidas | Alberto Calvo de Mora Riballo | Pendiente de respuesta |
| Corregir los errores detectados en la planificación del PUD | Alberto Calvo de Mora Riballo | No indicada |
| Crear y compartir un documento para registrar las horas reales invertidas en el desarrollo | Alberto Calvo de Mora Riballo | No indicada |
| Actualizar el diagrama de casos de uso y subirlo al repositorio | Héctor Espinosa Navarro | No indicada |
| Incorporar al repositorio la documentación de apoyo generada para la implementación | Héctor Espinosa Navarro | No indicada |
| Comenzar la implementación de los casos de uso asignados | Todos los miembros del equipo | Durante la semana siguiente |
| Revisar y corregir elementos pendientes de la wiki y documentación | Equipo completo | Continuo |

---

## Dudas y cuestiones pendientes

- Confirmar si puede modificarse la planificación del PUD respecto a la entregada previamente.
- Aclarar el modelo de versionado que debe utilizarse durante el desarrollo.
- Confirmar el procedimiento exacto para documentar versiones y módulos.
- Determinar si determinados diagramas y documentos de análisis deben generarse para cada caso de uso o únicamente para los más relevantes.
- Verificar los requisitos exactos relacionados con cobertura de pruebas y validación de calidad.
- Confirmar la interpretación correcta de algunos apartados del plan de calidad y de pruebas.

---

## Próxima reunión

No se fijó una fecha concreta durante la reunión. El equipo acordó avanzar durante la semana en los casos de uso prioritarios y resolver las dudas pendientes con la profesora antes de continuar con la implementación general.

---

**Fin del Acta 5**