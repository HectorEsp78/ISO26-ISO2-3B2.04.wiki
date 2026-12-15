# Autoevaluación y experiencia

## DIARIO DEL PROYECTO

### Cronología

| Fechas | Qué hicimos |
|---|---|
| 5 – 27 de octubre | Creación del repositorio, la estructura Maven multimódulo y la integración continua. Reparto de roles, requisitos y restricciones. |
| Hasta el 17 de noviembre | Documentación de la primera entrega: casos de uso, plan de desarrollo (PUD), gestión de la configuración y gestión de la calidad. |
| 17 – 24 de noviembre | Vemos que el plan no cabe en el calendario y lo rehacemos. |
| 24 de noviembre – 8 de diciembre | Bloque 1: CU12, CU13, CU06, CU10 y CU09. Primera release y corrección de su versión a 0.1.0. |
| 7 – 12 de diciembre | Bloque 2 y release 0.2.0. |
| 12 – 14 de diciembre | Bloque 3 y release 0.3.0. |
| 14 – 15 de diciembre | Bloque 4, pruebas cruzadas, correcciones y release final 1.0.0. |

### El plan no cabía en el calendario

Es el problema que más nos hizo cambiar. En el primer plan, las seis personas trabajábamos a la vez en cada iteración y las iteraciones iban una detrás de otra. En la reunión del 17 de noviembre vimos que faltaban unos 39 días de trabajo (29 para los casos de uso y 10 de transición), cuando quedaban unos 20 días laborables hasta la entrega.

Lo hablamos con la profesora y el 23 de noviembre preparamos una nueva planificación:

| | Plan anterior (v1.2) | Plan nuevo (v2.0) |
|---|---|---|
| Personas por iteración | 6 | 1 |
| Iteraciones a la vez | 1 | 6 |
| Horas de los casos de uso | 735 h | 566 h |
| Elaboración y Construcción | 29 días | 14 días |
| Duración total | 44 días | 24 días |
| Coste | 21.375 € | 15.650 € |

Cada integrante pasó a ser responsable de cuatro casos de uso completos, uno de cada bloque. También redujimos las estimaciones de CU17, CU18, CU19 y CU21, que eran demasiado altas, y las de las fases de Inicio y Transición. Conservamos el plan original como histórico.

El cambio nos permitió llegar a los 24 casos de uso, pero no evitó los retrasos. El Bloque 1 se cerró más tarde de lo previsto y los siguientes se fueron comprimiendo, hasta hacer el Bloque 4 en los dos últimos días.

**Qué hemos aprendido:** hay que comparar las estimaciones con el calendario al hacer el plan, y no cuando toca empezar a programar.

### El versionado y Maven

El 7 de diciembre publicamos la primera release como 1.0.0, con los módulos en 1.4.0. La profesora nos indicó que la 1.0.0 debía ser la entrega final, así que el 8 de diciembre lo corregimos:

- En `main`, mediante un hotfix, el proyecto pasó a 0.1.0 y los módulos a 0.5.0.
- En `develop`, los módulos pasaron a 0.7.0, porque ya incluía CU01 y CU02.
- La etiqueta y la release `v1.0.0` se sustituyeron por `v0.1.0`.
- Actualizamos la guía de versionado (DEC-098) y la plantilla de pull request.

La confusión venía de no distinguir dos números:

- **El pom padre** representa el producto y sube 0.1.0 en cada release.
- **Los módulos** `comun`, `servidor` y `cliente` suben 0.1.0 en cada iteración que los modifica.

Con esta regla, las releases 0.2.0 y 0.3.0 salieron con los módulos en 0.12.0 y 0.18.0, es decir, una subida por cada caso de uso terminado.

**Qué hemos aprendido:** el esquema de versiones se acuerda y se confirma antes de la primera release. Corregirlo después afecta a los `pom.xml`, las ramas, las etiquetas y la documentación.

### Otros aspectos de GitHub

- **Dependencias entre casos de uso.** CU08 tuvo que esperar a CU14, y varios casos de uso modificaban clases compartidas. Por eso acordamos no integrar un bloque hasta cerrar el anterior.
- **Fusiones.** El último día, el cliente dejó de abrir ventanas al arrancar por unas líneas duplicadas, seguramente en una fusión. El CI no lo detectó porque la capa de presentación no tiene pruebas automáticas.
- **Diagramas de análisis.** Primero decidimos no hacerlos para cada caso de uso, pero el 1 de diciembre rectificamos y hubo que añadirlos.

---

## AUTOEVALUACIÓN DEL GRUPO

**Nota que creemos que vamos a sacar: 7**

### Por qué creemos que la merecemos

- Hemos implementado los 24 casos de uso, con cliente JavaFX, servidor por sockets y base de datos MySQL.
- Cada caso de uso tiene su especificación, sus diagramas y sus pruebas cruzadas, hechas por un compañero distinto del autor.
- La release 0.3.0 se publicó con 3162 pruebas automáticas sin fallos y la cobertura de ramas mínima del 75 % verificada con JaCoCo.
- Hemos trabajado con issues, ramas, pull requests e integración continua, y hemos dejado registradas más de 160 decisiones en `DECISIONS.md`.

### Por qué no nos ponemos más

- El trabajo se concentró en las dos últimas semanas y el Bloque 4 se hizo en dos días, con poco margen para revisarlo.
- No cumplimos las fechas previstas, ni siquiera después de rehacer la planificación.
- Parte de la documentación y del registro de horas se completó al final, y no siempre usamos el mismo criterio para separar las horas de implementación y las de pruebas.
- La interfaz gráfica solo se comprueba a mano, y por eso se nos escapó algún error hasta el último día.

### Traza de un requisito: RF12, Gestionar pacientes

Elegimos este requisito porque fue la primera iteración y es la base de los demás.

| Paso | Evidencia |
|---|---|
| Requisito | **RF12:** «El sistema permitirá al personal administrativo registrar, modificar y dar de baja pacientes». |
| Caso de uso | **CU12 · Gestionar pacientes**, prioridad alta, iteración 1. Responsable: Héctor Espinosa Navarro. |
| Issues | [#26](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/issues/26) (caso de uso), [#27](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/issues/27) (servidor), [#28](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/issues/28) (cliente) y [#73](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/issues/73) (pruebas) |
| Especificación | PR [#30](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/pull/30), con flujos, reglas de negocio y nueve criterios de aceptación |
| Análisis y diseño | Diagramas en la PR [#95](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/pull/95) y decisiones DEC-055 a DEC-061 y DEC-091 a DEC-093 |
| Implementación | Cliente en la PR [#50](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/pull/50) y servidor en la PR [#75](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/pull/75) |
| Pruebas del autor | PR [#74](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/pull/74) y [#75](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/pull/75), según el plan de pruebas de CU12 |
| Pruebas cruzadas | PR [#84](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/pull/84), de Álvaro Braojos Martín: 67 casos, todos superados y sin defectos |
| Release | [v0.1.0](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/releases/tag/v0.1.0), línea base de la arquitectura |

Con un ejemplo concreto, el criterio CA-03 exige rechazar un paciente con un DNI incorrecto. Esa regla se programó en `ValidadorPaciente`, la comprueba el caso de prueba `CP-CU12-15` y está incluida en la release 0.1.0.

La traza también enseña el retraso: la iteración estaba prevista del 24 al 26 de noviembre, las pruebas cruzadas terminaron el 2 de diciembre y los diagramas se integraron el 6 de diciembre.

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
# Autoevaluación personal

**Nota individual que creo que merezco:** 7

He sido responsable de cuatro casos de uso —**CU01** (Gestionar citas), **CU15** (Administrar listas de espera), **CU07** (Prescribir prueba de seguimiento) y **CU18** (Gestionar roles y permisos)—, cubriendo especificación, diagramas, servidor y cliente con apoyo de agentes de IA.

Además, me he encargado de las pruebas cruzadas de **CU09**, **CU02**, **CU21** y **CU23**, de la gestión de la configuración y el versionado (Plan de Configuración, primera release y unificación final en `v1.0.0`), y de crear la skill `pruebas-cu` para estandarizar las pruebas del equipo.

Creo que he cumplido con mi parte, aunque no me pongo más nota por tres motivos:

- **Trabajo acumulado al final.** Gran parte de la implementación y las pruebas se concentró en diciembre, con menos margen para revisar.
- **Error en la primera release.** Se publicó como `1.0.0` en vez de `0.1.0` y hubo que corregir versiones, etiquetas y documentación.
- **Revisión del código generado con IA.** Con las prisas finales revisé menos algunos detalles y aparecieron defectos tardíos, como en CU18.

## Qué he aprendido y en qué he mejorado

- **Git, GitHub y gestión de la configuración.** Trabajo por ramas, pull requests, trazabilidad con issues y un uso real del versionado semántico tras corregir la primera release.
- **Pruebas sistemáticas.** Diseño de pruebas cruzadas con *Each Use*, JUnit 6 y JaCoCo, y cómo estandarizar el proceso para todo el equipo con la skill `pruebas-cu`.
- **Trabajo en equipo en un proyecto largo.** Coordinar casos de uso independientes e integrar cambios continuos sin romper el trabajo de los compañeros.

Si empezara de nuevo, repartiría mejor la carga desde el principio, aclararía el versionado antes de la primera entrega y reservaría siempre tiempo para revisar a mano lo generado con IA.

## Evaluación de la asignatura

**Lo que más me ha gustado**

- Trabajar en un proyecto parecido a uno real, en equipo de seis personas, con ramas, pull requests, pruebas cruzadas y releases.
- Integrar agentes de IA en todo el proceso de desarrollo, incluidas skills reutilizables.

**Lo que menos me ha gustado**

- La falta de información para casi todas las fases del proyecto, en general, el aporte de información por parte de la teoría y las prácticas sin hablar con los profesores es insuficiente y debido a que estamos en tiempos donde el acceso a la IA es mucho más fácil y rápido que escribir o preguntar en persona a un profesor, esa falta de información hace que la primera fuente sea siempre la IA, llegando así a información incompleta y de vez en cuando errónea.

**Lo que cambiaría**

- Dar guías y ejemplos concretos desde el principio sobre el versionado del proyecto y de los módulos, la estrategia de ramas y el formato de las releases.

## Consejos para los alumnos del año que viene

- **Empezad pronto y bien.** Dedicad todo vuestro tiempo inicial a aclarar todos los conceptos con el profesor y dedicad muchas horas más al inicio del proyecto, esto ayuda a entender por completo como hacer cada fase del proyecto y si lográis hacer de forma correcta la primera iteración, aunque echéis más horas de las planificadas, el resto de iteraciones serán mucho más cortas. 

## PABLO PARDO SÁNCHEZ

### Autoevaluación personal
**Nota individual que creo que merezco: 7**

He sido el responsable de cuatro casos de uso completos, uno por cada bloque: **CU06** (*Solicitar prueba diagnóstica*), **CU14** (*Administrar agendas*), **CU05** (*Consultar pruebas de seguimiento*) y **CU19** (*Auditar actividades*). En todos he trabajado desde la especificación y los diagramas hasta la implementación en servidor y cliente y sus pruebas unitarias, con apoyo de agentes de IA tal como planteaba el enunciado.

También me he encargado de:
- Las pruebas cruzadas de **CU10** (*Registrar realización de prueba*, issue #90), **CU16** (*Generar informes operativos*, issue #229) y **CU24** (*Crear copia de seguridad*, issue #301), verificando casos de equivalencia, valores límite y cobertura de ramas con JaCoCo.

Creo que he cumplido con mi parte del trabajo y por eso me pongo un 7, en línea con la nota del grupo. No me pongo más nota por aspectos de organización y seguimiento que podría haber llevado mejor:
- **Gestión del tiempo:** gran parte del desarrollo, las pruebas y las correcciones se concentraron en las últimas semanas de diciembre, dejando menos margen para revisar con calma.
- **Control de issues y trazabilidad al día:** en ocasiones me confundí con el momento de abrir o cerrar sub-issues, o dejé para más adelante el registro de horas reales y la subida de los *prompts* tras utilizarlos.

### Qué he aprendido y en qué he mejorado
Donde más he mejorado, con diferencia, es en el manejo de **Git y GitHub** dentro de un equipo: al principio me costaba bastante entender el flujo de trabajo colaborativo y ahora me manejo con comodidad:
- **Ramas y pull requests:** trabajar con ramas separadas por disciplina y módulo (`feature/`, `docs/`, `pruebas`), integrar cambios en `develop` mediante *pull requests* con la plantilla del repositorio y resolver conflictos cuando coincidían modificaciones en archivos compartidos.
- **Issues y versionado:** estructurar cada caso de uso en una *issue* padre con sus sub-issues de servidor y cliente, vincularlas mediante `Closes` y `Refs` y adaptar las versiones de los módulos tras la corrección del esquema de versionado.
- **Pruebas y entornos:** comprobar en la práctica cómo pruebas dependientes del sistema operativo (como permisos POSIX en `CU24`) se omiten en Windows mediante `Assumptions` y se validan en el entorno Linux de integración continua (GitHub Actions).

Si empezara de nuevo, repartiría mejor la carga desde el principio del cuatrimestre para avanzar poco a poco, y apuntaría las horas y subiría los *prompts* justo al terminar cada tarea.

### Evaluación de la asignatura
#### Lo que más me ha gustado
Que el proyecto se plantee como un caso real en equipo, obligándonos a coordinarnos entre seis personas, trabajar con *issues*, ramas, revisiones cruzadas mediante *pull requests* e integración continua para ver cómo funciona un entorno de desarrollo real.

#### Lo que menos me ha gustado
Que al inicio del proyecto no se terminaba de explicar con claridad cómo empezar ni cómo organizar exactamente el flujo de trabajo completo, lo que hizo que perdiéramos tiempo al principio hasta encajar todas las piezas.

#### Lo que cambiaría
Mejorar la explicación inicial del proyecto incluyendo una guía o un ejemplo completo de referencia de cómo se desarrolla un caso de uso de principio a fin (documentación, diagramas, código, pruebas, *issues* y versionado), para tener una base clara desde el primer día.

### Consejos para los alumnos del año que viene
1. **Preguntad todas las dudas desde el principio:** preguntar es gratis y tanto la profesora como los compañeros ayudan mucho; no os quedéis bloqueados sin saber cómo enfocar una entrega.
2. **No dejéis el trabajo para el final:** empezad pronto, repartid bien las tareas desde el primer día e id avanzando poco a poco.
3. **Poneos fechas límite realistas y cumplidlas:** marcar hitos intermedios propios evita que se acumulen implementaciones, pruebas y correcciones en los últimos días.

## CARLA DACUÑA FERNÁNDEZ
Autoevaluación personal
Nota individual que creo que merezco: 8

He sido la responsable de cuatro casos de uso: CU09 (Gestionar informes), CU02 (Enviar notificación), CU21 (Generar estadísticas globales) y CU23 (Autenticarse). En todos he trabajado desde la especificación y los diagramas hasta el servidor y el cliente, con apoyo de agentes de IA, como planteaba el enunciado.

También me he encargado de:

* Las pruebas cruzadas de CU01, CU15, CU07 y CU18. En CU15 y en CU18 se encontraron defectos. En CU18 fueron cinco, y después los corregí yo, con el acuerdo de Óscar, en una rama `bugfix` con un commit por defecto.
* La revisión de la release 0.3.0.

Creo que he cumplido con mi parte del trabajo y por eso me pongo un 8. No me pongo más nota por cómo repartí el tiempo:

* Trabajo acumulado al final. Parte de la implementación, de las pruebas cruzadas y de las correcciones se concentró en diciembre, y coincidieron varias tareas a la vez, con menos margen para revisar con calma.

Qué he aprendido y en qué he mejorado
Donde más he mejorado es en Git y GitHub:

* Ramas y pull requests. He trabajado con ramas separadas para la documentación, el servidor, el cliente, las pruebas y las correcciones, y he integrado los cambios en `develop` mediante pull requests con la plantilla del repositorio.
* Trazabilidad. He relacionado issues, commits y pull requests con `Closes` y `Refs`, de forma que se puede seguir un requisito o un defecto hasta el cambio que lo resuelve.
* Cambios que afectan a los demás. Al corregir CU18 modifiqué el esquema de la base de datos. Aprendí que una tabla ya creada no se actualiza sola con el script, y que hay que avisar al equipo de cómo migrarla para no bloquear su trabajo.

Si empezara de nuevo, repartiría mejor el trabajo a lo largo del cuatrimestre y no dejaría para el final las pruebas y las correcciones.

Evaluación de la asignatura
Lo que más me ha gustado
Trabajar en un proyecto parecido a uno real, con issues, pull requests, revisiones cruzadas y releases.

Lo que menos me ha gustado
Que no se explicó del todo bien cómo debía desarrollarse el trabajo. Estuvimos bastante tiempo sin saber qué hacer, y eso retrasó en parte el avance. Además, era la primera vez que hacíamos un trabajo en grupo en el que dependíamos de lo que hacía el resto, y esas dependencias también frenaron el avance.

Lo que cambiaría

* Explicar desde el principio cómo se desarrolla el trabajo, con un ejemplo completo de un caso de uso (especificación, diagramas, código, pruebas y versionado).
* Planificar las dependencias entre los casos de uso para que nadie se quede parado esperando a otro.

Consejos para los alumnos del año que viene

1. Empezad pronto. No dejéis la implementación, las pruebas y las correcciones para las últimas semanas.
2. Preguntad las dudas cuanto antes. Si no sabéis cómo se hace una parte del trabajo, no esperéis a tenerla bloqueada.
3. Avisad al grupo de lo que vais a necesitar de los demás y de lo que los demás necesitan de vosotros, para no frenar a nadie.

## ÁLVARO BRAOJOS MARTÍN

### Autoevaluación personal

**Nota individual que creo que merezco: 8**

He sido el responsable de cuatro casos de uso completos, uno de cada bloque: CU13 (Gestionar citas médicas), CU03 (Consultar historial de pruebas), CU11 (Consultar estadísticas) y CU20 (Integrar sistemas hospitalarios). En todos he hecho la especificación, los diagramas de análisis y diseño, el servidor, el cliente y las pruebas unitarias, con apoyo de agentes de IA, como planteaba el enunciado, y declarando su uso en cada pull request.

También me he encargado de:

- Las pruebas cruzadas de CU12 (Héctor), CU04, CU22 y CU17 (Alberto), con pruebas automáticas y manuales. En CU22 encontré un defecto en la pantalla de operaciones (issue #167), que Alberto corrigió y volví a comprobar.
- Corregir la no conformidad NC-CU03-01 que encontró Alberto al probar mi CU03 (issue #160, PR #164).
- La versión 2.0 del Plan de Gestión de la Calidad (PR #149) y su resumen en la wiki.
- Revisar el estado general del proyecto: completé en la wiki documentos de casos de uso que faltaban y revisé qué quedaba pendiente en los casos de uso terminados (issues, horas, diagramas y enlaces) antes de la entrega.
- Coordinarme mucho con el grupo: avisar de lo que faltaba, aclarar dudas de la profesora (orden de las issues, cierre de los casos de uso en el orden del PUD, versionado) y revisar y aprobar pull requests de compañeros.
- En el trabajo teórico, con Alberto (pareja 3): el ejercicio teórico del Problema 2 (becas) y las pruebas JUnit del Problema 1 (parking).

Creo que he cumplido con mi parte y he ayudado bastante al resto del grupo, por eso me pongo un punto más que la nota del grupo. No me pongo más nota por:

- **Dependencia de la IA.** Gran parte del código y de las pruebas lo generé con ayuda de la IA. Lo he revisado, probado y entendido antes de subirlo, pero no lo habría hecho tan rápido sin ella.
- **Trabajo al final.** Igual que el resto del grupo, los bloques 3 y 4 los hice en pocos días, y el CU20 en el último fin de semana.
- **Algún despiste con Git.** Por ejemplo, fusioné por error una pull request de pruebas que cerraba la issue de otro caso de uso (#205) y tuve que reabrirla.

### Qué he aprendido y en qué he mejorado

Al empezar no sabía usar GitHub, y es donde más he mejorado:

- **Git Flow.** Trabajar en ramas `feature/` y `bugfix/`, sin tocar `develop` directamente, y hacer `git add` solo de los archivos que tocaba.
- **Issues y pull requests.** Una issue padre por caso de uso con sus sub-issues, y pull requests separadas para análisis y diseño, servidor y cliente, cada una revisada por un compañero.
- **Pruebas.** La diferencia entre las pruebas unitarias del autor y las pruebas cruzadas, y lo útil que es que otra persona pruebe tu código: así salió la NC-CU03-01.
- **Conflictos.** Resolver choques con archivos compartidos (`DECISIONS.md`, `Servidor.java`, `AplicacionCliente.java`) cuando otro compañero fusionaba antes que yo.

Si empezara de nuevo, empezaría a programar antes y apuntaría las horas justo al terminar cada tarea.

### Evaluación de la asignatura

**Lo que más me ha gustado**

Trabajar como en un proyecto real, con un repositorio común, revisiones entre compañeros e integración continua.

**Lo que menos me ha gustado**

La carga de trabajo concentrada al final y la cantidad de documentación para cada caso de uso.

**Lo que cambiaría**

Explicar desde el principio con un ejemplo cómo funcionan el versionado, las releases y los diagramas que se piden en cada disciplina.

### Consejos para los alumnos del año que viene

1. **Aprended Git y GitHub cuanto antes**, con un repositorio de prueba, antes de empezar el proyecto.
2. **Pedid a otro compañero que pruebe vuestro código pronto**: encuentra fallos que vosotros no veis.

## ALBERTO CALVO DE MORA RIBALLO
### Autoevaluación personal

**Nota individual que creo que merezco: 7**

He sido el responsable de cuatro casos de uso: CU10 (Registrar la realización de pruebas), CU22 (Guardar estado de operaciones), CU04 (Registrar incidencias y encuestas) y CU17 (Configurar parámetros del sistema). En todos he trabajado desde la especificación y los diagramas hasta el servidor y el cliente, con apoyo de agentes de IA, como planteaba el enunciado.

**También me he encargado de:**

Las pruebas cruzadas de CU03, CU06, CU11 y CU20. En CU03 se encontró la no conformidad NC-CU03-01 (issue #160). En CU11 y CU20 escribí 67 y 116 casos, con mvn clean verify en verde y más del 75 % de ramas.
La wiki del proyecto, la planificación del PUD y el registro de horas.

**Creo que he cumplido con mi parte del trabajo y por eso me pongo un 7. No me pongo más nota por cómo repartí el tiempo:**

Trabajo acumulado al final. CU04 y CU17 los hice en los últimos días de la entrega y las pruebas cruzadas de CU20 el mismo día, con poco margen para revisar.
Interfaz sin pruebas automáticas. En CU17, tras crear un tipo de prueba, el formulario seguía en modo modificación y solo lo vi probando a mano.

### Qué he aprendido y en qué he mejorado

**Donde más he mejorado es en las pruebas y en GitHub:**

Pruebas. He aprendido a diseñar casos con clases de equivalencia, valores límite y Each Use, y a probar el código de otro sin tocarlo. En CU20 vi que H2 y MySQL podrían tratar distinto los nombres con tilde, algo que las pruebas del autor no cubrían.
Issues, ramas y pull requests. He trabajado con una issue padre por caso de uso y sub-issues, y he integrado los cambios en develop mediante pull requests. En CU17, el CI detectó que reutilicé el nombre de una operación que ya existía en CU13; ahora compruebo lo ya registrado antes de nombrar nada.

Si empezara de nuevo, repartiría mejor el trabajo a lo largo del cuatrimestre y probaría la interfaz a mano después de cada fusión.

### Evaluación de la asignatura

**Lo que más me ha gustado**

Trabajar en un proyecto parecido a uno real, con issues, pull requests, integración continua y releases.

**Lo que menos me ha gustado**

La carga de trabajo y el peso de la documentación de cada caso de uso frente al del código.

### Lo que cambiaría

Menos casos de uso para profundizar más en cada uno, y un ejemplo completo desde el principio de cómo se hace un caso de uso (documentación, diagramas, código, pruebas y versionado).

### Consejos para los alumnos del año que viene

**Si empezais pronto lo llevareis bien, y no os preocupeis si al principio cuesta que luego se aprende rapido**
