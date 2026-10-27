# Acta 3 - Reunión de Organización y Planificación de la Iteración 0

## Datos de la reunión

- **Fecha:** 15 de octubre de 2026
- **Asistentes:**
  - Héctor Espinosa Navarro
  - Óscar Carrasco Ramírez
  - Pablo Pardo Sánchez
  - Carla Dacuña Fernández
  - Álvaro Braojos Martín
  - Alberto Calvo de Mora Riballo

- **Objetivo de la reunión:** organizar el inicio del proyecto, establecer herramientas y metodología de trabajo, definir la estructura inicial de la documentación y repartir los casos de uso correspondientes a la Iteración 0.

---

## Orden del día

1. Designación de roles del equipo.
2. Selección de herramientas de desarrollo y apoyo.
3. Organización de la comunicación y reuniones.
4. Revisión de los entregables de la Iteración 0.
5. Estructuración de la wiki y del archivo `decisions.md`.
6. Gestión de incidencias (*issues*) y tablero del proyecto.
7. Identificación y reparto de casos de uso.
8. Asignación de tareas iniciales.

---

## Desarrollo de la reunión

### 1. Organización inicial del proyecto

Se confirmó que el repositorio del proyecto ya había sido creado y alojado en GitHub.

El equipo aceptó que Héctor Espinosa Navarro asumiera las funciones de coordinador del proyecto al haber sido el responsable de la creación del repositorio.

También se debatió la figura del secretario del grupo. Se plantearon varias candidaturas, pero no se alcanzó una decisión definitiva durante la reunión.

### 2. Herramientas de trabajo

Se acordó utilizar:

- GitHub como repositorio de código y documentación.
- Microsoft Teams para la celebración de reuniones y coordinación.
- Visual Studio Code como entorno de desarrollo.
- Java como lenguaje de programación.
- Visual Paradigm para la elaboración de diagramas.
- Git y Maven como herramientas de gestión del proyecto.

Respecto a las herramientas de inteligencia artificial, se valoraron distintas alternativas. Tras debatir las ventajas e inconvenientes de Claude y GitHub Copilot, se decidió utilizar GitHub Copilot como herramienta principal debido a su disponibilidad entre los integrantes y su integración con el entorno de desarrollo.

### 3. Metodología de trabajo

Se revisaron las indicaciones recogidas en el enunciado acerca del uso de la inteligencia artificial.

El equipo concluyó que las tareas de análisis, requisitos, planificación, diseño y validación seguirán siendo responsabilidad de los integrantes del grupo, mientras que la generación de código podrá apoyarse en herramientas de IA, siempre bajo revisión humana.

### 4. Revisión de la Iteración 0

Se analizaron los requisitos previstos para la primera fase del proyecto y las entregas futuras.

Se recordó que:

- Cada requisito funcional se corresponde con un caso de uso.
- Cada caso de uso se desarrollará en una iteración.
- La documentación inicial deberá incluir requisitos, casos de uso, restricciones y planificación.

También se revisaron las fechas de entrega indicadas en la asignatura y la necesidad de ir completando progresivamente la documentación requerida.

### 5. Wiki y documentación

Se acordó utilizar la wiki del repositorio como repositorio central de documentación del proyecto.

Se concluyó que deberá incluir, entre otros elementos:

- Actas de reunión.
- Diagramas.
- Planificación del proyecto.
- Documentación de requisitos.
- Casos de uso.
- Documentación complementaria requerida por la asignatura.

Respecto al archivo `decisions.md`, se debatió su contenido y propósito. El equipo interpretó que debe servir para registrar las decisiones relevantes adoptadas durante el desarrollo del proyecto, incluyendo el contexto, las alternativas valoradas y la decisión finalmente tomada.

### 6. Gestión de incidencias y tablero

Se revisó el uso de GitHub Issues y del tablero Kanban asociado al proyecto.

Tras consultar ejemplos de cursos anteriores, se debatió la forma en que debían organizarse las incidencias de la Iteración 0.

Aunque se analizaron distintas posibilidades, se acordó inicialmente crear incidencias específicas para documentar la obtención de requisitos y los casos de uso, utilizando las plantillas proporcionadas en el repositorio.

### 7. Casos de uso y requisitos

Se discutió la estructura de los requisitos funcionales del sistema y su transformación en casos de uso.

El equipo identificó aproximadamente 21 funcionalidades principales susceptibles de convertirse en casos de uso.

Se acordó repartirlos por actores funcionales para facilitar la elaboración de la documentación.

### 8. Reparto de casos de uso

Se estableció el siguiente reparto de trabajo:

- **Carla Dacuña Fernández:** cuatro casos de uso asociados al actor Paciente.
- **Álvaro Braojos:** cuatro casos de uso asociados al actor Médico.
- **Pablo Pardo Sánchez:** un caso de uso restante de Paciente y dos asociados al actor Médico.
- **Óscar Carrasco Ramírez:** cuatro casos de uso asociados al actor Personal Administrativo.
- **Alberto:** tres casos de uso asociados al actor Administrador del Sistema.
- **Héctor Espinosa Navarro:** dos casos de uso restantes de Administrador del Sistema y uno de Personal Administrativo.

El equipo acordó que cada integrante documentaría los casos de uso que le hubieran sido asignados.

### 9. Planificación de reuniones

Se debatieron diferentes alternativas para la periodicidad de las reuniones.

Finalmente, se acordó celebrar una reunión semanal fija los martes a las 11:30 horas.

---

## Acuerdos adoptados

1. Héctor Espinosa Navarro actuará como coordinador del proyecto.
2. Microsoft Teams será la herramienta principal de comunicación y reuniones.
3. GitHub Copilot será la herramienta de IA utilizada por el equipo.
4. Visual Studio Code será el entorno de desarrollo.
5. Java será el lenguaje de programación del proyecto.
6. Visual Paradigm será la herramienta utilizada para la elaboración de diagramas.
7. La wiki actuará como repositorio central de la documentación.
8. El archivo `decisions.md` recogerá las decisiones relevantes tomadas durante el proyecto.
9. Se utilizarán GitHub Issues para el seguimiento de tareas y documentación.
10. Se aprueba el reparto de casos de uso entre los miembros del equipo.
11. Las reuniones ordinarias se celebrarán semanalmente los martes a las 11:30 horas.

---

## Tareas pendientes

| Tarea | Responsable | Fecha límite |
|---------|---------|---------|
| Generar e incorporar el acta de la reunión a la wiki | Héctor Espinosa Navarro | No indicada |
| Actualizar y mantener `decisions.md` | Héctor Espinosa Navarro | No indicada |
| Elaborar los casos de uso asignados | Todos los miembros del equipo | Antes de la siguiente revisión |
| Crear la documentación inicial de requisitos y casos de uso | Héctor Espinosa Navarro | No indicada |
| Elaborar el diagrama general de casos de uso | Héctor Espinosa Navarro | Cuando los casos de uso estén completados |
| Documentar las restricciones del proyecto | Álvaro Braojos | No indicada |
| Priorizar los casos de uso y asignarlos a fases del PUD | Óscar Carrasco Ramírez | No indicada |
| Crear la estructura base de la wiki siguiendo referencias de cursos anteriores | Alberto | No indicada |
| Configurar y mantener las incidencias de la Iteración 0 | Héctor Espinosa Navarro | No indicada |

---

## Dudas y cuestiones pendientes

- Definir formalmente quién asumirá el cargo de secretario del proyecto.
- Determinar el formato definitivo de las incidencias de GitHub para la Iteración 0.
- Confirmar el contenido exacto requerido para `decisions.md`.
- Verificar la forma correcta de documentar requisitos y casos de uso según las indicaciones de la asignatura.
- Determinar cómo reflejar la priorización de casos de uso dentro de las fases del PUD.
- Obtener la licencia de Visual Paradigm mencionada durante la reunión.

---

## Próxima reunión

Se acordó celebrar reuniones semanales los **martes a las 11:30 horas**. No se especificó una fecha concreta para la siguiente sesión.

---

**Fin del Acta 3**