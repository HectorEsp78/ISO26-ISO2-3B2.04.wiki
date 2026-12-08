# Acta 8 - Revisión Técnica, Versionado y Pruebas Cruzadas

## Datos de la reunión

- **Fecha:** 8 de diciembre de 2026, 11:27 h.
- **Asistentes:**
  - Héctor Espinosa Navarro
  - Óscar Carrasco Ramírez
  - Carla Dacuña Fernández
  - Álvaro Braojos Martín
  - Pablo Pardo Sánchez

- **Ausencia comunicada:** Alberto, quien indicó que no podía conectarse.

- **Objetivo de la reunión:** revisar las observaciones realizadas por la profesora sobre el estado del proyecto, organizar las correcciones necesarias, establecer el reparto de pruebas cruzadas y coordinar las tareas pendientes para las próximas entregas.

---

## Orden del día

1. Revisión de las observaciones realizadas por la profesora.
2. Corrección del sistema de versionado.
3. Reorganización del código en paquetes.
4. Revisión de la gestión de calidad.
5. Documentación de las funcionalidades incluidas en cada release.
6. Organización y reparto de las pruebas cruzadas.
7. Estado de implementación de los casos de uso.
8. Planificación de la segunda release.
9. Revisión del trabajo teórico y de la wiki.
10. Organización de las tareas pendientes y plazos de entrega.

---

## Desarrollo de la reunión

### 1. Revisión de las observaciones de la profesora

Héctor Espinosa Navarro y Pablo Pardo Sánchez trasladaron al resto del equipo las observaciones realizadas por la profesora durante la sesión de laboratorio anterior.

Se identificaron varios aspectos que debían corregirse o completarse:

- Sistema de versionado del proyecto.
- Organización del código fuente en paquetes.
- Documentación de gestión de calidad.
- Descripción de las funcionalidades incluidas en cada release.
- Revisión de los requisitos establecidos para la entrega final.

Se informó de que la profesora enviaría posteriormente un correo electrónico con las correcciones detalladas.

Héctor se comprometió a compartir dicho correo con el resto del equipo cuando lo recibiera.

### 2. Corrección del sistema de versionado

Se detectó que el sistema de versionado utilizado hasta el momento no se ajustaba a las indicaciones de la profesora.

Se aclaró que las versiones del proyecto deberán seguir la siguiente estructura:

- **Versión 0.1.0:** primera release del proyecto.
- **Versión 0.2.0:** segunda release.
- **Versión 0.3.0 y posteriores:** siguientes releases.
- **Versión 1.0.0:** versión final correspondiente a la entrega definitiva.

Asimismo, se explicó que los módulos cliente, servidor y común deberán incrementar el componente intermedio de su numeración (+0.1.0) conforme avance la implementación de los casos de uso.

Se confirmó que el versionado de estos módulos ya se estaba realizando correctamente.

Héctor Espinosa Navarro asumió la responsabilidad de corregir el versionado general y documentar en la wiki los motivos de la modificación.

### 3. Reorganización del código en paquetes

Se trasladó la indicación de la profesora sobre la necesidad de organizar adecuadamente el código fuente mediante paquetes diferenciados según su funcionalidad.

Durante la reunión se revisó la estructura actual del repositorio y se identificó la conveniencia de separar determinados componentes.

Como propuesta inicial se planteó:

- Crear paquetes específicos para las interfaces.
- Crear paquetes específicos para las excepciones.
- Mantener una organización coherente del resto del código según su responsabilidad.

El equipo consideró adecuada esta reorganización inicial.

No obstante, la estructura definitiva quedó pendiente de las aclaraciones adicionales que pudiera proporcionar la profesora.

### 4. Revisión de la gestión de calidad

Se identificaron deficiencias en el documento de gestión de calidad.

Aunque el documento recoge características como seguridad, fiabilidad y otros atributos de calidad, no especifica suficientemente los procedimientos mediante los cuales se garantizará su cumplimiento.

Se concluyó que es necesario incorporar una explicación de cómo se verificará cada requisito de calidad.

Álvaro Braojos Martín, responsable de la elaboración del documento original, aceptó realizar las modificaciones correspondientes.

### 5. Documentación de las releases

Se comentó que cada release del proyecto debe incluir una descripción de las funcionalidades incorporadas.

Esta documentación deberá permitir identificar qué casos de uso y funcionalidades forman parte de cada versión publicada.

Aunque se confirmó la necesidad de incluir esta información, no se concretó el formato definitivo.

El equipo quedó a la espera de recibir las indicaciones adicionales de la profesora.

### 6. Organización de las pruebas cruzadas

Se acordó realizar las pruebas cruzadas mediante parejas de integrantes.

Las parejas establecidas fueron:

- **Óscar Carrasco Ramírez y Carla Dacuña Fernández.**
- **Álvaro Braojos Martín y Alberto.**
- **Pablo Pardo Sánchez y Héctor Espinosa Navarro.**

El objetivo es que cada integrante pruebe los casos de uso desarrollados por su compañero, favoreciendo la revisión independiente de las funcionalidades implementadas.

Se aprobó el siguiente reparto:

| Responsable de las pruebas | Casos de uso asignados |
|----------------------------|------------------------|
| Carla Dacuña Fernández | CU1, CU7, CU15 y CU18 |
| Óscar Carrasco Ramírez | CU2, CU21 y CU23 |
| Alberto | CU3, CU11 y CU20 |
| Álvaro Braojos Martín | CU4, CU17 y CU22 |
| Pablo Pardo Sánchez | CU8, CU16 y CU24 |
| Héctor Espinosa Navarro | CU5, CU14 y CU19 |

Este reparto quedó confirmado durante la reunión y se acordó dejar constancia de él en el acta.

### 7. Estado de implementación de los casos de uso

Se revisó el progreso de los casos de uso correspondientes a la segunda release.

Se confirmó que:

- **CU1:** implementación completada.
- **CU2:** implementación completada.
- **CU3:** pendiente de completar las pruebas asignadas a Alberto.
- **CU8:** pendiente de implementación y pruebas.
- **CU14:** pendiente de finalizar su implementación.

Héctor explicó que el CU8 depende funcionalmente del CU14, desarrollado por Pablo Pardo Sánchez.

Esta dependencia se debe a que el CU8 necesita disponer de la funcionalidad de gestión de agendas para gestionar las solicitudes correspondientes.

Por tanto, Héctor no podrá completar su caso de uso hasta que Pablo finalice la implementación necesaria.

Pablo confirmó que continuaría trabajando en su caso de uso.

Óscar señaló que el CU15 podría presentar una dependencia similar respecto a la gestión de agendas.

### 8. Planificación de la segunda release

Se debatió la posibilidad de acelerar el ritmo de desarrollo para completar la segunda release durante la misma semana.

Óscar consideró que, teniendo en cuenta el estado actual de los casos de uso, podría estar disponible en los próximos días.

Héctor propuso realizar un esfuerzo adicional para finalizarla durante esa semana.

No se estableció una fecha definitiva, ya que todavía existían implementaciones y pruebas pendientes.

### 9. Revisión del trabajo teórico

Se revisó el estado del trabajo teórico, especialmente las tareas relacionadas con el problema 3.

Se identificó que todavía quedaban pendientes aspectos de implementación y documentación de pruebas.

Durante la conversación se aclaró la necesidad de completar la implementación antes de finalizar las pruebas correspondientes.

También se recordó que la entrega del segundo trabajo teórico deberá realizarse mediante:

- Un archivo comprimido en formato ZIP.
- Tres documentos PDF independientes.
- Un documento PDF correspondiente a cada repositorio.

Asimismo, se recordó que los repositorios utilizados para las pruebas deben estar enlazados desde la wiki del proyecto.

### 10. Corrección de la wiki

Se detectó que la wiki contenía dos páginas con información duplicada:

- Trabajo teórico.
- Parte de testing.

Tras comprobar que ambas contenían prácticamente la misma información, se acordó eliminar una de ellas.

Héctor Espinosa Navarro asumió la responsabilidad de realizar esta corrección.

### 11. Plazo de entrega

Pablo Pardo Sánchez informó de que la profesora había aclarado las condiciones de entrega del proyecto.

Según lo comunicado, la entrega posterior al día 15 supondría una penalización del 10 % por cada semana de retraso.

El equipo manifestó su intención de completar el trabajo para el **15 de diciembre de 2026**, con el objetivo de evitar penalizaciones.

No obstante, se reconoció que el cumplimiento de este objetivo dependería de la finalización de los casos de uso y de las pruebas pendientes.

---

## Acuerdos adoptados

1. Corregir el sistema de versionado del proyecto, utilizando `0.1.0` para la primera release y `1.0.0` para la versión final.

2. Documentar en la wiki la justificación de los cambios realizados en el versionado.

3. Reorganizar inicialmente el código fuente mediante paquetes diferenciados para interfaces y excepciones, pendiente de concretar la estructura definitiva.

4. Completar el documento de gestión de calidad, incorporando los procedimientos necesarios para verificar el cumplimiento de los requisitos establecidos.

5. Documentar las funcionalidades incluidas en cada release.

6. Aprobar el reparto de pruebas cruzadas entre los integrantes del equipo.

7. Priorizar la finalización de los casos de uso pendientes para avanzar hacia la segunda release.

8. Eliminar la duplicidad detectada en las páginas de la wiki relacionadas con el trabajo teórico.

9. Compartir con el equipo las aclaraciones adicionales que proporcione la profesora.

10. Intentar completar la entrega del proyecto antes del 15 de diciembre de 2026 para evitar penalizaciones.

---

## Tareas pendientes

| Tarea | Responsable | Fecha límite |
|-------|-------------|--------------|
| Corregir el versionado del proyecto | Héctor Espinosa Navarro | No indicada |
| Documentar en la wiki la justificación del cambio de versionado | Héctor Espinosa Navarro | No indicada |
| Reorganizar el código en paquetes diferenciados | Pendiente de asignación | No indicada |
| Completar los procedimientos de verificación del documento de gestión de calidad | Álvaro Braojos Martín | No indicada |
| Documentar las funcionalidades incluidas en cada release | Pendiente de asignación | No indicada |
| Compartir las aclaraciones de la profesora con el equipo | Héctor Espinosa Navarro | Tras recibir el correo |
| Realizar las pruebas cruzadas de los casos de uso asignados | Todos los integrantes, según el reparto establecido | No indicada |
| Completar las pruebas del CU3 | Alberto | No indicada |
| Finalizar la implementación del CU14 | Pablo Pardo Sánchez | Lo antes posible |
| Implementar y probar el CU8 | Héctor Espinosa Navarro | Tras finalizar el CU14 |
| Revisar la posible dependencia del CU15 respecto al CU14 | Pendiente de asignación | No indicada |
| Completar la implementación y documentación de pruebas del problema 3 | Pendiente de confirmar | No indicada |
| Eliminar la página duplicada de la wiki | Héctor Espinosa Navarro | No indicada |
| Avanzar en la preparación de la segunda release | Equipo completo | Durante la semana, como objetivo propuesto |
| Completar los trabajos pendientes para la entrega | Equipo completo | Objetivo: 15 de diciembre de 2026 |

---

## Dudas y cuestiones pendientes

- Confirmar la estructura definitiva de paquetes que debe utilizarse para organizar el código fuente.
- Recibir el correo de la profesora con las correcciones detalladas del proyecto.
- Determinar el formato exacto de la documentación de funcionalidades incluidas en cada release.
- Verificar si el CU15 depende de la implementación de la gestión de agendas.
- Completar las pruebas pendientes de los casos de uso correspondientes a la segunda release.
- Finalizar la implementación y documentación de pruebas del problema 3 del trabajo teórico.
- Confirmar si será posible completar la segunda release durante la semana prevista.
- Verificar que todos los elementos requeridos para la entrega final estén correctamente documentados.

---

## Próxima reunión

No se acordó una fecha concreta para la siguiente reunión.

El equipo continuará coordinándose para resolver las correcciones indicadas por la profesora, completar los casos de uso pendientes y avanzar en las pruebas necesarias para la siguiente release.

---

**Fin del Acta 8**