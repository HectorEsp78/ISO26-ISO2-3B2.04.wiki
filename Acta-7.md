# Acta 7 - Reunión de Seguimiento del Bloque 1, Documentación UML y Reparto de Pruebas

## Datos de la reunión

- **Fecha:** 1 de diciembre de 2026
- **Asistentes:**
  - Óscar Carrasco Ramírez
  - Alberto Calvo de Mora Riballo
  - Álvaro Braojos Martín
  - Carla Dacuña Fernández
  - Pablo Pardo Sánchez
  - Héctor Espinosa Navarro

- **Objetivo de la reunión:** revisar el estado de implementación del primer bloque de iteraciones, concretar el formato y publicación de los diagramas de análisis y diseño en la wiki, organizar el reparto cruzado de pruebas y coordinar la generación de la primera *release* y el avance del trabajo teórico.

---

## Orden del día

1. Revisión del estado de implementación del Bloque 1.
2. Organización y formato de los diagramas de análisis y diseño en la wiki.
3. Reparto cruzado de pruebas unitarias y uso de herramientas de apoyo.
4. Gestión de *Pull Requests*, versionado y planificación de la primera *release*.
5. Seguimiento del trabajo teórico en parejas.

---

## Desarrollo de la reunión

### 1. Estado de implementación del Bloque 1 y orden de iteraciones

El equipo revisó el progreso de los casos de uso correspondientes al primer bloque de iteraciones:

- **Carla:** pendiente de finalizar y subir la parte del servidor.
- **Pablo:** pendiente de completar la parte del cliente.
- **Alberto:** pendiente de finalizar la parte del servidor/cliente correspondiente y subir sus diagramas.
- **Héctor:** iniciará el trabajo de sus diagramas e implementación durante la semana.

Se recordó la indicación de la profesora respecto a **respetar estrictamente el orden secuencial de las iteraciones**, evitando adelantar el desarrollo o integración de bloques posteriores antes de cerrar el Bloque 1. Asimismo, se señaló la necesidad de justificar en el registro de decisiones los retrasos acumulados respecto a las fechas inicialmente planificadas.

Se fijó como objetivo cerrar el **Bloque 1** al día siguiente como máximo y avanzar con el **Bloque 2** antes del viernes o durante el puente.

### 2. Diagramas de análisis y diseño en la wiki

Tras las aclaraciones recibidas en clase, se rectificó el criterio anterior y se confirmó que **sí deben elaborarse diagramas de análisis y diseño** por caso de uso (diagramas de secuencia, clases y *mockups* según corresponda en cada iteración), pudiendo apoyarse en herramientas de IA para generarlos en formato **PlantUML** (`.puml`) y exportarlos a imagen.

Para organizar esta documentación, se acordó:

1. Crear dos páginas específicas en la wiki: una para **Diagramas de Análisis** y otra para **Diagramas de Diseño**, estructuradas por secciones para cada caso de uso.
2. Subir al repositorio tanto el código fuente en PlantUML (`.puml`) como las imágenes generadas, enlazándolas desde la wiki y desde la especificación de cada caso de uso.
3. Actualizar y aprobar la modificación en `DECISIONS.md` para dejar constancia de que finalmente sí se realizan diagramas en la fase de análisis.

### 3. Reparto cruzado de pruebas y estandarización

Con el fin de garantizar que las pruebas sean diseñadas y ejecutadas por un integrante distinto al autor de la implementación, se estableció el siguiente reparto cruzado por parejas para el Bloque 1:

- **Héctor Espinosa Navarro ↔ Álvaro Braojos Martín** (se realizan las pruebas mutuamente).
- **Alberto Calvo de Mora Riballo ↔ Pablo Pardo Sánchez** (se realizan las pruebas mutuamente).
- **Carla Dacuña Fernández ↔ Óscar Carrasco Ramírez** (se realizan las pruebas mutuamente).

Adicionalmente, Óscar informó de la creación de una *skill* personalizada para asistir en la generación de casos de prueba (extrayendo valores de entrada y escenarios de equivalencia para su validación previa antes de generar los tests), comprometiéndose a compartirla con el resto del equipo una vez verificada.

### 4. Gestión de Pull Requests y primera *Release*

Se advirtió sobre la importancia de **no abrir ni mezclar nuevas *Pull Requests* que modifiquen clases compartidas mientras existan PR abiertas del bloque anterior**, ya que invalidan las pruebas y generan conflictos o código obsoleto. Por este motivo, los casos de uso correspondientes al Bloque 2 (como el de Óscar) permanecerán sin integrar hasta cerrar el Bloque 1.

Una vez completadas las implementaciones y pruebas cruzadas del Bloque 1, se procederá a generar la **primera *release* en `main`**, eliminando la etiqueta `-SNAPSHOT` y actualizando el número de versión conforme se incorpore nueva funcionalidad.

### 5. Seguimiento del trabajo teórico

Se recordó al equipo la necesidad de ir avanzando en paralelo con el trabajo teórico en parejas, cuya distribución ya se encuentra publicada en la página correspondiente de la wiki del proyecto.

---

## Acuerdos adoptados

1. Respetar el orden secuencial de las iteraciones y no integrar casos de uso del Bloque 2 hasta completar y cerrar el Bloque 1.
2. Elaborar los diagramas de análisis y diseño de cada caso de uso en formato PlantUML (`.puml`) junto con sus respectivas imágenes, alojándolos en el repositorio.
3. Crear dos páginas independientes en la wiki (**Diagramas de Análisis** y **Diagramas de Diseño**) organizadas por casos de uso y enlazadas a los archivos del repositorio.
4. Actualizar `DECISIONS.md` para reflejar la inclusión obligatoria de diagramas de análisis (rectificando la decisión anterior) y justificar el desfase en las fechas de iteración.
5. Ejecutar las pruebas unitarias de forma cruzada entre las parejas asignadas para el Bloque 1, empleando la *skill* compartida por Óscar para homogeneizar los tests.
6. Evitar la apertura de *Pull Requests* de bloques posteriores mientras haya PR abiertas del bloque en curso para no invalidar las pruebas.
7. Publicar la primera *release* en `main` en cuanto finalicen las implementaciones y pruebas del Bloque 1, retirando el sufijo `-SNAPSHOT` y gestionando el incremento de versión.

---

## Tareas pendientes

| Tarea | Responsable | Fecha límite |
| :--- | :--- | :--- |
| Finalizar la implementación pendiente (servidor/cliente) de los casos de uso del Bloque 1 | Carla Dacuña, Pablo Pardo y Alberto Calvo | Mañana (2 de diciembre) |
| Generar en PlantUML y subir al repositorio los diagramas de análisis y diseño de cada caso de uso | Todos los miembros del equipo | Mañana (2 de diciembre) |
| Crear las páginas de *Diagramas de Análisis* y *Diagramas de Diseño* en la wiki y enlazar los diagramas | Equipo completo | Mañana (2 de diciembre) |
| Aprobar y fusionar la actualización de `DECISIONS.md` (diagramas de análisis y justificación de retrasos) | Equipo completo | Lo antes posible |
| Compartir con el equipo la *skill* para la generación de pruebas unitarias | Óscar Carrasco Ramírez | Lo antes posible |
| Realizar las pruebas cruzadas de los casos de uso del Bloque 1 según el reparto por parejas | Equipo completo | Tras finalizar implementaciones |
| Generar la primera *release* del sistema en `main` y actualizar el versionado (quitar `-SNAPSHOT`) | Óscar Carrasco Ramírez | Al cerrar el Bloque 1 |
| Avanzar en la resolución de los problemas del trabajo teórico en parejas | Equipo completo | Antes del 15 de diciembre |

---

## Dudas y cuestiones pendientes

- Confirmar el esquema exacto de incremento de números de versión (versionado semántico) al retirar `-SNAPSHOT` en cada *release*.
- Definir el nuevo emparejamiento de pruebas cruzadas para el Bloque 2 una vez cerrada la primera *release*.

---

## Próxima reunión

No se fijó una fecha extraordinaria durante la sesión, manteniéndose la reunión semanal habitual del equipo. Durante los próximos días el grupo se coordinará de forma continua por el canal de comunicación para cerrar el Bloque 1, ejecutar las pruebas cruzadas y publicar la primera *release*.

---

**Fin del Acta 7**