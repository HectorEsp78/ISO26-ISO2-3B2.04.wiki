# Autoevaluación y experiencia
(Una sección por persona, obligatoria según el enunciado)
## HÉCTOR ESPINOSA NAVARRO

### Autoevaluación personal

**Nota individual que creo que merezco: 7**

He sido el coordinador del grupo y el responsable de cuatro casos de uso: CU12 (Gestionar pacientes), CU08 (Gestionar solicitudes de pruebas), CU16 (Generar informes operativos) y CU24 (Crear copia de seguridad). En todos he trabajado desde la especificación y los diagramas hasta el servidor y el cliente, con apoyo de agentes de IA, como planteaba el enunciado.

También me he encargado de:

- Las pruebas cruzadas de CU13, CU14, CU05 y CU19. En CU19 se encontraron ocho defectos, que después corregí.
- Las releases 0.2.0 y 0.3.0, y la corrección del versionado de la primera release.
- La propuesta de nueva planificación, con un caso de uso por persona e iteración.

Creo que he cumplido con mi parte del trabajo. No me pongo más nota por la organización, que podría haber llevado mejor:

- **Trabajo acumulado al final.** Gran parte de la implementación se concentró en diciembre. En los últimos días coincidieron funcionalidades, pruebas y correcciones, con menos margen para revisar.
- **Coordinación mejorable.** Como coordinador, tendría que haber hecho un seguimiento más continuo del grupo para detectar antes los retrasos.
- **Registro de horas.** No siempre las apunté al día. Además, anoté mis pruebas unitarias en el apartado de pruebas, que en la planificación estaba pensado sobre todo para las cruzadas.

### Qué he aprendido y en qué he mejorado

Donde más he mejorado es en **Git y GitHub**:

- **Ramas y pull requests.** He trabajado con ramas separadas para la documentación, el servidor, el cliente y las pruebas, y he integrado los cambios en `develop` mediante pull requests.
- **Trazabilidad.** He relacionado issues, commits y pull requests, de forma que se puede seguir un requisito hasta la versión que lo incluye.
- **Releases.** He preparado releases con su etiqueta y su integración posterior en `develop`. La primera se numeró como 1.0.0, pero ese número correspondía a la entrega final, así que la corregí a 0.1.0 con un hotfix.
- **Cuidado con las fusiones.** Al final del proyecto, el cliente dejó de abrir ventanas al arrancar por unas líneas duplicadas, seguramente por una fusión mal resuelta. El CI no lo detectó porque esa parte de la interfaz no tiene pruebas automáticas. Me quedo con que, después de fusionar, también hay que arrancar la aplicación y comprobarla a mano.

Si empezara de nuevo, repartiría mejor el trabajo a lo largo del cuatrimestre, revisaría el estado del grupo cada semana y apuntaría las horas al terminar cada tarea.

### Evaluación de la asignatura

**Lo que más me ha gustado**

Trabajar en un proyecto parecido a uno real. Hemos tenido que organizarnos entre seis personas, repartir responsabilidades, abrir issues, revisar pull requests y publicar versiones.

**Lo que menos me ha gustado**

- **La carga de trabajo.** Son 24 casos de uso, cada uno con su especificación, diagramas, código y pruebas, y me parecen demasiados para el tiempo disponible.
- **El peso de la documentación.** Le hemos dedicado mucho esfuerzo en comparación con el código.

**Lo que cambiaría**

- Reducir el número de casos de uso, para poder profundizar más en cada uno.
- Pedir menos documentos o hacerlos más breves, y centrarse en los que de verdad ayudan a desarrollar.
- Dar criterios más claros desde el principio, sobre todo en el versionado. Un ejemplo completo de cómo evolucionan las versiones del proyecto y de los módulos nos habría evitado corregir la primera release.

### Consejos para los alumnos del año que viene

1. **Empezad pronto.** Repartid los casos de uso cuanto antes y no dejéis la implementación para las últimas semanas. Las pruebas, las correcciones y la documentación también llevan tiempo.
2. **Aclarad las dudas cuanto antes.** Preguntad a la profesora por el versionado y el formato de las entregas antes de publicar la primera release. Corregirlo después obliga a cambiar versiones, ramas y documentos.
## ÓSCAR CARRASCO RAMÍREZ
## PABLO PARDO SÁNCHEZ
## CARLA DACUÑA FERNÁNDEZ
## ÁLVARO BRAOJOS MARTÍN
## ALBERTO CALVO DE MORA RIBALLO

