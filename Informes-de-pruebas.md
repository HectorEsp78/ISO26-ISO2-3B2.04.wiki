# Informe de pruebas — CU12: Gestionar pacientes

- **Caso de uso:** CU12 — Gestionar pacientes (RF12)
- **Responsable de las pruebas:** Álvaro Braojos Martín (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Héctor Espinosa Navarro.
- **Módulos probados:** `servidor` (con `comun`) y `cliente`
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`) · H2 en memoria en modo MySQL (`DEC-093`)
- **Fecha:** 2026-12-02
- **Rama / PR:** `feature/pruebas-CU12` · PR #84 · issue #73

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU12/CU12_Gestionar_pacientes.pdf` (v0.2): flujos 6.1–6.4, FA-01 a FA-08, apartado 8 (datos), RN-01 a RN-04, CA-01 a CA-09.
- Decisiones aplicables: `DEC-033`, `DEC-039`, `DEC-041`, `DEC-048`, `DEC-052`, `DEC-055` a `DEC-060`, `DEC-091`, `DEC-093`, `DEC-096`.
- Clases bajo prueba: `PacienteService` (servidor, que usa `ValidadorPaciente` y `Paciente` de `comun` y `PacienteDAO` contra H2) y `GestorPacientesCliente` (cliente).
- Pruebas ya existentes del autor (PS, VP, GC… del `Plan_de_Pruebas_CU12`): no se modifican. Estas pruebas cruzadas van en clases nuevas para que el diseño sea independiente del del autor.
- Fecha de hoy fija en los tests: **2026-12-02** (`Clock.fixed`).

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación: `alta(paciente)` (flujo 6.1)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` | `CEV-1`: DNI 8 dígitos + letra correcta (`12345678Z`)<br>`CEV-2`: NIE X (`X1234567L`)<br>`CEV-3`: NIE Z (`Z1234567R`)<br>`CEV-4`: en minúsculas y con espacios (`" 87654321x "`), se guarda normalizado | `AVL-V1`: 8 dígitos | `CEI-1`: vacío → obligatorio<br>`CEI-2`: letra de control incorrecta (`12345678A`)<br>`CEI-3`: NIE con letra inicial no permitida (`W1234567L`) | `AVL-I1`: 7 dígitos (`1234567Z`)<br>`AVL-I2`: 9 dígitos (`123456789Z`) |
| `tarjetaSanitaria` | `CEV-5`: 16 mayúsculas/dígitos<br>`CEV-6`: 16 en minúsculas, se guarda en mayúsculas | `AVL-V2`: longitud 16 | `CEI-4`: vacía → obligatorio<br>`CEI-5`: carácter no permitido (`-`) | `AVL-I3`: 15 caracteres<br>`AVL-I4`: 17 caracteres |
| `nombre` | `CEV-7`: letras con tilde (`María`)<br>`CEV-8`: con espacio, guion y apóstrofo (`Ana-Belén D'Ors`) | `AVL-V3`: 1 carácter (`A`)<br>`AVL-V4`: 50 caracteres | `CEI-6`: vacío o solo espacios → obligatorio<br>`CEI-7`: con dígitos (`Mar1a`)<br>`CEI-8`: solo símbolos sin letras (`-'`) | `AVL-I5`: 51 caracteres |
| `apellidos` | `CEV-9`: letras con espacio (`Pérez Gómez`) | `AVL-V5`: 1 carácter<br>`AVL-V6`: 100 caracteres | `CEI-9`: vacío → obligatorio | `AVL-I6`: 101 caracteres |
| `fechaNacimiento` (opcional) | `CEV-10`: fecha intermedia (`1992-07-15`)<br>`CEV-11`: vacía | `AVL-V7`: `1900-01-01`<br>`AVL-V8`: hoy (`2026-12-02`) | `CEI-10`: formato no ISO (`15/07/1992`) | `AVL-I7`: `1899-12-31`<br>`AVL-I8`: mañana (`2026-12-03`) |
| `sexo` (opcional) | `CEV-12`: `MUJER`<br>`CEV-13`: `HOMBRE`<br>`CEV-14`: vacío<br>`CEV-15`: en minúsculas (`hombre`) | — | `CEI-11`: fuera de la lista (`OTRO`) | — |
| `telefono` | `CEV-16`: empieza por 6<br>`CEV-17`: por 7<br>`CEV-18`: por 8<br>`CEV-19`: por 9 | `AVL-V9`: 9 dígitos | `CEI-12`: vacío → obligatorio<br>`CEI-13`: empieza por 5 (`511222333`) | `AVL-I9`: 8 dígitos<br>`AVL-I10`: 10 dígitos |
| `correo` (opcional) | `CEV-20`: `usuario@dominio.ext`<br>`CEV-21`: vacío | `AVL-V10`: 100 caracteres | `CEI-14`: sin `@` (`maria.example.com`) | `AVL-I11`: 101 caracteres |
| `direccion` (opcional) | `CEV-22`: texto<br>`CEV-23`: vacía | `AVL-V11`: 200 caracteres | — | `AVL-I12`: 201 caracteres |
| `estado` recibido | `CEV-24`: `ACTIVO`<br>`CEV-25`: `BAJA` (se ignora: el alta siempre crea `ACTIVO`) | — | — | — |
| Precondición: DNI | `CEV-26`: DNI no registrado | — | `CEI-15`: DNI de un paciente activo (RN-01)<br>`CEI-16`: DNI de un paciente de baja (RN-01) | — |
| Precondición: tarjeta | `CEV-27`: tarjeta libre | — | `CEI-17`: tarjeta de otro paciente | — |

#### Operación: `buscar(dni)` (flujo 6.2)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` | `CEV-28`: DNI válido<br>`CEV-29`: en minúsculas y con espacios | — | `CEI-18`: vacío<br>`CEI-19`: letra incorrecta | — |
| Precondición: paciente | `CEV-30`: registrado y activo<br>`CEV-31`: registrado y de baja | — | `CEI-20`: no registrado (FA-04) | — |

#### Operación: `modificar(paciente)` (flujo 6.3)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Datos nuevos | `CEV-32`: cambian teléfono y dirección<br>`CEV-33`: mantiene su propia tarjeta | — | `CEI-21`: campo obligatorio vacío (nombre)<br>`CEI-22`: campo no válido (teléfono de 8 dígitos)<br>`CEI-23`: tarjeta de otro paciente | — |
| `dni` | `CEV-34`: el del paciente, en minúsculas (RN-03: el DNI no cambia) | — | `CEI-24`: vacío | — |
| `estado` recibido | `CEV-35`: `BAJA` (se ignora: modificar no da de baja) | — | — | — |
| Precondición: paciente | `CEV-36`: registrado y activo | — | `CEI-25`: no registrado<br>`CEI-26`: de baja (CA-07) | — |

#### Operación: `baja(dni)` (flujo 6.4) y `comprobar(dni)`

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` | `CEV-37`: DNI válido | — | `CEI-27`: letra incorrecta | — |
| Precondición: paciente | `CEV-38`: activo sin citas<br>`CEV-39`: activo con citas pendientes (RN-04) | — | `CEI-28`: ya de baja<br>`CEI-29`: no registrado | — |
| Cancelación de citas | `CEV-40`: funciona | — | `CEI-30`: falla (lanza excepción) | — |
| `comprobar`: estado | `CEV-41`: `ACTIVO`<br>`CEV-42`: `BAJA` | — | `CEI-31`: no registrado | — |

#### Cliente: `GestorPacientesCliente` (con un servicio falso)

| Variable / Precondición | Clases válidas (`CEV`) | Clases inválidas (`CEI`) |
| :--- | :--- | :--- |
| Datos del formulario | `CEV-43`: válidos | `CEI-32`: varios campos no válidos a la vez (acumulación) |
| Respuesta del servidor | `CEV-44`: correcta | `CEI-33`: error de negocio (`DNI_DUPLICADO`)<br>`CEI-34`: sin conexión (FA-08)<br>`CEI-35`: `PACIENTE_NO_ENCONTRADO` |
| Paciente seleccionado | `CEV-45`: activo | `CEI-36`: de baja |
| DNI de búsqueda | `CEV-46`: válido | `CEI-37`: no válido |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01:** no puede haber dos pacientes con el mismo DNI/NIE (tampoco si el primero está de baja). También se comprueba que la tarjeta sanitaria es única (apartado 8).
- **RN-02:** la baja es lógica: el paciente pasa a `BAJA` y se sigue encontrando.
- **RN-03:** el DNI no se modifica: `modificar` actúa sobre el paciente con ese DNI.
- **RN-04 / DEC-048:** al dar de baja se piden cancelar las citas pendientes con el motivo «Baja del paciente»; si la cancelación falla, el paciente sigue activo.
- **FA-01 / FA-02 / FA-03:** dato obligatorio que falta, DNI no válido y DNI duplicado en el alta.
- **FA-04:** búsqueda de un DNI no registrado.
- **FA-05:** la modificación aplica las mismas validaciones que el alta.
- **FA-06:** cancelar la baja en el diálogo de confirmación es de la capa JavaFX (excluida, `DEC-060`): se verifica a mano, no con JUnit.
- **FA-07:** paciente con citas pendientes al darlo de baja.
- **FA-08:** sin conexión con el servidor (cliente).
- **CA-07:** un paciente de baja no se puede modificar ni volver a dar de baja.
- **CA-08:** los datos se conservan al «reiniciar» (nuevo servicio sobre la misma BD).

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio combinándolos con valores válidos nominales en el resto de parámetros.

**Paciente nominal (P0)**, usado en los casos inválidos con un solo campo cambiado: `dni=12345678Z`, `tarjeta=CMCM000000000004`, `nombre=María`, `apellidos=Pérez Gómez`, `fecha=1992-07-15`, `sexo=MUJER`, `telefono=611222333`, `correo=maria.perez@example.com`, `direccion=C/ Toledo 3, Ciudad Real`.

### 2.1 Casos de prueba válidos (Each Use)

El alta tiene 4 casos válidos porque las variables con más valores válidos (`dni`, `nombre`, `fechaNacimiento`, `sexo`, `telefono`) tienen 4.

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU12-01` | `PacienteService.alta` | BD vacía | P0 (`12345678Z`, `CMCM000000000004`, `María`, `Pérez Gómez`, `1992-07-15`, `MUJER`, `611222333`, correo y dirección nominales, estado `ACTIVO`) | `CEV-1`, `AVL-V1`, `CEV-5`, `AVL-V2`, `CEV-7`, `CEV-9`, `CEV-10`, `CEV-12`, `CEV-16`, `AVL-V9`, `CEV-20`, `CEV-22`, `CEV-24`, `CEV-26`, `CEV-27` | Paciente registrado `ACTIVO`; `buscar("12345678Z")` lo devuelve con los mismos datos (CA-01) |
| `CP-CU12-02` | `PacienteService.alta` | BD vacía | `X1234567L`, `abcd123456789012`, `Ana-Belén D'Ors`, apellidos de 1 car. (`B`), fecha vacía, `HOMBRE`, `722333444`, correo vacío, dirección vacía, estado `BAJA` | `CEV-2`, `CEV-6`, `CEV-8`, `AVL-V5`, `CEV-11`, `CEV-13`, `CEV-17`, `CEV-21`, `CEV-23`, `CEV-25` | Registrado `ACTIVO` (no `BAJA`) y tarjeta guardada como `ABCD123456789012` |
| `CP-CU12-03` | `PacienteService.alta` | BD vacía | `Z1234567R`, tarjeta nominal 2, nombre de 1 car. (`A`), apellidos de 100 car., fecha `1900-01-01`, sexo vacío, `833444555`, correo de 100 car., dirección de 200 car. | `CEV-3`, `AVL-V3`, `AVL-V6`, `AVL-V7`, `CEV-14`, `CEV-18`, `AVL-V10`, `AVL-V11` | Registrado `ACTIVO` |
| `CP-CU12-04` | `PacienteService.alta` | BD vacía | `" 87654321x "`, tarjeta nominal 3, nombre de 50 car., apellidos nominales, fecha de hoy `2026-12-02`, `hombre`, `944555666`, resto nominal | `CEV-4`, `AVL-V4`, `AVL-V8`, `CEV-15`, `CEV-19` | Registrado con DNI `87654321X` y sexo `HOMBRE` |
| `CP-CU12-05` | `PacienteService.buscar` | P0 registrado activo | `"12345678Z"` | `CEV-28`, `CEV-30` | Devuelve P0 con estado `ACTIVO` |
| `CP-CU12-06` | `PacienteService.buscar` | P0 registrado y dado de baja | `"  12345678z "` | `CEV-29`, `CEV-31` | Devuelve P0 con estado `BAJA` |
| `CP-CU12-07` | `PacienteService.modificar` | P0 registrado activo | P0 con DNI `12345678z`, teléfono `699888777`, dirección `C/ Alarcos 1`, estado `BAJA` | `CEV-32`, `CEV-33`, `CEV-34`, `CEV-35`, `CEV-36` | Cambios guardados; sigue `ACTIVO`; mismo DNI |
| `CP-CU12-08` | `PacienteService.baja` | P0 activo; cancelación que cuenta llamadas | `"12345678Z"` | `CEV-37`, `CEV-38`, `CEV-40` | Paciente en `BAJA`, se sigue encontrando (RN-02); se pide cancelar citas una vez |
| `CP-CU12-09` | `PacienteService.baja` | P0 activo con 2 citas pendientes (la cancelación devuelve 2) | `"12345678Z"` | `CEV-39` | Se llama a la cancelación con `12345678Z` y «Baja del paciente» (RN-04, FA-07); paciente en `BAJA` |
| `CP-CU12-10` | `PacienteService.comprobar` | P0 activo y P1 de baja | `"12345678Z"`, `"87654321X"` | `CEV-41`, `CEV-42` | `ACTIVO` y `BAJA` |
| `CP-CU12-11` | `PacienteService` (persistencia) | P0 dado de alta; se crea un servicio nuevo sobre la misma BD | `buscar("12345678Z")` | CA-08 | El nuevo servicio encuentra a P0 |
| `CP-CU12-12` | `GestorPacientesCliente.alta` | Servicio falso que responde bien | P0 | `CEV-43`, `CEV-44` | Éxito, mensaje «Paciente María Pérez Gómez dado de alta correctamente.»; el servicio recibe 1 llamada |
| `CP-CU12-13` | `GestorPacientesCliente.baja` / `comprobar` | Servicio falso; P0 activo | P0 / `"12345678Z"` | `CEV-45`, `CEV-46` | Baja correcta; comprobar indica que existe y está activo |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

En todos los inválidos del alta (`CP-CU12-14` a `CP-CU12-41`) se comprueba además que **no se guarda nada** (`buscar` del DNI da `PACIENTE_NO_ENCONTRADO`, o el paciente que ya existía no cambia).

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU12-14` | `PacienteService.alta` | BD vacía | P0 con `dni=""` | `CEI-1` (FA-01) | `CAMPO_OBLIGATORIO` (dni) |
| `CP-CU12-15` | `PacienteService.alta` | BD vacía | P0 con `dni=12345678A` | `CEI-2` (FA-02, CA-03) | `CAMPO_NO_VALIDO` (dni) |
| `CP-CU12-16` | `PacienteService.alta` | BD vacía | P0 con `dni=W1234567L` | `CEI-3` | `CAMPO_NO_VALIDO` (dni) |
| `CP-CU12-17` | `PacienteService.alta` | BD vacía | P0 con `dni=1234567Z` | `AVL-I1` | `CAMPO_NO_VALIDO` (dni) |
| `CP-CU12-18` | `PacienteService.alta` | BD vacía | P0 con `dni=123456789Z` | `AVL-I2` | `CAMPO_NO_VALIDO` (dni) |
| `CP-CU12-19` | `PacienteService.alta` | BD vacía | P0 con `tarjeta=""` | `CEI-4` | `CAMPO_OBLIGATORIO` (tarjetaSanitaria) |
| `CP-CU12-20` | `PacienteService.alta` | BD vacía | P0 con `tarjeta=CMCM-00000000004` | `CEI-5` | `CAMPO_NO_VALIDO` (tarjetaSanitaria) |
| `CP-CU12-21` | `PacienteService.alta` | BD vacía | P0 con tarjeta de 15 car. | `AVL-I3` | `CAMPO_NO_VALIDO` (tarjetaSanitaria) |
| `CP-CU12-22` | `PacienteService.alta` | BD vacía | P0 con tarjeta de 17 car. | `AVL-I4` | `CAMPO_NO_VALIDO` (tarjetaSanitaria) |
| `CP-CU12-23` | `PacienteService.alta` | BD vacía | P0 con `nombre="   "` | `CEI-6` (FA-01, CA-02) | `CAMPO_OBLIGATORIO` (nombre) |
| `CP-CU12-24` | `PacienteService.alta` | BD vacía | P0 con `nombre=Mar1a` | `CEI-7` | `CAMPO_NO_VALIDO` (nombre) |
| `CP-CU12-25` | `PacienteService.alta` | BD vacía | P0 con `nombre=-'` | `CEI-8` | `CAMPO_NO_VALIDO` (nombre) |
| `CP-CU12-26` | `PacienteService.alta` | BD vacía | P0 con nombre de 51 car. | `AVL-I5` | `CAMPO_NO_VALIDO` (nombre) |
| `CP-CU12-27` | `PacienteService.alta` | BD vacía | P0 con `apellidos=""` | `CEI-9` | `CAMPO_OBLIGATORIO` (apellidos) |
| `CP-CU12-28` | `PacienteService.alta` | BD vacía | P0 con apellidos de 101 car. | `AVL-I6` | `CAMPO_NO_VALIDO` (apellidos) |
| `CP-CU12-29` | `PacienteService.alta` | BD vacía | P0 con `fecha=15/07/1992` | `CEI-10` | `CAMPO_NO_VALIDO` (fechaNacimiento) |
| `CP-CU12-30` | `PacienteService.alta` | BD vacía | P0 con `fecha=1899-12-31` | `AVL-I7` | `CAMPO_NO_VALIDO` (fechaNacimiento) |
| `CP-CU12-31` | `PacienteService.alta` | BD vacía | P0 con `fecha=2026-12-03` | `AVL-I8` | `CAMPO_NO_VALIDO` (fechaNacimiento) |
| `CP-CU12-32` | `PacienteService.alta` | BD vacía | P0 con `sexo=OTRO` | `CEI-11` | `CAMPO_NO_VALIDO` (sexo) |
| `CP-CU12-33` | `PacienteService.alta` | BD vacía | P0 con `telefono=""` | `CEI-12` | `CAMPO_OBLIGATORIO` (telefono) |
| `CP-CU12-34` | `PacienteService.alta` | BD vacía | P0 con `telefono=511222333` | `CEI-13` | `CAMPO_NO_VALIDO` (telefono) |
| `CP-CU12-35` | `PacienteService.alta` | BD vacía | P0 con `telefono=61122233` | `AVL-I9` | `CAMPO_NO_VALIDO` (telefono) |
| `CP-CU12-36` | `PacienteService.alta` | BD vacía | P0 con `telefono=6112223334` | `AVL-I10` | `CAMPO_NO_VALIDO` (telefono) |
| `CP-CU12-37` | `PacienteService.alta` | BD vacía | P0 con `correo=maria.example.com` | `CEI-14` | `CAMPO_NO_VALIDO` (correo) |
| `CP-CU12-38` | `PacienteService.alta` | BD vacía | P0 con correo de 101 car. | `AVL-I11` | `CAMPO_NO_VALIDO` (correo) |
| `CP-CU12-39` | `PacienteService.alta` | BD vacía | P0 con dirección de 201 car. | `AVL-I12` | `CAMPO_NO_VALIDO` (direccion) |
| `CP-CU12-40` | `PacienteService.alta` | P0 registrado activo | P0 con otra tarjeta | `CEI-15` (RN-01, FA-03, CA-04) | `DNI_DUPLICADO`; P0 no cambia |
| `CP-CU12-41` | `PacienteService.alta` | P0 registrado y de baja | P0 con otra tarjeta | `CEI-16` (RN-01) | `DNI_DUPLICADO` |
| `CP-CU12-42` | `PacienteService.alta` | P1 registrado con tarjeta `CMCM000000000004` | P0 (misma tarjeta) | `CEI-17` | `TARJETA_DUPLICADA`; P0 no se guarda |
| `CP-CU12-43` | `PacienteService.buscar` | BD vacía | `""` | `CEI-18` | `CAMPO_OBLIGATORIO` (dni) |
| `CP-CU12-44` | `PacienteService.buscar` | BD vacía | `"12345678A"` | `CEI-19` | `CAMPO_NO_VALIDO` (dni) |
| `CP-CU12-45` | `PacienteService.buscar` | BD vacía | `"12345678Z"` | `CEI-20` (FA-04, CA-05) | `PACIENTE_NO_ENCONTRADO` |
| `CP-CU12-46` | `PacienteService.modificar` | P0 activo | P0 con `nombre=""` | `CEI-21` (FA-05, CA-06) | `CAMPO_OBLIGATORIO` (nombre); no se guarda |
| `CP-CU12-47` | `PacienteService.modificar` | P0 activo | P0 con `telefono=61122233` | `CEI-22` (FA-05, CA-06) | `CAMPO_NO_VALIDO` (telefono); no se guarda |
| `CP-CU12-48` | `PacienteService.modificar` | P0 y P1 activos | P0 con la tarjeta de P1 | `CEI-23` | `TARJETA_DUPLICADA`; no se guarda |
| `CP-CU12-49` | `PacienteService.modificar` | P0 activo | P0 con `dni=""` | `CEI-24` | `CAMPO_OBLIGATORIO` (dni) |
| `CP-CU12-50` | `PacienteService.modificar` | BD vacía | P0 | `CEI-25` | `PACIENTE_NO_ENCONTRADO` |
| `CP-CU12-51` | `PacienteService.modificar` | P0 de baja | P0 con teléfono nuevo | `CEI-26` (CA-07, DEC-041) | `PACIENTE_DE_BAJA`; no se guarda |
| `CP-CU12-52` | `PacienteService.baja` | P0 activo | `"12345678A"` | `CEI-27` | `CAMPO_NO_VALIDO` (dni); no se cancelan citas |
| `CP-CU12-53` | `PacienteService.baja` | P0 ya de baja | `"12345678Z"` | `CEI-28` (CA-07) | `PACIENTE_DE_BAJA`; no se cancelan citas |
| `CP-CU12-54` | `PacienteService.baja` | BD vacía | `"12345678Z"` | `CEI-29` | `PACIENTE_NO_ENCONTRADO`; no se cancelan citas |
| `CP-CU12-55` | `PacienteService.baja` | P0 activo; la cancelación lanza excepción | `"12345678Z"` | `CEI-30` (DEC-048) | Se propaga el error y P0 sigue `ACTIVO` |
| `CP-CU12-56` | `PacienteService.comprobar` | BD vacía | `"12345678Z"` | `CEI-31` | `PACIENTE_NO_ENCONTRADO` |
| `CP-CU12-57` | `GestorPacientesCliente.alta` | Servicio falso | P0 con `nombre=""` y `telefono=511222333` | `CEI-32` (acumulación, FA-01) | Error con campos `[NOMBRE, TELEFONO]` en ese orden, mensaje con «Revisa también los demás campos marcados.»; **no** se llama al servidor |
| `CP-CU12-58` | `GestorPacientesCliente.alta` | Servicio falso que lanza `DNI_DUPLICADO` | P0 | `CEI-33` | Error «Ya existe un paciente con ese DNI/NIE.» con campo `DNI` |
| `CP-CU12-59` | `GestorPacientesCliente.alta` | Servicio falso que lanza `SIN_CONEXION` | P0 | `CEI-34` (FA-08) | Resultado `sinConexion = true` con el mensaje de sin conexión |
| `CP-CU12-60` | `GestorPacientesCliente.buscar` | Servicio falso que lanza `PACIENTE_NO_ENCONTRADO` | `"12345678Z"` | `CEI-35` (FA-04) | Error «No existe ningún paciente con ese DNI/NIE.» |
| `CP-CU12-61` | `GestorPacientesCliente.buscar` | Servicio falso | `"12345678A"` | `CEI-37` | Error con campo `DNI`; **no** se llama al servidor |
| `CP-CU12-62` | `GestorPacientesCliente.modificar` / `baja` | Servicio falso; P0 en estado `BAJA` | P0 de baja | `CEI-36` (CA-07) | Las dos devuelven error de paciente de baja y **no** llaman al servidor |

---

### 2.3 Casos adicionales de caja blanca (cobertura de ramas)

Añadidos en el paso 4 porque, contando solo estas pruebas, `GestorPacientesCliente` se quedaba en el 73,1 % de ramas (19/26). Con ellos llega al 100 % (26/26).

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Técnica | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU12-63` | `GestorPacientesCliente.modificar` | Servicio falso; P0 activo | P0 | Caja blanca - cobertura de ramas | Éxito, «Datos de María Pérez Gómez guardados correctamente.» |
| `CP-CU12-64` | `GestorPacientesCliente.modificar` | Servicio falso; P0 activo | P0 con `telefono=61122233` | Caja blanca - cobertura de ramas | Error con campo `TELEFONO`; no llama al servidor |
| `CP-CU12-65` | `GestorPacientesCliente.comprobar` | Servicio falso que devuelve `BAJA` | `"12345678Z"` | Caja blanca - cobertura de ramas | «El paciente 12345678Z existe, pero está dado de baja.» |
| `CP-CU12-66` | `GestorPacientesCliente.comprobar` | Servicio falso | `"12345678A"` | Caja blanca - cobertura de ramas | Error con campo `DNI`; no llama al servidor |
| `CP-CU12-67` | `GestorPacientesCliente.puedeModificar` | — | `null` y P0 activo | Caja blanca - cobertura de ramas | `false` y `true` |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU12-01` | `servidor` | `PacienteServicePruebasCU12Test` | `cp01AltaNominal()` | [`PacienteServicePruebasCU12Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/pacientes/PacienteServicePruebasCU12Test.java) |
| `CP-CU12-02` | `servidor` | `PacienteServicePruebasCU12Test` | `cp02AltaNieXOpcionalesVacios()` | ídem |
| `CP-CU12-03` | `servidor` | `PacienteServicePruebasCU12Test` | `cp03AltaLimitesValidos()` | ídem |
| `CP-CU12-04` | `servidor` | `PacienteServicePruebasCU12Test` | `cp04AltaNormalizaYLimiteSuperior()` | ídem |
| `CP-CU12-05` | `servidor` | `PacienteServicePruebasCU12Test` | `cp05BuscarActivo()` | ídem |
| `CP-CU12-06` | `servidor` | `PacienteServicePruebasCU12Test` | `cp06BuscarDeBajaNormalizado()` | ídem |
| `CP-CU12-07` | `servidor` | `PacienteServicePruebasCU12Test` | `cp07ModificarValido()` | ídem |
| `CP-CU12-08` | `servidor` | `PacienteServicePruebasCU12Test` | `cp08BajaLogica()` | ídem |
| `CP-CU12-09` | `servidor` | `PacienteServicePruebasCU12Test` | `cp09BajaConCitasPendientes()` | ídem |
| `CP-CU12-10` | `servidor` | `PacienteServicePruebasCU12Test` | `cp10Comprobar()` | ídem |
| `CP-CU12-11` | `servidor` | `PacienteServicePruebasCU12Test` | `cp11Persistencia()` | ídem |
| `CP-CU12-14` … `CP-CU12-39` | `servidor` | `PacienteServicePruebasCU12Test` | `cp14a39AltaConUnCampoNoValido(...)` (parametrizado, 26 ejecuciones, el ID va en el nombre) | ídem |
| `CP-CU12-40` | `servidor` | `PacienteServicePruebasCU12Test` | `cp40AltaDniDuplicado()` | ídem |
| `CP-CU12-41` | `servidor` | `PacienteServicePruebasCU12Test` | `cp41AltaDniDeUnPacienteDeBaja()` | ídem |
| `CP-CU12-42` | `servidor` | `PacienteServicePruebasCU12Test` | `cp42AltaTarjetaDuplicada()` | ídem |
| `CP-CU12-43` | `servidor` | `PacienteServicePruebasCU12Test` | `cp43BuscarDniVacio()` | ídem |
| `CP-CU12-44` | `servidor` | `PacienteServicePruebasCU12Test` | `cp44BuscarDniNoValido()` | ídem |
| `CP-CU12-45` | `servidor` | `PacienteServicePruebasCU12Test` | `cp45BuscarNoRegistrado()` | ídem |
| `CP-CU12-46` | `servidor` | `PacienteServicePruebasCU12Test` | `cp46ModificarNombreVacio()` | ídem |
| `CP-CU12-47` | `servidor` | `PacienteServicePruebasCU12Test` | `cp47ModificarTelefonoNoValido()` | ídem |
| `CP-CU12-48` | `servidor` | `PacienteServicePruebasCU12Test` | `cp48ModificarTarjetaDeOtro()` | ídem |
| `CP-CU12-49` | `servidor` | `PacienteServicePruebasCU12Test` | `cp49ModificarDniVacio()` | ídem |
| `CP-CU12-50` | `servidor` | `PacienteServicePruebasCU12Test` | `cp50ModificarNoRegistrado()` | ídem |
| `CP-CU12-51` | `servidor` | `PacienteServicePruebasCU12Test` | `cp51ModificarPacienteDeBaja()` | ídem |
| `CP-CU12-52` | `servidor` | `PacienteServicePruebasCU12Test` | `cp52BajaDniNoValido()` | ídem |
| `CP-CU12-53` | `servidor` | `PacienteServicePruebasCU12Test` | `cp53BajaDosVeces()` | ídem |
| `CP-CU12-54` | `servidor` | `PacienteServicePruebasCU12Test` | `cp54BajaNoRegistrado()` | ídem |
| `CP-CU12-55` | `servidor` | `PacienteServicePruebasCU12Test` | `cp55BajaFallaLaCancelacion()` | ídem |
| `CP-CU12-56` | `servidor` | `PacienteServicePruebasCU12Test` | `cp56ComprobarNoRegistrado()` | ídem |
| `CP-CU12-12` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp12AltaValida()` | [`GestorPacientesClientePruebasCU12Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorPacientesClientePruebasCU12Test.java) |
| `CP-CU12-13` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp13BajaYComprobarActivo()` | ídem |
| `CP-CU12-57` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp57AltaVariosErrores()` | ídem |
| `CP-CU12-58` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp58AltaDniDuplicadoEnServidor()` | ídem |
| `CP-CU12-59` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp59AltaSinConexion()` | ídem |
| `CP-CU12-60` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp60BuscarNoEncontrado()` | ídem |
| `CP-CU12-61` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp61BuscarDniNoValido()` | ídem |
| `CP-CU12-62` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp62OperarConPacienteDeBaja()` | ídem |
| `CP-CU12-63` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp63ModificarActivoValido()` | ídem |
| `CP-CU12-64` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp64ModificarActivoTelefonoNoValido()` | ídem |
| `CP-CU12-65` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp65ComprobarPacienteDeBaja()` | ídem |
| `CP-CU12-66` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp66ComprobarDniNoValido()` | ídem |
| `CP-CU12-67` | `cliente` | `GestorPacientesClientePruebasCU12Test` | `cp67PuedeModificarSinPaciente()` | ídem |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** en el servidor, la cancelación de citas (`CancelacionCitas`, interfaz funcional) se sustituye por lambdas que registran las llamadas, devuelven 2 citas canceladas o lanzan una excepción. En el cliente, `ServicioFalso` (clase interna) implementa `ServicioPacientes`, registra cada llamada y lanza la `ExcepcionServicio` que pida el caso. Sin Mockito ni dependencias nuevas.
- **Fixtures y determinismo:** BD H2 nueva en memoria por test (`jdbc:h2:mem:<UUID>;MODE=MySQL`) creada con `/sql/01_esquema.sql`; `Clock.fixed` a 2026-12-02 para los límites de la fecha de nacimiento; pacientes nominales P0 y P1 y el helper `p0Con(campo, valor)` para aislar cada clase inválida.
- **Independencia:** no se modifica ningún test del autor ni código de producción; las clases de test son nuevas.
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`). FA-06 (cancelar la baja en el diálogo) se verifica a mano.

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `servidor` | `PacienteServicePruebasCU12Test` | 54 | 54 | 0 | 0 | 0 | 0.361 |
| `cliente` | `GestorPacientesClientePruebasCU12Test` | 13 | 13 | 0 | 0 | 0 | 0.017 |
| **Total pruebas cruzadas CU12** | — | **67** | **67** | **0** | **0** | **0** | **0.378** |

Build completo (`mvn verify`, todos los tests del proyecto): 0 fallos y 0 errores en `comun`, `servidor` y `cliente`.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`).

Resultado de `mvn verify` (todos los tests del módulo):

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `dominio.ValidadorPaciente` | `36 / 36` | `100.0 %` | `96.5 %` | `98.7 %` | ✅ |
| `comun` | `dominio.Paciente` | `15 / 15` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`347 / 361`** | **`96.1 %`** | **`98.6 %`** | **`98.0 %`** | ✅ |
| `servidor` | `pacientes.PacienteService` | `10 / 12` | `83.3 %` | `95.2 %` | `94.4 %` | ✅ |
| `servidor` | `pacientes.PacienteDAO` | `17 / 18` | `94.4 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`404 / 428`** | **`94.4 %`** | **`95.1 %`** | **`96.2 %`** | ✅ |
| `cliente` | `logica.GestorPacientesCliente` | `26 / 26` | `100.0 %` | `96.6 %` | `97.5 %` | ✅ |
| **Resumen módulo** | **`cliente`** | **`707 / 741`** | **`95.4 %`** | **`99.1 %`** | **`99.3 %`** | ✅ |

Ejecutando **solo** las pruebas cruzadas (`mvn clean test jacoco:report -Dtest=*PruebasCU12Test`), las clases del CU12 quedan así: `PacienteService` 10/12 ramas (83,3 %) y `GestorPacientesCliente` 26/26 (100 %). `ValidadorPaciente` (en `comun`) se ejecuta desde el servidor y el cliente, pero JaCoCo solo lo cuenta con los tests del propio módulo `comun`.

Las 2 ramas sin cubrir de `PacienteService` son los casos en que `dao.actualizar(...)` o `dao.cambiarEstado(...)` devuelven `false` justo después de haber encontrado al paciente (borrado concurrente entre dos sentencias). No se pueden provocar con pruebas de caja negra sobre H2 sin modificar el código; tampoco las cubren los tests del autor.

### 4.4 Defectos / No conformidades detectadas
- Ninguno: los 67 casos aprobados pasaron en verde a la primera, sin tocar código de producción.

# Informe de pruebas — CU09: Gestionar informes

- **Caso de uso:** CU09 — Gestionar informes (`RF09`)
- **Responsable de las pruebas:** Óscar Carrasco Ramírez. Implementación del CU09: Carla Dacuña Fernández (DEC-052, DEC-096).
- **Módulos probados:** `comun`, `servidor`, `cliente` *(excluyendo `es.uclm.esi.iso2.cliente.presentacion` según `DEC-060`)*
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-03
- **Rama / PR:** `feature/C09-pruebas` · PR #87 · issue #40

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU09/CU09_Gestionar_informes.pdf`
- Decisiones aplicables: `DEC-033`, `DEC-035`, `DEC-052`, `DEC-053`, `DEC-055`, `DEC-058`, `DEC-060`, `DEC-068`, `DEC-069`, `DEC-070`, `DEC-071`, `DEC-072`, `DEC-073`, `DEC-093`, `DEC-096`
- Clases bajo prueba:
  - `comun`: `ValidadorInforme`, `FormatoImagen`, `Informe`, `ImagenDiagnostica`, `EstadoInforme`, `ErrorInforme`, `ProtocoloInformes`
  - `servidor`: `InformeService`, `InformeDAO`, `AlmacenImagenesEnDisco`, `AlmacenImagenesEnMemoria`, `InformeException`, `NotificadorSimulado`, `OperacionesInformes`
  - `cliente`: `GestorInformesCliente`, `MensajesErrorInformes`, `ResultadoInformes`, `ServicioInformesEnMemoria`, `ServicioInformesSocket`, `FabricaServicioInformes`, `ExcepcionInformes`, `FiltroInformes`

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación 1: Validación de dominio (`ValidadorInforme`, `FormatoImagen`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `hallazgos` | `CEV-1`: texto no vacío tras normalizar (con/sin espacios extremos, `;`, `\n`, `\`) | `AVL-V1`: longitud = 1 carácter<br>`AVL-V2`: longitud = 4000 caracteres | `CEI-1`: `null`, `""` o solo espacios | `AVL-I1`: longitud = 4001 caracteres |
| `conclusion` | `CEV-2`: texto no vacío tras normalizar | `AVL-V3`: longitud = 1 carácter<br>`AVL-V4`: longitud = 1000 caracteres | `CEI-2`: `null`, `""` o solo espacios | `AVL-I2`: longitud = 1001 caracteres |
| `nombre` (fichero imagen) | `CEV-3`: nombre sin `/` ni `\` (con/sin espacios extremos) | `AVL-V5`: longitud = 1 carácter<br>`AVL-V6`: longitud = 100 caracteres | `CEI-3`: `null`, `""` o solo espacios<br>`CEI-4`: contiene `/` o `\` (p. ej. `../rx.png`, `a\b.png`) | `AVL-I3`: longitud = 101 caracteres |
| `formato` / extensión | `CEV-4`: `JPG` (`.jpg` / `.jpeg`, insensible a mayúsculas)<br>`CEV-5`: `PNG` (`.png`, insensible a mayúsculas) | — | `CEI-5`: `null` o extensión no permitida (`.gif`, `.dcm`, sin extensión) | — |
| `tamano` / `contenido` (bytes) | `CEV-6`: tamaño intermedio en `(1, 5 242 880)` | `AVL-V7`: 1 byte<br>`AVL-V8`: 5 MB (`5 242 880` bytes, `DEC-068`) | `CEI-6`: contenido `null` | `AVL-I4`: 0 bytes o negativo (`-1`)<br>`AVL-I5`: 5 MB + 1 (`5 242 881` bytes) |

#### Operación 2: Creación de informe — Flujo 6.1 (`InformeService.crearInforme`, `InformeDAO`, `GestorInformesCliente.crear`, `ServicioInformesEnMemoria.crear`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idMedico` (`DEC-072`, RN-09) | `CEV-7`: identificador válido (con/sin espacios extremos) | `AVL-V9`: longitud = 1 carácter<br>`AVL-V10`: longitud = 20 caracteres | `CEI-7`: `null`, `""` o solo espacios | `AVL-I6`: longitud = 21 caracteres |
| `idPrueba` (entrada) | `CEV-8`: entero positivo (`> 0`) | `AVL-V11`: `1` (entero positivo mínimo) | `CEI-8`: `null`, vacío o no numérico (`"abc"`) | `AVL-I7`: `0` o negativo (`-4`) en cliente |
| Estado previo de la prueba (CU10 / BD) | `CEV-9`: prueba existente, `REALIZADA`, del médico y sin informe previo | — | `CEI-9`: prueba inexistente (FA-02)<br>`CEI-10`: prueba no realizada / `CANCELADA` (RN-01, FA-02)<br>`CEI-11`: prueba de paciente de otro médico (RN-02, FA-03)<br>`CEI-12`: ya existe informe para la prueba (RN-03, FA-04) | — |
| `hallazgos`, `conclusion` | Reutiliza `CEV-1`, `CEV-2` | Reutiliza `AVL-V1..V4` | Reutiliza `CEI-1`, `CEI-2` | Reutiliza `AVL-I1`, `AVL-I2` |

#### Operación 3: Edición y finalización de informe — Flujos 6.3 y 6.5 (`editarInforme`, `finalizarInforme`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idInforme` / `informe` | `CEV-10`: identificador de informe existente | — | `CEI-13`: `null` (servidor o cliente) | — |
| Propiedad y estado del informe | `CEV-11`: informe del médico en estado `BORRADOR` (RN-05) | — | `CEI-14`: informe inexistente (FA-07)<br>`CEI-15`: informe de otro médico (RN-02, FA-03)<br>`CEI-16`: informe en estado `FINALIZADO` (RN-05, RN-06, FA-07) | — |
| `hallazgos`, `conclusion` (edición) | Reutiliza `CEV-1`, `CEV-2` | Reutiliza `AVL-V1..V4` | Reutiliza `CEI-1`, `CEI-2` (FA-06) | Reutiliza `AVL-I1`, `AVL-I2` (FA-06) |
| Servicio de notificaciones (CU02) | `CEV-12`: notificador disponible (RN-06)<br>`CEV-13`: notificador falla / lanza excepción (FA-11: finaliza igualmente) | — | — | — |

#### Operación 4: Búsqueda y consulta de informes — Flujo 6.2 (`buscarInformes`, `obtenerInforme`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idMedico` | Reutiliza `CEV-7` | Reutiliza `AVL-V9`, `AVL-V10` | Reutiliza `CEI-7` | Reutiliza `AVL-I6` |
| `dni` (filtro) | `CEV-14`: `null` / vacío (sin filtro)<br>`CEV-15`: DNI/NIE válido (mayúsculas o minúsculas/espacios, `DEC-055`) | — | `CEI-17`: DNI/NIE con formato o letra incorrectos | — |
| `idPrueba` (filtro) | `CEV-16`: `null` / vacío (sin filtro)<br>`CEV-17`: entero positivo válido | — | `CEI-18`: texto no numérico o `≤ 0` | — |
| `desde`, `hasta` (rango de fechas) | `CEV-18`: ambos `null` (sin filtro)<br>`CEV-19`: `desde < hasta` | `AVL-V12`: `desde == hasta` (día completo inclusivo)<br>`AVL-V13`: solo `desde` o solo `hasta` | `CEI-19`: fecha mal formada en protocolo (`"ayer"`) | `AVL-I8`: `desde > hasta` (`hasta = desde - 1 día`) |
| `estado` (filtro) | `CEV-20`: `null` / vacío (sin filtro)<br>`CEV-21`: `BORRADOR`<br>`CEV-22`: `FINALIZADO` | — | `CEI-20`: estado desconocido en protocolo (`"PENDIENTE"`) | — |
| Conjunto de resultados | `CEV-23`: ≥ 1 informe del médico (ordenado del más reciente al más antiguo; ocultando informes ajenos)<br>`CEV-24`: 0 coincidencias (FA-05) | — | — | — |

#### Operación 5: Gestión de imágenes diagnósticas — Flujos 6.4 y 6.2 paso 4 (`adjuntarImagen`, `listarImagenes`, `obtenerImagen`, `AlmacenImagenes*`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idPrueba` / `idImagen` y propiedad | `CEV-25`: prueba `REALIZADA` del médico (adjuntar/listar) o imagen existente de prueba del médico | — | Reutiliza `CEI-8..11` (prueba nula, inexistente, no realizada o ajena)<br>`CEI-21`: `idImagen` `null` o inexistente | — |
| Datos de imagen (`nombre`, `formato`, `contenido`) | Reutiliza `CEV-3..6` | Reutiliza `AVL-V5..V8` | Reutiliza `CEI-3..6` | Reutiliza `AVL-I3..I5` |
| Estado del almacén físico (`IAlmacenImagenes`) | `CEV-26`: fichero accesible en disco/memoria (`<id>.<ext>`) | — | `CEI-22`: fallo de E/S al guardar (rollback de la fila en BD, `DEC-071`)<br>`CEI-23`: fichero ausente/borrado al leer (FA-09, CA-10) | — |

#### Operación 6: Protocolo, sockets y fábrica (`ProtocoloInformes`, `OperacionesInformes`, `ServicioInformesSocket`, `FabricaServicioInformes`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Mensajes del protocolo (`DEC-070`) | `CEV-27`: petición y respuesta bien formadas (con escape `;`, `\n`, `\` y Base64) | `AVL-V14`: lista vacía (`OK;0`) | `CEI-24`: número de argumentos incorrecto (`PETICION_NO_VALIDA`)<br>`CEI-25`: Base64 corrupto o respuesta que incumple protocolo (`RESPUESTA_NO_VALIDA`) | `AVL-I9`: contador negativo (`-1`) en respuesta de lista |
| Conexión TCP (`ServicioInformesSocket`) | `CEV-28`: servidor escuchando y respondiendo | — | `CEI-26`: servidor no disponible o cierre sin respuesta (FA-12 → `SIN_CONEXION`) | — |
| Configuración (`FabricaServicioInformes`) | `CEV-29`: modo `socket` (defecto o personalizado)<br>`CEV-30`: modo `memoria` | `AVL-V15`: puerto = `1`<br>`AVL-V16`: puerto = `65535` | `CEI-27`: modo desconocido (`"nube"`) o puerto no numérico (`"abc"`) | `AVL-I10`: puerto = `0`<br>`AVL-I11`: puerto = `65536` |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01 / FA-02 / CA-03:** Solo se puede crear informe y adjuntar imagen sobre una prueba existente y en estado `REALIZADA`.
- **RN-02 / FA-03 / CA-04:** Un médico solo puede operar sobre pruebas e informes de sus propios pacientes; los informes ajenos no se muestran ni se revela su existencia.
- **RN-03 / FA-04 / CA-05:** Solo puede existir un informe vigente por prueba (`INFORME_YA_EXISTE` con el identificador del informe existente, garantizado también con `UNIQUE` en BD).
- **RN-04 / FA-01 / FA-06 / CA-02:** Hallazgos (1..4000) y conclusión (1..1000) son obligatorios y respetan su longitud máxima; ante fallo no se modifica nada y se señala el campo.
- **RN-05 / FA-07 / CA-06:** Solo se puede editar un informe en estado `BORRADOR` conservando su identificador; uno `FINALIZADO` devuelve `INFORME_NO_EDITABLE`.
- **RN-06 / FA-10 / FA-11 / CA-07:** Finalizar es irreversible, asigna `fechaFinalizacion` y solicita aviso a CU02; si CU02 falla, el informe queda `FINALIZADO` igualmente.
- **RN-07 / FA-08 / CA-08 (`DEC-068`):** Las imágenes solo pueden ser `JPG` o `PNG` de entre 1 byte y 5 MB (`5 242 880` bytes), con nombre de 1..100 caracteres sin `/` ni `\`.
- **RN-08 / FA-09 / CA-10 (`DEC-071`):** La imagen pertenece a la prueba y se guarda como `<idImagen>.<ext>` fuera de BD; ante fallo de disco se revierte la fila en BD, y si falta el fichero al leer se devuelve `IMAGEN_NO_DISPONIBLE` sin impedir el resto de la consulta.
- **RN-09 (`DEC-072`):** Identificación provisional del médico (1..20 caracteres) como primer campo de cada petición.
- **FA-05 / CA-09 / FA-12 / CA-11 / CA-12:** Búsqueda combinable ordenada por fecha descendente, aviso sin coincidencias, comunicación exclusiva por sockets TCP y gestión de `SIN_CONEXION`.

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos (20 casos válidos), y **aislamiento individual** de cada clase/límite inválido y regla de negocio combinándolos con valores válidos nominales en el resto de parámetros (42 casos inválidos/excepción), totalizando 62 casos de prueba trazables (`CP-CU09-01` a `CP-CU09-62`).

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU09-01` | `ValidadorInforme.validarTextos` (+ `normalizar`) | — | `hallazgos = "  Hallazgo; con\nsalto  "`, `conclusion = " Normal "` | `CEV-1`, `CEV-2` | Normaliza sin espacios extremos; `Optional.empty()` |
| `CP-CU09-02` | `ValidadorInforme.validarTextos` | — | `hallazgos = "a"` (1 car.), `conclusion = "b"` (1 car.) | `AVL-V1`, `AVL-V3` | `Optional.empty()` |
| `CP-CU09-03` | `ValidadorInforme.validarTextos` | — | `hallazgos = 4000 car.`, `conclusion = 1000 car.` | `AVL-V2`, `AVL-V4` | `Optional.empty()` |
| `CP-CU09-04` | `ValidadorInforme.validarImagen` + `FormatoImagen` | — | `nombre = "torax.JPG"` (y `"rx.jpeg"`), `formato = JPG`, `tamano = 1024` | `CEV-3`, `CEV-4`, `CEV-6` | Formato `JPG` deducido; `Optional.empty()` |
| `CP-CU09-05` | `ValidadorInforme.validarImagen` + `FormatoImagen` | — | `nombre = "x"` (1 car.) / `"a.png"`, `formato = PNG`, `tamano = 1` | `AVL-V5`, `CEV-5`, `AVL-V7` | Formato `PNG` deducido; `Optional.empty()` |
| `CP-CU09-06` | `ValidadorInforme.validarImagen` | — | `nombre = 100 car.`, `formato = JPG`, `tamano = 5 242 880` | `AVL-V6`, `CEV-4`, `AVL-V8` | `Optional.empty()` |
| `CP-CU09-07` | `InformeService.crearInforme` / `GestorInformesCliente.crear` | Prueba `1` `REALIZADA` de `MEDICO1`, sin informe previo | `idMedico = " MEDICO1 "`, `idPrueba = 1`, `hallazgos = "  Sin hallazgos; OK\nL2  "`, `conclusion = "Normal"` | `CEV-7`, `CEV-8`, `CEV-9`, `AVL-V11`, `CEV-1`, `CEV-2` | Crea informe `BORRADOR`, `dni` copiado (`12345678Z`), `fechaCreacion` fijada, `fechaFinalizacion = null`, persistido en BD |
| `CP-CU09-08` | `InformeService.crearInforme` | Prueba `1` `REALIZADA` del médico `"M"`, sin informe | `idMedico = "M"` (1 car.), `idPrueba = 1`, `hallazgos = "h"`, `conclusion = "c"` | `AVL-V9`, `CEV-8`, `CEV-9`, `AVL-V1`, `AVL-V3` | Crea informe `BORRADOR` con `idMedico = "M"` |
| `CP-CU09-09` | `InformeService.crearInforme` | Prueba `1` `REALIZADA` del médico de 20 car., sin informe | `idMedico = "M"*20`, `idPrueba = 1`, `hallazgos = "h"*4000`, `conclusion = "c"*1000` | `AVL-V10`, `CEV-8`, `CEV-9`, `AVL-V2`, `AVL-V4` | Crea informe `BORRADOR` con longitudes máximas |
| `CP-CU09-10` | `InformeService.editarInforme` / `GestorInformesCliente.editar` | Informe `BORRADOR` existente de `MEDICO1` | `idInforme` existente, `hallazgos = "  Actualizado  "`, `conclusion = "Nueva conclusión"` | `CEV-10`, `CEV-11`, `CEV-1`, `CEV-2` | Actualiza textos conservando `id`, `idPrueba`, `dni`, `fechaCreacion` y estado `BORRADOR` |
| `CP-CU09-11` | `InformeService.finalizarInforme` / `GestorInformesCliente.finalizar` | Informe `BORRADOR` de `MEDICO1`; notificador disponible | `idMedico = "MEDICO1"`, `idInforme` existente | `CEV-10`, `CEV-11`, `CEV-12` | Pasa a `FINALIZADO`, asigna `fechaFinalizacion`, invoca `avisarInformeDisponible(dni, id)` |
| `CP-CU09-12` | `InformeService.finalizarInforme` | Informe `BORRADOR` de `MEDICO1`; notificador lanza excepción | `idMedico = "MEDICO1"`, `idInforme` existente | `CEV-10`, `CEV-11`, `CEV-13` | Queda `FINALIZADO` con `fechaFinalizacion` pese al fallo de CU02 (FA-11) |
| `CP-CU09-13` | `InformeService.buscarInformes` + `obtenerInforme` / `GestorInformesCliente.buscar` | 2 informes de `MEDICO1` (en `T1` y `T2`) y 1 de `OTRO_MEDICO` | Sin filtros (`dni = null`, `idPrueba = null`, `desde = null`, `hasta = null`, `estado = null`) | `CEV-7`, `CEV-14`, `CEV-16`, `CEV-18`, `CEV-20`, `CEV-23` | Devuelve solo los 2 de `MEDICO1` ordenados del más reciente al más antiguo; `obtenerInforme` devuelve el propio |
| `CP-CU09-14` | `InformeService.buscarInformes` / `ServicioInformesEnMemoria.buscar` | 2 informes de `MEDICO1` (prueba `1` `BORRADOR` DNI `12345678Z`, prueba `2` `FINALIZADO` DNI `X1234567L`) | `dni = " 12345678z "` (minúsculas/espacios), `idPrueba = 1`, `desde = T1-1d`, `hasta = T1+1d`, `estado = BORRADOR` | `CEV-15`, `CEV-17`, `CEV-19`, `CEV-21`, `CEV-23` | Normaliza DNI a mayúsculas y devuelve únicamente el informe de la prueba `1` |
| `CP-CU09-15` | `InformeService.buscarInformes` / `InformeDAO.buscar` | Informe `FINALIZADO` creado el día `D` a las `18:30` | `desde = D`, `hasta = D`, `estado = FINALIZADO`, resto sin filtro | `AVL-V12`, `CEV-22`, `CEV-23` | Devuelve el informe del día `D` (rango inclusivo de día completo) |
| `CP-CU09-16` | `InformeService.buscarInformes` / `GestorInformesCliente.buscar` | Informes creados el día `D` | `desde = D+1 día`, resto sin filtro | `AVL-V13`, `CEV-24`, `AVL-V14` | Lista vacía; en cliente mensaje `"No hay informes que cumplan los filtros."` (FA-05) |
| `CP-CU09-17` | `InformeService.adjuntarImagen` + `listarImagenes` + `obtenerImagen` + `AlmacenImagenesEnDisco` | Prueba `1` `REALIZADA` de `MEDICO1`; almacén en disco | `nombre = " torax.png "`, `formato = PNG`, `contenido = {1,2,3,4,5}` | `CEV-25`, `CEV-3`, `CEV-5`, `CEV-6`, `CEV-26` | Crea fichero `<id>.png` en disco, `listarImagenes` devuelve metadatos en orden de alta, `obtenerImagen` devuelve bytes exactos |
| `CP-CU09-18` | `InformeService.adjuntarImagen` + `listarImagenes` | Pruebas `1` y `2` `REALIZADA` de `MEDICO1` sin imágenes | En prueba `1`: JPG 1 byte (`AVL-V7`) y JPG 5 MB (`AVL-V8`); listar prueba `2` | `CEV-25`, `CEV-4`, `AVL-V7`, `AVL-V8`, `AVL-V14` | Ambas imágenes se guardan con tamaño `1` y `5 242 880`; `listarImagenes(2)` devuelve lista vacía |
| `CP-CU09-19` | `ProtocoloInformes` + `OperacionesInformes` + `ServicioInformesSocket` + `Servidor` + `FabricaServicioInformes` | Servidor real en puerto efímero + H2 + disco | Peticiones crear/editar/finalizar/buscar/subir/obtener con `;`, `\n`, `\` y Base64; fábrica modo `socket` puerto `1` | `CEV-27`, `CEV-28`, `CEV-29`, `AVL-V15` | Ida y vuelta exacta por sockets TCP (`CA-11`, `CA-12`); fábrica crea `ServicioInformesSocket` con puerto `1` |
| `CP-CU09-20` | `FabricaServicioInformes.crear` | — | Propiedades `modo = memoria` y `modo = socket` con `puerto = 65535` | `CEV-30`, `AVL-V16` | Crea `ServicioInformesEnMemoria` y `ServicioInformesSocket` en puerto `65535` respectivamente |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU09-21` | `ValidadorInforme.validarTextos` / `InformeService.crearInforme` | Prueba `1` `REALIZADA` de `MEDICO1` | `hallazgos = null` / `""` / `"   "`, `conclusion = "Normal"` | `CEI-1` (RN-04, FA-01, CA-02) | `CAMPO_OBLIGATORIO` (`hallazgos`); no persiste |
| `CP-CU09-22` | `ValidadorInforme.validarTextos` / `InformeService.crearInforme` | Prueba `1` `REALIZADA` de `MEDICO1` | `hallazgos = "a"*4001`, `conclusion = "Normal"` | `AVL-I1` (RN-04) | `CAMPO_NO_VALIDO` (`hallazgos`); no persiste |
| `CP-CU09-23` | `ValidadorInforme.validarTextos` / `InformeService.crearInforme` | Prueba `1` `REALIZADA` de `MEDICO1` | `hallazgos = "Normal"`, `conclusion = null` / `""` / `"  "` | `CEI-2` (RN-04, FA-01, CA-02) | `CAMPO_OBLIGATORIO` (`conclusion`); no persiste |
| `CP-CU09-24` | `ValidadorInforme.validarTextos` / `InformeService.crearInforme` | Prueba `1` `REALIZADA` de `MEDICO1` | `hallazgos = "Normal"`, `conclusion = "a"*1001` | `AVL-I2` (RN-04) | `CAMPO_NO_VALIDO` (`conclusion`); no persiste |
| `CP-CU09-25` | `ValidadorInforme.validarImagen` / `InformeService.adjuntarImagen` | Prueba `1` `REALIZADA` de `MEDICO1` | `nombre = null` / `""` / `"  "`, `formato = PNG`, `tamano = 10` | `CEI-3` | `CAMPO_OBLIGATORIO` (`nombre`) |
| `CP-CU09-26` | `ValidadorInforme.validarImagen` / `InformeService.adjuntarImagen` | Prueba `1` `REALIZADA` de `MEDICO1` | `nombre = "../rx.png"` y `"dir\\rx.png"`, `formato = PNG`, `tamano = 10` | `CEI-4` (`DEC-068`) | `CAMPO_NO_VALIDO` (`nombre`) |
| `CP-CU09-27` | `ValidadorInforme.validarImagen` / `InformeService.adjuntarImagen` | Prueba `1` `REALIZADA` de `MEDICO1` | `nombre = "a"*101`, `formato = PNG`, `tamano = 10` | `AVL-I3` (`DEC-068`) | `CAMPO_NO_VALIDO` (`nombre`) |
| `CP-CU09-28` | `ValidadorInforme.validarImagen` + `FormatoImagen` / `GestorInformesCliente.subirImagen` | Prueba `1` `REALIZADA` de `MEDICO1` | `nombre = "rx.gif"` / `"rx.dcm"`, `formato = null`, `contenido = {1,2}` | `CEI-5` (RN-07, FA-08, CA-08) | `IMAGEN_FORMATO_NO_VALIDO` |
| `CP-CU09-29` | `InformeService.adjuntarImagen` / `GestorInformesCliente.subirImagen` | Prueba `1` `REALIZADA` de `MEDICO1` | `nombre = "rx.png"`, `formato = PNG`, `contenido = null` | `CEI-6` | `CAMPO_OBLIGATORIO` (`contenido`) |
| `CP-CU09-30` | `ValidadorInforme.validarImagen` / `InformeService.adjuntarImagen` | Prueba `1` `REALIZADA` de `MEDICO1` | `nombre = "rx.png"`, `formato = PNG`, `tamano = 0` y `-1` (`byte[0]`) | `AVL-I4` | `CAMPO_OBLIGATORIO` (`contenido`) |
| `CP-CU09-31` | `ValidadorInforme.validarImagen` / `InformeService.adjuntarImagen` | Prueba `1` `REALIZADA` de `MEDICO1` | `nombre = "rx.png"`, `formato = PNG`, `tamano = 5 242 881` | `AVL-I5` (RN-07, `DEC-068`, FA-08, CA-08) | `IMAGEN_DEMASIADO_GRANDE` |
| `CP-CU09-32` | `InformeService.crearInforme` | Prueba `1` `REALIZADA` de `MEDICO1` | `idMedico = null` / `"   "`, `idPrueba = 1`, textos válidos | `CEI-7` (RN-09) | `CAMPO_OBLIGATORIO` (`medico`) |
| `CP-CU09-33` | `InformeService.crearInforme` | Prueba `1` `REALIZADA` de `MEDICO1` | `idMedico = "M"*21`, `idPrueba = 1`, textos válidos | `AVL-I6` (`DEC-072`) | `CAMPO_NO_VALIDO` (`medico`) |
| `CP-CU09-34` | `InformeService.crearInforme` / `GestorInformesCliente.crear` | — | `idPrueba = null` (servidor) / `""` / `"abc"` (cliente), textos válidos | `CEI-8` | `CAMPO_OBLIGATORIO` / `CAMPO_NO_VALIDO` (`idPrueba`) |
| `CP-CU09-35` | `GestorInformesCliente.crear` | — | `idPrueba = "0"` y `"-4"`, textos válidos | `AVL-I7` | `CAMPO_NO_VALIDO` (`idPrueba`) |
| `CP-CU09-36` | `InformeService.crearInforme` / `ServicioInformesEnMemoria.crear` | No existe prueba `99` | `idMedico = "MEDICO1"`, `idPrueba = 99`, textos válidos | `CEI-9` (FA-02, CA-03) | `PRUEBA_NO_ENCONTRADA`; no persiste |
| `CP-CU09-37` | `InformeService.crearInforme` / `ServicioInformesEnMemoria.crear` | Prueba `3` en estado `CANCELADA` de `MEDICO1` | `idMedico = "MEDICO1"`, `idPrueba = 3`, textos válidos | `CEI-10` (RN-01, FA-02, CA-03) | `PRUEBA_NO_REALIZADA`; no persiste |
| `CP-CU09-38` | `InformeService.crearInforme` / `ServicioInformesEnMemoria.crear` | Prueba `4` `REALIZADA` de `OTRO_MEDICO` | `idMedico = "MEDICO1"`, `idPrueba = 4`, textos válidos | `CEI-11` (RN-02, FA-03, CA-04) | `PRUEBA_NO_PERMITIDA`; no persiste |
| `CP-CU09-39` | `InformeService.crearInforme` + `InformeDAO.insertar` | Prueba `1` ya tiene informe con `id = k` | `idMedico = "MEDICO1"`, `idPrueba = 1`, textos válidos | `CEI-12` (RN-03, FA-04, CA-05) | `INFORME_YA_EXISTE` con detalle = `String.valueOf(k)` |
| `CP-CU09-40` | `InformeService` / `GestorInformesCliente` | — | `idInforme = null` (servidor) / `informe = null` (cliente) | `CEI-13` | `CAMPO_OBLIGATORIO` (`idInforme`) en servidor; `INFORME_NO_EDITABLE` en cliente |
| `CP-CU09-41` | `InformeService` (`editar` / `finalizar` / `obtener`) | No existe informe `99` | `idMedico = "MEDICO1"`, `idInforme = 99` | `CEI-14` (FA-07) | `INFORME_NO_ENCONTRADO` |
| `CP-CU09-42` | `InformeService` (`editar` / `finalizar` / `obtener`) | Informe existente pertenece a `MEDICO1` | `idMedico = "OTRO_MEDICO"`, `idInforme` de `MEDICO1` | `CEI-15` (RN-02, FA-03, CA-04) | `INFORME_NO_ENCONTRADO` (sin revelar existencia) |
| `CP-CU09-43` | `InformeService.editarInforme` / `GestorInformesCliente.editar` | Informe de `MEDICO1` ya `FINALIZADO` | `idMedico = "MEDICO1"`, `idInforme`, textos válidos nuevos | `CEI-16` (RN-05, FA-07, CA-06) | `INFORME_NO_EDITABLE`; textos intactos |
| `CP-CU09-44` | `InformeService.finalizarInforme` / `ServicioInformesEnMemoria.finalizar` | Informe de `MEDICO1` ya `FINALIZADO` | `idMedico = "MEDICO1"`, `idInforme` | `CEI-16` (RN-06, FA-07) | `INFORME_NO_EDITABLE`; no envía segundo aviso |
| `CP-CU09-45` | `InformeService.editarInforme` / `ServicioInformesEnMemoria.editar` | Informe `BORRADOR` de `MEDICO1` con hallazgos `"a"` y conclusión `"b"` | `hallazgos = ""` (y en otro caso `conclusion = "x"*1001`) | `CEI-1` / `AVL-I2` (FA-06) | `CAMPO_OBLIGATORIO` / `CAMPO_NO_VALIDO`; el informe conserva `"a"` y `"b"` |
| `CP-CU09-46` | `InformeService.buscarInformes` / `GestorInformesCliente.buscar` / `ServicioInformesEnMemoria.buscar` | — | `dni = "123"` (formato inválido), resto sin filtro | `CEI-17` (`DEC-055`, `DEC-070`) | `CAMPO_NO_VALIDO` (`dni`) |
| `CP-CU09-47` | `GestorInformesCliente.buscar` / `OperacionesInformes` | — | `idPrueba = "abc"` (y `"0"` en cliente), resto sin filtro | `CEI-18` | `CAMPO_NO_VALIDO` (`idPrueba`) |
| `CP-CU09-48` | `OperacionesInformes` (`BUSCAR_INFORMES`) | — | `desde = "ayer"`, resto sin filtro | `CEI-19` | `ERROR;CAMPO_NO_VALIDO;desde` |
| `CP-CU09-49` | `InformeService.buscarInformes` / `GestorInformesCliente.buscar` | — | `desde = 2026-11-26`, `hasta = 2026-11-25` (`desde > hasta`) | `AVL-I8` | `CAMPO_NO_VALIDO` (`hasta`) |
| `CP-CU09-50` | `OperacionesInformes` (`BUSCAR_INFORMES`) | — | `estado = "PENDIENTE"`, resto sin filtro | `CEI-20` | `ERROR;CAMPO_NO_VALIDO;estado` |
| `CP-CU09-51` | `InformeService.adjuntarImagen` / `ServicioInformesEnMemoria.subirImagen` | Prueba `3` `CANCELADA` de `MEDICO1` | `idPrueba = 3`, `"rx.png"`, `PNG`, `{1,2,3}` | `CEI-10` (RN-01, `DEC-073`) | `PRUEBA_NO_REALIZADA`; no guarda imagen |
| `CP-CU09-52` | `InformeService.adjuntarImagen` + `listarImagenes` | No existe prueba `99`; prueba `4` es de `OTRO_MEDICO` | `idPrueba = 99` (A) e `idPrueba = 4` (B) | `CEI-9`, `CEI-11` (RN-02, FA-03) | `PRUEBA_NO_ENCONTRADA` (A) y `PRUEBA_NO_PERMITIDA` (B) |
| `CP-CU09-53` | `InformeService.adjuntarImagen` | `IAlmacenImagenes.guardar` lanza excepción | Prueba `1` `REALIZADA`, `"rx.png"`, `PNG`, `{1,2,3}` | `CEI-22` (`DEC-071`) | Propaga fallo y elimina la fila en tabla `imagen` (sin registros huérfanos) |
| `CP-CU09-54` | `InformeService.obtenerImagen` / `ServicioInformesEnMemoria.obtenerImagen` | No existe imagen `99` | `idImagen = null` (servidor) e `idImagen = 99` | `CEI-21` | `CAMPO_OBLIGATORIO` (`idImagen`) / `IMAGEN_NO_DISPONIBLE` |
| `CP-CU09-55` | `InformeService.obtenerImagen` / `ServicioInformesEnMemoria.obtenerImagen` | Imagen adjunta a prueba `1` de `MEDICO1` | `idMedico = "OTRO_MEDICO"`, `idImagen` de `MEDICO1` | `CEI-11` (RN-02, FA-03) | Acceso denegado sin devolver contenido (`PRUEBA_NO_PERMITIDA` / `IMAGEN_NO_DISPONIBLE`) |
| `CP-CU09-56` | `InformeService.obtenerImagen` + `AlmacenImagenesEnDisco` | Imagen registrada en BD cuyo fichero fue borrado | `idMedico = "MEDICO1"`, `idImagen` sin fichero | `CEI-23` (FA-09, CA-10) | `IMAGEN_NO_DISPONIBLE`; `listarImagenes` y `obtenerInforme` siguen funcionando |
| `CP-CU09-57` | `OperacionesInformes` | — | Las 8 operaciones de CU09 con número de campos incorrecto | `CEI-24` (`DEC-057`, `DEC-070`) | `ERROR;PETICION_NO_VALIDA` |
| `CP-CU09-58` | `OperacionesInformes` + `ServicioInformesSocket` + `ProtocoloInformes` | — | Base64 inválido (`"###"`); respuesta `"OK;1;2"` o índice `-1` | `CEI-25` | `CAMPO_NO_VALIDO` (`contenido`) / `RESPUESTA_NO_VALIDA` / `IllegalArgumentException` |
| `CP-CU09-59` | `ProtocoloInformes` (`informesDesdeCampos`, `imagenesDesdeCampos`) | — | Lista de campos con contador negativo `List.of("-1")` | `AVL-I9` | `IllegalArgumentException` |
| `CP-CU09-60` | `ServicioInformesSocket` + `GestorInformesCliente` | Puerto sin servidor o servidor que cierra sin responder | Cualquier operación de informes | `CEI-26` (FA-12) | `SIN_CONEXION` (`sinConexion == true` en `ResultadoInformes`) |
| `CP-CU09-61` | `FabricaServicioInformes.crear` | — | `modo = "nube"` (A); `puerto = "abc"` (B) | `CEI-27` | `IllegalArgumentException` |
| `CP-CU09-62` | `FabricaServicioInformes.crear` | — | `puerto = "0"` (`AVL-I10`) y `puerto = "65536"` (`AVL-I11`) | `AVL-I10`, `AVL-I11` | `IllegalArgumentException` |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU09-01..06` | `comun` | `ValidadorInformeTest` | `cpCu0901TextosNominalesValidos()` .. `cpCu0906ImagenJpgLimitesSuperiores()` | [`ValidadorInformeTest.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorInformeTest.java) |
| `CP-CU09-21..31` | `comun` | `ValidadorInformeTest` | `cpCu0921A24TextosInvalidos(...)`, `cpCu0925A31ImagenInvalida(...)`, `cpCu0928ExtensionesNoPermitidas()` | [`ValidadorInformeTest.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorInformeTest.java) |
| `CP-CU09-16`, `18`, `19`, `58`, `59` | `comun` | `ProtocoloInformesTest` | `cpCu0919ProtocoloIdaYVueltaConEscapeYBase64()`, `cpCu0916Y18ListasVacias()`, `cpCu0958ContenidoBase64Corrupto()`, `cpCu0959ContadorNegativoEnLista()` | [`ProtocoloInformesTest.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloInformesTest.java) |
| `CP-CU09-07..18` | `servidor` | `InformeServiceTest` | `cpCu0907CrearInformeNominal()` .. `cpCu0918AdjuntarLimitesTamanoYListarVacia()` | [`InformeServiceTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/informes/InformeServiceTest.java) |
| `CP-CU09-21..46`, `49`, `51..56` | `servidor` | `InformeServiceTest` | `cpCu0921A24*`, `cpCu0925A31*`, `cpCu0932A34*`, `cpCu0936A39*`, `cpCu0940A45*`, `cpCu0946BuscarConDniInvalido()`, `cpCu0949BuscarConRangoInvertido()`, `cpCu0951A56ErroresImagenes()` | [`InformeServiceTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/informes/InformeServiceTest.java) |
| `CP-CU09-15`, `39` | `servidor` | `InformeDAOTest` | `cpCu0915BusquedaDiaCompletoInclusivo()`, `cpCu0939UnicidadEnBaseDeDatos()` | [`InformeDAOTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/informes/InformeDAOTest.java) |
| `CP-CU09-17`, `56` | `servidor` | `AlmacenImagenesTest` | `cpCu0917AlmacenEnDiscoGuardaYLee()`, `cpCu0956AlmacenEnDiscoFicheroAusente()` | [`AlmacenImagenesTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/informes/AlmacenImagenesTest.java) |
| `CP-CU09-19`, `47`, `48`, `50`, `57`, `58` | `servidor` | `OperacionesInformesTest` | `cpCu0919ProtocoloCompletoConEscape()`, `cpCu0947*`, `cpCu0948*`, `cpCu0950*`, `cpCu0957NumeroCamposIncorrecto(...)`, `cpCu0958SubirImagenBase64Corrupto()` | [`OperacionesInformesTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesInformesTest.java) |
| `CP-CU09-19`, `56` | `servidor` | `ServidorInformesTest` | `crearFinalizarYSubirUnaImagenPorSocket()` | [`ServidorInformesTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorInformesTest.java) |
| `CP-CU09-07`, `10`, `11`, `13`, `16`, `28`, `29`, `34`, `35`, `40`, `43`, `46`, `47`, `49`, `60` | `cliente` | `GestorInformesClienteTest` | `cpCu0907Y10Y11CicloCompletoCliente()`, `cpCu0913Y16*`, `cpCu0928Y29*`, `cpCu0934Y35*`, `cpCu0940Y43*`, `cpCu0946Y47Y49*`, `cpCu0960SinConexion()` | [`GestorInformesClienteTest.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorInformesClienteTest.java) |
| `CP-CU09-07`, `14`, `36..39`, `44..46`, `51`, `54`, `55` | `cliente` | `ServicioInformesEnMemoriaTest` | `cpCu0907Y14*`, `cpCu0936A39*`, `cpCu0944A46*`, `cpCu0951SubirImagenPruebaNoRealizada()`, `cpCu0954Y55*` | [`ServicioInformesEnMemoriaTest.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioInformesEnMemoriaTest.java) |
| `CP-CU09-19`, `58`, `60` | `cliente` | `ServicioInformesSocketTest` | `cpCu0919ComunicacionPorSocket()`, `cpCu0958RespuestaMalFormada()`, `cpCu0960ServidorCierraSinResponder()` | [`ServicioInformesSocketTest.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioInformesSocketTest.java) |
| `CP-CU09-19`, `20`, `61`, `62` | `cliente` | `FabricaServicioInformesTest` | `cpCu0919ModoSocketPuertoMinimo()`, `cpCu0920ModoMemoriaYPuertoMaximo()`, `cpCu0961ModoOPuertoNoNumerico()`, `cpCu0962PuertosLimiteInvalidos()` | [`FabricaServicioInformesTest.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioInformesTest.java) |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios (Java puro, sin Mockito ni dependencias externas):** `PruebasSimuladas` (`IConsultaPruebas`), lambdas de `IConsultaPruebas` e `INotificador`, `AlmacenImagenesEnMemoria` y stub anónimo de `IAlmacenImagenes` con fallo de E/S simulado, proxy dinámico de `ServicioInformes` en `GestorInformesClienteTest`, y `ServerSocket(0)` en hilo demonio en `ServicioInformesSocketTest`.
- **Fixtures y determinismo:** H2 en memoria en modo MySQL ejecutando `01_esquema.sql` (`BaseDatosInformes`, `DEC-093`), `Clock.fixed(...)` para fechas/horas deterministas, `@TempDir` de JUnit 6 para `AlmacenImagenesEnDisco` y puertos efímeros (`0`) para las pruebas TCP. Todos los casos `CP-CU09-01..62` se integraron mediante clases anidadas `@Nested` con `@DisplayName` y `@ParameterizedTest` en las clases `*Test.java` existentes sin romper ni duplicar tests previos.
- **Exclusiones:** Capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `ValidadorInformeTest` | 35 | 35 | 0 | 0 | 0 | 0.169 |
| `comun` | `ProtocoloInformesTest` | 18 | 18 | 0 | 0 | 0 | 0.108 |
| `servidor` | `AlmacenImagenesTest` | 8 | 8 | 0 | 0 | 0 | 0.305 |
| `servidor` | `InformeDAOTest` | 8 | 8 | 0 | 0 | 0 | 0.264 |
| `servidor` | `InformeServiceTest` | 38 | 38 | 0 | 0 | 0 | 0.761 |
| `servidor` | `OperacionesInformesTest` | 26 | 26 | 0 | 0 | 0 | 0.407 |
| `servidor` | `ServidorInformesTest` | 1 | 1 | 0 | 0 | 0 | 0.049 |
| `cliente` | `GestorInformesClienteTest` | 26 | 26 | 0 | 0 | 0 | 0.163 |
| `cliente` | `MensajesErrorInformesTest` | 5 | 5 | 0 | 0 | 0 | 0.014 |
| `cliente` | `FabricaServicioInformesTest` | 8 | 8 | 0 | 0 | 0 | 0.028 |
| `cliente` | `ServicioInformesEnMemoriaTest` | 27 | 27 | 0 | 0 | 0 | 0.098 |
| `cliente` | `ServicioInformesSocketTest` | 17 | 17 | 0 | 0 | 0 | 0.122 |
| **Total CU09** | **12 clases** | **217** | **217** | **0** | **0** | **0** | **2.488** |

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`).

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `dominio.ValidadorInforme` | `26 / 26` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `dominio.FormatoImagen` | `8 / 8` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `protocolo.ProtocoloInformes` | `32 / 32` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `dominio.Informe` | `0 / 2` | `0.0 %`* | `75.0 %` | `89.7 %` | ℹ️ |
| `comun` | `dominio.ImagenDiagnostica` / `EstadoInforme` / `ErrorInforme` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`349 / 361`** | **`96.7 %`** | **`98.8 %`** | **`98.1 %`** | ✅ |
| `servidor` | `informes.InformeService` | `33 / 34` | `97.1 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `informes.InformeDAO` | `30 / 32` | `93.8 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `red.OperacionesInformes` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `informes.AlmacenImagenesEnDisco` | `0 / 0` | `N/A (0 ramas)` | `86.7 %` | `86.9 %` | ✅ |
| `servidor` | `informes.AlmacenImagenesEnMemoria` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `informes.InformeException` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `informes.NotificadorSimulado` / `ImagenConContenido` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`407 / 436`** | **`93.3 %`** | **`95.1 %`** | **`96.2 %`** | ✅ |
| `cliente` | `logica.GestorInformesCliente` | `63 / 66` | `95.5 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.MensajesErrorInformes` | `42 / 42` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ServicioInformesEnMemoria` | `63 / 68` | `92.6 %` | `99.0 %` | `99.3 %` | ✅ |
| `cliente` | `servicio.ServicioInformesSocket` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.FabricaServicioInformes` | `11 / 12` | `91.7 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ExcepcionInformes` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.ResultadoInformes` / `servicio.FiltroInformes` / `ImagenConContenido` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente` *(sin `presentacion`)*** | **`710 / 743`** | **`95.6 %`** | **`99.3 %`** | **`99.4 %`** | ✅ |

*\*Nota: `Informe.esBorrador()` se ejecuta y cubre durante los tests de `servidor` y `cliente`; el módulo `comun` supera el umbral con un 96.7 %.*

### 4.4 Defectos / No conformidades detectadas (Pruebas cruzadas — `DEC-052`)
- **`DEF-CU09-01` (`CP-CU09-14`) — `servidor/src/main/java/es/uclm/esi/iso2/servidor/informes/InformeService.java:109-117` (`DEC-055`):**
  - *Esperado vs. obtenido:* al buscar con `dni = " 12345678z "` (minúsculas y espacios) se esperaba recuperar el informe `[1]`, pero se obtenía `[]` porque `buscarInformes` no normalizaba el DNI a mayúsculas (`Paciente.normalizarDni`).
  - *Estado:* **Corregido y verificado** en verde tras aprobación del responsable.
- **`DEF-CU09-02` (`CP-CU09-46`) — `servidor/src/main/java/es/uclm/esi/iso2/servidor/informes/InformeService.java:109-117` (`DEC-055`, `DEC-070`, Fiabilidad):**
  - *Esperado vs. obtenido:* al buscar con `dni = "123"` se esperaba `InformeException(CAMPO_NO_VALIDO, "dni")`, pero el servidor no validaba el formato del DNI y lanzaba la consulta SQL directamente.
  - *Estado:* **Corregido y verificado** en verde tras aprobación del responsable.
- **`DEF-CU09-03` (`CP-CU09-51`) — `cliente/src/main/java/es/uclm/esi/iso2/cliente/servicio/ServicioInformesEnMemoria.java:145-154` (`RN-01`, `DEC-073`):**
  - *Esperado vs. obtenido:* al subir una imagen a una prueba no realizada (`realizada = false`) se esperaba `ExcepcionInformes(PRUEBA_NO_REALIZADA)`, pero `subirImagen` no comprobaba `prueba.realizada()` y guardaba la imagen (discrepando de `InformeService.adjuntarImagen`).
  - *Estado:* **Corregido y verificado** en verde tras aprobación del responsable.

