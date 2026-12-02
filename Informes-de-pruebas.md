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

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `servidor/target/reports/surefire.html` y `cliente/target/reports/surefire.html`
- **JaCoCo:** `servidor/target/site/jacoco/index.html` y `cliente/target/site/jacoco/index.html`
