# Informes de pruebas

<details>
<summary><strong>Informe de pruebas — CU12: Gestionar pacientes</strong></summary>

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

</details>

<details>
<summary><strong>Informe de pruebas — CU13: Gestionar citas médicas</strong></summary>

- **Caso de uso:** CU13 — Gestionar citas médicas (RF13)
- **Responsable de las pruebas:** Héctor Espinosa Navarro (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Álvaro Braojos Martín.
- **Módulos probados:** `servidor` (con `comun`) y `cliente` *(excluyendo `es.uclm.esi.iso2.cliente.presentacion` según `DEC-060`)*
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`) · H2 en memoria en modo MySQL (`DEC-093`)
- **Fecha:** 2026-12-06
- **Rama / PR:** `feature/pruebas-CU13` · PR #86 · issue #85

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU13/CU13_Gestionar_citas_medicas.pdf`: flujos 6.1–6.4, FA-01 a FA-11, RN-01 a RN-09, CA-01 a CA-14.
- Decisiones aplicables: `DEC-033`, `DEC-039`, `DEC-042` a `DEC-047`, `DEC-052`, `DEC-060`, `DEC-062` a `DEC-066`, `DEC-093`, `DEC-096`.
- Clases bajo prueba: `CitaService` (servidor, que usa `CitaDAO` contra H2 y la comprobación de pacientes de CU12) y `GestorCitasCliente` (cliente, que usa `FormatosCitas`, `MensajesCitas` y `Catalogo`).
- Pruebas ya existentes del autor (`CitaServiceTest`, `GestorCitasClienteTest`…): no se modifican. Estas pruebas cruzadas van en clases nuevas para que el diseño sea independiente del del autor.
- Momento actual fijo en los tests: **miércoles 2026-12-02 a las 10:00** (`Clock.fixed`).
- Catálogo de ejemplo (`DEC-047`, `02_datos.sql`): tipos de prueba 1 a 5 (Radiografía de tórax 15 min, Ecografía abdominal 30, Mamografía 20, TAC craneal 30, Resonancia de rodilla 45) y recursos 1 a 5.
- Horario de citación provisional (`DEC-044`, RN-03): de lunes a viernes, de 08:00 a 20:00 (la cita debe empezar y terminar dentro).

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación: `asignarCita(datos)` (flujo 6.1)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dniPaciente` | `CEV-1`: DNI (`12345678Z`)<br>`CEV-2`: NIE (`X1234567L`)<br>`CEV-3`: en minúsculas y con espacios (`" 12345678z "`), se guarda normalizado | — | `CEI-1`: `null` → obligatorio<br>`CEI-2`: en blanco (`"   "`) → obligatorio<br>`CEI-3`: letra de control incorrecta (`12345678A`) | — |
| `idTipoPrueba` | `CEV-4`: tipo del catálogo (`2`) | `AVL-V1`: `1` (primero)<br>`AVL-V2`: `5` (último) | `CEI-4`: `null` → obligatorio | `AVL-I1`: `0`<br>`AVL-I2`: `6` (fuera del catálogo) |
| `idRecurso` | `CEV-5`: recurso de la lista (`2`, `3`) | `AVL-V3`: `1`<br>`AVL-V4`: `5` | `CEI-5`: `null` → obligatorio | `AVL-I3`: `0`<br>`AVL-I4`: `6` |
| `inicio` | `CEV-6`: miércoles futuro dentro del horario (`09/12 10:00`)<br>`CEV-7`: lunes<br>`CEV-8`: viernes | `AVL-V5`: a la apertura (`08:00`)<br>`AVL-V6`: termina justo al cierre (`19:15` + 45 min = `20:00`)<br>`AVL-V7`: un minuto después de ahora (`02/12 10:01`) | `CEI-6`: `null` → obligatorio (FA-01)<br>`CEI-7`: fecha pasada (ayer) (FA-03)<br>`CEI-8`: sábado<br>`CEI-9`: domingo | `AVL-I5`: justo ahora (`02/12 10:00`, RN-02)<br>`AVL-I6`: `07:59`<br>`AVL-I7`: termina a las `20:01` |
| `duracionMinutos` (opcional) | `CEV-9`: vacía → la del tipo de prueba<br>`CEV-10`: indicada (`15`) | `AVL-V8`: `1` | `CEI-10`: negativa (`-1`) | `AVL-I8`: `0` |
| Precondición: paciente | `CEV-11`: registrado y activo | — | `CEI-11`: no registrado (FA-02)<br>`CEI-12`: dado de baja (RN-01) | — |
| Precondición: solapes (cita A = recurso 2, 09/12 de 10:00 a 10:30) | `CEV-12`: recurso y paciente libres<br>`CEV-13`: A está cancelada (CA-11) | `AVL-V9`: empieza justo cuando acaba A (`10:30`)<br>`AVL-V10`: acaba justo cuando empieza A (`10:00`) | `CEI-13`: otro paciente en el mismo recurso (RN-04)<br>`CEI-14`: el mismo paciente en otro recurso (RN-05)<br>`CEI-15`: cita que contiene a A (`09:00`–`11:00`) | `AVL-I9`: empieza un minuto antes de que acabe A (`10:29`)<br>`AVL-I10`: acaba un minuto después de que empiece A (`10:01`) |

#### Operación: `buscarCitas(dni, desde, hasta, estado)` (flujo 6.2)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` | `CEV-14`: sin filtro (`null`)<br>`CEV-15`: en minúsculas y con espacios<br>`CEV-16`: paciente sin citas (FA-06) | — | — | — |
| `desde` / `hasta` | `CEV-17`: sin filtro | `AVL-V11`: `desde = hasta` (un solo día)<br>`AVL-V12`: citas justo en los dos días límite (rango inclusivo) | — | `AVL-I11`: `hasta` un día antes de `desde` |
| `estado` | `CEV-18`: sin filtro<br>`CEV-19`: `CANCELADA` | — | — | — |

#### Operación: `reprogramarCita(id, recurso, inicio, duracion)` (flujo 6.3)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Datos que cambian | `CEV-20`: solo la fecha y hora<br>`CEV-21`: solo el recurso<br>`CEV-22`: solo la duración<br>`CEV-23`: nuevo horario que se solapa con el suyo propio (RN-07) | — | `CEI-16`: recurso que no existe (`6`)<br>`CEI-17`: fecha pasada (FA-07)<br>`CEI-18`: sábado<br>`CEI-19`: se solapa con otra cita del recurso (FA-07) | `AVL-I12`: duración `0` |
| `id` | `CEV-24`: cita existente | — | `CEI-20`: no existe (`999`, CA-09) | — |
| Precondición: cita | `CEV-25`: `PROGRAMADA` y futura | — | `CEI-21`: `CANCELADA` (FA-08) | `AVL-I13`: su inicio es justo ahora (RN-08) |
| Precondición: paciente | `CEV-26`: sigue activo | — | `CEI-22`: dado de baja después de asignar la cita (RN-07) | — |

#### Operación: `cancelarCita(id, motivo)` (flujo 6.4)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `motivo` | `CEV-27`: texto (`Paciente indispuesto`)<br>`CEV-28`: con espacios en los extremos, se guarda recortado | `AVL-V13`: 1 carácter<br>`AVL-V14`: 255 caracteres | `CEI-23`: `null` → obligatorio (FA-09)<br>`CEI-24`: en blanco → obligatorio | `AVL-I14`: 256 caracteres |
| `id` | `CEV-29`: cita existente | — | `CEI-25`: no existe (CA-09) | — |
| Precondición: cita | `CEV-30`: `PROGRAMADA` y futura | — | `CEI-26`: ya cancelada (FA-08) | `AVL-I15`: su inicio es justo ahora (RN-08) |

#### Operación: `listarTiposPrueba()` / `listarRecursos()` (catálogo, `DEC-047`)

| Variable / Precondición | Clases válidas (`CEV`) | Clases inválidas (`CEI`) |
| :--- | :--- | :--- |
| Catálogo de ejemplo cargado | `CEV-31`: 5 tipos ordenados por nombre, con su duración<br>`CEV-32`: 5 recursos ordenados por nombre | — |

#### Cliente: `GestorCitasCliente` (con un servicio falso)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| DNI del formulario | `CEV-33`: en minúsculas y con espacios, se envía normalizado<br>`CEV-34`: NIE | — | `CEI-27`: vacío<br>`CEI-28`: letra incorrecta | — |
| Tipo de prueba / recurso | `CEV-35`: seleccionados | — | `CEI-29`: sin tipo<br>`CEI-30`: sin recurso | — |
| Fecha (`dd/mm/aaaa`) | `CEV-36`: fecha válida | — | `CEI-31`: vacía<br>`CEI-32`: fecha inexistente (`31/02/2026`) | — |
| Hora (`hh:mm`) | `CEV-37`: hora válida | `AVL-V15`: `08:00` | `CEI-33`: vacía<br>`CEI-34`: `25:00` | — |
| Duración | `CEV-38`: vacía → se envía `null` | `AVL-V16`: `"1"` | `CEI-35`: no numérica (`abc`) | `AVL-I16`: `"0"` |
| Varios campos erróneos | — | — | `CEI-36`: sin DNI ni hora (acumulación) | — |
| Respuesta del servidor | `CEV-39`: correcta | — | `CEI-37`: `SOLAPE_RECURSO` (FA-04)<br>`CEI-38`: `PACIENTE_DE_BAJA` (FA-02)<br>`CEI-39`: `FECHA_PASADA` (FA-03)<br>`CEI-40`: `SIN_CONEXION` (FA-11)<br>`CEI-41`: `CAMPO_NO_VALIDO` (inicio) al reprogramar | — |
| Cita seleccionada (reprogramar / cancelar) | `CEV-40`: `PROGRAMADA` y futura | — | `CEI-42`: `CANCELADA` (FA-08)<br>`CEI-43`: reprogramar sin hora | `AVL-I17`: empieza justo ahora (RN-08) |
| Motivo de cancelación | `CEV-41`: con espacios en los extremos, se envía recortado | `AVL-V17`: 255 caracteres | `CEI-44`: vacío (FA-09) | `AVL-I18`: 256 caracteres |
| Filtros de búsqueda | `CEV-42`: sin filtros y sin resultados (FA-06)<br>`CEV-43`: DNI, un solo día y estado, 1 resultado<br>`CEV-44`: 2 resultados | — | `CEI-45`: DNI no válido<br>`CEI-46`: «Desde» en formato ISO (`2026-12-09`)<br>`CEI-47`: «Hasta» anterior a «Desde» | — |
| Catálogo | `CEV-45`: se carga (tipos y recursos) | — | — | — |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01:** solo se cita a pacientes registrados y activos (también al reprogramar, por si se dio de baja después).
- **RN-02:** no se asigna ni reprograma una cita que empieza antes del momento actual; «justo ahora» ya se rechaza.
- **RN-03 / DEC-044:** horario provisional de lunes a viernes de 08:00 a 20:00; la cita debe empezar y terminar dentro.
- **RN-04 / RN-05:** no hay dos citas `PROGRAMADA` solapadas en el mismo recurso ni para el mismo paciente; el error indica con qué cita choca.
- **RN-06 / DEC-043:** dos citas consecutivas (una acaba cuando empieza la otra) no se solapan.
- **RN-07 / DEC-045:** reprogramar modifica la misma cita (conserva el id) y no la compara consigo misma.
- **RN-08:** solo se reprograma o cancela una cita `PROGRAMADA` que todavía no ha empezado.
- **RN-09 / DEC-046:** cancelar exige motivo (1 a 255 caracteres) y es lógico: la cita queda `CANCELADA` y se sigue encontrando.
- **FA-01 a FA-04:** dato obligatorio que falta, paciente no válido, fecha pasada o fuera de horario y solape de recurso; **FA-05:** solape del paciente.
- **FA-06:** búsqueda sin resultados.
- **FA-07 / FA-08:** reprogramación con datos no válidos o de una cita cancelada o ya empezada: la cita no cambia.
- **FA-09:** cancelación sin motivo.
- **FA-10:** desistir en el diálogo de cancelación es de la capa JavaFX (excluida, `DEC-060`): se verifica a mano, no con JUnit.
- **FA-11:** sin conexión con el servidor (cliente).
- **CA-01 a CA-12:** cubiertos (ver la columna «Clases / Límites cubiertos»).
- **CA-13** (persistencia en MySQL) y **CA-14** (todo por sockets) quedan fuera de estas pruebas cruzadas: no dependen de `CitaService` ni de `GestorCitasCliente`. `CitaDAO`, `OperacionesCitas` y `ServicioCitasSocket` los prueban los tests del autor.

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio combinándolos con valores válidos nominales en el resto de parámetros.

**Cita nominal (A)**, usada en los casos inválidos con un solo dato cambiado: paciente `12345678Z` (activo), tipo `2` (Ecografía abdominal, 30 min), recurso `2` (Ecógrafo 1), inicio miércoles `09/12/2026 10:00`, duración vacía (→ termina a las 10:30).

**Pacientes simulados de CU12:** `12345678Z` y `X1234567L` activos, `87654321X` de baja y `11111111H` no registrado.

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU13-01` | `CitaService.asignarCita` | Sin citas | A (`12345678Z`, tipo 2, recurso 2, `09/12 10:00`, duración vacía) | `CEV-1`, `CEV-4`, `CEV-5`, `CEV-6`, `CEV-9`, `CEV-11`, `CEV-12` | Cita `PROGRAMADA` de 30 min (fin 10:30); se encuentra por DNI (CA-01) |
| `CP-CU13-02` | `CitaService.asignarCita` | Sin citas | `X1234567L`, tipo 1, recurso 1, lunes `07/12 08:00`, duración `1` | `CEV-2`, `AVL-V1`, `AVL-V3`, `CEV-7`, `AVL-V5`, `AVL-V8` | `PROGRAMADA`, duración 1 |
| `CP-CU13-03` | `CitaService.asignarCita` | Sin citas | `" 12345678z "`, tipo 5, recurso 5, viernes `11/12 19:15`, duración vacía | `CEV-3`, `AVL-V2`, `AVL-V4`, `CEV-8`, `AVL-V6` | Guardada con DNI `12345678Z`, 45 min, fin `20:00` |
| `CP-CU13-04` | `CitaService.asignarCita` | Sin citas | `12345678Z`, tipo 1, recurso 3, hoy `02/12 10:01`, duración `15` | `AVL-V7`, `CEV-10` | `PROGRAMADA`, inicio 10:01, 15 min |
| `CP-CU13-29` | `CitaService.asignarCita` | A asignada | `X1234567L`, recurso 2, `09/12 10:30` | `AVL-V9` (RN-06, CA-07) | Se acepta; hay 2 citas |
| `CP-CU13-30` | `CitaService.asignarCita` | A asignada | `X1234567L`, recurso 2, `09/12 09:30`, 30 min | `AVL-V10` (RN-06, CA-07) | Se acepta; fin `10:00` |
| `CP-CU13-31` | `CitaService.asignarCita` | A asignada y cancelada | `X1234567L`, recurso 2, `09/12 10:00` | `CEV-13` (CA-11) | Se acepta con otro id |
| `CP-CU13-33` | `CitaService.buscarCitas` | A, B (`X1234567L`, `07/12 09:00`) y C (`12345678Z`, `11/12 12:00`, cancelada) | sin filtros | `CEV-14`, `CEV-17`, `CEV-18` | `[B, A, C]` (ordenadas por fecha y hora) |
| `CP-CU13-34` | `CitaService.buscarCitas` | A, B y C | `dni=" 12345678z "` | `CEV-15` | `[A, C]` |
| `CP-CU13-35` | `CitaService.buscarCitas` | A, B y C | `desde = hasta = 09/12` | `AVL-V11` | `[A]` |
| `CP-CU13-36` | `CitaService.buscarCitas` | A, B y C | `desde=07/12`, `hasta=11/12` | `AVL-V12` | `[B, A, C]` |
| `CP-CU13-37` | `CitaService.buscarCitas` | A, B y C | `estado=CANCELADA` | `CEV-19` | `[C]` |
| `CP-CU13-38` | `CitaService.buscarCitas` | A, B y C | `dni=87654321X` | `CEV-16` (FA-06) | Lista vacía |
| `CP-CU13-40` | `CitaService.reprogramarCita` | A asignada | inicio `10/12 11:00` | `CEV-20`, `CEV-24`, `CEV-25`, `CEV-26` (CA-08) | Mismo id, recurso 2 y 30 min; sigue habiendo 1 cita |
| `CP-CU13-41` | `CitaService.reprogramarCita` | A asignada | recurso `4` | `CEV-21` | Mismo id e inicio, recurso 4 |
| `CP-CU13-42` | `CitaService.reprogramarCita` | A asignada | duración `45` | `CEV-22` | 45 min, mismo inicio y recurso |
| `CP-CU13-43` | `CitaService.reprogramarCita` | A asignada | inicio `09/12 10:15` | `CEV-23` (RN-07) | Se acepta (no choca consigo misma) |
| `CP-CU13-53` | `CitaService.cancelarCita` | A asignada | `Paciente indispuesto` | `CEV-27`, `CEV-29`, `CEV-30` (CA-10) | `CANCELADA` con su motivo; se sigue encontrando |
| `CP-CU13-54` | `CitaService.cancelarCita` | A asignada | `x` | `AVL-V13` | `CANCELADA` |
| `CP-CU13-55` | `CitaService.cancelarCita` | A asignada | 255 caracteres | `AVL-V14` | `CANCELADA` con el motivo completo |
| `CP-CU13-56` | `CitaService.cancelarCita` | A asignada | `"  Viaje  "` | `CEV-28` | Motivo guardado `Viaje` |
| `CP-CU13-63` | `CitaService.listarTiposPrueba` | Catálogo de ejemplo | — | `CEV-31` | 5 tipos; el primero «Ecografía abdominal», el último «TAC craneal»; el tipo 1 dura 15 min |
| `CP-CU13-64` | `CitaService.listarRecursos` | Catálogo de ejemplo | — | `CEV-32` | 5 recursos; el primero «Ecógrafo 1», el último «TAC 1» |
| `CP-CU13-65` | `GestorCitasCliente.asignar` | Servicio falso; catálogo cargado | `" 12345678z "`, T2, R2, `09/12/2026`, `10:00`, duración vacía | `CEV-33`, `CEV-35`, `CEV-36`, `CEV-37`, `CEV-38`, `CEV-39` | Envía `12345678Z`, `2026-12-09T10:00`, duración `null`; «Cita nº 1 asignada a 12345678Z el 09/12/2026 a las 10:00 (Ecografía abdominal, Ecógrafo 1).» |
| `CP-CU13-66` | `GestorCitasCliente.asignar` | Servicio falso | `X1234567L`, T1, R4, `07/12/2026`, `08:00`, `"1"` | `CEV-34`, `AVL-V15`, `AVL-V16` | Envía duración 1 |
| `CP-CU13-82` | `GestorCitasCliente.reprogramar` | Servicio falso; cita nº 5 `PROGRAMADA` y futura | R4, `10/12/2026`, `11:00` | `CEV-40` (CA-08) | Envía `5\|4\|2026-12-10T11:00\|null`; «Cita nº 5 reprogramada al 10/12/2026 a las 11:00 (TAC 1).» |
| `CP-CU13-87` | `GestorCitasCliente.cancelar` | Servicio falso; cita nº 5 | `"  Viaje  "` | `CEV-41` (CA-10) | Envía `Viaje`; «Cita nº 5 cancelada.» |
| `CP-CU13-88` | `GestorCitasCliente.cancelar` | Servicio falso; cita nº 5 | 255 caracteres | `AVL-V17` | Éxito |
| `CP-CU13-92` | `GestorCitasCliente.buscar` | Servicio falso sin resultados | filtros vacíos | `CEV-42` (FA-06) | Envía todo `null`; «No hay ninguna cita con esos filtros.» |
| `CP-CU13-93` | `GestorCitasCliente.buscar` | Servicio falso con 1 cita | `" 12345678z "`, `09/12/2026`, `09/12/2026`, `PROGRAMADA` | `CEV-43` | Envía `12345678Z\|2026-12-09\|2026-12-09\|PROGRAMADA`; «Se ha encontrado 1 cita.» |
| `CP-CU13-94` | `GestorCitasCliente.buscar` | Servicio falso con 2 citas | filtros vacíos | `CEV-44` | «Se han encontrado 2 citas.» |
| `CP-CU13-98` | `GestorCitasCliente.cargarCatalogo` | Servicio falso; catálogo vacío | — | `CEV-45` | Pide tipos y recursos; `nombreRecurso(4)` = «TAC 1» |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

En todos los inválidos de `asignarCita` (`CP-CU13-05` a `CP-CU13-28` y `CP-CU13-32`) se comprueba además que **no se guarda nada** (o que solo sigue estando la cita A). En los de `reprogramarCita` y `cancelarCita` se comprueba que **la cita no cambia**. En los del cliente marcados con «no llama al servidor» se comprueba que el servicio falso no ha recibido ninguna llamada.

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU13-05` | `CitaService.asignarCita` | Sin citas | A con `dni=null` | `CEI-1` (FA-01, CA-02) | `CAMPO_OBLIGATORIO` (dni) |
| `CP-CU13-06` | `CitaService.asignarCita` | Sin citas | A con `dni="   "` | `CEI-2` | `CAMPO_OBLIGATORIO` (dni) |
| `CP-CU13-07` | `CitaService.asignarCita` | Sin citas | A con `dni=12345678A` | `CEI-3` | `CAMPO_NO_VALIDO` (dni) |
| `CP-CU13-08` | `CitaService.asignarCita` | Sin citas | A con `dni=11111111H` | `CEI-11` (FA-02, CA-03) | `PACIENTE_NO_ENCONTRADO` |
| `CP-CU13-09` | `CitaService.asignarCita` | Sin citas | A con `dni=87654321X` | `CEI-12` (RN-01, CA-03) | `PACIENTE_DE_BAJA` (dni) |
| `CP-CU13-10` | `CitaService.asignarCita` | Sin citas | A con `tipo=null` | `CEI-4` | `CAMPO_OBLIGATORIO` (idTipoPrueba) |
| `CP-CU13-11` | `CitaService.asignarCita` | Sin citas | A con `tipo=0` | `AVL-I1` | `CAMPO_NO_VALIDO` (idTipoPrueba) |
| `CP-CU13-12` | `CitaService.asignarCita` | Sin citas | A con `tipo=6` | `AVL-I2` | `CAMPO_NO_VALIDO` (idTipoPrueba) |
| `CP-CU13-13` | `CitaService.asignarCita` | Sin citas | A con `recurso=null` | `CEI-5` | `CAMPO_OBLIGATORIO` (idRecurso) |
| `CP-CU13-14` | `CitaService.asignarCita` | Sin citas | A con `recurso=0` | `AVL-I3` | `CAMPO_NO_VALIDO` (idRecurso) |
| `CP-CU13-15` | `CitaService.asignarCita` | Sin citas | A con `recurso=6` | `AVL-I4` | `CAMPO_NO_VALIDO` (idRecurso) |
| `CP-CU13-16` | `CitaService.asignarCita` | Sin citas | A con `inicio=null` | `CEI-6` (FA-01) | `CAMPO_OBLIGATORIO` (inicio) |
| `CP-CU13-17` | `CitaService.asignarCita` | Sin citas | A con `inicio=02/12 10:00` (ahora) | `AVL-I5` (RN-02) | `FECHA_PASADA` (inicio) |
| `CP-CU13-18` | `CitaService.asignarCita` | Sin citas | A con `inicio=01/12 10:00` | `CEI-7` (FA-03, CA-04) | `FECHA_PASADA` (inicio) |
| `CP-CU13-19` | `CitaService.asignarCita` | Sin citas | A con `inicio=07/12 07:59` | `AVL-I6` (RN-03) | `FUERA_DE_HORARIO` (inicio) |
| `CP-CU13-20` | `CitaService.asignarCita` | Sin citas | tipo 1, recurso 1, `11/12 19:46`, 15 min (fin `20:01`) | `AVL-I7` (RN-03, CA-04) | `FUERA_DE_HORARIO` (inicio) |
| `CP-CU13-21` | `CitaService.asignarCita` | Sin citas | A con `inicio=12/12 10:00` (sábado) | `CEI-8` | `FUERA_DE_HORARIO` (inicio) |
| `CP-CU13-22` | `CitaService.asignarCita` | Sin citas | A con `inicio=13/12 10:00` (domingo) | `CEI-9` | `FUERA_DE_HORARIO` (inicio) |
| `CP-CU13-23` | `CitaService.asignarCita` | Sin citas | A con `duracion=0` | `AVL-I8` | `CAMPO_NO_VALIDO` (duracion) |
| `CP-CU13-24` | `CitaService.asignarCita` | Sin citas | A con `duracion=-1` | `CEI-10` | `CAMPO_NO_VALIDO` (duracion) |
| `CP-CU13-25` | `CitaService.asignarCita` | A asignada | `X1234567L`, recurso 2, `09/12 10:15` | `CEI-13` (RN-04, FA-04, CA-05) | `SOLAPE_RECURSO` con el id de A |
| `CP-CU13-26` | `CitaService.asignarCita` | A asignada | `12345678Z`, tipo 1, recurso 1, `09/12 10:15` | `CEI-14` (RN-05, FA-05, CA-06) | `SOLAPE_PACIENTE` con el id de A |
| `CP-CU13-27` | `CitaService.asignarCita` | A asignada | `X1234567L`, recurso 2, `09/12 10:29` | `AVL-I9` (RN-06) | `SOLAPE_RECURSO` con el id de A |
| `CP-CU13-28` | `CitaService.asignarCita` | A asignada | `X1234567L`, recurso 2, `09/12 09:31`, 30 min | `AVL-I10` (RN-06) | `SOLAPE_RECURSO` con el id de A |
| `CP-CU13-32` | `CitaService.asignarCita` | A asignada | `X1234567L`, recurso 2, `09/12 09:00`, 120 min | `CEI-15` (RN-04) | `SOLAPE_RECURSO` con el id de A |
| `CP-CU13-39` | `CitaService.buscarCitas` | Sin citas | `desde=10/12`, `hasta=09/12` | `AVL-I11` | `CAMPO_NO_VALIDO` (hasta) |
| `CP-CU13-44` | `CitaService.reprogramarCita` | Sin citas | `id=999` | `CEI-20` (CA-09) | `CITA_NO_ENCONTRADA` |
| `CP-CU13-45` | `CitaService.reprogramarCita` | A cancelada | inicio `10/12 11:00` | `CEI-21` (FA-08, CA-09) | `CITA_NO_MODIFICABLE`; A no cambia |
| `CP-CU13-46` | `CitaService.reprogramarCita` | A asignada; reloj en `09/12 10:00` (inicio de A) | inicio `10/12 11:00` | `AVL-I13` (RN-08, CA-09) | `CITA_NO_MODIFICABLE`; A no cambia |
| `CP-CU13-47` | `CitaService.reprogramarCita` | A asignada | recurso `6` | `CEI-16` (FA-07) | `CAMPO_NO_VALIDO` (idRecurso); A no cambia |
| `CP-CU13-48` | `CitaService.reprogramarCita` | A asignada | inicio `01/12 10:00` | `CEI-17` (FA-07, RN-02) | `FECHA_PASADA` (inicio); A no cambia |
| `CP-CU13-49` | `CitaService.reprogramarCita` | A asignada | inicio `12/12 10:00` (sábado) | `CEI-18` (RN-03) | `FUERA_DE_HORARIO` (inicio); A no cambia |
| `CP-CU13-50` | `CitaService.reprogramarCita` | A asignada | duración `0` | `AVL-I12` | `CAMPO_NO_VALIDO` (duracion); A no cambia |
| `CP-CU13-51` | `CitaService.reprogramarCita` | A y B (`X1234567L`, recurso 2, `10/12 11:00`) | inicio de A `10/12 11:15` | `CEI-19` (FA-07, RN-04) | `SOLAPE_RECURSO` con el id de B; A no cambia |
| `CP-CU13-52` | `CitaService.reprogramarCita` | A asignada; después `12345678Z` pasa a estar de baja | inicio `10/12 11:00` | `CEI-22` (RN-01, RN-07) | `PACIENTE_DE_BAJA` (dni); A no cambia |
| `CP-CU13-57` | `CitaService.cancelarCita` | A asignada | `motivo=null` | `CEI-23` (FA-09) | `CAMPO_OBLIGATORIO` (motivo); A sigue `PROGRAMADA` |
| `CP-CU13-58` | `CitaService.cancelarCita` | A asignada | `motivo="   "` | `CEI-24` (FA-09) | `CAMPO_OBLIGATORIO` (motivo); A no cambia |
| `CP-CU13-59` | `CitaService.cancelarCita` | A asignada | motivo de 256 caracteres | `AVL-I14` | `CAMPO_NO_VALIDO` (motivo); A no cambia |
| `CP-CU13-60` | `CitaService.cancelarCita` | Sin citas | `id=999` | `CEI-25` (CA-09) | `CITA_NO_ENCONTRADA` |
| `CP-CU13-61` | `CitaService.cancelarCita` | A cancelada con «Primer motivo» | `Otro motivo` | `CEI-26` (FA-08) | `CITA_NO_MODIFICABLE`; conserva «Primer motivo» |
| `CP-CU13-62` | `CitaService.cancelarCita` | A asignada; reloj en `09/12 10:00` | `Tarde` | `AVL-I15` (RN-08) | `CITA_NO_MODIFICABLE`; A sigue `PROGRAMADA` |
| `CP-CU13-67` | `GestorCitasCliente.asignar` | Servicio falso | DNI vacío | `CEI-27` (FA-01) | «Falta el campo obligatorio «DNI/NIE del paciente».», campo `dni`; no llama al servidor |
| `CP-CU13-68` | `GestorCitasCliente.asignar` | Servicio falso | `12345678A` | `CEI-28` | «El campo «DNI/NIE del paciente» no es válido…», campo `dni`; no llama al servidor |
| `CP-CU13-69` | `GestorCitasCliente.asignar` | Servicio falso | sin tipo | `CEI-29` | Falta «Tipo de prueba»; no llama al servidor |
| `CP-CU13-70` | `GestorCitasCliente.asignar` | Servicio falso | sin recurso | `CEI-30` | Falta «Recurso»; no llama al servidor |
| `CP-CU13-71` | `GestorCitasCliente.asignar` | Servicio falso | fecha vacía | `CEI-31` | Falta «Fecha»; no llama al servidor |
| `CP-CU13-72` | `GestorCitasCliente.asignar` | Servicio falso | `31/02/2026` | `CEI-32` | «El campo «Fecha» no es válido: debe ser una fecha dd/mm/aaaa.»; no llama al servidor |
| `CP-CU13-73` | `GestorCitasCliente.asignar` | Servicio falso | hora vacía | `CEI-33` | Falta «Hora»; no llama al servidor |
| `CP-CU13-74` | `GestorCitasCliente.asignar` | Servicio falso | `25:00` | `CEI-34` | «El campo «Hora» no es válido…»; no llama al servidor |
| `CP-CU13-75` | `GestorCitasCliente.asignar` | Servicio falso | duración `"0"` | `AVL-I16` | «El campo «Duración» no es válido…»; no llama al servidor |
| `CP-CU13-76` | `GestorCitasCliente.asignar` | Servicio falso | duración `"abc"` | `CEI-35` | «El campo «Duración» no es válido…»; no llama al servidor |
| `CP-CU13-77` | `GestorCitasCliente.asignar` | Servicio falso | DNI y hora vacíos | `CEI-36` (acumulación) | Campos `[dni, hora]` en ese orden y «Revisa también los demás campos marcados.»; no llama al servidor |
| `CP-CU13-78` | `GestorCitasCliente.asignar` | Servicio falso lanza `SOLAPE_RECURSO` («7») | A | `CEI-37` (FA-04) | «El recurso ya tiene otra cita a esa hora (choca con la cita nº 7).», campos `[recurso, fecha, hora]` |
| `CP-CU13-79` | `GestorCitasCliente.asignar` | Servicio falso lanza `PACIENTE_DE_BAJA` | A | `CEI-38` (FA-02) | «El paciente está dado de baja: no se le pueden asignar citas.», campo `dni` |
| `CP-CU13-80` | `GestorCitasCliente.asignar` | Servicio falso lanza `FECHA_PASADA` | A | `CEI-39` (FA-03) | Campos `[fecha, hora]`; `sinConexion = false` |
| `CP-CU13-81` | `GestorCitasCliente.asignar` | Servicio falso lanza `SIN_CONEXION` | A | `CEI-40` (FA-11) | `sinConexion = true` y mensaje «No hay conexión con el servidor…» |
| `CP-CU13-83` | `GestorCitasCliente.reprogramar` | Cita nº 5 `CANCELADA` | R4, `10/12/2026`, `11:00` | `CEI-42` (FA-08) | Mensaje de `CITA_NO_MODIFICABLE`; no llama al servidor |
| `CP-CU13-84` | `GestorCitasCliente.reprogramar` | Cita nº 5 que empieza justo ahora | R4, `10/12/2026`, `11:00` | `AVL-I17` (RN-08) | `puedeModificar = false` y mensaje de `CITA_NO_MODIFICABLE`; no llama al servidor |
| `CP-CU13-85` | `GestorCitasCliente.reprogramar` | Cita nº 5 futura | hora vacía | `CEI-43` | Falta «Hora»; no llama al servidor |
| `CP-CU13-86` | `GestorCitasCliente.reprogramar` | Servicio falso lanza `CAMPO_NO_VALIDO` (inicio) | R4, `10/12/2026`, `11:00` | `CEI-41` | «El campo «Fecha y hora» no es válido…», campos `[fecha, hora]` |
| `CP-CU13-89` | `GestorCitasCliente.cancelar` | Cita nº 5 futura | motivo vacío | `CEI-44` (FA-09) | Falta «Motivo de la cancelación»; no llama al servidor |
| `CP-CU13-90` | `GestorCitasCliente.cancelar` | Cita nº 5 futura | 256 caracteres | `AVL-I18` | «…debe ser un texto de hasta 255 caracteres.»; no llama al servidor |
| `CP-CU13-91` | `GestorCitasCliente.cancelar` | Cita nº 5 `CANCELADA` | `Otro motivo` | `CEI-42` (FA-08) | Mensaje de `CITA_NO_MODIFICABLE`; no llama al servidor |
| `CP-CU13-95` | `GestorCitasCliente.buscar` | Servicio falso | `dni=12345678A` | `CEI-45` | Campo `dni`; no llama al servidor |
| `CP-CU13-96` | `GestorCitasCliente.buscar` | Servicio falso | `desde=2026-12-09` | `CEI-46` | «El campo «Desde» no es válido: debe ser una fecha dd/mm/aaaa.»; no llama al servidor |
| `CP-CU13-97` | `GestorCitasCliente.buscar` | Servicio falso | `desde=10/12/2026`, `hasta=09/12/2026` | `CEI-47` | Campo `hasta`; no llama al servidor |

No hizo falta añadir casos de caja blanca: todas las clases del CU13 superan el 75 % de ramas solo con los casos de caja negra (ver 4.3).

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

Cada test lleva su ID en el `@DisplayName`, así que el ID sale también en el informe de Surefire.

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU13-01` | `servidor` | `CitaServicePruebasCU13Test` | `cp01AsignarNominal()` | [`CitaServicePruebasCU13Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/citas/CitaServicePruebasCU13Test.java) |
| `CP-CU13-02` | `servidor` | `CitaServicePruebasCU13Test` | `cp02AsignarLimitesInferiores()` | ídem |
| `CP-CU13-03` | `servidor` | `CitaServicePruebasCU13Test` | `cp03AsignarLimitesSuperiores()` | ídem |
| `CP-CU13-04` | `servidor` | `CitaServicePruebasCU13Test` | `cp04AsignarUnMinutoDespuesDeAhora()` | ídem |
| `CP-CU13-05` | `servidor` | `CitaServicePruebasCU13Test` | `cp05DniNulo()` | ídem |
| `CP-CU13-06` | `servidor` | `CitaServicePruebasCU13Test` | `cp06DniEnBlanco()` | ídem |
| `CP-CU13-07` | `servidor` | `CitaServicePruebasCU13Test` | `cp07DniLetraIncorrecta()` | ídem |
| `CP-CU13-08` | `servidor` | `CitaServicePruebasCU13Test` | `cp08PacienteNoExiste()` | ídem |
| `CP-CU13-09` | `servidor` | `CitaServicePruebasCU13Test` | `cp09PacienteDeBaja()` | ídem |
| `CP-CU13-10` | `servidor` | `CitaServicePruebasCU13Test` | `cp10TipoNulo()` | ídem |
| `CP-CU13-11` | `servidor` | `CitaServicePruebasCU13Test` | `cp11TipoCero()` | ídem |
| `CP-CU13-12` | `servidor` | `CitaServicePruebasCU13Test` | `cp12TipoSeis()` | ídem |
| `CP-CU13-13` | `servidor` | `CitaServicePruebasCU13Test` | `cp13RecursoNulo()` | ídem |
| `CP-CU13-14` | `servidor` | `CitaServicePruebasCU13Test` | `cp14RecursoCero()` | ídem |
| `CP-CU13-15` | `servidor` | `CitaServicePruebasCU13Test` | `cp15RecursoSeis()` | ídem |
| `CP-CU13-16` | `servidor` | `CitaServicePruebasCU13Test` | `cp16InicioNulo()` | ídem |
| `CP-CU13-17` | `servidor` | `CitaServicePruebasCU13Test` | `cp17InicioIgualAAhora()` | ídem |
| `CP-CU13-18` | `servidor` | `CitaServicePruebasCU13Test` | `cp18InicioAyer()` | ídem |
| `CP-CU13-19` | `servidor` | `CitaServicePruebasCU13Test` | `cp19AntesDeApertura()` | ídem |
| `CP-CU13-20` | `servidor` | `CitaServicePruebasCU13Test` | `cp20TerminaDespuesDelCierre()` | ídem |
| `CP-CU13-21` | `servidor` | `CitaServicePruebasCU13Test` | `cp21Sabado()` | ídem |
| `CP-CU13-22` | `servidor` | `CitaServicePruebasCU13Test` | `cp22Domingo()` | ídem |
| `CP-CU13-23` | `servidor` | `CitaServicePruebasCU13Test` | `cp23DuracionCero()` | ídem |
| `CP-CU13-24` | `servidor` | `CitaServicePruebasCU13Test` | `cp24DuracionNegativa()` | ídem |
| `CP-CU13-25` | `servidor` | `CitaServicePruebasCU13Test` | `cp25SolapeRecurso()` | ídem |
| `CP-CU13-26` | `servidor` | `CitaServicePruebasCU13Test` | `cp26SolapePaciente()` | ídem |
| `CP-CU13-27` | `servidor` | `CitaServicePruebasCU13Test` | `cp27SolapeUnMinutoAlFinal()` | ídem |
| `CP-CU13-28` | `servidor` | `CitaServicePruebasCU13Test` | `cp28SolapeUnMinutoAlPrincipio()` | ídem |
| `CP-CU13-29` | `servidor` | `CitaServicePruebasCU13Test` | `cp29ConsecutivaDespues()` | ídem |
| `CP-CU13-30` | `servidor` | `CitaServicePruebasCU13Test` | `cp30ConsecutivaAntes()` | ídem |
| `CP-CU13-31` | `servidor` | `CitaServicePruebasCU13Test` | `cp31HuecoLiberadoAlCancelar()` | ídem |
| `CP-CU13-32` | `servidor` | `CitaServicePruebasCU13Test` | `cp32SolapeQueContiene()` | ídem |
| `CP-CU13-33` | `servidor` | `CitaServicePruebasCU13Test` | `cp33BuscarSinFiltros()` | ídem |
| `CP-CU13-34` | `servidor` | `CitaServicePruebasCU13Test` | `cp34BuscarPorDniNormalizado()` | ídem |
| `CP-CU13-35` | `servidor` | `CitaServicePruebasCU13Test` | `cp35BuscarUnSoloDia()` | ídem |
| `CP-CU13-36` | `servidor` | `CitaServicePruebasCU13Test` | `cp36BuscarRangoInclusivo()` | ídem |
| `CP-CU13-37` | `servidor` | `CitaServicePruebasCU13Test` | `cp37BuscarPorEstado()` | ídem |
| `CP-CU13-38` | `servidor` | `CitaServicePruebasCU13Test` | `cp38BuscarSinResultados()` | ídem |
| `CP-CU13-39` | `servidor` | `CitaServicePruebasCU13Test` | `cp39BuscarRangoInvertido()` | ídem |
| `CP-CU13-40` | `servidor` | `CitaServicePruebasCU13Test` | `cp40ReprogramarInicio()` | ídem |
| `CP-CU13-41` | `servidor` | `CitaServicePruebasCU13Test` | `cp41ReprogramarRecurso()` | ídem |
| `CP-CU13-42` | `servidor` | `CitaServicePruebasCU13Test` | `cp42ReprogramarDuracion()` | ídem |
| `CP-CU13-43` | `servidor` | `CitaServicePruebasCU13Test` | `cp43ReprogramarSolapandoseConsigoMisma()` | ídem |
| `CP-CU13-44` | `servidor` | `CitaServicePruebasCU13Test` | `cp44ReprogramarInexistente()` | ídem |
| `CP-CU13-45` | `servidor` | `CitaServicePruebasCU13Test` | `cp45ReprogramarCancelada()` | ídem |
| `CP-CU13-46` | `servidor` | `CitaServicePruebasCU13Test` | `cp46ReprogramarYaEmpezada()` | ídem |
| `CP-CU13-47` | `servidor` | `CitaServicePruebasCU13Test` | `cp47ReprogramarRecursoNoValido()` | ídem |
| `CP-CU13-48` | `servidor` | `CitaServicePruebasCU13Test` | `cp48ReprogramarFechaPasada()` | ídem |
| `CP-CU13-49` | `servidor` | `CitaServicePruebasCU13Test` | `cp49ReprogramarSabado()` | ídem |
| `CP-CU13-50` | `servidor` | `CitaServicePruebasCU13Test` | `cp50ReprogramarDuracionCero()` | ídem |
| `CP-CU13-51` | `servidor` | `CitaServicePruebasCU13Test` | `cp51ReprogramarConSolape()` | ídem |
| `CP-CU13-52` | `servidor` | `CitaServicePruebasCU13Test` | `cp52ReprogramarPacienteDadoDeBaja()` | ídem |
| `CP-CU13-53` | `servidor` | `CitaServicePruebasCU13Test` | `cp53CancelarNominal()` | ídem |
| `CP-CU13-54` | `servidor` | `CitaServicePruebasCU13Test` | `cp54CancelarMotivoUnCaracter()` | ídem |
| `CP-CU13-55` | `servidor` | `CitaServicePruebasCU13Test` | `cp55CancelarMotivo255()` | ídem |
| `CP-CU13-56` | `servidor` | `CitaServicePruebasCU13Test` | `cp56CancelarMotivoConEspacios()` | ídem |
| `CP-CU13-57` | `servidor` | `CitaServicePruebasCU13Test` | `cp57CancelarMotivoNulo()` | ídem |
| `CP-CU13-58` | `servidor` | `CitaServicePruebasCU13Test` | `cp58CancelarMotivoEnBlanco()` | ídem |
| `CP-CU13-59` | `servidor` | `CitaServicePruebasCU13Test` | `cp59CancelarMotivo256()` | ídem |
| `CP-CU13-60` | `servidor` | `CitaServicePruebasCU13Test` | `cp60CancelarInexistente()` | ídem |
| `CP-CU13-61` | `servidor` | `CitaServicePruebasCU13Test` | `cp61CancelarYaCancelada()` | ídem |
| `CP-CU13-62` | `servidor` | `CitaServicePruebasCU13Test` | `cp62CancelarYaEmpezada()` | ídem |
| `CP-CU13-63` | `servidor` | `CitaServicePruebasCU13Test` | `cp63ListarTiposPrueba()` | ídem |
| `CP-CU13-64` | `servidor` | `CitaServicePruebasCU13Test` | `cp64ListarRecursos()` | ídem |
| `CP-CU13-65` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp65AsignarNominal()` | [`GestorCitasClientePruebasCU13Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorCitasClientePruebasCU13Test.java) |
| `CP-CU13-66` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp66AsignarLimites()` | ídem |
| `CP-CU13-67` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp67DniVacio()` | ídem |
| `CP-CU13-68` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp68DniNoValido()` | ídem |
| `CP-CU13-69` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp69TipoNulo()` | ídem |
| `CP-CU13-70` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp70RecursoNulo()` | ídem |
| `CP-CU13-71` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp71FechaVacia()` | ídem |
| `CP-CU13-72` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp72FechaInexistente()` | ídem |
| `CP-CU13-73` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp73HoraVacia()` | ídem |
| `CP-CU13-74` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp74HoraNoValida()` | ídem |
| `CP-CU13-75` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp75DuracionCero()` | ídem |
| `CP-CU13-76` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp76DuracionNoNumerica()` | ídem |
| `CP-CU13-77` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp77VariosErrores()` | ídem |
| `CP-CU13-78` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp78SolapeRecurso()` | ídem |
| `CP-CU13-79` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp79PacienteDeBaja()` | ídem |
| `CP-CU13-80` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp80FechaPasada()` | ídem |
| `CP-CU13-81` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp81SinConexion()` | ídem |
| `CP-CU13-82` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp82ReprogramarNominal()` | ídem |
| `CP-CU13-83` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp83ReprogramarCancelada()` | ídem |
| `CP-CU13-84` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp84ReprogramarYaEmpezada()` | ídem |
| `CP-CU13-85` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp85ReprogramarSinHora()` | ídem |
| `CP-CU13-86` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp86ReprogramarInicioNoValido()` | ídem |
| `CP-CU13-87` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp87CancelarNominal()` | ídem |
| `CP-CU13-88` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp88CancelarMotivo255()` | ídem |
| `CP-CU13-89` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp89CancelarSinMotivo()` | ídem |
| `CP-CU13-90` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp90CancelarMotivo256()` | ídem |
| `CP-CU13-91` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp91CancelarYaCancelada()` | ídem |
| `CP-CU13-92` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp92BuscarSinResultados()` | ídem |
| `CP-CU13-93` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp93BuscarUnResultado()` | ídem |
| `CP-CU13-94` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp94BuscarVariosResultados()` | ídem |
| `CP-CU13-95` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp95BuscarDniNoValido()` | ídem |
| `CP-CU13-96` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp96BuscarDesdeFormatoIncorrecto()` | ídem |
| `CP-CU13-97` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp97BuscarRangoInvertido()` | ídem |
| `CP-CU13-98` | `cliente` | `GestorCitasClientePruebasCU13Test` | `cp98CargarCatalogo()` | ídem |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** en el servidor, la comprobación de pacientes de CU12 (`ComprobacionPaciente`, interfaz funcional) se sustituye por los `PacientesSimulados` del autor envueltos en una lambda que permite dar de baja a un paciente a mitad de un test (`CP-CU13-52`). En el cliente, `ServicioFalso` (clase interna) implementa `ServicioCitas`, guarda lo que recibe en cada operación y lanza la `ExcepcionServicioCitas` que pida el caso. Sin Mockito ni dependencias nuevas.
- **Fixtures y determinismo:** BD H2 nueva en memoria por test (`BaseDatosCitas.nueva()`, modo MySQL) creada con `/sql/01_esquema.sql` y `/sql/02_datos.sql`, así que el catálogo es el mismo que en MySQL; `Clock.fixed` al miércoles 2026-12-02 a las 10:00 para los límites de «ahora» y del horario; un segundo `CitaService` sobre la misma BD con el reloj en el inicio de la cita (2026-12-09 10:00) para comprobar RN-08 (`CP-CU13-46` y `CP-CU13-62`); cita nominal A y helpers `datos(...)`, `dic(dia, hora, minuto)` y `assertAsignacionRechazada(...)` para aislar cada clase inválida.
- **Independencia:** no se modifica ningún test del autor ni código de producción; las clases de test son nuevas. Solo se reutilizan, sin cambiarlas, las clases de apoyo `BaseDatosCitas` y `PacientesSimulados` del autor.
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`). FA-10 (desistir de cancelar en el diálogo) se verifica a mano.

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn clean verify
mvn clean test jacoco:report -Dtest='*PruebasCU13Test' -Dsurefire.failIfNoSpecifiedTests=false
```

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `servidor` | `CitaServicePruebasCU13Test` | 64 | 64 | 0 | 0 | 0 | 0.662 |
| `cliente` | `GestorCitasClientePruebasCU13Test` | 34 | 34 | 0 | 0 | 0 | 0.056 |
| **Total pruebas cruzadas CU13** | — | **98** | **98** | **0** | **0** | **0** | **0.718** |

Build completo (`mvn clean verify`, todos los tests del proyecto): 808 tests (`comun` 144, `servidor` 350, `cliente` 314), 0 fallos y 0 errores.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`).

Resultado de `mvn clean verify` (todos los tests del módulo):

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `dominio.Cita` | `6 / 6` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `dominio.TipoPrueba` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `protocolo.ProtocoloCitas` | `32 / 32` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `dominio.DatosCita` / `EstadoCita` / `Recurso` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`347 / 361`** | **`96.1 %`** | **`98.6 %`** | **`98.0 %`** | ✅ |
| `servidor` | `citas.CitaService` | `58 / 58` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `citas.CitaDAO` | `29 / 30` | `96.7 %` | `89.1 %` | `91.3 %` | ✅ |
| `servidor` | `citas.CitaException` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `red.OperacionesCitas` | `6 / 6` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`404 / 428`** | **`94.4 %`** | **`95.1 %`** | **`96.2 %`** | ✅ |
| `cliente` | `logica.GestorCitasCliente` | `87 / 90` | `96.7 %` | `100.0 %` | `99.4 %` | ✅ |
| `cliente` | `logica.MensajesCitas` | `35 / 35` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.FormatosCitas` | `9 / 9` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.Catalogo` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ServicioCitasEnMemoria` | `92 / 92` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ServicioCitasSocket` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.FabricaServicioCitas` / `ExcepcionServicioCitas` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.EntradaCita` / `ResultadoCitas` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente` *(sin `presentacion`)*** | **`868 / 905`** | **`95.9 %`** | **`99.4 %`** | **`99.4 %`** | ✅ |

Ejecutando **solo** las pruebas cruzadas (`-Dtest='*PruebasCU13Test'`), las clases del CU13 quedan así: `CitaService` 54/58 ramas (93,1 %), `CitaDAO` 28/30 (93,3 %) y `GestorCitasCliente` 82/90 (91,1 %). Todas superan el 75 %, así que no se añadieron casos de caja blanca. Las ramas que solo cubren los tests del autor son:
- `CitaService`: buscar con «desde» pero sin «hasta», el error de la comprobación de pacientes con un campo asociado, una cita que terminaría al día siguiente y el cambio de estado que falla porque otro puesto acaba de modificar la cita (concurrencia).
- `CitaDAO`: la actualización que no modifica ninguna fila.
- `GestorCitasCliente`: cancelar con motivo `null`, `puedeModificar(null)`, un texto `null` en los campos y un error `CAMPO_OBLIGATORIO` / `CAMPO_NO_VALIDO` del servidor sin campo asociado.

Las 3 ramas de `GestorCitasCliente` que no cubre nadie son esa misma búsqueda solo con «desde» (`GestorCitasCliente.java:135`) y dos ramas de `esObligatorioVacio` (líneas 289-290) que solo se darían si el tipo de prueba o el recurso tuvieran un valor y aun así se marcaran como erróneos; la validación del cliente solo los marca cuando faltan, así que no se pueden alcanzar sin cambiar el código. La rama sin cubrir de `CitaDAO` es guardar una cita con motivo de cancelación no vacío por la vía de inserción (`CitaDAO.java:259`), que el servicio nunca usa: las citas nuevas siempre se insertan sin motivo.

### 4.4 Defectos / No conformidades detectadas
- Ninguno: los 98 casos aprobados pasaron en verde a la primera, sin tocar código de producción.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `servidor/target/surefire-reports/` y `cliente/target/surefire-reports/` (`TEST-*PruebasCU13Test.xml`)
- **JaCoCo:** `servidor/target/site/jacoco/index.html` y `cliente/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU09: Gestionar informes</strong></summary>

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
| `CP-CU09-01..06` | `comun` | `ValidadorInformeTest` | `cpCu0901TextosNominalesValidos()` .. `cpCu0906ImagenJpgLimitesSuperiores()` | [`ValidadorInformeTest.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorInformeTest.java) |
| `CP-CU09-21..31` | `comun` | `ValidadorInformeTest` | `cpCu0921A24TextosInvalidos(...)`, `cpCu0925A31ImagenInvalida(...)`, `cpCu0928ExtensionesNoPermitidas()` | [`ValidadorInformeTest.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorInformeTest.java) |
| `CP-CU09-16`, `18`, `19`, `58`, `59` | `comun` | `ProtocoloInformesTest` | `cpCu0919ProtocoloIdaYVueltaConEscapeYBase64()`, `cpCu0916Y18ListasVacias()`, `cpCu0958ContenidoBase64Corrupto()`, `cpCu0959ContadorNegativoEnLista()` | [`ProtocoloInformesTest.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloInformesTest.java) |
| `CP-CU09-07..18` | `servidor` | `InformeServiceTest` | `cpCu0907CrearInformeNominal()` .. `cpCu0918AdjuntarLimitesTamanoYListarVacia()` | [`InformeServiceTest.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/informes/InformeServiceTest.java) |
| `CP-CU09-21..46`, `49`, `51..56` | `servidor` | `InformeServiceTest` | `cpCu0921A24*`, `cpCu0925A31*`, `cpCu0932A34*`, `cpCu0936A39*`, `cpCu0940A45*`, `cpCu0946BuscarConDniInvalido()`, `cpCu0949BuscarConRangoInvertido()`, `cpCu0951A56ErroresImagenes()` | [`InformeServiceTest.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/informes/InformeServiceTest.java) |
| `CP-CU09-15`, `39` | `servidor` | `InformeDAOTest` | `cpCu0915BusquedaDiaCompletoInclusivo()`, `cpCu0939UnicidadEnBaseDeDatos()` | [`InformeDAOTest.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/informes/InformeDAOTest.java) |
| `CP-CU09-17`, `56` | `servidor` | `AlmacenImagenesTest` | `cpCu0917AlmacenEnDiscoGuardaYLee()`, `cpCu0956AlmacenEnDiscoFicheroAusente()` | [`AlmacenImagenesTest.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/informes/AlmacenImagenesTest.java) |
| `CP-CU09-19`, `47`, `48`, `50`, `57`, `58` | `servidor` | `OperacionesInformesTest` | `cpCu0919ProtocoloCompletoConEscape()`, `cpCu0947*`, `cpCu0948*`, `cpCu0950*`, `cpCu0957NumeroCamposIncorrecto(...)`, `cpCu0958SubirImagenBase64Corrupto()` | [`OperacionesInformesTest.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesInformesTest.java) |
| `CP-CU09-19`, `56` | `servidor` | `ServidorInformesTest` | `crearFinalizarYSubirUnaImagenPorSocket()` | [`ServidorInformesTest.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorInformesTest.java) |
| `CP-CU09-07`, `10`, `11`, `13`, `16`, `28`, `29`, `34`, `35`, `40`, `43`, `46`, `47`, `49`, `60` | `cliente` | `GestorInformesClienteTest` | `cpCu0907Y10Y11CicloCompletoCliente()`, `cpCu0913Y16*`, `cpCu0928Y29*`, `cpCu0934Y35*`, `cpCu0940Y43*`, `cpCu0946Y47Y49*`, `cpCu0960SinConexion()` | [`GestorInformesClienteTest.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorInformesClienteTest.java) |
| `CP-CU09-07`, `14`, `36..39`, `44..46`, `51`, `54`, `55` | `cliente` | `ServicioInformesEnMemoriaTest` | `cpCu0907Y14*`, `cpCu0936A39*`, `cpCu0944A46*`, `cpCu0951SubirImagenPruebaNoRealizada()`, `cpCu0954Y55*` | [`ServicioInformesEnMemoriaTest.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioInformesEnMemoriaTest.java) |
| `CP-CU09-19`, `58`, `60` | `cliente` | `ServicioInformesSocketTest` | `cpCu0919ComunicacionPorSocket()`, `cpCu0958RespuestaMalFormada()`, `cpCu0960ServidorCierraSinResponder()` | [`ServicioInformesSocketTest.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioInformesSocketTest.java) |
| `CP-CU09-19`, `20`, `61`, `62` | `cliente` | `FabricaServicioInformesTest` | `cpCu0919ModoSocketPuertoMinimo()`, `cpCu0920ModoMemoriaYPuertoMaximo()`, `cpCu0961ModoOPuertoNoNumerico()`, `cpCu0962PuertosLimiteInvalidos()` | [`FabricaServicioInformesTest.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioInformesTest.java) |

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

</details>

<details>
<summary><strong>Informe de pruebas — CU06: Solicitar prueba diagnóstica</strong></summary>

- **Caso de uso:** CU06 — Solicitar prueba diagnóstica (implementación de Pablo Pardo Sánchez; pruebas de Alberto Calvo De Mora Riballo, DEC-096)
- **Módulos probados:** `comun`, `servidor`, `cliente` (sin la capa `presentacion`)
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-06
- **Rama / PR:** `feature/pruebas-CU06` · PR #94 · issue #91

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU06/CU06_Solicitar_prueba_diagnostica.docx`
- Decisiones aplicables: `DEC-047`, `DEC-081` a `DEC-087`, `DEC-033`, `DEC-052`, `DEC-060`
- Clases bajo prueba: `ValidadorSolicitud`, `SolicitudService`, `CatalogoPruebas`, `OperacionesSolicitudes`, `GestorSolicitudesCliente`

### 1.2 Variables, clases de equivalencia y valores límite

#### Operación: `crearSolicitud(idMedico, datos)`

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` | `CEV-1`: DNI/NIE con formato y letra correctos de paciente activo | — | `CEI-1`: vacío o solo espacios; `CEI-2`: formato o letra incorrectos; `CEI-3`: paciente no registrado; `CEI-4`: paciente de baja | — |
| `idTipoPrueba` | `CEV-2`: tipo existente y activo | — | `CEI-5`: 0 (no informado); `CEI-6`: negativo; `CEI-7`: inexistente; `CEI-8`: inactivo | `AVL-I1`: 0 y −1 |
| `indicacionClinica` | `CEV-3`: texto de 1 a 500 caracteres | `AVL-V1`: 1 y 500 caracteres | `CEI-9`: vacío; `CEI-10`: solo espacios; `CEI-11`: más de 500 | `AVL-I2`: 501 caracteres |
| `justificacion` | `CEV-4`: texto de 1 a 500 caracteres | `AVL-V2`: 1 y 500 caracteres | `CEI-12`: vacío o solo espacios; `CEI-13`: más de 500 | `AVL-I3`: 501 caracteres |
| `prioridad` | `CEV-5`: URGENTE; `CEV-6`: PREFERENTE; `CEV-7`: ORDINARIO | — | `CEI-14`: nula (sin valor por defecto); fuera de lista (por sockets) | — |
| `idMedico` | `CEV-8`: de 1 a 20 caracteres | `AVL-V3`: 20 caracteres | `CEI-15`: vacío | `AVL-I4`: 21 caracteres |

### 1.3 Reglas de negocio y flujos cubiertos
- **RN-01 a RN-06:** validación, paciente activo, tipo activo, textos, prioridad, valores asignados por el sistema.
- **RN-07:** la solicitud no crea ninguna cita.
- **FA-01 a FA-05, FA-07:** campo obligatorio, paciente, tipo, prioridad, longitud y sin conexión.
- **CA-07:** requisitos del tipo (preparación, contraste, consentimiento) disponibles al elegirlo.
- **CA-10:** persistencia tras recrear el servicio sobre la misma base de datos.
- **Sin cubrir en automático:** CA-09 (rol Médico; no existe sesión hasta CU23) y FA-06 (desistir; es solo interfaz).

---

## 2. Combinarlos

### 2.1 Casos válidos (Each Use)

| ID | Operación / Clase | Valores de entrada | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU06-01` | `crearSolicitud` | DNI 12345678Z, tipo 1, textos válidos, ORDINARIO | `CEV-1..4`, `CEV-7`, `CEV-8` | `PENDIENTE_DE_CITAR`, con id, fecha y médico |
| `CP-CU06-02` | `crearSolicitud` | Prioridad URGENTE | `CEV-5` | Se acepta y se guarda |
| `CP-CU06-03` | `crearSolicitud` | Prioridad PREFERENTE | `CEV-6` | Se acepta y se guarda |
| `CP-CU06-15` | `crearSolicitud` | Indicación de 500 caracteres | `AVL-V1` | Se guarda completa |
| `CP-CU06-18` | `crearSolicitud` | Justificación de 500 caracteres | `AVL-V2` | Se guarda completa |
| `CP-CU06-20` | `crearSolicitud` | Textos y DNI con espacios o minúsculas | normalización | Se guardan recortados y el DNI en mayúsculas |
| `CP-CU06-21` | `crearSolicitud` | Solicitud válida | RN-07 | No se crea ninguna cita |
| `CP-CU06-23` | `CREAR_SOLICITUD` (sockets) | NIE X1234567L, tipo 4, ORDINARIO | DEC-084 | `OK;…;PENDIENTE_DE_CITAR;` |
| `CP-CU06-26` | `obtenerSolicitud` | Nuevo servicio sobre la misma BD | CA-10 | La solicitud sigue disponible |
| `CP-CU06-28` | `LISTAR_TIPOS_PRUEBA_ACTIVOS` y gestor | Catálogo de ejemplo | CA-07 | Preparación, contraste y consentimiento visibles |

### 2.2 Casos inválidos y de excepción (aislados)

| ID | Operación / Clase | Valores de entrada | Clase / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU06-04` | `crearSolicitud` | Prioridad nula | `CEI-14`, RN-05 | `CAMPO_OBLIGATORIO` en `prioridad`; nada guardado |
| `CP-CU06-05` | `crearSolicitud` | DNI vacío | `CEI-1` | `CAMPO_OBLIGATORIO` en `dni` |
| `CP-CU06-06` | `crearSolicitud` | DNI `1234`, `12345678A` | `CEI-2` | `CAMPO_NO_VALIDO` en `dni` |
| `CP-CU06-07` | `crearSolicitud` | DNI 11111111H no registrado | `CEI-3`, RN-02 | `PACIENTE_NO_ENCONTRADO` |
| `CP-CU06-08` | `crearSolicitud` | Paciente de baja | `CEI-4`, RN-02 | `PACIENTE_DE_BAJA` en `dni` |
| `CP-CU06-09` | `crearSolicitud` | Tipo 0 | `CEI-5` | `CAMPO_OBLIGATORIO` en `idTipoPrueba` |
| `CP-CU06-10` | `crearSolicitud` | Tipo −1 | `CEI-6`, `AVL-I1` | `CAMPO_NO_VALIDO` en `idTipoPrueba` |
| `CP-CU06-11` | `crearSolicitud` | Tipo 999 | `CEI-7`, RN-03 | `TIPO_PRUEBA_NO_ENCONTRADO` |
| `CP-CU06-12` | `crearSolicitud` | Tipo 4 desactivado | `CEI-8`, RN-03 | `TIPO_PRUEBA_INACTIVO` |
| `CP-CU06-13` | `crearSolicitud` | Indicación vacía | `CEI-9`, RN-04 | `CAMPO_OBLIGATORIO` en `indicacion` |
| `CP-CU06-14` | `crearSolicitud` | Indicación solo espacios | `CEI-10`, RN-04 | `CAMPO_OBLIGATORIO` en `indicacion` |
| `CP-CU06-16` | `crearSolicitud` | Indicación de 501 caracteres | `CEI-11`, `AVL-I2` | `CAMPO_NO_VALIDO` en `indicacion` |
| `CP-CU06-17` | `crearSolicitud` | Justificación vacía o solo espacios | `CEI-12`, RN-04 | `CAMPO_OBLIGATORIO` en `justificacion` |
| `CP-CU06-18b` | `crearSolicitud` | Justificación de 501 caracteres | `CEI-13`, `AVL-I3` | `CAMPO_NO_VALIDO` en `justificacion` |
| `CP-CU06-19` | `crearSolicitud` | Médico vacío; médico de 21 caracteres | `CEI-15`, `AVL-I4`, RN-01 | `CAMPO_OBLIGATORIO` / `CAMPO_NO_VALIDO` en `idMedico` |
| `CP-CU06-22` | `crearSolicitud` | Varios campos inválidos a la vez | DEC-081 | Se informa del primero según el orden |
| `CP-CU06-24` | `CREAR_SOLICITUD` (sockets) | Campos de menos o de más; operación desconocida | DEC-084 | `ERROR;PETICION_NO_VALIDA` |
| `CP-CU06-25` | `GestorSolicitudesCliente` | Servicio que lanza `SIN_CONEXION` | FA-07 | Resultado `sinConexion`, sin excepción |
| `CP-CU06-27` | `buscarSolicitudes` | Otro médico | RN-01 | No devuelve las solicitudes ajenas |
| `CP-CU06-29` | `GestorSolicitudesCliente` | Catálogo con un tipo inactivo | RN-03 | Solo se ofrecen tipos activos |
| `CP-CU06-30` | `GestorSolicitudesCliente.buscar` | Tras crear una solicitud | CA-11 | Devuelve la solicitud del médico |

*(Las variantes `b` y `c` de un identificador comprueban el mismo caso por otra capa o con otro dato.)*

---

## 3. Escribir el test

### 3.1 Trazabilidad

| Módulo | Clase de test | Casos |
| :--- | :--- | :--- |
| `comun` | `ValidadorSolicitudPruebasCU06Test` | 01–06, 09, 10, 13–20, 22 |
| `servidor` | `SolicitudServicePruebasCU06Test` | 01–22, 26, 27 |
| `servidor` | `OperacionesSolicitudesPruebasCU06Test` | 04, 07–12, 16, 18, 19, 21, 23, 24, 28 |
| `cliente` | `GestorSolicitudesClientePruebasCU06Test` | 01–09, 12–18, 20, 22, 25, 28–30 |

Cada método JUnit se llama como su caso (por ejemplo `cp12TipoInactivoSeRechaza`).

### 3.2 Dobles, fixtures y notas
- **Dobles propios (Java puro):** `PacientesSolicitudes` (paciente simulado de Pablo, reutilizado sin modificar) y subclases anónimas de `ServicioSolicitudesEnMemoria` que lanzan el error pedido.
- **Fixtures y determinismo:** H2 en memoria con los scripts de MySQL (`BaseDatosSolicitudes`) y `Clock.fixed` el 7/12/2026 a las 09:30.
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` fuera de la cobertura (`DEC-060`).
- **No se tocan** los tests ni el código de Pablo (`DEC-052`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn clean verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire)

Clases de test nuevas de CU06:

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `ValidadorSolicitudPruebasCU06Test` | 19 | 19 | 0 | 0 | 0 | 0.043 |
| `servidor` | `SolicitudServicePruebasCU06Test` | 27 | 27 | 0 | 0 | 0 | 0.754 |
| `servidor` | `OperacionesSolicitudesPruebasCU06Test` | 13 | 13 | 0 | 0 | 0 | 0.498 |
| `cliente` | `GestorSolicitudesClientePruebasCU06Test` | 19 | 19 | 0 | 0 | 0 | 0.095 |
| **Total CU06 (pruebas cruzadas)** | — | **78** | **78** | **0** | **0** | **0** | **1.390** |

Totales de cada módulo (incluyen los tests ya existentes):

| Módulo | Ejecutados | Fallidos | Errores | Omitidos |
| :--- | ---: | ---: | ---: | ---: |
| `comun` | 163 | 0 | 0 | 0 |
| `servidor` | 391 | 0 | 0 | 0 |
| `cliente` | 327 | 0 | 0 | 0 |

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas** por módulo (`DEC-033`, `DEC-060`). La cobertura es la de todo el módulo con todos sus tests; `cliente` excluye `es.uclm.esi.iso2.cliente.presentacion`.

| Módulo | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `347 / 361` | 96.1 % | 98.6 % | 98.0 % | ✅ |
| `servidor` | `404 / 428` | 94.4 % | 95.1 % | 96.2 % | ✅ |
| `cliente` | `860 / 897` | 95.9 % | 99.4 % | 99.4 % | ✅ |

Todos los módulos superan el umbral, por lo que no se añadieron casos de caja blanca (apartado 2.3).

### 4.4 Defectos / No conformidades detectadas

**Código:** no se ha detectado ningún defecto en la implementación de CU06; los 78 casos pasan.

**Documentación (especificación `CU06_Solicitar_prueba_diagnostica`)**, para que los corrija su autor:
- El apartado 8 se titula «Datos de la cita» y debería ser «Datos de la solicitud».
- La tabla del flujo 6.1 usa la columna «Personal Administrativo»; el actor es el Médico.
- El flujo alternativo FA-06 remite al «paso 5 del flujo 6.2», que no existe.
- La sección 10 dice «Implicación en CU13» en vez de CU06.

**No verificable automáticamente:**
- **CA-09** (solo el rol Médico crea solicitudes): no hay sesión hasta CU23; hoy el médico llega como parámetro.
- **FA-06** (el médico desiste): es comportamiento de la pantalla JavaFX, excluida de la cobertura.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `<modulo>/target/reports/surefire.html`
- **JaCoCo:** `<modulo>/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU10: Registrar realización de prueba</strong></summary>

- **Caso de uso:** CU10 — Registrar realización de prueba (RF10)
- **Responsable de las pruebas:** Pablo Pardo Sánchez (pruebas cruzadas, DEC-052). **Implementación:** Alberto Calvo De Mora Riballo.
- **Módulos probados:** comun, servidor y cliente (sin la capa `presentacion`)
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite + Combinación Each Use (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, DEC-033 / DEC-060)
- **Fecha:** 2026-12-07
- **Rama / PR:** `feature/pruebas-CU10` · PR #97 · issue #45

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- **Especificación:** `docs/casos-de-uso/CU10/CU10_Registro_Pruebas.pdf`
- **Decisiones aplicables:** DEC-074, DEC-075, DEC-076, DEC-077, DEC-078, DEC-079, DEC-080, DEC-082, DEC-090, DEC-033, DEC-052, DEC-060.
- **Clases bajo prueba:** `ValidadorPrueba`, `ProtocoloPruebas`, `PruebaService`, `OperacionesPruebas`, `GestorPruebasCliente`, `ServicioPruebasEnMemoria`.
- **Pruebas ya existentes del autor** (`PruebaServiceTest`, `ValidadorPruebaTest`, `ProtocoloPruebasTest`, `GestorPruebasClienteTest`, `ServicioPruebasEnMemoriaTest`, `OperacionesPruebasTest`): no se modifican. Estas pruebas cruzadas van en clases nuevas para que el diseño sea independiente del del autor.

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación: `registrarRealizacion(idMedico, idSolicitud, fechaHora, observaciones, incidencias)` (flujo 6.2)

| Variable / Precondición | Clases válidas (CEV) | Valores límite válidos (AVL-V) | Clases inválidas (CEI) | Valores límite inválidos (AVL-I) |
|---|---|---|---|---|
| `idMedico` | CEV-1: `"medico1"` (de 1 a 20 caracteres) | AVL-V1: `"A"` (longitud 1)<br>AVL-V2: 20 caracteres | CEI-1: vacío o solo espacios → `CAMPO_OBLIGATORIO` | CEI-2: 21 caracteres → `CAMPO_NO_VALIDO` |
| `idSolicitud` | CEV-2: solicitud existente, CITADA, cita PROGRAMADA, sin prueba previa | AVL-V3: 1 (identificador mínimo) | CEI-3: inexistente → `SOLICITUD_NO_ENCONTRADA`<br>CEI-4: paciente no del médico → `SOLICITUD_NO_PERMITIDA`<br>CEI-5: ya tiene prueba → `PRUEBA_YA_EXISTE`<br>CEI-6: sin cita o cita no PROGRAMADA → `SOLICITUD_SIN_CITA` | — |
| `fechaHora` | CEV-3: fecha/hora no posterior al momento actual | AVL-V4: momento actual | CEI-7: fecha futura → `FECHA_FUTURA`<br>CEI-8: `null` → `CAMPO_OBLIGATORIO` | — |
| `observaciones` | CEV-4: texto de hasta 1000 caracteres | AVL-V5: 1 carácter<br>AVL-V6: 1000 caracteres | CEI-9: más de 1000 caracteres → `CAMPO_NO_VALIDO` | — |
| `incidencias` | CEV-5: lista vacía `[]` | AVL-V7: 1 incidencia válida | CEI-10: tipo `null` → `CAMPO_OBLIGATORIO`<br>CEI-11: descripción vacía → `CAMPO_OBLIGATORIO`<br>CEI-12: descripción de más de 500 caracteres → `CAMPO_NO_VALIDO` | — |
| Precondición: solicitud y cita | CEV-26: solicitud existe, pertenece al médico y tiene cita PROGRAMADA (RN-01, RN-02, CA-03) | — | CEI-13: solicitud no existe (RN-01, CA-03)<br>CEI-14: no es del médico (RN-02, CA-04)<br>CEI-15: cita ya finalizada o cancelada (CA-03) | — |
| Precondición: única prueba por solicitud | CEV-27: solicitud sin prueba previa (RN-05, CA-05) | — | CEI-16: ya tiene prueba registrada (RN-05, CA-05) | — |

#### Operación: `registrarCancelacion(idMedico, idSolicitud, motivo)` (flujo 6.3)

| Variable / Precondición | Clases válidas (CEV) | Valores límite válidos (AVL-V) | Clases inválidas (CEI) | Valores límite inválidos (AVL-I) |
|---|---|---|---|---|
| `idMedico` | CEV-1: `"medico1"` (de 1 a 20 caracteres) | AVL-V1: `"A"` (longitud 1)<br>AVL-V2: 20 caracteres | CEI-1: vacío o solo espacios → `CAMPO_OBLIGATORIO` | CEI-2: 21 caracteres → `CAMPO_NO_VALIDO` |
| `idSolicitud` | CEV-2: solicitud existente, CITADA, del médico | AVL-V3: 1 | CEI-3: inexistente → `SOLICITUD_NO_ENCONTRADA`<br>CEI-4: paciente no del médico → `SOLICITUD_NO_PERMITIDA`<br>CEI-5: sin cita PROGRAMADA → `SOLICITUD_SIN_CITA` | — |
| `motivo` | CEV-3: texto de 1 a 255 caracteres | AVL-V4: 1 carácter<br>AVL-V5: 255 caracteres | CEI-6: vacío o solo espacios → `CAMPO_OBLIGATORIO` | CEI-7: más de 255 caracteres → `CAMPO_NO_VALIDO` |

#### Operación: `anadirIncidencia(idMedico, idPrueba, tipo, descripcion)` (flujo 6.5)

| Variable / Precondición | Clases válidas (CEV) | Valores límite válidos (AVL-V) | Clases inválidas (CEI) | Valores límite inválidos (AVL-I) |
|---|---|---|---|---|
| `idMedico` | CEV-1: `"medico1"` (de 1 a 20 caracteres) | AVL-V1: `"A"` (longitud 1)<br>AVL-V2: 20 caracteres | CEI-1: vacío o solo espacios → `CAMPO_OBLIGATORIO` | CEI-2: 21 caracteres → `CAMPO_NO_VALIDO` |
| `idPrueba` | CEV-2: prueba existente, del médico | AVL-V3: 1 | CEI-3: inexistente → `PRUEBA_NO_ENCONTRADA`<br>CEI-4: no del médico → `PRUEBA_NO_PERMITIDA` | — |
| `tipo` | CEV-4: TECNICA, PACIENTE, MATERIAL u OTRA | — | CEI-5: `null` → `CAMPO_OBLIGATORIO` | — |
| `descripcion` | CEV-5: texto de 1 a 500 caracteres | AVL-V4: 1 carácter<br>AVL-V5: 500 caracteres | CEI-6: vacío o solo espacios → `CAMPO_OBLIGATORIO` | CEI-7: más de 500 caracteres → `CAMPO_NO_VALIDO` |

#### Operación: `buscarSolicitudesPendientes(idMedico, dni)` y `buscarPruebas(idMedico, filtro)` (flujos 6.1 y 6.4)

| Variable / Precondición | Clases válidas (CEV) | Valores límite válidos (AVL-V) | Clases inválidas (CEI) | Valores límite inválidos (AVL-I) |
|---|---|---|---|---|
| `idMedico` | CEV-1: `"medico1"` (de 1 a 20 caracteres) | AVL-V1: `"A"` (longitud 1)<br>AVL-V2: 20 caracteres | CEI-1: vacío o solo espacios → `CAMPO_OBLIGATORIO` | CEI-2: 21 caracteres → `CAMPO_NO_VALIDO` |
| `dni` / filtros | CEV-3: vacío (sin filtro, todos los pacientes) | CEV-4: `"12345678Z"` (filtro por paciente válido) | CEI-3: formato DNI inválido → `CAMPO_NO_VALIDO` (DEC-055) | — |
| `filtro.desde` / `filtro.hasta` | CEV-5: desde ≤ hasta | CEV-6: desde == hasta (un solo día) | CEI-4: hasta anterior a desde → `CAMPO_NO_VALIDO` | — |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01:** la solicitud existe y pertenece al médico (paciente del médico).
- **RN-02:** el paciente de la solicitud o de la prueba es del médico.
- **RN-05:** solo una prueba por solicitud.
- **RN-07:** el registro de la prueba cambia tres cosas (prueba, cita y solicitud) de forma atómica; si falla el paso 3 o 4, se borra la prueba (DEC-076).
- **CA-03:** la cita debe estar PROGRAMADA (`SOLICITUD_SIN_CITA`).
- **CA-05:** la restricción UNIQUE de `id_solicitud` impide duplicados aunque lleguen dos peticiones a la vez.
- **CA-09:** la fecha de realización no puede ser posterior al momento actual (`FECHA_FUTURA`).

---

## 2. Combinarlos
Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio, combinándolos con valores válidos nominales en el resto de parámetros.

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
|---|---|---|---|---|---|
| CP-CU10-01 | `PruebaService.registrarRealizacion` | Solicitud CITADA, cita PROGRAMADA, paciente del médico, sin prueba previa | `idMedico="medico1"`, `idSolicitud=101`, `fechaHora=2026-11-26T09:30`, `observaciones="Sin novedad"`, `incidencias=[]` | CEV-1, CEV-2, CEV-3, CEV-4, CEV-5 | OK, prueba REALIZADA, cita REALIZADA, solicitud REALIZADA |
| CP-CU10-02 | `PruebaService.registrarRealizacion` | Solicitud CITADA, cita PROGRAMADA | `idMedico="A"`, `idSolicitud=1`, `fechaHora=ahora`, `observaciones="a"`, `incidencias=[una válida]` | AVL-V1, AVL-V3, AVL-V4, AVL-V5, AVL-V7 | OK, prueba creada con incidencia |
| CP-CU10-03 | `PruebaService.registrarRealizacion` | Solicitud CITADA, cita PROGRAMADA | `idMedico="abcdefghijklmnopqrst"`, `idSolicitud=101`, `fechaHora=2026-11-26T09:30`, `observaciones=1000 caracteres`, `incidencias=[]` | AVL-V2, CEV-2, CEV-3, AVL-V6, CEV-5 | OK, prueba creada con observaciones al límite |
| CP-CU10-04 | `PruebaService.registrarCancelacion` | Solicitud CITADA, cita PROGRAMADA, paciente del médico | `idMedico="medico1"`, `idSolicitud=101`, `motivo="Paciente ausente"` | CEV-1, CEV-2, CEV-3 | OK, prueba CANCELADA, cita CANCELADA, solicitud CANCELADA |
| CP-CU10-05 | `PruebaService.registrarCancelacion` | Solicitud CITADA, cita PROGRAMADA | `idMedico="A"`, `idSolicitud=1`, `motivo="x"` | AVL-V1, AVL-V3, AVL-V4 | OK, prueba cancelada |
| CP-CU10-06 | `PruebaService.anadirIncidencia` | Prueba REALIZADA existente, del médico | `idMedico="medico1"`, `idPrueba=50`, `tipo=TECNICA`, `descripcion="Fallo de conexión"` | CEV-1, CEV-2, CEV-4, CEV-5 | OK, incidencia guardada |
| CP-CU10-07 | `PruebaService.anadirIncidencia` | Prueba REALIZADA existente | `idMedico="A"`, `idPrueba=1`, `tipo=MATERIAL`, `descripcion="x"` | AVL-V1, AVL-V3, CEV-4, AVL-V4 | OK, incidencia guardada |
| CP-CU10-08 | `PruebaService.buscarSolicitudesPendientes` | Médico con citas programadas sin prueba | `idMedico="medico1"`, `dni=""` | CEV-1, CEV-3 | Lista de pendientes (posiblemente vacía) |
| CP-CU10-09 | `PruebaService.buscarPruebas` | Médico con pruebas registradas | `idMedico="medico1"`, `filtro=sin filtros` | CEV-1, CEV-5 | Lista de resúmenes de pruebas |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
|---|---|---|---|---|---|
| CP-CU10-10 | `PruebaService.registrarRealizacion` | — | `idMedico=""` | CEI-1 | `CAMPO_OBLIGATORIO` (`CAMPO_MEDICO`) |
| CP-CU10-11 | `PruebaService.registrarRealizacion` | — | `idMedico="abcdefghijklmnopqrstu"` (21 chars) | CEI-2 | `CAMPO_NO_VALIDO` (`CAMPO_MEDICO`) |
| CP-CU10-12 | `PruebaService.registrarRealizacion` | — | `idSolicitud=999` | CEI-3 | `SOLICITUD_NO_ENCONTRADA` |
| CP-CU10-13 | `PruebaService.registrarRealizacion` | — | `idSolicitud=202` (paciente no del médico) | CEI-4 | `SOLICITUD_NO_PERMITIDA` |
| CP-CU10-14 | `PruebaService.registrarRealizacion` | — | `idSolicitud=303` (ya tiene prueba) | CEI-5 | `PRUEBA_YA_EXISTE` |
| CP-CU10-15 | `PruebaService.registrarRealizacion` | — | `idSolicitud=404` (cita no PROGRAMADA / sin cita) | CEI-6 | `SOLICITUD_SIN_CITA` |
| CP-CU10-16 | `PruebaService.registrarRealizacion` | — | `fechaHora=2026-12-03T10:00:00` (futuro) | CEI-7 | `FECHA_FUTURA` |
| CP-CU10-17 | `PruebaService.registrarRealizacion` | — | `fechaHora=null` | CEI-8 | `CAMPO_OBLIGATORIO` (`CAMPO_FECHA_HORA`) |
| CP-CU10-18 | `PruebaService.registrarRealizacion` | — | `observaciones` de 1001 caracteres | CEI-9 | `CAMPO_NO_VALIDO` (`CAMPO_OBSERVACIONES`) |
| CP-CU10-19 | `PruebaService.registrarRealizacion` | — | incidencia con `tipo=null` | CEI-10 | `CAMPO_OBLIGATORIO` (`CAMPO_TIPO`) |
| CP-CU10-20 | `PruebaService.registrarRealizacion` | — | incidencia con descripción vacía | CEI-11 | `CAMPO_OBLIGATORIO` (`CAMPO_DESCRIPCION`) |
| CP-CU10-21 | `PruebaService.registrarRealizacion` | — | incidencia con descripción de 501 caracteres | CEI-12 | `CAMPO_NO_VALIDO` (`CAMPO_DESCRIPCION`) |
| CP-CU10-22 | `PruebaService.registrarCancelacion` | — | `idMedico=""` | CEI-1 | `CAMPO_OBLIGATORIO` (`CAMPO_MEDICO`) |
| CP-CU10-23 | `PruebaService.registrarCancelacion` | — | `idSolicitud=999` | CEI-3 | `SOLICITUD_NO_ENCONTRADA` |
| CP-CU10-24 | `PruebaService.registrarCancelacion` | — | `motivo=""` | CEI-6 | `CAMPO_OBLIGATORIO` (`CAMPO_MOTIVO`) |
| CP-CU10-25 | `PruebaService.registrarCancelacion` | — | `motivo` de 256 caracteres | CEI-7 | `CAMPO_NO_VALIDO` (`CAMPO_MOTIVO`) |
| CP-CU10-26 | `PruebaService.anadirIncidencia` | — | `idMedico=""` | CEI-1 | `CAMPO_OBLIGATORIO` (`CAMPO_MEDICO`) |
| CP-CU10-27 | `PruebaService.anadirIncidencia` | — | `idPrueba=999` | CEI-3 | `PRUEBA_NO_ENCONTRADA` |
| CP-CU10-28 | `PruebaService.anadirIncidencia` | — | `tipo=null` | CEI-5 | `CAMPO_OBLIGATORIO` (`CAMPO_TIPO`) |
| CP-CU10-29 | `PruebaService.anadirIncidencia` | — | `descripcion=""` | CEI-6 | `CAMPO_OBLIGATORIO` (`CAMPO_DESCRIPCION`) |
| CP-CU10-30 | `PruebaService.anadirIncidencia` | — | `descripcion` de 501 caracteres | CEI-7 | `CAMPO_NO_VALIDO` (`CAMPO_DESCRIPCION`) |
| CP-CU10-31 | `PruebaService.buscarSolicitudesPendientes` | — | `idMedico=""` | CEI-1 | `CAMPO_OBLIGATORIO` (`CAMPO_MEDICO`) |
| CP-CU10-32 | `PruebaService.buscarPruebas` | — | `idMedico=""` | CEI-1 | `CAMPO_OBLIGATORIO` (`CAMPO_MEDICO`) |
| CP-CU10-33 | `PruebaService.buscarPruebas` | — | `filtro.hasta` antes que `filtro.desde` | CEI-4 | `CAMPO_NO_VALIDO` (`CAMPO_HASTA`) |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

Cada test se asocia al caso de la sección 2 que implementa. Los marcados como **Compl.** son pruebas complementarias de capa (protocolo, sockets, cliente, consulta, rollback) que no forman parte de CP-CU10-01 a 33 pero refuerzan la cobertura.

**Clases de test**

| Módulo | Clase | Archivo |
|---|---|---|
| comun | `ValidadorPruebaPruebasCU10Test` | `comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorPruebaPruebasCU10Test.java` |
| comun | `ProtocoloPruebasPruebasCU10Test` | `comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloPruebasPruebasCU10Test.java` |
| servidor | `PruebaServicePruebasCU10Test` | `servidor/src/test/java/es/uclm/esi/iso2/servidor/pruebas/PruebaServicePruebasCU10Test.java` |
| servidor | `OperacionesPruebasPruebasCU10Test` | `servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesPruebasPruebasCU10Test.java` |
| cliente | `GestorPruebasClientePruebasCU10Test` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorPruebasClientePruebasCU10Test.java` |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioPruebasEnMemoriaPruebasCU10Test.java` |

**Casos y métodos**

| Módulo | Clase de test | Método JUnit 6 | Caso |
|---|---|---|---|
| comun | `ValidadorPruebaPruebasCU10Test` | `medicoValido()` | CP-CU10-02, 03 |
| comun | `ValidadorPruebaPruebasCU10Test` | `medicoObligatorio()` | CP-CU10-10 |
| comun | `ValidadorPruebaPruebasCU10Test` | `medicoDemasiadoLargo()` | CP-CU10-11 |
| comun | `ValidadorPruebaPruebasCU10Test` | `realizacionValida()` | CP-CU10-01 |
| comun | `ValidadorPruebaPruebasCU10Test` | `fechaFutura()` | CP-CU10-16 |
| comun | `ValidadorPruebaPruebasCU10Test` | `fechaNula()` | CP-CU10-17 |
| comun | `ValidadorPruebaPruebasCU10Test` | `observacionesDemasiadoLargas()` | CP-CU10-18 |
| comun | `ValidadorPruebaPruebasCU10Test` | `incidenciaTipoNulo()` | CP-CU10-19 |
| comun | `ValidadorPruebaPruebasCU10Test` | `incidenciaDescripcionVacia()` | CP-CU10-20 |
| comun | `ValidadorPruebaPruebasCU10Test` | `incidenciaDescripcionDemasiadoLarga()` | CP-CU10-21 |
| comun | `ValidadorPruebaPruebasCU10Test` | `motivoValido()` | CP-CU10-05 |
| comun | `ValidadorPruebaPruebasCU10Test` | `motivoObligatorio()` | CP-CU10-24 |
| comun | `ValidadorPruebaPruebasCU10Test` | `motivoDemasiadoLargo()` | CP-CU10-25 |
| comun | `ValidadorPruebaPruebasCU10Test` | `incidenciaTipoNuloDirecto()` | CP-CU10-28 |
| comun | `ValidadorPruebaPruebasCU10Test` | `incidenciaDescripcionVaciaDirecta()` | CP-CU10-29 |
| comun | `ValidadorPruebaPruebasCU10Test` | `incidenciaDescripcionDemasiadoLargaDirecta()` | CP-CU10-30 |
| comun | `ValidadorPruebaPruebasCU10Test` | `filtroHastaAntesQueDesde()` | CP-CU10-33 |
| comun | `ValidadorPruebaPruebasCU10Test` | `filtroSinFiltros()` | CP-CU10-09 |
| comun | `ProtocoloPruebasPruebasCU10Test` | `pruebaRealizadaVaYVuelve()` | CP-CU10-01 |
| comun | `ProtocoloPruebasPruebasCU10Test` | `pruebaCanceladaVaYVuelve()` | CP-CU10-04 |
| comun | `ProtocoloPruebasPruebasCU10Test` | `pruebaNoValida()` | Compl. |
| comun | `ProtocoloPruebasPruebasCU10Test` | `incidenciaVaYVuelve()` | CP-CU10-06 |
| comun | `ProtocoloPruebasPruebasCU10Test` | `listaDePendientes()` | CP-CU10-08 |
| comun | `ProtocoloPruebasPruebasCU10Test` | `listaDeResumenes()` | CP-CU10-09 |
| comun | `ProtocoloPruebasPruebasCU10Test` | `peticiones()` | Compl. |
| servidor | `PruebaServicePruebasCU10Test` | `registrarRealizacionGuardaPruebaYCambiaEstados()` | CP-CU10-01 |
| servidor | `PruebaServicePruebasCU10Test` | `realizarRechazaMedicoVacio()` | CP-CU10-10 |
| servidor | `PruebaServicePruebasCU10Test` | `realizarRechazaMedicoDemasiadoLargo()` | CP-CU10-11 |
| servidor | `PruebaServicePruebasCU10Test` | `realizarRechazaFechaFutura()` | CP-CU10-16 |
| servidor | `PruebaServicePruebasCU10Test` | `realizarRechazaFechaNula()` | CP-CU10-17 |
| servidor | `PruebaServicePruebasCU10Test` | `realizarRechazaObservacionesDemasiadoLargas()` | CP-CU10-18 |
| servidor | `PruebaServicePruebasCU10Test` | `realizarRechazaSolicitudInexistente()` | CP-CU10-12 |
| servidor | `PruebaServicePruebasCU10Test` | `realizarRechazaPacienteNoDelMedico()` | CP-CU10-13 |
| servidor | `PruebaServicePruebasCU10Test` | `realizarRechazaSolicitudConPruebaPrevia()` | CP-CU10-14 |
| servidor | `PruebaServicePruebasCU10Test` | `realizarRechazaSinCitaProgramada()` | CP-CU10-15 |
| servidor | `PruebaServicePruebasCU10Test` | `registrarCancelacionCancelaEstados()` | CP-CU10-04 |
| servidor | `PruebaServicePruebasCU10Test` | `cancelarRechazaMedicoVacio()` | CP-CU10-22 |
| servidor | `PruebaServicePruebasCU10Test` | `cancelarRechazaSolicitudInexistente()` | CP-CU10-23 |
| servidor | `PruebaServicePruebasCU10Test` | `cancelarRechazaMotivoVacio()` | CP-CU10-24 |
| servidor | `PruebaServicePruebasCU10Test` | `cancelarRechazaMotivoDemasiadoLargo()` | CP-CU10-25 |
| servidor | `PruebaServicePruebasCU10Test` | `siFallaSolicitudSeBorraPrueba()` | Compl. (RN-07, DEC-076) |
| servidor | `PruebaServicePruebasCU10Test` | `anadirIncidenciaAPruebaDelMedico()` | CP-CU10-06 |
| servidor | `PruebaServicePruebasCU10Test` | `incidenciaRechazaMedicoVacio()` | CP-CU10-26 |
| servidor | `PruebaServicePruebasCU10Test` | `incidenciaRechazaPruebaNoEncontrada()` | CP-CU10-27 |
| servidor | `PruebaServicePruebasCU10Test` | `incidenciaRechazaTipoNulo()` | CP-CU10-28 |
| servidor | `PruebaServicePruebasCU10Test` | `pendientesDelMedicoOrdenadasPorCita()` | CP-CU10-08 |
| servidor | `PruebaServicePruebasCU10Test` | `pendientesExigeMedico()` | CP-CU10-31 |
| servidor | `PruebaServicePruebasCU10Test` | `buscarPruebasConFiltros()` | CP-CU10-09 |
| servidor | `PruebaServicePruebasCU10Test` | `buscarPruebasConFiltroNoValido()` | CP-CU10-33 |
| servidor | `PruebaServicePruebasCU10Test` | `consultarPruebaNoEncontrada()` | Compl. |
| servidor | `PruebaServicePruebasCU10Test` | `consultarPruebaNoPermitida()` | Compl. |
| servidor | `PruebaServicePruebasCU10Test` | `consultarPruebaMedicoVacio()` | Compl. |
| servidor | `OperacionesPruebasPruebasCU10Test` | `listarPendientes()` | CP-CU10-08 |
| servidor | `OperacionesPruebasPruebasCU10Test` | `registrarPruebaConIncidencias()` | CP-CU10-01 |
| servidor | `OperacionesPruebasPruebasCU10Test` | `registrarPruebaSinIncidenciasNiObservaciones()` | CP-CU10-01 |
| servidor | `OperacionesPruebasPruebasCU10Test` | `registrarPruebaConPeticionesMalFormadas()` | Compl. (protocolo) |
| servidor | `OperacionesPruebasPruebasCU10Test` | `cancelarPrueba()` | CP-CU10-04 |
| servidor | `OperacionesPruebasPruebasCU10Test` | `anadirIncidencia()` | CP-CU10-06 |
| servidor | `OperacionesPruebasPruebasCU10Test` | `buscarPruebas()` | CP-CU10-09 |
| servidor | `OperacionesPruebasPruebasCU10Test` | `obtenerPrueba()` | Compl. |
| servidor | `OperacionesPruebasPruebasCU10Test` | `erroresDelServicioSeConviertenEnRespuestas()` | Compl. |
| cliente | `GestorPruebasClientePruebasCU10Test` | `listarPendientes()` | CP-CU10-08 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `listarPendientesSinConexion()` | Compl. (sin conexión) |
| cliente | `GestorPruebasClientePruebasCU10Test` | `registrarRealizacionCorrecta()` | CP-CU10-01 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `registrarRealizacionFechaVacia()` | CP-CU10-17 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `registrarRealizacionFechaNula()` | CP-CU10-17 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `registrarRealizacionFechaFutura()` | CP-CU10-16 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `registrarRealizacionObservacionesDemasiadoLargas()` | CP-CU10-18 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `registrarRealizacionIncidenciaDescripcionVacia()` | CP-CU10-20 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `erroresDelServicioSolicitudNoEncontrada()` | CP-CU10-12 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `errorPruebaYaExisteIncluyeNumero()` | CP-CU10-14 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `registrarCancelacionCorrecta()` | CP-CU10-04 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `cancelarMotivoVacio()` | CP-CU10-24 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `cancelarMotivoDemasiadoLargo()` | CP-CU10-25 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `anadirIncidenciaCorrecta()` | CP-CU10-06 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `incidenciaTipoNulo()` | CP-CU10-28 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `incidenciaDescripcionVacia()` | CP-CU10-29 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `incidenciaPruebaNoEncontrada()` | CP-CU10-27 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `buscarPruebas()` | CP-CU10-09 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `buscarFiltroHastaAntesQueDesde()` | CP-CU10-33 |
| cliente | `GestorPruebasClientePruebasCU10Test` | `buscarDniInvalido()` | Compl. (DNI no válido, CEI-3) |
| cliente | `GestorPruebasClientePruebasCU10Test` | `obtenerPrueba()` | Compl. |
| cliente | `GestorPruebasClientePruebasCU10Test` | `obtenerPruebaNoEncontrada()` | Compl. |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `pendientesOrdenadosYFiltradosPorDni()` | CP-CU10-08 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `registrarRealizacionQuitaSolicitudDePendientes()` | CP-CU10-01 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `registrarRealizacionFechaFutura()` | CP-CU10-16 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `registrarRealizacionFechaNula()` | CP-CU10-17 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `registrarRealizacionSolicitudNoEncontrada()` | CP-CU10-12 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `registrarRealizacionSolicitudNoPermitida()` | CP-CU10-13 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `unaSolicitudSoloTieneUnaPrueba()` | CP-CU10-14 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `registrarCancelacionCancelaPrueba()` | CP-CU10-04 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `anadirIncidencia()` | CP-CU10-06 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | `buscarYObtener()` | CP-CU10-09 |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios (Java puro, sin Mockito ni dependencias externas):** en el cliente, `ServicioFalso` (clase interna) implementa `ServicioPruebas`, guarda lo que recibe y lanza la `ExcepcionServicioPruebas` que pide cada caso. En el servidor, las pruebas usan `EntornoPruebas` con H2 en memoria, CU13 real y versiones simuladas de CU06 y CU12 (`SolicitudesSimuladas` y `PacientesSimulados`) inyectadas en el constructor de `PruebaService`.
- **Fixtures y determinismo:** `Clock.fixed` para fechas/horas (miércoles 2026-11-26 a las 10:00). No se depende de red ni del orden de ejecución.
- **Independencia:** no se modifica ningún test del autor ni código de producción; las clases de test son nuevas.
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (DEC-060).

---

## 4. Informes

### 4.1 Comandos ejecutados
```
mvn clean verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
|---|---|---:|---:|---:|---:|---:|---:|
| comun | `ValidadorPruebaPruebasCU10Test` | 18 | 18 | 0 | 0 | 0 | 0.015 |
| comun | `ProtocoloPruebasPruebasCU10Test` | 7 | 7 | 0 | 0 | 0 | 0.016 |
| servidor | `PruebaServicePruebasCU10Test` | 27 | 27 | 0 | 0 | 0 | 0.231 |
| servidor | `OperacionesPruebasPruebasCU10Test` | 9 | 9 | 0 | 0 | 0 | 0.028 |
| cliente | `GestorPruebasClientePruebasCU10Test` | 22 | 22 | 0 | 0 | 0 | 0.042 |
| cliente | `ServicioPruebasEnMemoriaPruebasCU10Test` | 10 | 10 | 0 | 0 | 0 | 0.009 |
| **Total pruebas cruzadas CU10** | — | **93** | **93** | **0** | **0** | **0** | **0.341** |
| **Build completo** (`mvn clean verify`, todos los tests del proyecto) | — | **844** | **844** | **0** | **0** | **0** | — |

### 4.3 Cobertura de código (JaCoCo)
Umbral mínimo exigido: **≥ 75 % de cobertura de ramas** (BRANCH) por módulo (DEC-033, DEC-060).

Resultado de `mvn clean verify` (todos los tests de cada módulo; el cliente excluye `es.uclm.esi.iso2.cliente.presentacion`):

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
|---|---|:---:|:---:|:---:|:---:|:---:|
| comun | `dominio.ValidadorPrueba` | 35 / 36 | 97.2 % | 100.0 % | 100.0 % | ✅ |
| comun | `protocolo.ProtocoloPruebas` | 35 / 38 | 92.1 % | 96.0 % | 98.0 % | ✅ |
| **Resumen módulo** | **comun** | **347 / 361** | **96.1 %** | **98.6 %** | **98.0 %** | ✅ |
| servidor | `pruebas.PruebaService` | 24 / 24 | 100.0 % | 100.0 % | 100.0 % | ✅ |
| servidor | `red.OperacionesPruebas` | 12 / 12 | 100.0 % | 100.0 % | 100.0 % | ✅ |
| **Resumen módulo** | **servidor** | **404 / 428** | **94.4 %** | **95.1 %** | **96.2 %** | ✅ |
| cliente | `logica.GestorPruebasCliente` | 50 / 60 | 83.3 % | 100.0 % | 97.9 % | ✅ |
| cliente | `servicio.ServicioPruebasEnMemoria` | 47 / 48 | 97.9 % | 100.0 % | 99.8 % | ✅ |
| **Resumen módulo** | **cliente (sin presentacion)** | **707 / 741** | **95.4 %** | **99.1 %** | **99.3 %** | ✅ |

Todos los módulos superan el umbral, por lo que no se añadieron casos de caja blanca.

### 4.4 Defectos / No conformidades detectadas
**Ninguno:** los 93 tests pasaron en verde a la primera, sin tocar código de producción.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `comun/target/site/surefire.html`, `servidor/target/site/surefire.html`, `cliente/target/site/surefire.html`
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU02: Enviar notificación</strong></summary>

- **Caso de uso:** CU02 — Enviar notificación (`RF02`)
- **Responsable de las pruebas:** Óscar Carrasco Ramírez. Implementación del CU02: Carla Dacuña Fernández (`DEC-052`, `DEC-096`).
- **Módulos probados:** `comun`, `servidor`, `cliente` *(excluyendo `es.uclm.esi.iso2.cliente.presentacion` según `DEC-060`)*
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-07
- **Rama / PR:** `feature/pruebas-CU02` · PR #124 · issue #100

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU02/CU02_Enviar_notificacion.pdf`
- Decisiones aplicables: `DEC-033`, `DEC-035`, `DEC-052`, `DEC-053`, `DEC-058`, `DEC-060`, `DEC-069`, `DEC-093`, `DEC-096`, `DEC-103`, `DEC-104`, `DEC-105`, `DEC-106`, `DEC-107`
- Clases bajo prueba:
  - `comun`: `Notificacion`, `TipoNotificacion`, `EstadoNotificacion`, `ProtocoloNotificaciones`
  - `servidor`: `NotificacionService`, `NotificacionDAO`, `PlantillasNotificacion`, `PlanificadorAvisos`, `CanalNotificacionSimulado`, `NotificacionException`, `OperacionesNotificaciones`
  - `cliente`: `GestorNotificacionesCliente`, `MensajesNotificaciones`, `FormatosNotificaciones`, `ResultadoNotificaciones`, `ServicioNotificacionesEnMemoria`, `ServicioNotificacionesSocket`, `FabricaServicioNotificaciones`, `ExcepcionNotificaciones`

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación 1: Aviso de informe disponible — Flujo 6.1 (`NotificacionService.avisarInformeDisponible`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dniPaciente` | `CEV-1`: DNI/NIE válido de paciente activo (con/sin espacios y minúsculas) | — | `CEI-1`: `null`, `""` o solo espacios (`CAMPO_OBLIGATORIO`)<br>`CEI-2`: paciente inexistente (`PACIENTE_NO_ENCONTRADO`)<br>`CEI-3`: paciente de baja (`PACIENTE_DE_BAJA`) | — |
| `idInforme` y unicidad | `CEV-2`: informe sin notificación `INFORME_DISPONIBLE` previa | — | `CEI-4`: ya existe notificación `INFORME_DISPONIBLE` para ese `idInforme` (RN-03, FA-02) | — |
| Estado del canal (`ICanalNotificacion`) | `CEV-3`: canal disponible (`ENVIADA`, `intentos = 1`, sin datos clínicos) | — | `CEI-5`: canal falla / lanza excepción (`PENDIENTE`, `intentos = 1`, no revierte CU09, RN-06) | — |

#### Operación 2: Revisión periódica de avisos — Flujos 6.2 y 6.3 (`NotificacionService.revisarAvisos`, `PlantillasNotificacion`, `PlanificadorAvisos`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Inicio de la cita respecto a `ahora` | `CEV-4`: cita `PROGRAMADA` dentro de ventana | `AVL-V1`: `ahora + 1 min` (ambos avisos)<br>`AVL-V2`: `ahora + 24 h` (límite exacto recordatorio, incluido)<br>`AVL-V3`: `ahora + 24 h + 1 min` (solo preparación)<br>`AVL-V4`: `ahora + 48 h` (límite exacto preparación, incluido) | — | `AVL-I1`: `inicio == ahora` (ya empezada)<br>`AVL-I2`: `ahora + 48 h + 1 min` (fuera de ambas ventanas) |
| Estado de la cita | `CEV-5`: `PROGRAMADA` | — | `CEI-6`: `CANCELADA` o `REALIZADA` (CA-05, FA-05) | — |
| Preparación del tipo de prueba | `CEV-6`: texto notificable (p. ej. `"Ayunas 6 horas"`) | `AVL-V5`: mensaje > 500 car. recortado a `MAX_MENSAJE` (`500`) | `CEI-7`: `null`, vacío, espacios o `"No requiere preparación"` (FA-06)<br>`CEI-8`: tipo inexistente en catálogo (usa `"su prueba"` en recordatorio) | — |
| Paciente de la cita | `CEV-7`: paciente activo | — | `CEI-9`: paciente inexistente o de baja (RN-01, CA-06) | — |
| Reintentos y duplicados (`MAX_INTENTOS = 3`) | `CEV-8`: `PENDIENTE` con `intentos < 3` y cita vigente | `AVL-V6`: `intentos = 2` (3.er y último intento exitoso) | `CEI-10`: `PENDIENTE` de cita cancelada o ya empezada (FA-05)<br>`CEI-11`: aviso ya `ENVIADA` / `LEIDA` (no duplica, RN-03) | `AVL-I3`: `PENDIENTE` con `intentos = 3` (agotados, no reintenta más) |

#### Operación 3: Consulta y apertura de notificaciones — Flujo 6.4 (`listarNotificaciones`, `abrirNotificacion`, `GestorNotificacionesCliente`, `ServicioNotificaciones*`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` del paciente | `CEV-9`: DNI/NIE válido (normalizado a mayúsculas) | — | `CEI-12`: `null`, `""` o solo espacios (`CAMPO_OBLIGATORIO` `dni`) | — |
| `idNotificacion` y propiedad | `CEV-10`: notificación del paciente en `ENVIADA` o `PENDIENTE` (pasa a `LEIDA`)<br>`CEV-11`: notificación ya `LEIDA` (conserva `fechaLectura`) | — | `CEI-13`: `id` inexistente (`NOTIFICACION_NO_ENCONTRADA`, FA-08)<br>`CEI-14`: notificación de otro paciente (`NOTIFICACION_NO_ENCONTRADA`, RN-07, FA-08) | — |
| Listado / Formato / Red | `CEV-12`: ≥ 1 notificación (orden descendente, `sinLeer` correcto)<br>`CEV-13`: lista vacía (FA-07) | — | `CEI-15`: fallo de conexión TCP (`SIN_CONEXION`, FA-09)<br>`CEI-16`: nº de campos incorrecto (`PETICION_NO_VALIDA`) o respuesta inválida (`RESPUESTA_NO_VALIDA`) | — |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01 / FA-01 / CA-06:** Solo se notifica a pacientes registrados y activos.
- **RN-02 / RN-08 / CA-01:** Existen 3 tipos (`INFORME_DISPONIBLE`, `RECORDATORIO_CITA`, `PREPARACION_PRUEBA`); el de informe no incluye datos clínicos.
- **RN-03 / FA-02 / CA-03 / CA-04:** Unicidad por `(tipo, id_origen)` (garantizada por índice `UNIQUE`), sin duplicados.
- **RN-04 / CA-03:** Recordatorio para citas `PROGRAMADA` en las próximas 24 h (`ahora < inicio <= ahora + 24 h`).
- **RN-05 / FA-06 / CA-04:** Preparación para citas `PROGRAMADA` en las próximas 48 h con instrucciones notificables (`!= "No requiere preparación"`).
- **RN-06 / FA-03 / CA-02 / CA-09:** Fallo del canal no revierte la operación de origen; la notificación queda `PENDIENTE` y se reintenta hasta `3` intentos.
- **RN-07 / FA-08 / CA-07 / CA-08:** Un paciente solo consulta y abre sus propias notificaciones; al abrir pasa a `LEIDA` con su fecha.
- **FA-05 / CA-05:** No se generan ni reintentan avisos de citas canceladas, realizadas o ya empezadas.
- **FA-07 / FA-09 / CA-11:** Listado vacío informa adecuadamente; ante caída del servidor se devuelve `SIN_CONEXION`.

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio combinándolos con valores válidos nominales en el resto de parámetros (`CP-CU02-01` a `CP-CU02-29`).

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU02-01` | `NotificacionService.avisarInformeDisponible` | Paciente `12345678Z` activo, informe `7` sin aviso, canal OK | `dni = " 12345678z "`, `idInforme = 7` | `CEV-1`, `CEV-2`, `CEV-3` | Crea notificación `INFORME_DISPONIBLE` `ENVIADA`, `intentos = 1`, sin datos clínicos |
| `CP-CU02-02` | `NotificacionService.revisarAvisos` | Cita `PROGRAMADA` a `ahora + 1 min`, tipo con preparación `"Ayunas 6 horas"`, paciente activo | `revisarAvisos()` | `CEV-4`, `CEV-5`, `CEV-6`, `CEV-7`, `AVL-V1` | Genera y envía `RECORDATORIO_CITA` y `PREPARACION_PRUEBA` (`2` enviadas) |
| `CP-CU02-03` | `NotificacionService.revisarAvisos` | Cita `PROGRAMADA` a `ahora + 24 h` exactas, tipo con preparación | `revisarAvisos()` | `AVL-V2`, `CEV-5`, `CEV-6`, `CEV-7` | Límite 24 h incluido: genera y envía ambos avisos (`2` enviadas) |
| `CP-CU02-04` | `NotificacionService.revisarAvisos` | Cita `PROGRAMADA` a `ahora + 24 h + 1 min`, tipo con preparación | `revisarAvisos()` | `AVL-V3`, `CEV-5`, `CEV-6`, `CEV-7` | Solo genera y envía `PREPARACION_PRUEBA` (`1` enviada) |
| `CP-CU02-05` | `NotificacionService.revisarAvisos` | Cita `PROGRAMADA` a `ahora + 48 h` exactas, tipo con preparación larga (600 car.) | `revisarAvisos()` | `AVL-V4`, `AVL-V5`, `CEV-5`, `CEV-7` | Límite 48 h incluido: genera `PREPARACION_PRUEBA` con mensaje recortado a `500` car. |
| `CP-CU02-06` | `NotificacionService.revisarAvisos` | Notificación `PENDIENTE` con `intentos = 2` y cita `PROGRAMADA` vigente; canal ahora OK | `revisarAvisos()` | `CEV-8`, `AVL-V6` | Reintenta el envío (3.er intento) y pasa a `ENVIADA` (`intentos = 3`) |
| `CP-CU02-07` | `NotificacionService.listarNotificaciones` + `abrirNotificacion` | Paciente con 2 notificaciones (`ENVIADA` más reciente y `LEIDA` anterior) | `listar(" 12345678z ")` y `abrir("12345678Z", idReciente)` | `CEV-9`, `CEV-10`, `CEV-12` | Lista en orden descendente; `abrir` devuelve `LEIDA` con `fechaLectura = ahora` |
| `CP-CU02-08` | `NotificacionService.abrirNotificacion` | Notificación ya en estado `LEIDA` en `T1` | `abrir("12345678Z", idLeida)` en `T2 > T1` | `CEV-9`, `CEV-11` | Devuelve la notificación conservando `fechaLectura = T1` |
| `CP-CU02-09` | `GestorNotificacionesCliente.listar` + `FormatosNotificaciones` | Paciente sin notificaciones en memoria | `listar()` con DNI `"X1234567L"` | `CEV-9`, `CEV-13` | `exito = true`, lista vacía, mensaje `"No tienes notificaciones."` (FA-07) |
| `CP-CU02-10` | `GestorNotificacionesCliente` + `ServicioNotificacionesEnMemoria` + `FormatosNotificaciones` | Paciente con 3 notificaciones (1 `LEIDA`, 2 `ENVIADA`) | `listar()`, `abrir(1)`, `FormatosNotificaciones.tipo/estado/sinLeer` | `CEV-9`, `CEV-10`, `CEV-12` | `abrir` marca `LEIDA`, `sinLeer` es `true` solo en no leídas, textos formateados |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU02-11` | `NotificacionService.avisarInformeDisponible` | Canal OK | `dni = null` / `""` / `"  "`, `idInforme = 7` | `CEI-1` (RN-01) | `NotificacionException(CAMPO_OBLIGATORIO, "dni")`; no guarda nada |
| `CP-CU02-12` | `NotificacionService.avisarInformeDisponible` | Paciente inexistente `99999999R` | `dni = "99999999R"`, `idInforme = 7` | `CEI-2` (FA-01, CA-06) | `NotificacionException(PACIENTE_NO_ENCONTRADO)`; no guarda ni envía |
| `CP-CU02-13` | `NotificacionService.avisarInformeDisponible` | Paciente dado de baja `87654321X` | `dni = "87654321X"`, `idInforme = 7` | `CEI-3` (RN-01, FA-01) | `NotificacionException(PACIENTE_DE_BAJA)`; no guarda ni envía |
| `CP-CU02-14` | `NotificacionService.avisarInformeDisponible` | Ya existe `INFORME_DISPONIBLE` `ENVIADA` para informe `7` | `dni = "12345678Z"`, `idInforme = 7` | `CEI-4` (RN-03, FA-02) | No crea segunda notificación ni llama al canal |
| `CP-CU02-15` | `NotificacionService.avisarInformeDisponible` | Paciente activo; canal lanza `RuntimeException` | `dni = "12345678Z"`, `idInforme = 7` | `CEI-5` (RN-06, FA-03, CA-02) | No lanza excepción; guarda notificación `PENDIENTE` con `intentos = 1` |
| `CP-CU02-16` | `NotificacionService.revisarAvisos` | Cita `PROGRAMADA` con `inicio == ahora` | `revisarAvisos()` | `AVL-I1` | `0` avisos generados ni enviados |
| `CP-CU02-17` | `NotificacionService.revisarAvisos` | Cita `PROGRAMADA` con `inicio == ahora + 48 h + 1 min` | `revisarAvisos()` | `AVL-I2` | `0` avisos generados ni enviados |
| `CP-CU02-18` | `NotificacionService.revisarAvisos` | Cita `CANCELADA` y cita `REALIZADA` dentro de 24 h | `revisarAvisos()` | `CEI-6` (CA-05) | `0` avisos generados ni enviados |
| `CP-CU02-19` | `NotificacionService.revisarAvisos` + `PlantillasNotificacion` | Cita `PROGRAMADA` en 12 h con tipo `"No requiere preparación"` (y nulo/vacío) | `revisarAvisos()` | `CEI-7` (FA-06, `DEC-105`) | Solo genera `RECORDATORIO_CITA`, nunca `PREPARACION_PRUEBA` |
| `CP-CU02-20` | `NotificacionService.revisarAvisos` | Cita `PROGRAMADA` en 12 h cuyo tipo no existe en `ICatalogoPruebas` | `revisarAvisos()` | `CEI-8` | Genera `RECORDATORIO_CITA` con `"su prueba"` sin lanzar excepción |
| `CP-CU02-21` | `NotificacionService.revisarAvisos` | Cita en 12 h de paciente dado de baja / inexistente | `revisarAvisos()` | `CEI-9` (RN-01, CA-06) | `0` avisos para esa cita y continúa procesando otras citas |
| `CP-CU02-22` | `NotificacionService.revisarAvisos` | Notificación `PENDIENTE` con `intentos = 3` (`MAX_INTENTOS`) | `revisarAvisos()` | `AVL-I3` (RN-06, CA-09) | No vuelve a intentar el envío (`0` llamadas al canal) |
| `CP-CU02-23` | `NotificacionService.revisarAvisos` | Notificación `PENDIENTE` cuya cita fue cancelada o ya empezó | `revisarAvisos()` | `CEI-10` (FA-05) | No reintenta el envío (`0` llamadas al canal) |
| `CP-CU02-24` | `NotificacionService.revisarAvisos` | Dos ejecuciones seguidas de `revisarAvisos()` sobre la misma cita | 2.ª llamada a `revisarAvisos()` | `CEI-11` (RN-03, FA-02) | `0` avisos nuevos ni reenvíos en la 2.ª revisión |
| `CP-CU02-25` | `NotificacionService.listarNotificaciones` / `abrir` / `GestorCliente` | — | `dni = null` / `""` / `"   "` | `CEI-12` | `CAMPO_OBLIGATORIO` (`dni`) sin llamar al servicio en cliente |
| `CP-CU02-26` | `NotificacionService.abrirNotificacion` / `EnMemoria.abrir` | No existe notificación `999` | `dni = "12345678Z"`, `id = 999` | `CEI-13` (FA-08) | `NOTIFICACION_NO_ENCONTRADA` |
| `CP-CU02-27` | `NotificacionService.abrirNotificacion` / `EnMemoria.abrir` | Notificación pertenece a `X1234567L` | `dni = "12345678Z"`, `id` ajeno | `CEI-14` (RN-07, FA-08) | `NOTIFICACION_NO_ENCONTRADA` (sin revelar existencia) |
| `CP-CU02-28` | `GestorNotificacionesCliente` + `ServicioNotificacionesSocket` | Puerto cerrado / sin servidor | `listar()` y `abrir(1)` | `CEI-15` (FA-09) | `SIN_CONEXION` (`sinConexion == true`) |
| `CP-CU02-29` | `OperacionesNotificaciones` + `ServicioNotificacionesSocket` | — | `LISTAR_NOTIFICACIONES` sin/con exceso de args; respuesta `"HOLA"` o `"OK;1;2"` | `CEI-16` (`DEC-106`) | `PETICION_NO_VALIDA` en servidor; `RESPUESTA_NO_VALIDA` en cliente |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU02-01..08`, `11..27`, `29` | `servidor` | `NotificacionServicePruebasCU02Test` | `cp01AvisarInformeDisponibleNominal()` .. `cp29OperacionesProtocoloArgumentosIncorrectos()` | [`NotificacionServicePruebasCU02Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/notificaciones/NotificacionServicePruebasCU02Test.java) |
| `CP-CU02-09..10`, `25..29` | `cliente` | `GestorNotificacionesClientePruebasCU02Test` | `cp09ListarSinNotificaciones()`, `cp10ListarAbrirYFormatearEnMemoria()`, `cp25ClienteSinDni(...)`, `cp26Y27AbrirInexistenteOAjenaEnMemoria()`, `cp28SinConexionPorSocket()`, `cp29RespuestaMalFormadaPorSocket()` | [`GestorNotificacionesClientePruebasCU02Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorNotificacionesClientePruebasCU02Test.java) |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios (Java puro, sin Mockito ni dependencias externas):** `BaseDatosNotificaciones.CanalDePrueba` (`ICanalNotificacion` con contador de llamadas y fallos programables), `BaseDatosNotificaciones.PACIENTES` (`ComprobacionPaciente`), stubs anónimos de `ICatalogoPruebas` y `ServicioNotificaciones`, y `ServerSocket(0)` en hilo demonio para `ServicioNotificacionesSocket`.
- **Fixtures y determinismo:** H2 en memoria en modo MySQL ejecutando `01_esquema.sql` (`BaseDatosNotificaciones.nueva()`, `DEC-093`), `Clock.fixed(...)` para controlar las ventanas de 24 h y 48 h con exactitud de minutos, y `@ParameterizedTest` con `@NullAndEmptySource` para las validaciones de DNI obligatorio.
- **Exclusiones:** Capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn verify
mvn -o org.apache.maven.plugins:maven-surefire-report-plugin:3.6.1:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire — CU02)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `NotificacionTest` | 3 | 3 | 0 | 0 | 0 | 0.022 |
| `comun` | `ProtocoloNotificacionesTest` | 7 | 7 | 0 | 0 | 0 | 0.037 |
| `servidor` | `CanalNotificacionSimuladoTest` | 1 | 1 | 0 | 0 | 0 | 0.008 |
| `servidor` | `NotificacionDAOTest` | 10 | 10 | 0 | 0 | 0 | 0.118 |
| `servidor` | `NotificacionServicePruebasCU02Test` | 30 | 30 | 0 | 0 | 0 | 0.405 |
| `servidor` | `NotificacionServiceTest` | 34 | 34 | 0 | 0 | 0 | 0.351 |
| `servidor` | `PlanificadorAvisosTest` | 3 | 3 | 0 | 0 | 0 | 0.218 |
| `servidor` | `PlantillasNotificacionTest` | 4 | 4 | 0 | 0 | 0 | 0.004 |
| `servidor` | `OperacionesNotificacionesTest` | 8 | 8 | 0 | 0 | 0 | 0.015 |
| `servidor` | `ServidorNotificacionesTest` | 1 | 1 | 0 | 0 | 0 | 0.024 |
| `cliente` | `FormatosNotificacionesTest` | 4 | 4 | 0 | 0 | 0 | 0.046 |
| `cliente` | `GestorNotificacionesClientePruebasCU02Test` | 8 | 8 | 0 | 0 | 0 | 0.070 |
| `cliente` | `GestorNotificacionesClienteTest` | 7 | 7 | 0 | 0 | 0 | 0.015 |
| `cliente` | `FabricaServicioNotificacionesTest` | 5 | 5 | 0 | 0 | 0 | 0.012 |
| `cliente` | `ServicioNotificacionesEnMemoriaTest` | 4 | 4 | 0 | 0 | 0 | 0.014 |
| `cliente` | `ServicioNotificacionesSocketTest` | 5 | 5 | 0 | 0 | 0 | 0.029 |
| **Total CU02** | **16 clases** | **134** | **134** | **0** | **0** | **0** | **1.388** |

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`).

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `dominio.Notificacion` | `6 / 6` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `dominio.TipoNotificacion` / `EstadoNotificacion` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `protocolo.ProtocoloNotificaciones` | `15 / 16` | `93.8 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`413 / 471`** | **`87.7 %`** | **`90.9 %`** | **`90.6 %`** | ✅ |
| `servidor` | `notificaciones.NotificacionService` | `44 / 48` | `91.7 %` | `96.1 %` | `96.1 %` | ✅ |
| `servidor` | `notificaciones.NotificacionDAO` | `8 / 16` | `50.0 %` | `89.3 %` | `89.8 %` | ℹ️ |
| `servidor` | `notificaciones.PlantillasNotificacion` | `8 / 8` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `notificaciones.PlanificadorAvisos` | `6 / 6` | `100.0 %` | `93.9 %` | `97.2 %` | ✅ |
| `servidor` | `red.OperacionesNotificaciones` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `notificaciones.NotificacionException` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `notificaciones.CanalNotificacionSimulado` / `informes.NotificadorSimulado` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`521 / 564`** | **`92.4 %`** | **`95.1 %`** | **`96.2 %`** | ✅ |
| `cliente` | `logica.GestorNotificacionesCliente` | `15 / 16` | `93.8 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.MensajesNotificaciones` | `18 / 18` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.FormatosNotificaciones` | `10 / 10` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.ResultadoNotificaciones` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ServicioNotificacionesEnMemoria` | `10 / 10` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ServicioNotificacionesSocket` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.FabricaServicioNotificaciones` | `12 / 12` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ExcepcionNotificaciones` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente` *(sin `presentacion`)*** | **`1045 / 1275`** | **`82.0 %`** | **`85.3 %`** | **`86.4 %`** | ✅ |

### 4.4 Defectos / No conformidades detectadas
- Ninguno detectado — todos los casos aprobados (`CP-CU02-01` a `CP-CU02-29`) pasaron en verde.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `comun/target/site/surefire.html`, `servidor/target/site/surefire.html`, `cliente/target/site/surefire.html`
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU01: Gestionar citas del paciente</strong></summary>

- **Caso de uso:** CU01 — Gestionar citas del paciente (`RF01`)
- **Responsable de las pruebas:** Carla Dacuña Fernández (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación del CU01: Óscar Carrasco Ramírez.
- **Módulos probados:** `comun` / `servidor` / `cliente`
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-07
- **Rama / PR:** `feature/pruebas-CU01` · PR #127 · issue #125 · defecto #126

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU01/CU01_Gestionar_citas.pdf` (flujos FP, FA-01 a FA-03, FE-01 a FE-04, `RN-01` a `RN-04`, `CA-01` a `CA-09`).
- Decisiones aplicables: `DEC-033`, `DEC-039`, `DEC-044` (horario 08:00–20:00, lunes a viernes), `DEC-052`, `DEC-057`, `DEC-059`, `DEC-060`, `DEC-089` (la cancelación libera el hueco y devuelve a `PENDIENTE_DE_CITAR` la solicitud de CU06 enlazada), `DEC-092`, `DEC-093`, `DEC-096`, `DEC-099`.
- Estado del código: PR #111 (cliente y `comun`) y PR #121 (servidor), ya en `develop`. **CU01 no tiene ningún test propio**: ambas PR los dejan para el cruce (`DEC-096`). Los tests de otros CU que tocan `AplicacionCliente` o `Servidor` no se cuentan.
- Clases bajo prueba:
  - `comun`: `ProtocoloCitasPaciente`, `CitaPacienteDTO`, `RespuestaCitaDTO`, `EstadoCitaPaciente` y los DTO de petición.
  - `servidor`: `CitaPacienteServiceImpl`, `CitaPacienteDAO` (+ tablas `cita_estado_paciente` y `solicitud_cambio`), `OperacionesCitasPaciente`, `CitaEntity`, y un test de integración por sockets con `Servidor`.
  - `cliente`: `GestorCitasPacienteCliente`, `ServicioCitasPacienteEnMemoria`, `ServicioCitasPacienteSocket`, `FabricaServicioCitasPaciente`, `FormatosCitasPaciente`, `MensajesCitasPaciente`.

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

Convenciones: el reloj de los tests es fijo (`Clock.fixed`, **lunes 14/12/2026 09:00**). «Ahora» es ese instante. «Hueco libre» es una franja en la que el facultativo no tiene otra cita `PROGRAMADA` que se solape. «Cita propia» es la del paciente que opera.

#### Operación: `listarCitasPaciente(dni)` · `LISTAR_MIS_CITAS` (FP, FE-01)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dniPaciente` | `CEV-1`: DNI válido, paciente activo con citas · `CEV-2`: NIE válido, paciente activo sin citas · `CEV-3`: DNI en minúsculas y con espacios (se normaliza) | — | `CEI-1`: vacío o solo espacios · `CEI-2`: formato incorrecto (`1234`) · `CEI-3`: paciente inexistente · `CEI-4`: paciente de baja | — |
| Citas del paciente | `CEV-4`: varias, guardadas sin orden, de otros pacientes también en la tabla | `AVL-V1`: 0 citas (lista vacía) · `AVL-V2`: 1 cita | — | — |
| Estado mostrado (mapeo de CU13) | `CEV-5`: `PROGRAMADA` sin fila auxiliar → `PENDIENTE` · `CEV-6`: `PROGRAMADA` + `CONFIRMADA` · `CEV-7`: `PROGRAMADA` + `CAMBIO_SOLICITADO` · `CEV-8`: `CANCELADA` · `CEV-9`: `REALIZADA` → `FINALIZADA` | — | — | — |

#### Operación: `confirmarCita(idCita, dni)` · `CONFIRMAR_CITA` (FA-01)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idCita` | `CEV-10`: existe | — | `CEI-5`: no existe · `CEI-6`: vacío (TCP) · `CEI-7`: no numérico (TCP) · petición nula (`CEI-8`) | — |
| Titular | `CEV-11`: la cita es del paciente | — | `CEI-9`: la cita es de otro paciente (`RN-01`) | — |
| Estado de la cita | `CEV-12`: `PENDIENTE` | — | `CEI-10`: `CONFIRMADA` · `CEI-11`: `CAMBIO_SOLICITADO` · `CEI-12`: `CANCELADA` · `CEI-13`: `FINALIZADA` (`RN-02`) | — |
| Inicio de la cita | `CEV-13`: futura | `AVL-V3`: empieza en ahora + 1 min | `CEI-14`: pasada (`RN-03`) | `AVL-I1`: empieza exactamente ahora |
| Paciente | `CEV-1` (activo) | — | `CEI-4` (baja) | — |

#### Operación: `solicitarCambio(idCita, dni, nuevaFechaHora, motivo)` · `SOLICITAR_CAMBIO_CITA` (FA-02, FE-03)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `nuevaFechaHora` | `CEV-14`: laborable futura, 10:00, con hueco libre | `AVL-V4`: 08:00 (apertura) · `AVL-V5`: 19:30 (última franja que acaba a las 20:00 con duración de 30 min) | `CEI-15`: nula · `CEI-16`: formato incorrecto (TCP, `10/12/2026`) · `CEI-17`: vacía (TCP) · `CEI-18`: sábado · `CEI-19`: domingo · `CEI-20`: sin disponibilidad (se solapa con otra cita `PROGRAMADA` del facultativo) | `AVL-I2`: exactamente ahora · `AVL-I3`: ahora − 1 min · `AVL-I4`: 07:59 · `AVL-I5`: 20:01 · `AVL-I6`: 20:00 (empieza en el cierre, acabaría fuera del horario) |
| Disponibilidad | `CEV-15`: hueco libre | `AVL-V6`: franja contigua (la otra acaba justo cuando empieza la propuesta) | `CEI-20` | — |
| `motivoCambio` | `CEV-16`: texto normal · `CEV-17`: omitido o vacío | `AVL-V7`: 1 carácter · `AVL-V8`: 250 caracteres | — | `AVL-I7`: 251 caracteres |
| Estado de la cita | `CEV-18`: `PENDIENTE` · `CEV-19`: `CONFIRMADA` | — | `CEI-11`, `CEI-12`, `CEI-13` | — |
| Inicio de la cita, titular, `idCita`, paciente | `CEV-13`, `CEV-11`, `CEV-10`, `CEV-1` | `AVL-V3` | `CEI-14`, `CEI-9`, `CEI-5`, `CEI-4` | `AVL-I1` |

#### Operación: `cancelarCita(idCita, dni)` · `CANCELAR_CITA_PACIENTE` (FA-03)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Estado de la cita | `CEV-12`: `PENDIENTE` · `CEV-19`: `CONFIRMADA` · `CEV-20`: `CAMBIO_SOLICITADO` | — | `CEI-12`: `CANCELADA` · `CEI-13`: `FINALIZADA` | — |
| Inicio de la cita | `CEV-13` | `AVL-V3` | `CEI-14` | `AVL-I1` |
| `idCita`, titular, paciente | `CEV-10`, `CEV-11`, `CEV-1` | — | `CEI-5`, `CEI-9`, `CEI-4` | — |
| Coordinación con CU13 | `CEV-21`: `ICitaService.cancelarCita` acepta | — | `CEI-21`: CU13 rechaza la cancelación | — |

#### Capa de protocolo y red (`comun` y `servidor.red`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| N.º de argumentos de la petición | `CEV-22`: el que exige cada operación (1, 2, 4 y 2) | — | `CEI-22`: uno de más o de menos → `PETICION_NO_VALIDA` | — |
| Lista de citas en la respuesta (`OK;n;…`) | `CEV-23`: `n` coincide con los campos | `AVL-V1`, `AVL-V2` y `n = 3` | `CEI-23`: `n` no numérico, negativo o que no cuadra con los campos | — |
| Cita de 6 campos | `CEV-24`: campos correctos, texto con `;` escapado | — | `CEI-24`: faltan campos, estado desconocido, fecha mal formada | — |

#### Capa de persistencia (`CitaPacienteDAO` sobre H2 con `MODE=MySQL`, `DEC-093`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Estado en `cita` + fila auxiliar | `CEV-5` a `CEV-9` | — | `CEI-25`: `estado_paciente` fuera de `CONFIRMADA`/`CAMBIO_SOLICITADO` (`ck_cep_estado`) | — |
| `actualizarEstado` | `CEV-25`: cita `PROGRAMADA` | — | `CEI-26`: cita no `PROGRAMADA` o inexistente → `false` | — |
| Solape en la agenda del facultativo | `CEV-15` | `AVL-V6` | `CEI-20` · `CEI-27`: otra cita `CANCELADA` en esa franja (no bloquea, es válida) | — |
| Motivo vacío | `CEV-17` → se guarda `NULL` | — | — | — |

#### Capa cliente (`GestorCitasPacienteCliente`, fechas `dd/MM/aaaa` y horas `hh:mm`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dniAutenticado` | `CEV-1` | — | `CEI-1` (vacío), `CEI-2` (formato) | — |
| Nueva fecha del formulario | `CEV-26`: `dd/MM/aaaa` válida | — | `CEI-28`: vacía · `CEI-29`: formato incorrecto (`2026-12-20`) | — |
| Nueva hora del formulario | `CEV-27`: `hh:mm` válida | — | `CEI-30`: vacía · `CEI-31`: formato incorrecto (`25:00`) | — |
| Motivo del formulario | `CEV-16`, `CEV-17` | `AVL-V7`, `AVL-V8` | — | `AVL-I7` |
| Acción habilitada (`puedeConfirmar`, `puedeSolicitarCambio`, `puedeCancelar`) | estado y tiempo según `CEV-12`, `CEV-18`, `CEV-19`, `CEV-20`, `CEV-13` | `AVL-V3` | `CEI-10` a `CEI-14`, cita nula | `AVL-I1` |
| Respuesta del servicio | `CEV-28`: correcta | — | `CEI-32`: error con código · `CEI-33`: `SIN_CONEXION` (FE-04) · `CEI-34`: `RESPUESTA_NO_VALIDA` · `CEI-35`: tiempo de espera agotado | — |
| Propiedad `radiodiagnostico.paciente` | `CEV-29`: informada (se recorta) | — | `CEI-36`: sin definir o en blanco → DNI vacío (`DEC-099`) | — |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01** (propiedad de la cita): `CEI-9`, `CEV-4`.
- **RN-02** (citas cerradas, solo lectura): `CEI-12`, `CEI-13`.
- **RN-03** (cita ya vencida): `CEI-14`, `AVL-I1`.
- **RN-04** (el servidor valida todo, aunque el cliente ya valide): casos de la capa `servidor` con entradas que el cliente también bloquea.
- **FP / FE-01**: `CEV-4`, `AVL-V1`. **FA-01**: `CEV-12`. **FA-02**: `CEV-14` a `CEV-19`. **FA-03**: `CEV-12`, `CEV-19`, `CEV-20`.
- **FE-02**: `CEI-10` a `CEI-14`. **FE-03**: `CEI-15` a `CEI-20`, `AVL-I2` a `AVL-I7`. **FE-04**: `CEI-33`, `CEI-35`.
- **CA-01 a CA-09**: ver la trazabilidad al final de la sección 2.

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio combinándolos con valores válidos nominales en el resto de parámetros. Cada operación tiene sus propios casos válidos: `listar` 3, `confirmar` 2, `solicitarCambio` 4 (el máximo de valores válidos de una variable, el motivo), `cancelar` 3.

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU01-01` | `CitaPacienteServiceImpl.listarCitasPaciente` | Paciente `12345678Z` activo; 3 citas suyas guardadas sin orden y 1 de otro paciente | `12345678Z` | `CEV-1`, `CEV-4` | Devuelve solo sus 3 citas, ordenadas por fecha y hora (`CA-01`, `RN-01`) |
| `CP-CU01-02` | `CitaPacienteServiceImpl.listarCitasPaciente` | Paciente `X1234567L` activo sin citas | `X1234567L` | `CEV-2`, `AVL-V1` | Lista vacía, sin error (`FE-01`, `CA-02`) |
| `CP-CU01-03` | `CitaPacienteServiceImpl.listarCitasPaciente` | Igual que `CP-CU01-01` | `" 12345678z "` | `CEV-3`, `AVL-V2` (con una sola cita) | Se normaliza el DNI y devuelve la misma lista que con `12345678Z` |
| `CP-CU01-04` | `CitaPacienteServiceImpl.confirmarCita` | Cita `PENDIENTE`, futura, propia | `idCita`, `12345678Z` | `CEV-10`, `CEV-11`, `CEV-12`, `CEV-13` | `RespuestaCitaDTO` con `CONFIRMADA`; el repositorio guarda `CONFIRMADA` (`CA-03`) |
| `CP-CU01-05` | `CitaPacienteServiceImpl.confirmarCita` | Cita `PENDIENTE` que empieza en ahora + 1 min | `idCita`, `12345678Z` | `AVL-V3` | Pasa a `CONFIRMADA` |
| `CP-CU01-06` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE`; hueco libre | nueva = martes 15/12 10:00; motivo «Tengo otra visita» | `CEV-14`, `CEV-15`, `CEV-16`, `CEV-18` | Guarda la solicitud con fecha y motivo; la cita pasa a `CAMBIO_SOLICITADO` (`CA-04`) |
| `CP-CU01-07` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `CONFIRMADA`; hueco libre | nueva = 15/12 08:00; motivo `null` | `AVL-V4`, `CEV-17`, `CEV-19` | Se acepta; la solicitud guarda el motivo vacío |
| `CP-CU01-08` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE`; hueco libre | nueva = viernes 18/12 19:30; motivo de 250 caracteres | `AVL-V5`, `AVL-V8` | Se acepta |
| `CP-CU01-09` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE`; el facultativo tiene otra cita que acaba justo a la hora propuesta | nueva = 15/12 11:00; motivo «x» | `AVL-V6`, `AVL-V7` | Se acepta (la franja contigua no se solapa) |
| `CP-CU01-10` | `CitaPacienteServiceImpl.cancelarCita` | Cita `PENDIENTE` futura | `idCita`, `12345678Z` | `CEV-12`, `CEV-21` | `CANCELADA`; se invoca `ICitaService.cancelarCita(id, "Cancelada por el paciente")` y `liberarHueco` (`CA-06`, `DEC-089`) |
| `CP-CU01-11` | `CitaPacienteServiceImpl.cancelarCita` | Cita `CONFIRMADA` futura | idem | `CEV-19` | `CANCELADA` |
| `CP-CU01-12` | `CitaPacienteServiceImpl.cancelarCita` | Cita `CAMBIO_SOLICITADO` que empieza en ahora + 1 min | idem | `CEV-20`, `AVL-V3` | `CANCELADA` |
| `CP-CU01-13` | `CitaPacienteDAO.findByDniPacienteOrderByFechaHora` (H2) | Cinco citas del mismo paciente, una por estado | `12345678Z` | `CEV-5` a `CEV-9` | Estados: `PENDIENTE`, `CONFIRMADA`, `CAMBIO_SOLICITADO`, `CANCELADA`, `FINALIZADA` |
| `CP-CU01-14` | `CitaPacienteDAO.findByDniPacienteOrderByFechaHora` (H2) | Citas de dos pacientes mezcladas, con dos a la misma hora | `12345678Z` | `CEV-4` | Solo las suyas, orden por `inicio` y luego por `id` |
| `CP-CU01-15` | `CitaPacienteDAO.actualizarEstado` (H2) | Cita `PROGRAMADA` | `CONFIRMADA`, luego `CAMBIO_SOLICITADO` | `CEV-25` | Primero inserta la fila auxiliar y luego la actualiza; se lee de nuevo con otra conexión y persiste (`CA-08`, automatizado con H2) |
| `CP-CU01-16` | `CitaPacienteDAO.guardarSolicitudCambio` (H2) | Cita existente | solicitud con motivo; solicitud con motivo vacío | `CEV-16`, `CEV-17` | Devuelve la solicitud con `id` generado; el motivo vacío se guarda `NULL` |
| `CP-CU01-17` | `CitaPacienteDAO.existeDisponibilidad` (H2) | Facultativo con citas | franja libre; franja contigua; otro facultativo a la misma hora; franja con una cita `CANCELADA` | `CEV-15`, `AVL-V6`, `CEI-27` | `true` en los cuatro casos |
| `CP-CU01-18` | `CitaPacienteDAO.actualizarEstado(CANCELADA)` (H2) | Cita `PROGRAMADA` con fila auxiliar | `CANCELADA` | `CEV-8`, `CEV-25` | `cita.estado = CANCELADA` con motivo «Cancelada por el paciente»; borra la fila auxiliar; devuelve `true` |
| `CP-CU01-19` | `OperacionesCitasPaciente` con `ManejadorPeticiones` | Servicio con datos | `LISTAR_MIS_CITAS;12345678Z`, `CONFIRMAR_CITA;id;dni`, `SOLICITAR_CAMBIO_CITA;id;dni;2026-12-15T10:00;motivo`, `CANCELAR_CITA_PACIENTE;id;dni` | `CEV-22` | `OK;n;…` y `OK;` + 6 campos de la cita |
| `CP-CU01-20` | `Servidor` + sockets reales (H2) | Servidor arrancado en puerto efímero | las cuatro operaciones del `CP-CU01-19` | `CEV-22` | Misma respuesta que en `CP-CU01-19`, por socket (`CA-09`, `DEC-039`) |
| `CP-CU01-21` | `ProtocoloCitasPaciente.respuestaCitas` ↔ `citasDesdeCampos` | — | listas de 0, 1 y 3 citas | `CEV-23`, `AVL-V1`, `AVL-V2` | La lista leída es igual a la escrita |
| `CP-CU01-22` | `ProtocoloCitasPaciente.peticion*` | — | especialidad «A;B» y motivo con `;` | `CEV-24` | El `;` se escapa y se recupera igual; las 4 peticiones tienen el formato `OPERACION;arg…` |
| `CP-CU01-23` | `CitaPacienteDTO`, `RespuestaCitaDTO`, `EstadoCitaPaciente` | — | los 5 estados; `ok` y `error` | `CEV-5` a `CEV-9` | `esActiva` solo en `PENDIENTE`, `CONFIRMADA` y `CAMBIO_SOLICITADO`; `codigo()` = `C-<id>`; `esExito` solo con cita y sin error |
| `CP-CU01-24` | `GestorCitasPacienteCliente.consultarMisCitas` | Servicio en memoria | paciente con 0, 1 y 3 citas | `CEV-1`, `AVL-V1`, `AVL-V2` | «No tiene citas programadas actualmente.» · «Mostrando 1 cita programada.» · «Mostrando 3 citas programadas.» |
| `CP-CU01-25` | `GestorCitasPacienteCliente.puedeConfirmar/puedeSolicitarCambio/puedeCancelar` | Reloj fijo | citas en los 5 estados, a ahora + 1 min | `CEV-12`, `CEV-18`, `CEV-19`, `CEV-20`, `AVL-V3` | `confirmar`: solo `PENDIENTE`; `solicitar`: `PENDIENTE` y `CONFIRMADA`; `cancelar`: las 3 activas |
| `CP-CU01-26` | `GestorCitasPacienteCliente.solicitarCambio` | Servicio en memoria; cita `PENDIENTE` futura | fecha `15/12/2026`, hora `10:00`, motivo « Cambio de turno » | `CEV-26`, `CEV-27`, `CEV-16` | Se envía `2026-12-15T10:00` y el motivo sin espacios sobrantes; mensaje de éxito con el código de la cita |
| `CP-CU01-27` | `GestorCitasPacienteCliente.solicitarCambio` | Igual | motivo de 250 caracteres y motivo vacío | `AVL-V8`, `CEV-17` | Se acepta |
| `CP-CU01-28` | `GestorCitasPacienteCliente.preguntaConfirmacionCancelar` | Cita con datos | cualquiera | RC-01 | El texto incluye código, especialidad, facultativo, fecha y hora |
| `CP-CU01-29` | `ServicioCitasPacienteEnMemoria` (confirmar, solicitar, cancelar) | `conDatosDeEjemplo` con reloj fijo | `12345678Z`, citas 1042 (pendiente), 1051 (confirmada), 1060 (cambio solicitado) | `CEV-12`, `CEV-19`, `CEV-20` | Cada operación cambia el estado y el siguiente `listarMisCitas` lo muestra; `solicitudesCambio()` guarda la solicitud |
| `CP-CU01-30` | `ServicioCitasPacienteSocket` con servidor falso en puerto efímero | Servidor falso que responde `OK;…` | listar (2 citas), confirmar, solicitar, cancelar | `CEV-28` | Convierte la respuesta en `CitaPacienteDTO` y `RespuestaCitaDTO` correctos |
| `CP-CU01-31` | `FabricaServicioCitasPaciente` | Propiedades | modo memoria; modo servidor con host y puerto; `radiodiagnostico.paciente` = «  12345678Z  » | `CEV-29` | `ServicioCitasPacienteEnMemoria` o `ServicioCitasPacienteSocket` con host y puerto; DNI recortado |
| `CP-CU01-32` | `FormatosCitasPaciente`, `MensajesCitasPaciente` | — | los 5 estados; `FE-01`, `FE-02`, `FE-04` | `CEV-5` a `CEV-9` | Textos exactos de la ficha: «No es posible realizar acciones sobre una cita cancelada o pasada.» y «No se ha podido conectar con el servidor. Inténtelo de nuevo más tarde.» |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU01-33` | `CitaPacienteServiceImpl.listarCitasPaciente` | — | `""` | `CEI-1` | `CitaException` `CAMPO_OBLIGATORIO` (detalle `dniPaciente`) |
| `CP-CU01-34` | `CitaPacienteServiceImpl.listarCitasPaciente` | — | `1234` | `CEI-2` | `CAMPO_NO_VALIDO` (`dniPaciente`) |
| `CP-CU01-35` | `CitaPacienteServiceImpl.listarCitasPaciente` | Paciente no registrado | `99999999R` | `CEI-3` | `PACIENTE_NO_ENCONTRADO` (`dniPaciente`) |
| `CP-CU01-36` | `CitaPacienteServiceImpl.listarCitasPaciente` | Paciente dado de baja | `87654321X` | `CEI-4` | `PACIENTE_DE_BAJA` (`dniPaciente`) |
| `CP-CU01-37` | `CitaPacienteServiceImpl.confirmarCita` | No existe la cita | `idCita` = 9999 | `CEI-5` | `CITA_NO_ENCONTRADA` |
| `CP-CU01-38` | `CitaPacienteServiceImpl.confirmarCita` | Cita `PENDIENTE` de otro paciente | `idCita` ajena, `12345678Z` | `CEI-9`, `RN-01` | `CITA_NO_AUTORIZADA`; no cambia el estado |
| `CP-CU01-39` | `CitaPacienteServiceImpl.confirmarCita` | Cita `CONFIRMADA` | propia | `CEI-10` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-40` | `CitaPacienteServiceImpl.confirmarCita` | Cita `CAMBIO_SOLICITADO` | propia | `CEI-11` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-41` | `CitaPacienteServiceImpl.confirmarCita` | Cita `CANCELADA` | propia | `CEI-12`, `RN-02` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-42` | `CitaPacienteServiceImpl.confirmarCita` | Cita `FINALIZADA` | propia | `CEI-13`, `RN-02` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-43` | `CitaPacienteServiceImpl.confirmarCita` | Cita `PENDIENTE` que empieza exactamente ahora | propia | `AVL-I1`, `RN-03` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-44` | `CitaPacienteServiceImpl.confirmarCita` | Cita `PENDIENTE` de ayer | propia | `CEI-14`, `RN-03` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-45` | `CitaPacienteServiceImpl.confirmarCita` | Paciente dado de baja | `87654321X` | `CEI-4` | `PACIENTE_DE_BAJA` |
| `CP-CU01-46` | `CitaPacienteServiceImpl.confirmarCita` | — | petición `null` | `CEI-8` | `CAMPO_OBLIGATORIO` (`idCita`) |
| `CP-CU01-47` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` | `nuevaFechaHora = null` | `CEI-15`, `FE-03` | `CAMPO_OBLIGATORIO` (`nuevaFechaHora`) |
| `CP-CU01-48` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` | nueva = ahora | `AVL-I2` | `FECHA_PASADA` |
| `CP-CU01-49` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` | nueva = ahora − 1 min | `AVL-I3` | `FECHA_PASADA` |
| `CP-CU01-50` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` | nueva = 15/12 07:59 | `AVL-I4`, `DEC-044` | `FUERA_DE_HORARIO` |
| `CP-CU01-51` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` | nueva = 15/12 20:01 | `AVL-I5`, `DEC-044` | `FUERA_DE_HORARIO` |
| `CP-CU01-52` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` | nueva = sábado 19/12 10:00 | `CEI-18`, `DEC-044` | `FUERA_DE_HORARIO` |
| `CP-CU01-53` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` | nueva = domingo 20/12 10:00 | `CEI-19`, `DEC-044` | `FUERA_DE_HORARIO` |
| `CP-CU01-54` ⚠ | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` (duración 30 min); hueco libre | nueva = 15/12 20:00 | `AVL-I6`, `DEC-044` | `FUERA_DE_HORARIO`. **Resultado:** falló en la primera ejecución (se aceptaba); corregido, ver `DEF-CU01-01` en 4.4 |
| `CP-CU01-55` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE`; `existeDisponibilidad = false` | nueva = 15/12 10:00 | `CEI-20`, `CA-05` | `SIN_DISPONIBILIDAD` |
| `CP-CU01-56` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` | motivo de 251 caracteres | `AVL-I7` | `CAMPO_NO_VALIDO` (`motivoCambio`) |
| `CP-CU01-57` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `CAMBIO_SOLICITADO` | fecha válida | `CEI-11` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-58` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `CANCELADA` | fecha válida | `CEI-12` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-59` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `FINALIZADA` | fecha válida | `CEI-13` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-60` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` de ayer | fecha válida | `CEI-14`, `RN-03` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-61` | `CitaPacienteServiceImpl.solicitarCambio` | Cita de otro paciente | fecha válida | `CEI-9` | `CITA_NO_AUTORIZADA` |
| `CP-CU01-62` | `CitaPacienteServiceImpl.solicitarCambio` | No existe la cita | fecha válida | `CEI-5` | `CITA_NO_ENCONTRADA` |
| `CP-CU01-63` | `CitaPacienteServiceImpl.solicitarCambio` | Paciente dado de baja | fecha válida | `CEI-4` | `PACIENTE_DE_BAJA` |
| `CP-CU01-64` | `CitaPacienteServiceImpl.solicitarCambio` | Cita `PENDIENTE` | nueva = ahora (rechazo por `FECHA_PASADA`) | Postcondición de fallo | El repositorio no recibe `guardarSolicitudCambio` ni `actualizarEstado`; la cita sigue `PENDIENTE` |
| `CP-CU01-65` | `CitaPacienteServiceImpl.cancelarCita` | Cita `CANCELADA` | propia | `CEI-12` | `CITA_NO_MODIFICABLE`; no llama a `ICitaService` |
| `CP-CU01-66` | `CitaPacienteServiceImpl.cancelarCita` | Cita `FINALIZADA` | propia | `CEI-13` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-67` | `CitaPacienteServiceImpl.cancelarCita` | Cita `PENDIENTE` de ayer | propia | `CEI-14`, `RN-03` | `CITA_NO_MODIFICABLE` |
| `CP-CU01-68` | `CitaPacienteServiceImpl.cancelarCita` | Cita de otro paciente | `12345678Z` | `CEI-9`, `RN-01` | `CITA_NO_AUTORIZADA`; no cancela |
| `CP-CU01-69` | `CitaPacienteServiceImpl.cancelarCita` | No existe la cita | 9999 | `CEI-5` | `CITA_NO_ENCONTRADA` |
| `CP-CU01-70` | `CitaPacienteServiceImpl.cancelarCita` | Paciente dado de baja | `87654321X` | `CEI-4` | `PACIENTE_DE_BAJA` |
| `CP-CU01-71` | `CitaPacienteServiceImpl.cancelarCita` | `ICitaService.cancelarCita` lanza `CitaException` | cita `PENDIENTE` propia | `CEI-21` | La excepción se propaga con su código; no se llama a `liberarHueco` |
| `CP-CU01-72` | `OperacionesCitasPaciente` | — | `CONFIRMAR_CITA;1` (falta un argumento) y `LISTAR_MIS_CITAS;a;b` | `CEI-22` | `ERROR;PETICION_NO_VALIDA` |
| `CP-CU01-73` | `OperacionesCitasPaciente` | — | `CONFIRMAR_CITA;abc;12345678Z` | `CEI-7` | `ERROR;CAMPO_NO_VALIDO;idCita` |
| `CP-CU01-74` | `OperacionesCitasPaciente` | — | `CANCELAR_CITA_PACIENTE;;12345678Z` | `CEI-6` | `ERROR;CAMPO_OBLIGATORIO;idCita` |
| `CP-CU01-75` | `OperacionesCitasPaciente` | — | `SOLICITAR_CAMBIO_CITA;1;12345678Z;15/12/2026;x` | `CEI-16` | `ERROR;CAMPO_NO_VALIDO;nuevaFechaHora` |
| `CP-CU01-76` | `OperacionesCitasPaciente` | — | `SOLICITAR_CAMBIO_CITA;1;12345678Z;;x` | `CEI-17` | `ERROR;CAMPO_OBLIGATORIO;nuevaFechaHora` |
| `CP-CU01-77` | `OperacionesCitasPaciente` | Cita de otro paciente | `CONFIRMAR_CITA;id;12345678Z` | `CEI-9` | `ERROR;CITA_NO_AUTORIZADA` |
| `CP-CU01-78` | `CitaPacienteDAO.actualizarEstado` (H2) | Cita `CANCELADA`, `REALIZADA` o inexistente | `CONFIRMADA`, `CANCELADA` | `CEI-26` | Devuelve `false` y no modifica nada |
| `CP-CU01-79` | `CitaPacienteDAO.existeDisponibilidad` (H2) | Otra cita `PROGRAMADA` del facultativo en la franja | solape parcial y solape total | `CEI-20` | `false` |
| `CP-CU01-80` | Esquema `01_esquema.sql` (H2) | — | `INSERT` en `cita_estado_paciente` con `estado_paciente = 'PENDIENTE'` | `CEI-25` | Violación de `ck_cep_estado` |
| `CP-CU01-81` | Esquema `01_esquema.sql` (H2) | Cita con fila auxiliar y solicitud | `DELETE` de la cita | `ON DELETE CASCADE` | Se borran la fila auxiliar y la solicitud |
| `CP-CU01-82` | `ProtocoloCitasPaciente.citasDesdeCampos` | — | `n` = «abc», `n` = −1, `n` = 2 con campos de 1 cita | `CEI-23` | `IllegalArgumentException` |
| `CP-CU01-83` | `ProtocoloCitasPaciente.citaDesdeCampos` | — | 5 campos; estado `XXX`; fecha `10/12/2026` | `CEI-24` | `IllegalArgumentException` |
| `CP-CU01-84` | `GestorCitasPacienteCliente.consultarMisCitas` | DNI autenticado vacío o `1234` | — | `CEI-1`, `CEI-2` | Error de validación en el campo `dniPaciente`; **no** se llama al servicio |
| `CP-CU01-85` | `GestorCitasPacienteCliente.solicitarCambio` | Cita `PENDIENTE` futura | fecha vacía · hora vacía · ambas vacías | `CEI-28`, `CEI-30` | `CAMPO_OBLIGATORIO` sobre `nuevaFecha`/`nuevaHora`; con ambas, el mensaje añade «Revisa también los demás campos marcados.»; no se llama al servicio |
| `CP-CU01-86` | `GestorCitasPacienteCliente.solicitarCambio` | Cita `PENDIENTE` futura | fecha `2026-12-20`; hora `25:00` | `CEI-29`, `CEI-31` | `CAMPO_NO_VALIDO` sobre el campo afectado; no se llama al servicio |
| `CP-CU01-87` | `GestorCitasPacienteCliente.solicitarCambio` | Cita `PENDIENTE` futura | motivo de 251 caracteres | `AVL-I7` | Error sobre `motivoCambio`; no se llama al servicio |
| `CP-CU01-88` | `GestorCitasPacienteCliente.confirmar/solicitarCambio/cancelar` | Cita `CANCELADA`, `FINALIZADA` o pasada | — | `CEI-12`, `CEI-13`, `CEI-14`, `FE-02` | «No es posible realizar acciones sobre una cita cancelada o pasada.»; no se llama al servicio |
| `CP-CU01-89` | `GestorCitasPacienteCliente` | El servicio lanza `SIN_CONEXION` | cualquier operación | `CEI-33`, `FE-04` | `sinConexion` con el mensaje de la ficha |
| `CP-CU01-90` | `GestorCitasPacienteCliente` | El servicio lanza `FECHA_PASADA`, `FUERA_DE_HORARIO`, `SIN_DISPONIBILIDAD`, `PACIENTE_DE_BAJA`, `CAMPO_NO_VALIDO(motivoCambio)` | — | `CEI-32` | Mensaje propio de cada código y campos afectados: `nuevaFecha`+`nuevaHora`, `dniPaciente` o `motivoCambio` |
| `CP-CU01-91` | `ServicioCitasPacienteEnMemoria` | `conDatosDeEjemplo` | listar: `87654321X` (baja) y `99999999R` (inexistente); operar sobre cita ajena, inexistente, cancelada, finalizada y pasada | `CEI-3`, `CEI-4`, `CEI-5`, `CEI-9`, `CEI-12`, `CEI-13`, `CEI-14` | Mismos códigos de error que en el servidor (paridad con `CP-CU01-35` a `CP-CU01-70`) |
| `CP-CU01-92` | `ServicioCitasPacienteEnMemoria.solicitarCambio` | Cita `PENDIENTE` | 07:59, 20:01, sábado, domingo, 20:00 (límite probado en `justoALasVeinte`, ver `DEF-CU01-01`), ahora, motivo de 251 | `AVL-I2` a `AVL-I7`, `CEI-18`, `CEI-19` | `FECHA_PASADA`, `FUERA_DE_HORARIO` o `CAMPO_NO_VALIDO`, igual que el servidor |
| `CP-CU01-93` ⚠ | `ServicioCitasPacienteEnMemoria.solicitarCambio` y `CitaPacienteDAO.existeDisponibilidad` | El mismo paciente tiene otra cita activa que se solapa con la hora propuesta (otro facultativo) | nueva = hora de esa cita | `CEI-20` | Mismo resultado en memoria y en servidor. **Resultado:** en memoria da `SIN_DISPONIBILIDAD` y el servidor solo mira al facultativo; se recoge como observación en 4.4, no como defecto |
| `CP-CU01-94` | `ServicioCitasPacienteSocket` | Servidor falso responde `ERROR;CITA_NO_AUTORIZADA` | confirmar | `CEI-32` | `ExcepcionServicioCitas` con ese código |
| `CP-CU01-95` | `ServicioCitasPacienteSocket` | Servidor falso responde `OK;abc` o una línea vacía | listar | `CEI-34` | `ExcepcionServicioCitas` `RESPUESTA_NO_VALIDA` |
| `CP-CU01-96` | `ServicioCitasPacienteSocket` | Puerto cerrado | cualquier operación | `CEI-33`, `FE-04` | `SIN_CONEXION` |
| `CP-CU01-97` | `ServicioCitasPacienteSocket` | Servidor falso que acepta y no responde (tiempo de espera 200 ms) | cualquier operación | `CEI-35` | `SIN_CONEXION` |
| `CP-CU01-98` | `FabricaServicioCitasPaciente.dniPaciente` | Propiedad ausente, vacía o solo espacios | — | `CEI-36`, `DEC-099` | Devuelve cadena vacía (el paciente lo escribe en pantalla) |

### 2.3 Casos manuales (no automatizables con JUnit; se ejecutan con la aplicación)

| ID | Qué se comprueba | Cómo | Resultado esperado |
| :--- | :--- | :--- | :--- |
| `PM-CU01-01` | `CA-08` y `RC-02`: persistencia con MySQL real | Confirmar una cita, solicitar un cambio en otra y cancelar una tercera; parar y arrancar el servidor; volver a abrir «Mis citas» | Los tres estados se conservan; las solicitudes siguen en `solicitud_cambio`; el hueco de la cancelada queda libre para CU13 |
| `PM-CU01-02` | `RC-01`: pantalla y diálogos | `mvn javafx:run` en modo memoria, rol `paciente`, pestaña «Mis citas (CU01)» | Estados legibles; el diálogo de cancelar es modal y al pulsar «Cancelar» no cambia nada; los botones se habilitan según el estado |
| `PM-CU01-03` | `CA-09` y `RC-04`: cliente con servidor real | Servidor y cliente arrancados; `-Dradiodiagnostico.paciente=<DNI>` | Todas las operaciones pasan por sockets; el cliente no abre la base de datos |
| `PM-CU01-04` | `FE-04` | Parar el servidor con el cliente abierto y pulsar «Actualizar» | Mensaje «No se ha podido conectar con el servidor. Inténtelo de nuevo más tarde.» sin cerrar la aplicación |

### 2.4 Trazabilidad con los criterios de aceptación

| Criterio | Casos |
| :--- | :--- |
| `CA-01` | 01, 03, 13, 14, 19, 20, 24 |
| `CA-02` | 02, 24 |
| `CA-03` | 04, 05, 19, 25, 29 |
| `CA-04` | 06 a 09, 26, 27, 29 |
| `CA-05` | 47 a 56, 64, 85 a 87, 90, 92, 93 |
| `CA-06` | 10 a 12, 18, 19, 28, 29 |
| `CA-07` | 39 a 44, 57 a 60, 65 a 67, 88 |
| `CA-08` | 15, 16, `PM-CU01-01` |
| `CA-09` | 20, 30, 94 a 97, `PM-CU01-03` |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

Los 98 casos automáticos están implementados. Un método puede cubrir varios casos y un caso puede necesitar más de un método (por ejemplo, un caso de DAO con varios valores). Los casos manuales `PM-CU01-01` a `PM-CU01-04` no se automatizan.

| ID Caso | Módulo | Clase de test | Método JUnit 6 |
| :--- | :--- | :--- | :--- |
| `CP-CU01-01` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `listarDevuelveSusCitasOrdenadas()` |
| `CP-CU01-02` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `listarSinCitasDevuelveListaVacia()` |
| `CP-CU01-03` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `listarNormalizaElDni()` |
| `CP-CU01-04` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaPendiente()` |
| `CP-CU01-05` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaQueEmpiezaEnUnMinuto()` |
| `CP-CU01-06` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioValido()` |
| `CP-CU01-07` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioALaApertura()` |
| `CP-CU01-08` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioALaUltimaFranjaConMotivoMaximo()` |
| `CP-CU01-09` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioConMotivoMinimo()` |
| `CP-CU01-10` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarCitaPendiente()` |
| `CP-CU01-11` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarCitaConfirmada()` |
| `CP-CU01-12` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarCitaConCambioSolicitadoAPuntoDeEmpezar()` |
| `CP-CU01-13` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `canceladaOFinalizadaGanaALaFilaAuxiliar()` |
| `CP-CU01-13` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `mapeoDeEstados()` |
| `CP-CU01-14` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `findById()` |
| `CP-CU01-14` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `ordenYFiltroPorPaciente()` |
| `CP-CU01-15` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `actualizarEstadoPersiste()` |
| `CP-CU01-15` | `servidor` | `ServidorCitasPacientePruebasCU01Test` | `reinicioConservaLosEstados()` |
| `CP-CU01-16` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `guardarSolicitudDeCambio()` |
| `CP-CU01-17` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `disponibilidadConDuracionPorDefecto()` |
| `CP-CU01-17` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `disponibilidadLibre()` |
| `CP-CU01-17` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `duracionDeLaPrueba()` |
| `CP-CU01-18` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `cancelarCita()` |
| `CP-CU01-18` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `liberarHueco()` |
| `CP-CU01-19` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `cancelarCorrecta()` |
| `CP-CU01-19` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `confirmarCorrecta()` |
| `CP-CU01-19` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `listarCorrecta()` |
| `CP-CU01-19` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `listarSinCitas()` |
| `CP-CU01-19` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `solicitarCorrecta()` |
| `CP-CU01-20` | `servidor` | `ServidorCitasPacientePruebasCU01Test` | `erroresPorSockets()` |
| `CP-CU01-20` | `servidor` | `ServidorCitasPacientePruebasCU01Test` | `gestionDeCitasPorSockets()` |
| `CP-CU01-21` | `comun` | `ProtocoloCitasPacientePruebasCU01Test` | `listaDeCeroUnaYTresCitas()` |
| `CP-CU01-21` | `comun` | `ProtocoloCitasPacientePruebasCU01Test` | `respuestaConUnaCita()` |
| `CP-CU01-22` | `comun` | `ProtocoloCitasPacientePruebasCU01Test` | `caracteresEspecialesSeEscapan()` |
| `CP-CU01-22` | `comun` | `ProtocoloCitasPacientePruebasCU01Test` | `formatoDeLasCuatroPeticiones()` |
| `CP-CU01-22` | `comun` | `ProtocoloCitasPacientePruebasCU01Test` | `listarConDniNuloEscribeCampoVacio()` |
| `CP-CU01-22` | `comun` | `ProtocoloCitasPacientePruebasCU01Test` | `respuestasDeError()` |
| `CP-CU01-23` | `comun` | `CitaPacienteDTOPruebasCU01Test` | `codigoYConEstado()` |
| `CP-CU01-23` | `comun` | `CitaPacienteDTOPruebasCU01Test` | `respuestaOkYError()` |
| `CP-CU01-23` | `comun` | `CitaPacienteDTOPruebasCU01Test` | `soloLosTresEstadosActivosSonActivos()` |
| `CP-CU01-23` | `comun` | `CitaPacienteDTOPruebasCU01Test` | `textosNulosSeConvierten()` |
| `CP-CU01-24` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `consultarConCitas()` |
| `CP-CU01-24` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `consultarNormalizaElDni()` |
| `CP-CU01-24` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `consultarSinCitas()` |
| `CP-CU01-25` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `accionesPermitidasPorEstado()` |
| `CP-CU01-26` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `confirmar()` |
| `CP-CU01-27` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `solicitarCambio()` |
| `CP-CU01-28` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `cancelar()` |
| `CP-CU01-29` | `cliente` | `ServicioCitasPacienteEnMemoriaPruebasCU01Test` | `datosDeEjemplo()` |
| `CP-CU01-29` | `cliente` | `ServicioCitasPacienteEnMemoriaPruebasCU01Test` | `listar()` |
| `CP-CU01-29` | `cliente` | `ServicioCitasPacienteEnMemoriaPruebasCU01Test` | `operacionesValidas()` |
| `CP-CU01-30` | `cliente` | `ServicioCitasPacienteSocketPruebasCU01Test` | `cancelar()` |
| `CP-CU01-30` | `cliente` | `ServicioCitasPacienteSocketPruebasCU01Test` | `listar()` |
| `CP-CU01-30` | `cliente` | `ServicioCitasPacienteSocketPruebasCU01Test` | `operaciones()` |
| `CP-CU01-30` | `cliente` | `ServicioCitasPacienteSocketPruebasCU01Test` | `solicitarCambio()` |
| `CP-CU01-31` | `cliente` | `FabricaServicioCitasPacientePruebasCU01Test` | `dniDelPaciente()` |
| `CP-CU01-31` | `cliente` | `FabricaServicioCitasPacientePruebasCU01Test` | `seleccionaElServicio()` |
| `CP-CU01-32` | `cliente` | `FormatosYMensajesCitasPacientePruebasCU01Test` | `codigoFechaYHora()` |
| `CP-CU01-32` | `cliente` | `FormatosYMensajesCitasPacientePruebasCU01Test` | `mensajesDeError()` |
| `CP-CU01-32` | `cliente` | `FormatosYMensajesCitasPacientePruebasCU01Test` | `textosDeEstado()` |
| `CP-CU01-33` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `listarConDniVacio()` |
| `CP-CU01-34` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `listarConDniMalFormado()` |
| `CP-CU01-35` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `listarDePacienteInexistente()` |
| `CP-CU01-36` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `listarDePacienteDeBaja()` |
| `CP-CU01-37` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaInexistente()` |
| `CP-CU01-38` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaAjena()` |
| `CP-CU01-39` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaYaConfirmada()` |
| `CP-CU01-40` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaConCambioSolicitado()` |
| `CP-CU01-41` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaCancelada()` |
| `CP-CU01-42` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaFinalizada()` |
| `CP-CU01-43` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaQueEmpiezaAhora()` |
| `CP-CU01-44` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarCitaPasada()` |
| `CP-CU01-45` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarConPacienteDeBaja()` |
| `CP-CU01-46` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `confirmarConPeticionNula()` |
| `CP-CU01-47` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioSinFecha()` |
| `CP-CU01-48` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioAAhora()` |
| `CP-CU01-49` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioAUnMinutoAntes()` |
| `CP-CU01-50` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioAntesDeLaApertura()` |
| `CP-CU01-51` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioDespuesDelCierre()` |
| `CP-CU01-52` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioUnSabado()` |
| `CP-CU01-53` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioUnDomingo()` |
| `CP-CU01-54` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioConElFinFueraDeHorario()` |
| `CP-CU01-54` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioJustoALasVeinte()` |
| `CP-CU01-55` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioSinDisponibilidad()` |
| `CP-CU01-56` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioConMotivoDemasiadoLargo()` |
| `CP-CU01-57` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioDeCitaConCambioSolicitado()` |
| `CP-CU01-58` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioDeCitaCancelada()` |
| `CP-CU01-59` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioDeCitaFinalizada()` |
| `CP-CU01-60` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioDeCitaPasada()` |
| `CP-CU01-61` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioDeCitaAjena()` |
| `CP-CU01-62` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioDeCitaInexistente()` |
| `CP-CU01-63` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioConPacienteDeBaja()` |
| `CP-CU01-64` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `solicitarCambioConPeticionNula()` |
| `CP-CU01-64` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `unRechazoNoAlteraNada()` |
| `CP-CU01-65` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarCitaCancelada()` |
| `CP-CU01-66` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarCitaFinalizada()` |
| `CP-CU01-67` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarCitaPasada()` |
| `CP-CU01-68` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarCitaAjena()` |
| `CP-CU01-69` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarCitaInexistente()` |
| `CP-CU01-70` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarConPacienteDeBaja()` |
| `CP-CU01-71` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarCitaCuandoCu13Rechaza()` |
| `CP-CU01-71` | `servidor` | `CitaPacienteServicePruebasCU01Test` | `cancelarConPeticionNula()` |
| `CP-CU01-72` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `numeroDeArgumentosIncorrecto()` |
| `CP-CU01-73` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `idCitaNoNumerico()` |
| `CP-CU01-74` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `idCitaVacio()` |
| `CP-CU01-75` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `fechaConFormatoIncorrecto()` |
| `CP-CU01-76` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `fechaVacia()` |
| `CP-CU01-77` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `errorDeNegocio()` |
| `CP-CU01-77` | `servidor` | `OperacionesCitasPacientePruebasCU01Test` | `errorNoControlado()` |
| `CP-CU01-78` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `actualizarEstadoConDestinoNoPermitido()` |
| `CP-CU01-78` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `actualizarEstadoDeCitasNoProgramadas()` |
| `CP-CU01-79` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `disponibilidadConSolape()` |
| `CP-CU01-80` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `esquemaRechazaEstadosNoPermitidos()` |
| `CP-CU01-81` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `esquemaBorraEnCascada()` |
| `CP-CU01-81` | `servidor` | `CitaPacienteDAOPruebasCU01Test` | `esquemaExigeQueExistaLaCita()` |
| `CP-CU01-82` | `comun` | `ProtocoloCitasPacientePruebasCU01Test` | `listaConNumeroDeCitasNoValido()` |
| `CP-CU01-83` | `comun` | `ProtocoloCitasPacientePruebasCU01Test` | `citaConCamposNoValidos()` |
| `CP-CU01-84` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `consultarConDniNoValido()` |
| `CP-CU01-85` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `consultarConErroresDelServicio()` |
| `CP-CU01-86` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `accionesSobreCitasPasadasONull()` |
| `CP-CU01-87` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `confirmarNoPermitido()` |
| `CP-CU01-88` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `cancelarNoPermitido()` |
| `CP-CU01-88` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `confirmarConRespuestaDeError()` |
| `CP-CU01-89` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `solicitarCambioConFormularioNoValido()` |
| `CP-CU01-90` | `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | `solicitarCambioConErroresDelServidor()` |
| `CP-CU01-91` | `cliente` | `ServicioCitasPacienteEnMemoriaPruebasCU01Test` | `errores()` |
| `CP-CU01-92` | `cliente` | `ServicioCitasPacienteEnMemoriaPruebasCU01Test` | `estadosNoModificables()` |
| `CP-CU01-93` | `cliente` | `ServicioCitasPacienteEnMemoriaPruebasCU01Test` | `justoALasVeinte()` |
| `CP-CU01-93` | `cliente` | `ServicioCitasPacienteEnMemoriaPruebasCU01Test` | `mismoFacultativoOcupado()` |
| `CP-CU01-93` | `cliente` | `ServicioCitasPacienteEnMemoriaPruebasCU01Test` | `validacionesDeLaNuevaFecha()` |
| `CP-CU01-94` | `cliente` | `ServicioCitasPacienteSocketPruebasCU01Test` | `errorDelServidor()` |
| `CP-CU01-95` | `cliente` | `ServicioCitasPacienteSocketPruebasCU01Test` | `respuestaNoValida()` |
| `CP-CU01-96` | `cliente` | `ServicioCitasPacienteSocketPruebasCU01Test` | `cierraSinResponder()` |
| `CP-CU01-97` | `cliente` | `ServicioCitasPacienteSocketPruebasCU01Test` | `sinServidor()` |
| `CP-CU01-98` | `cliente` | `FabricaServicioCitasPacientePruebasCU01Test` | `configuracionNoValida()` |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** servicio simulado (`ServicioSimulado`) para `OperacionesCitasPaciente`, repositorio en memoria para `CitaPacienteServiceImpl`, servicio falso para `GestorCitasPacienteCliente` y servidor falso de un solo uso para `ServicioCitasPacienteSocket`. Todo en Java puro, sin Mockito.
- **Base de datos:** H2 en memoria con `MODE=MySQL` (`DEC-093`) y los mismos scripts SQL que MySQL, con la ayuda `BaseDatosCitaPaciente`.
- **Fixtures y determinismo:** `Clock.fixed` (lunes 14/12/2026 09:00) en servicio y cliente. En el test de servidor completo por sockets (`ServidorCitasPacientePruebasCU01Test`) se usa el reloj del sistema, así que las fechas se calculan a partir de hoy, en día laborable.
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire)

Resultado tras corregir el defecto `DEF-CU01-01`. En la primera ejecución fallaron 2 tests (ver 4.4).

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `CitaPacienteDTOPruebasCU01Test` | 4 | 4 | 0 | 0 | 0 | 0.017 |
| `comun` | `ProtocoloCitasPacientePruebasCU01Test` | 8 | 8 | 0 | 0 | 0 | 0.015 |
| `servidor` | `CitaPacienteDAOPruebasCU01Test` | 17 | 17 | 0 | 0 | 0 | 0.120 |
| `servidor` | `CitaPacienteServicePruebasCU01Test` | 54 | 54 | 0 | 0 | 0 | 0.047 |
| `servidor` | `OperacionesCitasPacientePruebasCU01Test` | 12 | 12 | 0 | 0 | 0 | 0.013 |
| `servidor` | `ServidorCitasPacientePruebasCU01Test` | 3 | 3 | 0 | 0 | 0 | 0.052 |
| `cliente` | `FormatosYMensajesCitasPacientePruebasCU01Test` | 3 | 3 | 0 | 0 | 0 | 0.011 |
| `cliente` | `GestorCitasPacienteClientePruebasCU01Test` | 15 | 15 | 0 | 0 | 0 | 0.028 |
| `cliente` | `FabricaServicioCitasPacientePruebasCU01Test` | 3 | 3 | 0 | 0 | 0 | 0.006 |
| `cliente` | `ServicioCitasPacienteEnMemoriaPruebasCU01Test` | 8 | 8 | 0 | 0 | 0 | 0.008 |
| `cliente` | `ServicioCitasPacienteSocketPruebasCU01Test` | 8 | 8 | 0 | 0 | 0 | 0.018 |
| **Total** | — | **135** | **135** | **0** | **0** | **0** | **0.335** |

Suites completas del proyecto en la ejecución final: `servidor` 690 tests y `cliente` 491, sin fallos; `BUILD SUCCESS`.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`). Se muestran las clases de CU01. El `jacoco:check` de los tres módulos ha dado «All coverage checks have been met».

| Módulo | Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `servidor` | `OperacionesCitasPaciente` | `8 / 10` | `80.0 %` | `100.0 %` | `97.9 %` | ✅ |
| `servidor` | `CitaPacienteDAO` | `39 / 43` | `90.7 %` | `85.3 %` | `89.6 %` | ✅ |
| `servidor` | `ICitaPacienteRepository` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `SolicitudCambioEntity` | `1 / 2` | `50.0 %` | `100.0 %` | `96.0 %` | ❌ |
| `servidor` | `CitaPacienteServiceImpl` | `48 / 56` | `85.7 %` | `94.6 %` | `92.6 %` | ✅ |
| `servidor` | `CitaEntity` | `9 / 12` | `75.0 %` | `100.0 %` | `93.1 %` | ✅ |
| `cliente` | `FormatosCitasPaciente` | `9 / 9` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `MensajesCitasPaciente` | `28 / 28` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `GestorCitasPacienteCliente` | `77 / 80` | `96.2 %` | `98.3 %` | `98.8 %` | ✅ |
| `cliente` | `FabricaServicioCitasPaciente` | `8 / 8` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `ServicioCitasPacienteSocket` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `ServicioCitasPacienteEnMemoria` | `55 / 62` | `88.7 %` | `100.0 %` | `99.3 %` | ✅ |
| `comun` | `CitaPacienteDTO` | `12 / 12` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `EstadoCitaPaciente` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `ProtocoloCitasPaciente` | `17 / 18` | `94.4 %` | `100.0 %` | `99.4 %` | ✅ |
| **Resumen clases CU01** | **`comun`** | **`29 / 30`** | **`96.7 %`** | **`100.0 %`** | **`99.5 %`** | ✅ |
| **Resumen clases CU01** | **`servidor`** | **`105 / 123`** | **`85.4 %`** | **`91.4 %`** | **`92.2 %`** | ✅ |
| **Resumen clases CU01** | **`cliente`** | **`181 / 191`** | **`94.8 %`** | **`99.4 %`** | **`99.3 %`** | ✅ |

No se han necesitado casos adicionales de caja blanca: las clases de CU01 superan el umbral con los 98 casos aprobados.

### 4.4 Defectos / No conformidades detectadas

| ID | Caso | Esperado | Obtenido | Dónde | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DEF-CU01-01` (#126) | `CP-CU01-54` (servidor) y cliente en memoria (`justoALasVeinte`, etiquetado `CP-CU01-93`, límite previsto en `CP-CU01-92`) | `FUERA_DE_HORARIO` al pedir un cambio a las 20:00 (`DEC-044`: la cita debe acabar antes de las 20:00) | La solicitud se aceptaba y la cita pasaba a `CAMBIO_SOLICITADO` | `CitaPacienteServiceImpl.dentroDeHorario` (solo miraba el inicio) y `ServicioCitasPacienteEnMemoria.dentroDeHorario` (`!hora.isAfter(CIERRE)`) | Corregido en el commit `fix(CU01)` de este PR; los dos tests pasan |

Corrección: el servidor comprueba inicio y fin con la duración de la prueba (`duracionMinutos`, 30 min por defecto) y el cliente en memoria exige empezar antes de las 20:00 (no tiene duraciones). Se añadieron `CP-CU01-54` con 19:30 (se acepta) y 19:31 (se rechaza) y la prueba de `duracionMinutos` en el DAO.

**Observación (no es un defecto):** el cliente en memoria rechaza una fecha nueva si el mismo paciente ya tiene otra cita a esa hora; el servidor solo comprueba la disponibilidad del facultativo. Queda para decidir si ambos deben comportarse igual.

**Casos manuales (ejecutados por Carla, MySQL 8.0.27 local):** `PM-CU01-01` correcto (los estados confirmada, cambio solicitado y cancelada se conservan tras reiniciar el servidor), `PM-CU01-02` correcto, `PM-CU01-03` correcto, `PM-CU01-04` correcto (mensaje de error sin cerrar la aplicación). Sin defectos nuevos.

Observación de uso, no es un defecto: el campo de hora del diálogo de cambio exige `hh:mm` con dos dígitos (`09:30`, no `9:30`), coherente con su mensaje de error.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `<modulo>/target/site/surefire.html`
- **JaCoCo:** `<modulo>/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU03: Consultar historial de pruebas</strong></summary>
 
Responsable de CU03: Álvaro Braojos Martín
- **Pruebas cruzadas (DEC-052) realizadas por:** Alberto Calvo de Mora Riballo
- **Módulos probados:** `comun`, `servidor` y `cliente` (la capa `cliente.presentacion` queda fuera, DEC-060)
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-10
- **Issue:** #153
 
---
 
## 1. Valores de prueba
 
### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU03/CU03_Consultar_historial_de_pruebas.pdf` (v0.1, 07/12/2026).
- Decisiones aplicables: DEC-039, DEC-057, DEC-059, DEC-060, DEC-064, DEC-099 a DEC-102, DEC-033, DEC-052.
- Clases bajo prueba:
  - `comun`: `ValidadorHistorial`, `ProtocoloHistorial`, `PruebaHistorial`, `DetallePruebaHistorial`.
  - `servidor`: `HistorialService`, `HistorialDAO` (con H2 en modo MySQL), `OperacionesHistorial`, integración por sockets.
  - `cliente`: `GestorHistorialCliente`, `FormatosHistorial`, `MensajesHistorial`, `ServicioHistorialSocket`, `ServicioHistorialEnMemoria`, `FabricaServicioHistorial`.
- Ya existen tests de CU03 (autor del CU). Estas pruebas cruzadas se añaden en clases nuevas `*PruebasCU03Test`, sin modificar las existentes ni el código de producción.
 
### 1.2 Variables, precondiciones, clases de equivalencia y valores límite
 
#### Operación: `consultarHistorial(dni, desde, hasta)` — flujo 6.1
 
| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos (`AVL-V`) | Clases inválidas (`CEI`) | Límites inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` | `CEV-1` DNI · `CEV-2/3/4` NIE X/Y/Z · `CEV-5` con espacios y minúsculas | — | `CEI-1` vacío · `CEI-2` en blanco · `CEI-3` null · `CEI-4` letra de control errónea · `CEI-5` NIE con prefijo W · `CEI-6` NIE con letra errónea · `CEI-7` carácter no permitido · `CEI-8` sin letra | `AVL-I1` 7 dígitos · `AVL-I2` 9 dígitos |
| Paciente | `CEV-8` registrado y activo | — | `CEI-13` no registrado · `CEI-14` de baja | — |
| `desde` / `hasta` | `CEV-6` sin límite · `CEV-7` solo una de las dos | `AVL-V1` desde = hasta · `AVL-V2` desde = día de una prueba a las 00:00 · `AVL-V3` hasta = día de una prueba a las 23:59:59 | `CEI-22` (en el protocolo) formato no ISO · `CEI-23` fecha imposible | `AVL-I3` hasta = desde − 1 día · `AVL-I21` desde excluye lo del día anterior (23:59:59) · `AVL-I22` hasta excluye lo del día siguiente (00:00) |
| Datos del paciente | `CEV-9` varias realizadas, de la más reciente a la más antigua · `CEV-10` informe FINALIZADO · `CEV-11` informe BORRADOR · `CEV-12` sin informe · `CEV-13` sin pruebas · `CEV-14` rango sin pruebas | — | `CEI-15` prueba CANCELADA · `CEI-16` pruebas de otro paciente | — |
| Orden de validación | — | — | `CEI-17` no registrado + rango invertido · `CEI-18` de baja + rango invertido (flujo 6.1: pasos 4 y 5) | — |
 
#### Operación: `consultarPrueba(dni, idPrueba)` — flujo 6.2
 
| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos (`AVL-V`) | Clases inválidas (`CEI`) | Límites inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` y paciente | las de la operación anterior | — | las de la operación anterior (`CEI-1`, `CEI-4`, `CEI-13`, `CEI-14`) | — |
| `idPrueba` / prueba | `CEV-15` propia con informe FINALIZADO · `CEV-16` con informe BORRADOR · `CEV-17` sin informe ni observaciones | — | `CEI-19` inexistente · `CEI-20` de otro paciente · `CEI-21` CANCELADA propia | `AVL-I7` id 0 · `AVL-I8` id negativo |
 
#### Operaciones del protocolo `CONSULTAR_HISTORIAL` y `OBTENER_PRUEBA_HISTORIAL` (servidor, `comun`, cliente)
 
| Variable | Clases válidas (`CEV`) | Límites válidos (`AVL-V`) | Clases inválidas (`CEI`) | Límites inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Petición del servidor | `CEV-18` correcta · `CEV-19` idPrueba con espacios | — | `CEI-22`, `CEI-23` fechas mal escritas · `CEI-24` idPrueba vacío · `CEI-25` idPrueba no numérico · `CEI-26` error del servicio | `AVL-I9/I10` consultar con 2 y 4 argumentos · `AVL-I11/I12` obtener con 1 y 3 argumentos · `AVL-I13` idPrueba de 20 dígitos |
| Respuesta | `CEV-20` n = 0 y n = 3 · `CEV-21` textos con `;` y `\` · `CEV-22` detalle con y sin informe · `CEV-23` petición con null | — | `CEI-9` n no numérico · `CEI-10` n no cuadra · `CEI-11` booleano no válido · `CEI-12` fecha y hora mal escrita | `AVL-I4` n negativo · `AVL-I5/I6` detalle con 8 y 10 campos |
| Cliente ↔ servidor | `CEV-24` fecha dd/mm/aaaa · `CEV-25` configuración · `CEV-26` formatos de pantalla | `AVL-V4` 29/02/2028 · `AVL-V5` puertos 1 y 65535 | `CEI-27` ISO · `CEI-28` sin ceros · `CEI-29` texto · `CEI-30` DNI y fechas a la vez · `CEI-31` sin conexión · `CEI-32` error de campo del servidor u otro · `CEI-33` ERROR con detalle · `CEI-34` respuesta mal formada · `CEI-35` configuración no válida | `AVL-I14` 29/02/2027 · `AVL-I15` 31/04 · `AVL-I16` día 00 · `AVL-I17` mes 13 · `AVL-I18` 31/02 · `AVL-I19/I20` puertos 0 y 65536 |
 
### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01** el paciente solo ve sus pruebas, y solo si está registrado y activo (`CEI-13`, `CEI-14`, `CEI-16`, `CEI-20`).
- **RN-02** solo pruebas REALIZADAS (`CEI-15`, `CEI-21`).
- **RN-03** el informe solo se muestra FINALIZADO (`CEV-11`, `CEV-16`).
- **RN-04** una prueba ajena, cancelada o inexistente responde igual (`CEI-19`, `CEI-20`, `CEI-21` y su comparación).
- **RN-05** el detalle no incluye incidencias ni imágenes: solo los 9 campos de DEC-101.
- **FA-01** sin pruebas (`CEV-13`, `CEV-14`) · **FA-02** DNI vacío o no válido · **FA-03** paciente no registrado o de baja · **FA-04** fecha no válida o rango invertido · **FA-05** prueba que no está en su historial · **FA-06** informe en borrador o inexistente · **FA-07** sin conexión (`CEI-31`) · **CA-08** no se pierde lo escrito (el gestor devuelve `sinConexion` y la pantalla conserva los campos).
 
---
 
## 2. Combinarlos
 
Se aplica Each Use mínimo sobre las clases y límites válidos (máximo de valores válidos de una misma variable: 5, el DNI), y cada clase o límite inválido y cada regla de negocio se prueba **aislado** con valores válidos en el resto de parámetros.
 
> Las filas marcadas con ⚠ (`CP-CU03-…`, orden «fechas antes que paciente») son casos donde, según mi lectura, el código **no hace lo que dice la especificación**. Si fallan al ejecutarse, no tocaré el código de Álvaro (DEC-052): lo documentaré como no conformidad y abriré un issue.
 
### 2.1 Casos válidos (Each Use)
 
| ID | Capa · operación | Entrada / estado | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU03-01` | comun · ValidadorHistorial.validarDni | 12345678Z | CEV-1 | sin error |
| `CP-CU03-02` | comun · ValidadorHistorial.validarDni | X1234567L | CEV-2 | sin error |
| `CP-CU03-03` | comun · ValidadorHistorial.validarDni | Y1234567X | CEV-3 | sin error |
| `CP-CU03-04` | comun · ValidadorHistorial.validarDni | Z1234567R | CEV-4 | sin error |
| `CP-CU03-05` | comun · ValidadorHistorial.validarDni | " 12345678z " | CEV-5 | sin error (se normaliza) |
| `CP-CU03-06` | comun · ValidadorHistorial.validarRango | sin fechas / solo desde / solo hasta | CEV-6, CEV-7 | sin error |
| `CP-CU03-07` | comun · ValidadorHistorial.validarRango | desde = hasta | AVL-V1 | sin error |
| `CP-CU03-08` | servidor · HistorialService.consultarHistorial | paciente activo con 3 realizadas, sin fechas | CEV-8, CEV-9 | 3 pruebas de la más reciente a la más antigua, con tipo, fecha y hora, médico e informe |
| `CP-CU03-09` | servidor · HistorialService.consultarHistorial | desde = día de una prueba a las 00:00 | AVL-V2 | incluye esa prueba |
| `CP-CU03-10` | servidor · HistorialService.consultarHistorial | hasta = día de una prueba a las 23:59:59 | AVL-V3 | incluye esa prueba |
| `CP-CU03-11` | servidor · HistorialService.consultarHistorial | desde = hasta = un día | AVL-V1 | solo las pruebas de ese día |
| `CP-CU03-12` | servidor · HistorialService.consultarHistorial | informe FINALIZADO / BORRADOR / sin informe | CEV-10, CEV-11, CEV-12 | Disponible / Pendiente / Pendiente |
| `CP-CU03-13` | servidor · HistorialService.consultarHistorial | " 12345678z " en minúsculas y con espacios | CEV-5 | el DAO recibe 12345678Z |
| `CP-CU03-14` | servidor · HistorialService.consultarHistorial | paciente sin pruebas | CEV-13 (FA-01) | lista vacía |
| `CP-CU03-15` | servidor · HistorialService.consultarHistorial | rango sin pruebas | CEV-14 (FA-01) | lista vacía |
| `CP-CU03-16` | servidor · HistorialService.consultarPrueba | prueba propia, informe FINALIZADO | CEV-15 | 9 campos: observaciones, hallazgos, conclusión y fecha del informe |
| `CP-CU03-17` | servidor · HistorialService.consultarPrueba | prueba propia, informe en BORRADOR | CEV-16 (RN-03, FA-06) | datos de la prueba; sin textos del informe; no disponible |
| `CP-CU03-18` | servidor · HistorialService.consultarPrueba | prueba propia, sin informe y sin observaciones | CEV-17 (FA-06) | datos de la prueba; textos vacíos; no disponible |
| `CP-CU03-19` | servidor · OperacionesHistorial | CONSULTAR_HISTORIAL;dni;desde;hasta correcto | CEV-18 | OK;n; 5 campos por prueba |
| `CP-CU03-20` | servidor · OperacionesHistorial | CONSULTAR_HISTORIAL sin fechas (vacías) | CEV-6 | fechas null en el servicio |
| `CP-CU03-21` | servidor · OperacionesHistorial | OBTENER_PRUEBA_HISTORIAL;dni;" 3 " | CEV-19 | OK con 9 campos (el id se recorta) |
| `CP-CU03-22` | servidor · integración (sockets + H2) | historial con rango y detalle propio | CEV-8, CEV-15 | OK por socket, mismo resultado que el servicio |
| `CP-CU03-23` | comun · ProtocoloHistorial | historial de 0 y de 3 pruebas | CEV-20 | ida y vuelta sin pérdida |
| `CP-CU03-24` | comun · ProtocoloHistorial | tipo y observaciones con ';' y '\' | CEV-21 | ida y vuelta sin pérdida |
| `CP-CU03-25` | comun · ProtocoloHistorial | detalle con y sin informe | CEV-22 | ida y vuelta; fecha de informe vacía = null |
| `CP-CU03-26` | comun · ProtocoloHistorial | petición con dni y fechas null | CEV-23 | campos vacíos, sin excepción |
| `CP-CU03-27` | cliente · FormatosHistorial.fecha | "01/10/2026", " 01/10/2026 " | CEV-24 | fecha 2026-10-01 |
| `CP-CU03-28` | cliente · FormatosHistorial.fecha | "29/02/2028" | AVL-V4 | fecha válida (bisiesto) |
| `CP-CU03-29` | cliente · FormatosHistorial.fecha | null, "", "   " | CEV-6 | sin fecha (sin límite) |
| `CP-CU03-30` | cliente · GestorHistorialCliente.consultar | DNI minúsculas con espacios, sin fechas | CEV-5, CEV-8 | servicio recibe DNI normalizado; mensaje vacío |
| `CP-CU03-31` | cliente · GestorHistorialCliente.consultar | fechas 01/10/2026 y 31/10/2026 | CEV-24 | servicio recibe las dos LocalDate |
| `CP-CU03-32` | cliente · GestorHistorialCliente.consultar | servicio devuelve lista vacía, sin y con fechas | CEV-13, CEV-14 (FA-01) | mensajes «No tienes pruebas realizadas.» y «…entre esas fechas.» |
| `CP-CU03-33` | cliente · GestorHistorialCliente.obtener | detalle con informe disponible | CEV-15 | éxito, sin aviso |
| `CP-CU03-34` | cliente · GestorHistorialCliente.obtener | detalle sin informe disponible | CEV-16, CEV-17 (FA-06, CA-04) | éxito con el aviso «El informe… todavía no está disponible…» |
| `CP-CU03-35` | cliente · ServicioHistorialSocket | consultar y obtener contra servidor simulado | CEV-18, CEV-19 | envía la petición exacta y lee lista y detalle |
| `CP-CU03-36` | cliente · FabricaServicioHistorial | modo socket por defecto / memoria / puerto 1 / puerto 65535 / DNI de paciente | CEV-25, AVL-V5 | tipo de servicio y datos de ejemplo correctos |
| `CP-CU03-37` | cliente · ServicioHistorialEnMemoria | datos de ejemplo | CEV-8, CEV-15 | mismo orden, filtro y detalle que el servidor |
| `CP-CU03-38` | cliente · FormatosHistorial / MensajesHistorial | fecha y hora, estado del informe, textos vacíos | CEV-26 | dd/MM/aaaa HH:mm · Disponible/Pendiente · «—» |
 
### 2.2 Casos inválidos y de excepción (aislados)
 
| ID | Capa · operación | Entrada / estado | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU03-39` | comun · validarDni | "" | CEI-1 | CAMPO_OBLIGATORIO en dni |
| `CP-CU03-40` | comun · validarDni | "   " | CEI-2 | CAMPO_OBLIGATORIO en dni |
| `CP-CU03-41` | comun · validarDni | null | CEI-3 | CAMPO_OBLIGATORIO en dni |
| `CP-CU03-42` | comun · validarDni | 12345678A (letra errónea) | CEI-4 | CAMPO_NO_VALIDO en dni |
| `CP-CU03-43` | comun · validarDni | 1234567L (7 dígitos) | AVL-I1 | CAMPO_NO_VALIDO en dni |
| `CP-CU03-44` | comun · validarDni | 123456789Z (9 dígitos) | AVL-I2 | CAMPO_NO_VALIDO en dni |
| `CP-CU03-45` | comun · validarDni | W1234567L (prefijo W) | CEI-5 | CAMPO_NO_VALIDO en dni |
| `CP-CU03-46` | comun · validarDni | X1234567A (NIE con letra errónea) | CEI-6 | CAMPO_NO_VALIDO en dni |
| `CP-CU03-47` | comun · validarDni | 1234-678Z (carácter no permitido) | CEI-7 | CAMPO_NO_VALIDO en dni |
| `CP-CU03-48` | comun · validarDni | 12345678 (sin letra) | CEI-8 | CAMPO_NO_VALIDO en dni |
| `CP-CU03-49` | comun · validarRango | hasta = desde − 1 día | AVL-I3 | CAMPO_NO_VALIDO en hasta |
| `CP-CU03-50` | comun · ProtocoloHistorial | n no numérico en OK;n;… | CEI-9 | IllegalArgumentException |
| `CP-CU03-51` | comun · ProtocoloHistorial | n negativo | AVL-I4 | IllegalArgumentException |
| `CP-CU03-52` | comun · ProtocoloHistorial | n no cuadra con los campos recibidos | CEI-10 | IllegalArgumentException |
| `CP-CU03-53` | comun · ProtocoloHistorial | informeDisponible distinto de true/false | CEI-11 | IllegalArgumentException |
| `CP-CU03-54` | comun · ProtocoloHistorial | fecha y hora de la prueba mal escrita | CEI-12 | IllegalArgumentException |
| `CP-CU03-55` | comun · ProtocoloHistorial | detalle con 8 campos y con 10 campos | AVL-I5, AVL-I6 | IllegalArgumentException |
| `CP-CU03-56` | servidor · consultarHistorial | DNI vacío | CEI-1 (FA-02) | CAMPO_OBLIGATORIO en dni; no consulta a CU12 ni a la BD |
| `CP-CU03-57` | servidor · consultarHistorial | DNI con letra errónea | CEI-4 (FA-02) | CAMPO_NO_VALIDO en dni; no consulta a CU12 ni a la BD |
| `CP-CU03-58` | servidor · consultarHistorial | DNI válido no registrado | CEI-13 (FA-03) | PACIENTE_NO_ENCONTRADO |
| `CP-CU03-59` | servidor · consultarHistorial | paciente de baja | CEI-14 (FA-03) | PACIENTE_DE_BAJA |
| `CP-CU03-60` | servidor · consultarHistorial | hasta anterior a desde, paciente activo | AVL-I3 (FA-04) | CAMPO_NO_VALIDO en hasta |
| `CP-CU03-61` | servidor · consultarHistorial | desde = 2026-11-01 (prueba el 31/10 a las 23:59:59) | AVL-I21 | no incluye esa prueba |
| `CP-CU03-62` | servidor · consultarHistorial | hasta = 2026-10-31 (prueba el 01/11 a las 00:00) | AVL-I22 | no incluye esa prueba |
| `CP-CU03-63` | servidor · consultarHistorial | paciente con una prueba CANCELADA | CEI-15 (RN-02) | la cancelada no aparece |
| `CP-CU03-64` | servidor · consultarHistorial | otro paciente con pruebas | CEI-16 (RN-01) | sus pruebas no aparecen |
| `CP-CU03-65` | servidor · consultarHistorial | paciente no registrado + hasta anterior a desde | CEI-17 (flujo 6.1, pasos 4-5) ⚠ | CAMPO_NO_VALIDO en hasta: la especificación valida las fechas (paso 4) antes de comprobar al paciente (paso 5) |
| `CP-CU03-66` | servidor · consultarHistorial | paciente de baja + hasta anterior a desde | CEI-18 (flujo 6.1, pasos 4-5) ⚠ | CAMPO_NO_VALIDO en hasta (mismo criterio) |
| `CP-CU03-67` | servidor · consultarPrueba | id inexistente (9999) | CEI-19 (FA-05) | PRUEBA_NO_ENCONTRADA |
| `CP-CU03-68` | servidor · consultarPrueba | id 0 | AVL-I7 | PRUEBA_NO_ENCONTRADA |
| `CP-CU03-69` | servidor · consultarPrueba | id −1 | AVL-I8 | PRUEBA_NO_ENCONTRADA |
| `CP-CU03-70` | servidor · consultarPrueba | prueba de otro paciente | CEI-20 (RN-01, RN-04) | PRUEBA_NO_ENCONTRADA |
| `CP-CU03-71` | servidor · consultarPrueba | prueba CANCELADA propia | CEI-21 (RN-02) | PRUEBA_NO_ENCONTRADA |
| `CP-CU03-72` | servidor · consultarPrueba | las tres causas anteriores comparadas | RN-04 | mismo código y mismo detalle: no se revela cuál es la causa |
| `CP-CU03-73` | servidor · consultarPrueba | paciente de baja | CEI-14 | PACIENTE_DE_BAJA |
| `CP-CU03-74` | servidor · consultarPrueba | paciente no registrado | CEI-13 | PACIENTE_NO_ENCONTRADO |
| `CP-CU03-75` | servidor · consultarPrueba | DNI vacío | CEI-1 | CAMPO_OBLIGATORIO en dni |
| `CP-CU03-76` | servidor · consultarPrueba | DNI no válido | CEI-4 | CAMPO_NO_VALIDO en dni |
| `CP-CU03-77` | servidor · OperacionesHistorial | desde = 01/10/2026 (no ISO) | CEI-22 | ERROR;CAMPO_NO_VALIDO;desde, sin llamar al servicio |
| `CP-CU03-78` | servidor · OperacionesHistorial | hasta = 2026-02-30 | CEI-23 | ERROR;CAMPO_NO_VALIDO;hasta, sin llamar al servicio |
| `CP-CU03-79` | servidor · OperacionesHistorial | CONSULTAR_HISTORIAL con 2 argumentos | AVL-I9 | ERROR;PETICION_NO_VALIDA |
| `CP-CU03-80` | servidor · OperacionesHistorial | CONSULTAR_HISTORIAL con 4 argumentos | AVL-I10 | ERROR;PETICION_NO_VALIDA |
| `CP-CU03-81` | servidor · OperacionesHistorial | OBTENER_PRUEBA_HISTORIAL con 1 y con 3 argumentos | AVL-I11, AVL-I12 | ERROR;PETICION_NO_VALIDA |
| `CP-CU03-82` | servidor · OperacionesHistorial | idPrueba vacío | CEI-24 | ERROR;CAMPO_OBLIGATORIO;idPrueba |
| `CP-CU03-83` | servidor · OperacionesHistorial | idPrueba = abc | CEI-25 | ERROR;CAMPO_NO_VALIDO;idPrueba |
| `CP-CU03-84` | servidor · OperacionesHistorial | idPrueba de 20 dígitos | AVL-I13 | ERROR;CAMPO_NO_VALIDO;idPrueba |
| `CP-CU03-85` | servidor · OperacionesHistorial | el servicio lanza error con campo / sin campo | CEI-26 | ERROR;código;campo / ERROR;código |
| `CP-CU03-86` | servidor · integración (sockets + H2) | detalle de una prueba de otro paciente | CEI-20 (RN-04) | ERROR;PRUEBA_NO_ENCONTRADA |
| `CP-CU03-87` | servidor · integración (sockets + H2) | paciente de baja | CEI-14 | ERROR;PACIENTE_DE_BAJA |
| `CP-CU03-88` | cliente · FormatosHistorial.fecha | "2026-10-01" (ISO) | CEI-27 | no es fecha válida |
| `CP-CU03-89` | cliente · FormatosHistorial.fecha | "1/10/2026" (sin ceros) | CEI-28 | no es fecha válida |
| `CP-CU03-90` | cliente · FormatosHistorial.fecha | "29/02/2027" (no bisiesto) | AVL-I14 | no es fecha válida |
| `CP-CU03-91` | cliente · FormatosHistorial.fecha | "31/04/2026" | AVL-I15 | no es fecha válida |
| `CP-CU03-92` | cliente · FormatosHistorial.fecha | "00/10/2026" | AVL-I16 | no es fecha válida |
| `CP-CU03-93` | cliente · FormatosHistorial.fecha | "01/13/2026" | AVL-I17 | no es fecha válida |
| `CP-CU03-94` | cliente · FormatosHistorial.fecha | "abc" | CEI-29 | no es fecha válida |
| `CP-CU03-95` | cliente · GestorHistorialCliente.consultar | DNI vacío o en blanco | CEI-1, CEI-2 | error en campo dni; el servicio no se llama |
| `CP-CU03-96` | cliente · GestorHistorialCliente.consultar | DNI con letra errónea | CEI-4 | error en campo dni con el formato esperado; no se llama al servicio |
| `CP-CU03-97` | cliente · GestorHistorialCliente.consultar | desde = abc | CEI-29 | error en campo desde; no se llama al servicio |
| `CP-CU03-98` | cliente · GestorHistorialCliente.consultar | hasta = 31/02/2026 | AVL-I18 | error en campo hasta; no se llama al servicio |
| `CP-CU03-99` | cliente · GestorHistorialCliente.consultar | hasta 30/09/2026 y desde 01/10/2026 | AVL-I3 | error en campo hasta; no se llama al servicio |
| `CP-CU03-100` | cliente · GestorHistorialCliente.consultar | DNI no válido y fechas no válidas a la vez | CEI-30 | se señala solo el DNI (el primero) |
| `CP-CU03-101` | cliente · GestorHistorialCliente.consultar | servicio lanza PACIENTE_NO_ENCONTRADO / PACIENTE_DE_BAJA | CEI-13, CEI-14 (FA-03) | mensaje propio de cada caso, sin campo |
| `CP-CU03-102` | cliente · GestorHistorialCliente.consultar | servicio lanza SIN_CONEXION | CEI-31 (FA-07, CA-08) | resultado sinConexion con mensaje |
| `CP-CU03-103` | cliente · GestorHistorialCliente.consultar | servicio lanza CAMPO_NO_VALIDO en desde / otro error | CEI-32 | campo señalado / mensaje genérico sin campo |
| `CP-CU03-104` | cliente · GestorHistorialCliente.obtener | servicio lanza PRUEBA_NO_ENCONTRADA | CEI-19, CEI-20, CEI-21 (RN-04) | «Esa prueba no está en tu historial.» sea cual sea la causa |
| `CP-CU03-105` | cliente · GestorHistorialCliente.obtener | DNI no válido | CEI-4 | error en campo dni; el servicio no se llama |
| `CP-CU03-106` | cliente · GestorHistorialCliente.obtener | servicio lanza SIN_CONEXION | CEI-31 (FA-07) | resultado sinConexion |
| `CP-CU03-107` | cliente · ServicioHistorialSocket | respuesta ERROR;código;detalle | CEI-33 | ExcepcionServicioHistorial con código y detalle |
| `CP-CU03-108` | cliente · ServicioHistorialSocket | respuesta mal formada y línea sin formato | CEI-34 | RESPUESTA_NO_VALIDA |
| `CP-CU03-109` | cliente · ServicioHistorialSocket | nadie escucha / el servidor cierra sin responder | CEI-31 | SIN_CONEXION |
| `CP-CU03-110` | cliente · FabricaServicioHistorial | puerto 0 y puerto 65536 | AVL-I19, AVL-I20 | IllegalArgumentException |
| `CP-CU03-111` | cliente · FabricaServicioHistorial | puerto no numérico y modo desconocido | CEI-35 | IllegalArgumentException |
| `CP-CU03-112` | cliente · ServicioHistorialEnMemoria | DNI no válido, no registrado, de baja, rango invertido, prueba ajena | CEI-4, CEI-13, CEI-14, AVL-I3, CEI-20 | mismos códigos que el servidor real |
 
### 2.3 Casos manuales
 
Se ejecutan sobre la aplicación de escritorio en modo memoria:
`mvn -pl cliente javafx:run "-Dradiodiagnostico.modo=memoria" "-Dradiodiagnostico.rol=paciente" "-Dradiodiagnostico.pantalla=historial"`
 
| ID | Pasos | Resultado esperado | Resultado obtenido |
| :--- | :--- | :--- | :--- |
| `PM-CU03-01` | Escribir `12345678Z` y pulsar «Consultar» | Tabla con 3 pruebas, la más reciente primero, con el estado del informe (Disponible/Pendiente) | Pasa |
| `PM-CU03-02` | Seleccionar la prueba con informe y pulsar «Ver detalle e informe»; repetir con la ecografía (sin informe) | Se ven observaciones, hallazgos, conclusión y fecha del informe; la ecografía muestra el aviso de informe no disponible | Pasa |
| `PM-CU03-03` | Escribir un DNI con letra errónea (`12345678A`) o la fecha `31/02/2026` y pulsar «Consultar» | Mensaje de error y el foco pasa al campo erróneo | Pasa |
| `PM-CU03-04` | Consultar `X1234567L` (sin pruebas) y después `87654321X` (de baja) | «No tienes pruebas realizadas.» y mensaje de paciente de baja | Pasa |
 
---
## 3. Escribir el test
 
### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6
 
| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU03-01` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniNominal()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-02` | `comun` | `ValidadorHistorialPruebasCU03Test` | `nieX()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-03` | `comun` | `ValidadorHistorialPruebasCU03Test` | `nieY()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-04` | `comun` | `ValidadorHistorialPruebasCU03Test` | `nieZ()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-05` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniConEspaciosYMinusculas()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-06` | `comun` | `ValidadorHistorialPruebasCU03Test` | `rangoAbierto()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-07` | `comun` | `ValidadorHistorialPruebasCU03Test` | `rangoDeUnDia()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-08` | `servidor` | `HistorialServicePruebasCU03Test` | `historialCompleto()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-09` | `servidor` | `HistorialServicePruebasCU03Test` | `desdeIncluyeLaPruebaDeLasCeroHoras()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-10` | `servidor` | `HistorialServicePruebasCU03Test` | `hastaIncluyeLaPruebaDeLasVeintitresCincuentaYNueve()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-11` | `servidor` | `HistorialServicePruebasCU03Test` | `rangoDeUnSoloDia()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-12` | `servidor` | `HistorialServicePruebasCU03Test` | `estadoDelInforme()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-13` | `servidor` | `HistorialServicePruebasCU03Test` | `dniNormalizado()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-14` | `servidor` | `HistorialServicePruebasCU03Test` | `pacienteSinPruebas()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-15` | `servidor` | `HistorialServicePruebasCU03Test` | `rangoSinPruebas()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-16` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleConInformeFinalizado()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-17` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleConInformeEnBorrador()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-18` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleSinInforme()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-19` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `consultarCorrecta()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-20` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `consultarSinFechas()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-21` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `obtenerConIdConEspacios()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-22` | `servidor` | `ServidorHistorialPruebasCU03Test` | `historialYDetallePorSocket()` | [`ServidorHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorHistorialPruebasCU03Test.java) |
| `CP-CU03-23` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `historialIdaYVuelta()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-24` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `textosConSeparadores()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-25` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `detalleIdaYVuelta()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-26` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `peticionesConNulos()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-27` | `cliente` | `FormatosHistorialPruebasCU03Test` | `fechaValida()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-28` | `cliente` | `FormatosHistorialPruebasCU03Test` | `fechaBisiesto()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-29` | `cliente` | `FormatosHistorialPruebasCU03Test` | `sinFecha()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-30` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `dniNormalizado()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-31` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `conFechas()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-32` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `listaVacia()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-33` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `detalleConInforme()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-34` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `detalleSinInforme()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-35` | `cliente` | `ServicioHistorialSocketPruebasCU03Test` | `consultarYObtener()` | [`ServicioHistorialSocketPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioHistorialSocketPruebasCU03Test.java) |
| `CP-CU03-36` | `cliente` | `FabricaServicioHistorialPruebasCU03Test` | `configuracionValida()` | [`FabricaServicioHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioHistorialPruebasCU03Test.java) |
| `CP-CU03-37` | `cliente` | `ServicioHistorialEnMemoriaPruebasCU03Test` | `datosDeEjemplo()` | [`ServicioHistorialEnMemoriaPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioHistorialEnMemoriaPruebasCU03Test.java) |
| `CP-CU03-38` | `cliente` | `FormatosHistorialPruebasCU03Test` | `formatosDePantalla()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-38` | `cliente` | `MensajesYFormatosHistorialPruebasCU03Test` | `etiquetasYMensajes()` | [`MensajesYFormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/MensajesYFormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-39` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniVacio()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-40` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniEnBlanco()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-41` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniNulo()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-42` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniLetraErronea()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-43` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniSieteDigitos()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-44` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniNueveDigitos()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-45` | `comun` | `ValidadorHistorialPruebasCU03Test` | `niePrefijoW()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-46` | `comun` | `ValidadorHistorialPruebasCU03Test` | `nieLetraErronea()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-47` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniCaracterNoPermitido()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-48` | `comun` | `ValidadorHistorialPruebasCU03Test` | `dniSinLetra()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-49` | `comun` | `ValidadorHistorialPruebasCU03Test` | `rangoInvertido()` | [`ValidadorHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorHistorialPruebasCU03Test.java) |
| `CP-CU03-50` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `nNoNumerico()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-51` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `nNegativo()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-52` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `nNoCuadra()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-53` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `booleanoNoValido()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-54` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `fechaHoraNoValida()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-55` | `comun` | `ProtocoloHistorialPruebasCU03Test` | `detalleConNumeroDeCamposIncorrecto()` | [`ProtocoloHistorialPruebasCU03Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloHistorialPruebasCU03Test.java) |
| `CP-CU03-56` | `servidor` | `HistorialServicePruebasCU03Test` | `historialDniVacio()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-57` | `servidor` | `HistorialServicePruebasCU03Test` | `historialDniNoValido()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-58` | `servidor` | `HistorialServicePruebasCU03Test` | `historialPacienteNoRegistrado()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-59` | `servidor` | `HistorialServicePruebasCU03Test` | `historialPacienteDeBaja()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-60` | `servidor` | `HistorialServicePruebasCU03Test` | `historialRangoInvertido()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-61` | `servidor` | `HistorialServicePruebasCU03Test` | `desdeExcluyeLoDelDiaAnterior()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-62` | `servidor` | `HistorialServicePruebasCU03Test` | `hastaExcluyeLoDelDiaSiguiente()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-63` | `servidor` | `HistorialServicePruebasCU03Test` | `historialSinCanceladas()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-64` | `servidor` | `HistorialServicePruebasCU03Test` | `historialSoloDelPaciente()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-65` | `servidor` | `HistorialServicePruebasCU03Test` | `noRegistradoConRangoInvertido()` _(reactivado tras la corrección de NC-CU03-01)_ | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-66` | `servidor` | `HistorialServicePruebasCU03Test` | `deBajaConRangoInvertido()` _(reactivado tras la corrección de NC-CU03-01)_ | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-67` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleInexistente()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-68` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleIdCero()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-69` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleIdNegativo()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-70` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleDeOtroPaciente()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-71` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleDePruebaCancelada()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-72` | `servidor` | `HistorialServicePruebasCU03Test` | `lasTresCausasSeVenIgual()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-73` | `servidor` | `HistorialServicePruebasCU03Test` | `detallePacienteDeBaja()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-74` | `servidor` | `HistorialServicePruebasCU03Test` | `detallePacienteNoRegistrado()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-75` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleDniVacio()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-76` | `servidor` | `HistorialServicePruebasCU03Test` | `detalleDniNoValido()` | [`HistorialServicePruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/historial/HistorialServicePruebasCU03Test.java) |
| `CP-CU03-77` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `desdeNoIso()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-78` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `hastaImposible()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-79` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `consultarConDosArgumentos()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-80` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `consultarConCuatroArgumentos()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-81` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `obtenerConArgumentosIncorrectos()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-82` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `idVacio()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-83` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `idNoNumerico()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-84` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `idDesbordado()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-85` | `servidor` | `OperacionesHistorialPruebasCU03Test` | `errorDelServicio()` | [`OperacionesHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesHistorialPruebasCU03Test.java) |
| `CP-CU03-86` | `servidor` | `ServidorHistorialPruebasCU03Test` | `detalleAjenoPorSocket()` | [`ServidorHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorHistorialPruebasCU03Test.java) |
| `CP-CU03-87` | `servidor` | `ServidorHistorialPruebasCU03Test` | `pacienteDeBajaPorSocket()` | [`ServidorHistorialPruebasCU03Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorHistorialPruebasCU03Test.java) |
| `CP-CU03-88` | `cliente` | `FormatosHistorialPruebasCU03Test` | `fechaIso()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-89` | `cliente` | `FormatosHistorialPruebasCU03Test` | `fechaSinCeros()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-90` | `cliente` | `FormatosHistorialPruebasCU03Test` | `febreroNoBisiesto()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-91` | `cliente` | `FormatosHistorialPruebasCU03Test` | `dia31DeAbril()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-92` | `cliente` | `FormatosHistorialPruebasCU03Test` | `dia0()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-93` | `cliente` | `FormatosHistorialPruebasCU03Test` | `mes13()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-94` | `cliente` | `FormatosHistorialPruebasCU03Test` | `textoLibre()` | [`FormatosHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosHistorialPruebasCU03Test.java) |
| `CP-CU03-95` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `dniVacio()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-96` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `dniLetraErronea()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-97` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `desdeNoValido()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-98` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `hastaImposible()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-99` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `rangoInvertido()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-100` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `variosErrores()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-101` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `pacienteNoEncontradoYDeBaja()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-102` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `sinConexionAlConsultar()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-103` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `errorDelServicio()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-104` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `pruebaNoEncontrada()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-105` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `obtenerDniNoValido()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-106` | `cliente` | `GestorHistorialClientePruebasCU03Test` | `obtenerSinConexion()` | [`GestorHistorialClientePruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorHistorialClientePruebasCU03Test.java) |
| `CP-CU03-107` | `cliente` | `ServicioHistorialSocketPruebasCU03Test` | `respuestaDeError()` | [`ServicioHistorialSocketPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioHistorialSocketPruebasCU03Test.java) |
| `CP-CU03-108` | `cliente` | `ServicioHistorialSocketPruebasCU03Test` | `respuestasMalFormadas()` | [`ServicioHistorialSocketPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioHistorialSocketPruebasCU03Test.java) |
| `CP-CU03-109` | `cliente` | `ServicioHistorialSocketPruebasCU03Test` | `sinConexion()` | [`ServicioHistorialSocketPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioHistorialSocketPruebasCU03Test.java) |
| `CP-CU03-110` | `cliente` | `FabricaServicioHistorialPruebasCU03Test` | `puertosFueraDeRango()` | [`FabricaServicioHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioHistorialPruebasCU03Test.java) |
| `CP-CU03-111` | `cliente` | `FabricaServicioHistorialPruebasCU03Test` | `puertoYModoNoValidos()` | [`FabricaServicioHistorialPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioHistorialPruebasCU03Test.java) |
| `CP-CU03-112` | `cliente` | `ServicioHistorialEnMemoriaPruebasCU03Test` | `errores()` | [`ServicioHistorialEnMemoriaPruebasCU03Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioHistorialEnMemoriaPruebasCU03Test.java) |
 
### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / stubs propios (Java puro, sin Mockito ni dependencias nuevas):** servicio anónimo de `IHistorialService` en `OperacionesHistorialPruebasCU03Test`; `DaoEspia extends HistorialDAO` en `HistorialServicePruebasCU03Test`; servicio anónimo de `ServicioHistorial` en `GestorHistorialClientePruebasCU03Test`; servidor falso con `ServerSocket` en `ServicioHistorialSocketPruebasCU03Test`.
- **Fixtures y determinismo:** `BaseDatosHistorialPruebasCU03` crea una base H2 en memoria (modo MySQL, DEC-093) con el esquema real y datos propios: paciente `12345678Z` con 4 pruebas (límites 2026-10-01 00:00:00 y 2026-10-31 23:59:59, informe FINALIZADO / BORRADOR / ninguno, una CANCELADA), otro paciente `X1234567L`, uno sin pruebas y otro de baja. Fechas fijas, sin depender del reloj.
- **Integración:** `ServidorHistorialPruebasCU03Test` arranca el servidor completo en un puerto libre, con la comprobación real de pacientes de CU12.
- **Un caso con dos métodos:** `CP-CU03-38` tiene dos métodos (formatos y textos de mensajes), por eso hay 113 métodos JUnit para 112 casos.
- **Exclusiones:** la capa `es.uclm.esi.iso2.cliente.presentacion` queda fuera del cálculo de cobertura (`DEC-060`).
 
---
 
## 4. Informes
 
### 4.1 Comandos ejecutados
```bash
mvn clean verify
mvn surefire-report:report-only
```
Resultado: `BUILD SUCCESS` en los cuatro módulos del reactor.
 
### 4.2 Resultados de ejecución (Maven Surefire)
 
| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `ProtocoloHistorialPruebasCU03Test` | 10 | 10 | 0 | 0 | 0 | — |
| `comun` | `ValidadorHistorialPruebasCU03Test` | 18 | 18 | 0 | 0 | 0 | — |
| `servidor` | `HistorialServicePruebasCU03Test` | 32 | 32 | 0 | 0 | 0 | — |
| `servidor` | `OperacionesHistorialPruebasCU03Test` | 12 | 12 | 0 | 0 | 0 | — |
| `servidor` | `ServidorHistorialPruebasCU03Test` | 3 | 3 | 0 | 0 | 0 | — |
| `cliente` | `FabricaServicioHistorialPruebasCU03Test` | 3 | 3 | 0 | 0 | 0 | — |
| `cliente` | `FormatosHistorialPruebasCU03Test` | 11 | 11 | 0 | 0 | 0 | — |
| `cliente` | `GestorHistorialClientePruebasCU03Test` | 17 | 17 | 0 | 0 | 0 | — |
| `cliente` | `MensajesYFormatosHistorialPruebasCU03Test` | 1 | 1 | 0 | 0 | 0 | — |
| `cliente` | `ServicioHistorialEnMemoriaPruebasCU03Test` | 2 | 2 | 0 | 0 | 0 | — |
| `cliente` | `ServicioHistorialSocketPruebasCU03Test` | 4 | 4 | 0 | 0 | 0 | — |
| **Total** | — | **113** | **113** | **0** | **0** | **0** | — |
 
Resumen por módulo (solo tests de CU03): `comun` 28 · `servidor` 47 · `cliente` 38. En la primera ejecución `CP-CU03-65` y `CP-CU03-66` estaban omitidos (`@Disabled`) por la no conformidad NC-CU03-01 (111 pasados y 2 omitidos); tras su corrección (ver 4.4) se reactivaron y los 113 métodos pasan.
 
### 4.3 Cobertura de código (JaCoCo)
 
Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`). La cobertura es la de todo el módulo, con todos sus tests.
 
| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | módulo completo | 605 / 699 | 86.6 % | — | — | ✅ |
| `servidor` | módulo completo | 848 / 941 | 90.1 % | — | — | ✅ |
| `cliente` | módulo completo | 1592 / 1945 | 81.9 % | — | — | ✅ |
 
Cobertura de ramas de cada módulo: `comun` 605 / 699 (86,6 %) ✅ · `servidor` 848 / 941 (90,1 %) ✅ · `cliente` 1592 / 1945 (81,9 %) ✅. No hizo falta añadir casos de caja blanca.
 
### 4.4 Defectos / No conformidades detectadas
 
**NC-CU03-01 — `HistorialService.consultarHistorial` comprobaba el paciente antes de validar el rango de fechas** (issue #160, a cargo de Álvaro). **Estado: corregida** en la PR #164 (fusionada en `develop`).
 
- **Casos:** `CP-CU03-65` y `CP-CU03-66`. Se entregaron con `@Disabled` para no romper el build y se han reactivado con la corrección (no se tocó el código de producción en las pruebas, DEC-052).
- **Esperado** (especificación, flujo 6.1: el paso 4 valida DNI y fechas antes del paso 5, que comprueba el paciente): con `hasta` anterior a `desde`, respuesta `CAMPO_NO_VALIDO` en `hasta`, sea cual sea el estado del paciente.
- **Obtenido (antes de la corrección):** con un DNI válido no registrado (`11111111H`) respondía `PACIENTE_NO_ENCONTRADO`; con un paciente de baja (`87654321X`), `PACIENTE_DE_BAJA`. Con un paciente activo sí respondía `CAMPO_NO_VALIDO` en `hasta`.
- **Ubicación:** `servidor/src/main/java/es/uclm/esi/iso2/servidor/historial/HistorialService.java`, método `consultarHistorial`: `pacienteActivo(dni)` se ejecutaba antes que `ValidadorHistorial.validarRango(desde, hasta)`.
- **Resolución:** ahora se validan el DNI/NIE y el rango antes de comprobar al paciente.
 
### 4.5 Rutas a los informes HTML generados
- **Surefire:** `<modulo>/target/site/surefire.html`
- **JaCoCo:** `<modulo>/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU15: Administrar listas de espera</strong></summary>

- **Caso de uso:** CU15 — Administrar listas de espera (`RF15`, actor: Personal Administrativo)
- **Responsable de las pruebas:** Carla Dacuña Fernández (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación del CU15: Óscar Carrasco Ramírez.
- **Módulos probados:** `comun` / `servidor` / `cliente`
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-10
- **Rama / issues:** `feature/pruebas-CU15` · issue de pruebas #156 · defecto #157 · issue padre #140

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU15/CU15_Administrar_listas_de_espera.pdf` (flujos 6.1 a 6.5, alternativos `FA-01` a `FA-11`, `RN-01` a `RN-10`, `CA-01` a `CA-13`).
- Decisiones aplicables: `DEC-033`, `DEC-044` (horario provisional 08:00–20:00, lunes a viernes), `DEC-052`, `DEC-059`, `DEC-060`, `DEC-093`, `DEC-096`, y las que cita la ficha del caso de uso (`DEC-117` y `DEC-122` para las agendas cerradas y las franjas de CU14). `DECISIONS.md` no tiene ninguna decisión propia de CU15.
- Estado del código: PR #148 (documentación), #150 (diagramas), #151 (cliente) y #155 (servidor), ya en `develop`. **CU15 no tenía ningún test propio**: las PR los dejan para el cruce (`DEC-096`). Los tests de otros CU no se cuentan.
- Clases bajo prueba:
  - `comun`: `ProtocoloListasEspera`, `EntradaListaEspera`, `EstadoListaEspera`, `AltaListaEsperaRequestDTO`, `FiltroListaEsperaDTO` y el resto de DTO de la lista de espera.
  - `servidor`: `ListaEsperaService`, `ListaEsperaDAO` (tabla `lista_espera`), `OperacionesListasEspera` y un test de integración por sockets con `Servidor` (conexión con CU06, CU12 y CU13).
  - `cliente`: `GestorListasEsperaCliente`, `ServicioListasEsperaEnMemoria`, `ServicioListasEsperaSocket`, `FabricaServicioListasEspera`, `FormatosListasEspera`, `MensajesListasEspera`.

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

Convenciones: el reloj de los tests de servicio y cliente es fijo (`Clock.fixed`, **miércoles 02/12/2026 10:00**). «Hueco» es un intervalo de la duración del tipo de prueba, que empieza en el inicio de una franja y avanza de `duración` en `duración`. «Ocupado» es el que se solapa con una cita `PROGRAMADA` del mismo recurso o del mismo paciente.

#### Operación: `buscarEntradas(filtro)` · `LISTAR_ESPERA` (flujo 6.1)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idTipoPrueba` | `CEV-1`: un tipo con entradas · `CEV-2`: sin filtro | — | `CEI-1`: texto no numérico (protocolo) | — |
| `prioridad` | `CEV-3`: `URGENTE`, `PREFERENTE` u `ORDINARIO` · `CEV-4`: sin filtro | — | `CEI-2`: valor desconocido (protocolo) | — |
| `estado` | `CEV-5`: `EN_ESPERA`, `ASIGNADA` o `RETIRADA` · `CEV-6`: sin filtro | — | `CEI-3`: valor desconocido (protocolo) | — |
| `dniPaciente` | `CEV-7`: DNI válido · `CEV-8`: en minúsculas y con espacios (se normaliza) · `CEV-9`: vacío o solo espacios | — | `CEI-4`: formato incorrecto (`1234`), `FA-01` | — |
| Resultado | `CEV-10`: varias entradas, ordenadas por prioridad y luego por fecha de entrada (`RN-04`) | `AVL-V1`: 0 entradas (`FA-04`) · `AVL-V2`: 1 entrada | — | — |

#### Operación: `registrarEntrada(req)` · `REGISTRAR_ESPERA` (flujo 6.2)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idSolicitud` | `CEV-11`: solicitud `PENDIENTE_DE_CITAR` de un paciente activo (`RN-02`) | — | `CEI-5`: vacío o nulo (`FA-01`) · `CEI-6`: no numérico (cliente y protocolo) · `CEI-7`: no existe · `CEI-8`: no está `PENDIENTE_DE_CITAR` · `CEI-9`: paciente de baja · `CEI-10`: paciente inexistente en CU12 (`FA-02`) | `AVL-I1`: 0 · `AVL-I2`: negativo (`-1`, `-3`) |
| Entrada previa | `CEV-12`: la solicitud no tiene entrada · `CEV-13`: solo tiene una entrada `RETIRADA` | — | `CEI-11`: ya tiene una entrada `EN_ESPERA` (`RN-03`, `FA-03`) | — |
| `prioridad` | `CEV-14`: `URGENTE` · `CEV-15`: `PREFERENTE` · `CEV-16`: `ORDINARIO` · `CEV-17`: nula (usa la de la solicitud) | — | — | — |
| `observaciones` | `CEV-18`: vacías o nulas · `CEV-19`: texto normal, con espacios por los lados (se recorta) | `AVL-V3`: 500 caracteres | — | `AVL-I3`: 501 caracteres |

#### Operación: `cambiarPrioridad(req)` · `CAMBIAR_PRIORIDAD_ESPERA` (flujo 6.3)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idEntrada` | `CEV-20`: existe y está `EN_ESPERA` (`RN-09`) | — | `CEI-12`: petición nula o id vacío · `CEI-13`: no existe · `CEI-14`: está `ASIGNADA` o `RETIRADA` · `CEI-15`: deja de estar `EN_ESPERA` justo al guardar (otro usuario) | — |
| `nuevaPrioridad` | `CEV-21`: distinta de la actual | — | `CEI-16`: igual a la actual (`FA-05`) · `CEI-17`: nula | — |
| `motivo` | `CEV-22`: texto con espacios por los lados (se recorta) | `AVL-V4`: 1 carácter · `AVL-V5`: 255 caracteres | `CEI-18`: vacío, solo espacios o nulo (`FA-05`) | `AVL-I4`: 256 caracteres |

#### Operación: `consultarHuecos(idEntrada, idRecurso, desde, hasta)` · `CONSULTAR_HUECOS_ESPERA` (flujo 6.4)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idEntrada` | `CEV-20` | — | `CEI-13`, `CEI-14` | — |
| `idRecurso` | `CEV-23`: recurso existente | — | `CEI-19`: no existe · `CEI-20`: vacío o texto no numérico (protocolo) | — |
| `desde` / `hasta` | `CEV-24`: `desde` anterior a `hasta` · `CEV-25`: varios días | `AVL-V6`: `desde` = `hasta` | `CEI-21`: nulas o vacías (`FA-01`) · `CEI-22`: mal escritas (cliente `dd/mm/aaaa`, protocolo `aaaa-mm-dd`) · `CEI-23`: `hasta` anterior a `desde` | `AVL-I5`: `hasta` = `desde` − 1 día |
| Agenda del día (CU14) | `CEV-26`: sin agenda y laborable (08:00–20:00, `DEC-044`) · `CEV-27`: agenda abierta, solo cuentan las franjas `DISPONIBLE` · `CEV-28`: franja que no es múltiplo de la duración · `CEV-29`: hoy (solo horas posteriores a «ahora») | — | `CEI-24`: sábado o domingo sin agenda (`FA-07`) · `CEI-25`: agenda `CERRADA` (0 huecos) | — |
| Citas existentes (`RN-06`) | `CEV-30`: `PROGRAMADA` del recurso · `CEV-31`: `PROGRAMADA` del paciente en otro recurso · `CEV-32`: `CANCELADA`, o de otro paciente y otro recurso (no ocupan) | — | — | — |

#### Operación: `asignarHueco(req)` · `ASIGNAR_HUECO_ESPERA` (flujo 6.4, `RN-07`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idEntrada` | `CEV-20` | — | `CEI-12`, `CEI-13`, `CEI-14` | — |
| `idRecurso` | `CEV-23` | — | `CEI-26`: nulo · `CEI-27`: no existe (cliente en memoria) | — |
| `inicio` | `CEV-33`: hueco libre, futuro y dentro de horario | — | `CEI-28`: nulo · `CEI-29`: ya pasado (`FECHA_PASADA`) · `CEI-30`: fuera de horario (21:00 o fin de semana) · `CEI-31`: fuera de las franjas de la agenda (`FUERA_DE_AGENDA`) · `CEI-32`: solape de recurso · `CEI-33`: solape de paciente (`FA-08`) | — |
| `duracionMinutos` | `CEV-34`: nula (la del tipo de prueba) · `CEV-35`: positiva | `AVL-V7`: 1 | `CEI-34`: no numérica (cliente) | `AVL-I6`: 0 · `AVL-I7`: negativa |
| Paciente y solicitud al confirmar | `CEV-36`: siguen activo y pendiente | — | `CEI-35`: el paciente se da de baja antes de confirmar · `CEI-36`: la solicitud deja de estar pendiente (`FA-09`) | — |
| Atomicidad (`RN-07`) | `CEV-37`: cita + solicitud `CITADA` + entrada `ASIGNADA` | — | `CEI-37`: la entrada deja de estar `EN_ESPERA` al guardar · `CEI-38`: el DAO falla con una excepción · `CEI-39`: falla además la cancelación compensatoria | — |

#### Operación: `retirarEntrada(req)` · `RETIRAR_ESPERA` (flujo 6.5)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idEntrada` | `CEV-20` | — | `CEI-12`, `CEI-13`, `CEI-14` (ya retirada o ya asignada), `CEI-15` | — |
| `motivo` | `CEV-22` | `AVL-V4`, `AVL-V5` | `CEI-18`: vacío, solo espacios o nulo (`FA-10`) | `AVL-I4` |
| Resultado | `CEV-38`: baja lógica: la fila se conserva como `RETIRADA`, con motivo y fecha (`RN-08`) | — | — | — |

#### Transversal: protocolo, conexión y configuración

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Mensajes del protocolo | `CEV-39`: peticiones, entradas, huecos y asignaciones bien formados | — | `CEI-40`: nº de argumentos distinto del esperado · `CEI-41`: campos de menos, de más o con valores no numéricos · `CEI-42`: operación desconocida · `CEI-43`: fallo inesperado del servicio | — |
| Servidor | `CEV-40`: responde | — | `CEI-44`: no responde, cierra la conexión o no hay servidor (`FA-11`) · `CEI-45`: respuesta que no se puede interpretar | — |
| Configuración del cliente | `CEV-41`: modo `memoria`, `socket` o sin modo | — | `CEI-46`: modo desconocido · `CEI-47`: puerto no numérico o fuera de 1–65535 | — |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-02:** solo se registra una solicitud `PENDIENTE_DE_CITAR` de un paciente activo. **RN-03:** no se duplica una entrada `EN_ESPERA` por solicitud. **RN-04:** orden por prioridad y luego por fecha de entrada. **RN-05:** el cambio de prioridad exige motivo de 1 a 255 caracteres y una prioridad distinta, y conserva la fecha de entrada.
- **RN-06:** los huecos salen de las franjas `DISPONIBLE` de las agendas abiertas, o de `DEC-044` si no hay agenda, y descuentan las citas `PROGRAMADA`. **RN-07:** la asignación es atómica (cita + solicitud `CITADA` + entrada `ASIGNADA`). **RN-08:** la retirada es lógica y lleva motivo. **RN-09:** solo se modifica una entrada `EN_ESPERA`.
- **FA-01:** campo obligatorio o con formato incorrecto. **FA-02:** solicitud inexistente, no pendiente o paciente de baja. **FA-03:** duplicado. **FA-04:** sin resultados. **FA-05:** sin motivo o misma prioridad. **FA-06:** entrada inexistente o ya resuelta. **FA-07:** sin huecos. **FA-08:** hueco ocupado, solape o fuera de agenda al confirmar. **FA-09:** paciente de baja o solicitud ya no pendiente antes de confirmar. **FA-10:** retirada sin motivo. **FA-11:** sin conexión.
- **RN-10** (una cita cancelada devuelve la solicitud a `PENDIENTE_DE_CITAR`) la implementa CU13 y no se prueba aquí.

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio combinándolos con valores válidos nominales en el resto de parámetros. Los casos `CP-CU15-46` a `49` son transversales y se identifican por el módulo donde se prueban.

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU15-01` | `buscarEntradas` | 4 entradas de distinta prioridad y fecha | sin filtro (o `null`) | `CEV-2`, `CEV-4`, `CEV-6`, `CEV-9`, `CEV-10` | Todas, ordenadas por prioridad y luego por fecha (`RN-04`) |
| `CP-CU15-02` | `buscarEntradas` | entradas de dos tipos | `idTipoPrueba` = 2 | `CEV-1` | Solo las de ese tipo |
| `CP-CU15-03` | `buscarEntradas` | entradas urgente y ordinaria | `prioridad` = `ORDINARIO` | `CEV-3` | Solo las ordinarias |
| `CP-CU15-04` | `buscarEntradas` | una entrada en cada estado | `estado` = `EN_ESPERA`, `ASIGNADA`, `RETIRADA` | `CEV-5` | Solo las de ese estado |
| `CP-CU15-05` | `buscarEntradas` | entradas de dos pacientes | DNI ` 12345678z ` | `CEV-7`, `CEV-8` | Solo las de ese paciente (DNI normalizado) |
| `CP-CU15-06` | `buscarEntradas` | entradas variadas | tipo, prioridad, estado y DNI a la vez | `CEV-1`, `CEV-3`, `CEV-5`, `CEV-7` | Solo las que cumplen todos los filtros |
| `CP-CU15-09` | `registrarEntrada` | solicitud 46 pendiente | prioridad `URGENTE` | `CEV-11`, `CEV-12`, `CEV-14` | Entrada `EN_ESPERA`, fecha del reloj, datos de la solicitud |
| `CP-CU15-10` | `registrarEntrada` | solicitud 45 pendiente (urgente) | prioridad `PREFERENTE` | `CEV-15` | Prioridad indicada, no la de la solicitud |
| `CP-CU15-11` | `registrarEntrada` | solicitud 45 pendiente | prioridad `ORDINARIO` | `CEV-16` | Prioridad indicada |
| `CP-CU15-12` | `registrarEntrada` | solicitud 47 pendiente (ordinaria) | prioridad nula, observaciones de 500 caracteres con espacios | `CEV-17`, `CEV-19`, `AVL-V3` | Prioridad de la solicitud y observaciones recortadas |
| `CP-CU15-20` | `cambiarPrioridad` | entrada `ORDINARIO` en espera | `URGENTE`, motivo de 1 carácter | `CEV-20`, `CEV-21`, `CEV-22`, `AVL-V4` | Prioridad y motivo guardados, fecha de entrada intacta (`RN-05`) |
| `CP-CU15-21` | `cambiarPrioridad` | entrada en espera | `PREFERENTE`, motivo de 255 caracteres con espacios | `AVL-V5` | Cambio aceptado, motivo recortado |
| `CP-CU15-28` | `consultarHuecos` | recurso 1, jueves 03/12/2026, citas del recurso y del paciente | tipo de 30 min | `CEV-23`, `CEV-26`..`CEV-32` | Huecos de 08:00 a 20:00 sin los ocupados; con agenda, solo franjas `DISPONIBLE`; hoy, solo futuros |
| `CP-CU15-29` | `consultarHuecos` | recurso 1, tipo de 45 min | `desde` = `hasta`; y dos días | `CEV-24`, `CEV-25`, `AVL-V6` | Huecos de uno y de dos días laborables |
| `CP-CU15-34` | `asignarHueco` | entrada en espera de la solicitud 45 | recurso 1, jueves 10:00, 45 min | `CEV-33`, `CEV-35`, `CEV-36`, `CEV-37` | Cita creada, solicitud `CITADA`, entrada `ASIGNADA` (`RN-07`) |
| `CP-CU15-35` | `asignarHueco` | entrada en espera | duración nula | `CEV-34`, `AVL-V7` | Se usa la duración del tipo de prueba; con 1 minuto también se acepta |
| `CP-CU15-43` | `retirarEntrada` | entrada en espera | motivo ` No acude `; 255 caracteres | `CEV-22`, `CEV-38`, `AVL-V5` | Entrada `RETIRADA`, motivo recortado, fecha de resolución, fila conservada (`RN-08`) |
| `CP-CU15-46` | Protocolo y operaciones de red | mensajes bien formados | las seis peticiones y sus respuestas | `CEV-39` | Ida y vuelta sin pérdida de campos; formato de cada petición |
| `CP-CU15-47` | `Servidor` por sockets con H2 | solicitudes de CU06, pacientes de CU12, citas de CU13 | registrar, listar, cambiar prioridad, consultar huecos, asignar y retirar | `CEV-40` y todas las operaciones | Estados y base de datos coherentes en cada paso |
| `CP-CU15-48` | `Servidor` tras reiniciar | entradas en espera y retirada | reinicio del servidor sobre la misma base de datos | `CEV-40` | Las entradas y sus estados se conservan |
| `CP-CU15-49` | Cliente: fábrica y servicio de ejemplo | configuración por propiedades | modo `memoria`, `socket` y sin modo | `CEV-41` | Se crea el servicio correspondiente, con host y puerto |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU15-07` | `buscarEntradas` | ninguna entrada cumple | `idTipoPrueba` = 3 | `AVL-V1`, `FA-04` | Lista vacía, sin error; el cliente muestra «No se han encontrado entradas…» |
| `CP-CU15-08` | `buscarEntradas` | — | DNI `1234` | `CEI-4`, `FA-01` | `CAMPO_NO_VALIDO` en `dniPaciente`, y el cliente ni llama al servidor |
| `CP-CU15-13` | `registrarEntrada` | — | `idSolicitud` vacío o nulo | `CEI-5` | `CAMPO_OBLIGATORIO` en `idSolicitud` |
| `CP-CU15-14` | `registrarEntrada` | — | `idSolicitud` = 0, −1, −3 o `abc` | `AVL-I1`, `AVL-I2`, `CEI-6` | `CAMPO_NO_VALIDO` en `idSolicitud` (servidor, cliente en memoria y gestor) |
| `CP-CU15-15` | `registrarEntrada` | — | solicitud 999 | `CEI-7`, `FA-02` | `SOLICITUD_NO_ENCONTRADA` |
| `CP-CU15-16` | `registrarEntrada` | solicitud `CITADA` | solicitud 48 | `CEI-8`, `RN-02` | `SOLICITUD_NO_MODIFICABLE` |
| `CP-CU15-17` | `registrarEntrada` | paciente de baja o inexistente | solicitud 49 o 60 | `CEI-9`, `CEI-10` | `PACIENTE_DE_BAJA` o `PACIENTE_NO_ENCONTRADO` en `dniPaciente`; no se guarda nada |
| `CP-CU15-18` | `registrarEntrada` | la solicitud ya está en espera | solicitud 45 otra vez | `CEI-11`, `RN-03`, `FA-03` | `ENTRADA_ESPERA_DUPLICADA` (detalle: id de solicitud); tras una retirada sí se puede volver a registrar (`CEV-13`) |
| `CP-CU15-19` | `registrarEntrada` | — | observaciones de 501 caracteres | `AVL-I3` | `CAMPO_NO_VALIDO` en `observaciones` |
| `CP-CU15-22` | `cambiarPrioridad` | entrada en espera | motivo vacío, solo espacios o nulo | `CEI-18`, `FA-05` | `CAMPO_OBLIGATORIO` en `motivo`; prioridad sin cambios |
| `CP-CU15-23` | `cambiarPrioridad` | entrada en espera | motivo de 256 caracteres | `AVL-I4` | `CAMPO_NO_VALIDO` en `motivo` |
| `CP-CU15-24` | `cambiarPrioridad` | entrada `PREFERENTE` | `PREFERENTE` | `CEI-16`, `FA-05` | `PRIORIDAD_SIN_CAMBIO` |
| `CP-CU15-25` | `cambiarPrioridad` | entrada en espera | prioridad nula; petición nula | `CEI-17`, `CEI-12` | `CAMPO_OBLIGATORIO` en `prioridad` / `idEntrada` |
| `CP-CU15-26` | cambiar, huecos, asignar y retirar | — | entrada 999 | `CEI-13`, `FA-06` | `ENTRADA_ESPERA_NO_ENCONTRADA` |
| `CP-CU15-27` | cambiar, huecos, asignar y retirar | entrada `ASIGNADA` o `RETIRADA`; o carrera con otro usuario | cualquier cambio | `CEI-14`, `CEI-15`, `RN-09`, `FA-06` | `ENTRADA_ESPERA_NO_MODIFICABLE` |
| `CP-CU15-30` | `consultarHuecos` | fin de semana sin agenda, o agenda cerrada | sábado y domingo | `CEI-24`, `CEI-25`, `FA-07` | Lista vacía, sin error |
| `CP-CU15-31` | `consultarHuecos` | — | recurso 77 | `CEI-19` | `CAMPO_NO_VALIDO` en `idRecurso` |
| `CP-CU15-32` | `consultarHuecos` | — | `desde` o `hasta` nulas o vacías | `CEI-21`, `FA-01` | `CAMPO_OBLIGATORIO` en `desde` / `hasta` |
| `CP-CU15-33` | `consultarHuecos` | — | `hasta` = `desde` − 1 día; fecha mal escrita; `31/02/2026` | `AVL-I5`, `CEI-22`, `CEI-23` | `CAMPO_NO_VALIDO` en `hasta` / `desde` |
| `CP-CU15-36` | `asignarHueco` | entrada en espera | duración 0, −1, −5, `abc`, `4.5` | `AVL-I6`, `AVL-I7`, `CEI-34` | `CAMPO_NO_VALIDO` en `duracionMinutos`; entrada sigue en espera |
| `CP-CU15-37` | `asignarHueco` | entrada en espera | `inicio` una hora antes de «ahora» | `CEI-29` | `FECHA_PASADA` en `inicio` |
| `CP-CU15-38` | `asignarHueco` | entrada en espera | 21:00; sábado 10:00 | `CEI-30` | `FUERA_DE_HORARIO` en `inicio` |
| `CP-CU15-39` | `asignarHueco` | cita `PROGRAMADA` en el recurso | `inicio` que se solapa | `CEI-32`, `FA-08` | `SOLAPE_RECURSO`; entrada sigue en espera |
| `CP-CU15-40` | `asignarHueco` | cita `PROGRAMADA` del paciente en otro recurso | `inicio` que se solapa | `CEI-33`, `FA-08` | `SOLAPE_PACIENTE`; y `FUERA_DE_AGENDA` fuera de las franjas (`CEI-31`) |
| `CP-CU15-41` | `asignarHueco` | el paciente se da de baja, o la solicitud ya no está pendiente, tras registrar | hueco libre | `CEI-35`, `CEI-36`, `FA-09` | `PACIENTE_DE_BAJA` / `SOLICITUD_NO_MODIFICABLE`; no se crea la cita |
| `CP-CU15-42` | `asignarHueco` | la entrada deja de estar en espera al guardar; el DAO falla; falla la cancelación | hueco libre | `CEI-37`, `CEI-38`, `CEI-39`, `RN-07` | Se cancela la cita creada («Conflicto concurrente en lista de espera»); error original sin cambios |
| `CP-CU15-44` | `retirarEntrada` | entrada en espera | motivo vacío, solo espacios, nulo o de 256 caracteres; petición nula | `CEI-18`, `AVL-I4`, `FA-10` | `CAMPO_OBLIGATORIO` / `CAMPO_NO_VALIDO` en `motivo`; entrada sigue en espera |
| `CP-CU15-45` | `retirarEntrada` | entrada ya retirada, ya asignada o inexistente | segunda retirada | `CEI-14`, `CEI-13`, `FA-06` | `ENTRADA_ESPERA_NO_MODIFICABLE` / `ENTRADA_ESPERA_NO_ENCONTRADA`; motivo original intacto |

*(Los casos `CP-CU15-46` a `49` incluyen también sus variantes de error: argumentos de más o de menos, operación desconocida, fallo inesperado del servicio, respuesta no interpretable, servidor que cierra o no existe (`SIN_CONEXION`, `FA-11`), modo o puerto no válidos. Aparecen en la trazabilidad con su método.)*

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

Cada fila es un método JUnit 6. Los 49 casos de diseño quedan cubiertos; un test puede cubrir varios casos cuando comparten la misma ejecución (`13..19` significa del 13 al 19).

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU15-01` | `comun` | `EntradaListaEsperaPruebasCU15Test` | `desempateYFechaNula()` | [`EntradaListaEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/EntradaListaEsperaPruebasCU15Test.java) |
| `CP-CU15-01` | `comun` | `EntradaListaEsperaPruebasCU15Test` | `normalizacion()` | [`EntradaListaEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/EntradaListaEsperaPruebasCU15Test.java) |
| `CP-CU15-01` | `comun` | `EntradaListaEsperaPruebasCU15Test` | `ordenPrioridadYFifo()` | [`EntradaListaEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/EntradaListaEsperaPruebasCU15Test.java) |
| `CP-CU15-01` | `cliente` | `FormatosYMensajesListasEsperaPruebasCU15Test` | `prioridadYEstado()` | [`FormatosYMensajesListasEsperaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-01` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `buscarOrdenado()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-01` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `listarSinFiltrosOrdenado()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-01` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `listarSinFiltros()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-01..06` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `buscar()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-02..06` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `buscar()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-02` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `catalogos()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-02..06` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `buscarConFiltros()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-02` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `filtroPorTipo()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-03` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `filtroPorPrioridad()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-04` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `filtroPorEstado()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-05` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `filtroPorDniNormalizado()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-06` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `filtrosCombinados()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-07` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `buscarSinResultados()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-07` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `listarSinResultados()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-08` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `buscarDniNoValido()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-08` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `listarDniNoValido()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-08` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `listarErrorDelServicio()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-08` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `listarFiltrosNoValidos()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-09` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `registrar()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-09` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `crearConTipoInexistente()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-09` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `crearYLeer()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-09` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarUrgente()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-09` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `registrar()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-09/12` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `registrar()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-10` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarPreferente()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-11` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarOrdinario()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-12` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `registrarSinPrioridadYObservacionesLimite()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-12` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `observacionesLimiteYVacias()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-12` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarPrioridadPorDefectoYObservacionesLimite()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-12` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `registrarSinPrioridad()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-13` | `cliente` | `FormatosYMensajesListasEsperaPruebasCU15Test` | `etiquetas()` | [`FormatosYMensajesListasEsperaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-13/14/19` | `cliente` | `FormatosYMensajesListasEsperaPruebasCU15Test` | `mensajesDeCampo()` | [`FormatosYMensajesListasEsperaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-13` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `registrarSinSolicitud()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-13` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarSinSolicitud()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-13/14` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `registrarSolicitudNoValida()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-13/19` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `registrarCamposNoValidos()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-13..19 y 31..33` | `servidor` | `ServidorListasEsperaPruebasCU15Test` | `erroresPorSockets()` | [`ServidorListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorListasEsperaPruebasCU15Test.java) |
| `CP-CU15-14` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `registrarSolicitudNoValida()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-14` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarSolicitudNoPositiva()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-14` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `registrarSolicitudNoPositiva()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-15..18, 24, 26, 27, 45` | `cliente` | `FormatosYMensajesListasEsperaPruebasCU15Test` | `mensajesPropios()` | [`FormatosYMensajesListasEsperaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-15..18` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `registrarErroresDelServidor()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-15` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarSolicitudInexistente()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-15/16/17/18` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `registrarErroresDeNegocio()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-16` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarSolicitudNoPendiente()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-17` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarPacienteDeBaja()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-17` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarPacienteInexistente()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-18` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `existeActivaPorSolicitud()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-18` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarDuplicada()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-18` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarTrasRetirada()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-18` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `registrarDuplicada()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-19` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `registrarObservacionesDemasiadoLargasYVariosErrores()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-19` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `registrarObservacionesDemasiadoLargas()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-20` | `comun` | `EntradaListaEsperaPruebasCU15Test` | `cambiarPrioridadConservaFecha()` | [`EntradaListaEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/EntradaListaEsperaPruebasCU15Test.java) |
| `CP-CU15-20/21` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `cambiarPrioridad()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-20` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `actualizarPrioridad()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-20` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `cambiarPrioridad()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-20` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `cambiarPrioridad()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-20/22/23/24/25` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `cambiarPrioridad()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-21` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `cambiarPrioridadMotivoLimite()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-22/23/25` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `cambiarPrioridadCamposNoValidos()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-22` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `cambiarPrioridadSinMotivo()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-23` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `cambiarPrioridadMotivoDemasiadoLargo()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-24/26/27` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `cambiarPrioridadErroresDelServidor()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-24` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `cambiarPrioridadSinCambio()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-24` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `cambiarPrioridadSinCambio()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-25` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `cambiarPrioridadNula()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-25/26` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `cambiarPrioridadCamposNoValidos()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-26` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `buscarPorIdInexistente()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-26` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `cambiarPrioridadEntradaInexistente()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-26` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosEntradaNoValida()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-26/27` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `entradaNoModificable()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-27` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `puedeGestionar()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-27` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `actualizarPrioridadNoModificable()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-27` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `cambiarPrioridadCarreraConOtroUsuario()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-27` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `cambiarPrioridadEntradaNoModificable()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-28` | `cliente` | `FormatosYMensajesListasEsperaPruebasCU15Test` | `fechasYCodigos()` | [`FormatosYMensajesListasEsperaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-28/29` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `consultarHuecos()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-28` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosConAgendaAbierta()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-28` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosDescuentanCitas()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-28` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosFranjaNoMultiplo()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-28` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosIgnoranCitasCanceladas()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-28` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosSoloFuturos()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-28` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `consultarHuecos()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-28/29/30` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `consultarHuecos()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-28` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `huecosSoloFuturos()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-29` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosUnDiaYVariosDias()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-30/37..42` | `cliente` | `FormatosYMensajesListasEsperaPruebasCU15Test` | `mensajesDeHuecos()` | [`FormatosYMensajesListasEsperaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-30` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosConAgendaCerrada()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-30` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosFinDeSemana()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-30` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `consultarHuecosVacio()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-31/32/33` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `consultarHuecosCamposNoValidos()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-31` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosRecursoInexistente()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-31/32` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `consultarHuecosCamposNoValidos()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-31/32/33` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `consultarHuecosCamposNoValidos()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-32` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosFechasNulas()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-32` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `consultarHuecosFechaVaciaLaResuelveElServicio()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-33` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `huecosRangoInvertido()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-34` | `comun` | `EntradaListaEsperaPruebasCU15Test` | `asignada()` | [`EntradaListaEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/EntradaListaEsperaPruebasCU15Test.java) |
| `CP-CU15-34` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `asignarHueco()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-34` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `asignarHuecoCamposObligatorios()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-34` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `marcarAsignada()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-34` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHueco()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-34` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHuecoCamposObligatoriosYEntrada()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-34` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `asignarHueco()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-34` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `asignarHueco()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-34` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `asignarHuecoCamposObligatorios()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-35/36` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `asignarHuecoDuracion()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-35` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHuecoDuracionPorDefecto()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-35` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `asignarHuecoSinDuracionYCamposNoValidos()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-35/36` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `asignarHuecoDuracion()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-36` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHuecoDuracionNoValida()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-37..42` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `asignarHuecoErroresDelServidor()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-37/38/39/40` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHuecoErroresDeCitas()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-37/38/39/40` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `asignarHuecoErroresDeCita()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-41` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHuecoPacienteDeBajaAntesDeConfirmar()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-41` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHuecoSolicitudYaNoPendiente()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-41` | `servidor` | `ServidorListasEsperaPruebasCU15Test` | `pacienteDeBajaAntesDeAsignar()` | [`ServidorListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorListasEsperaPruebasCU15Test.java) |
| `CP-CU15-42` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHuecoCompensaLaCitaSiFallaElDao()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-42` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHuecoCompensaLaCitaSiLaEntradaYaNoEsModificable()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-42` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `asignarHuecoFallaLaCompensacion()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-43` | `comun` | `EntradaListaEsperaPruebasCU15Test` | `retirada()` | [`EntradaListaEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/EntradaListaEsperaPruebasCU15Test.java) |
| `CP-CU15-43` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `retirar()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-43` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `marcarRetirada()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-43` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `retirar()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-43` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `retirarMotivoLimites()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-43` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `retirar()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-43/44` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `retirar()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |
| `CP-CU15-44` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `retirarMotivoNoValido()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-44` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `retirarSinMotivo()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-44/45` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `retirarErrores()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-45` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `retirarNoModificable()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-45` | `servidor` | `ListaEsperaDAOPruebasCU15Test` | `retirarNoModificable()` | [`ListaEsperaDAOPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaDAOPruebasCU15Test.java) |
| `CP-CU15-45` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `retirarCarreraConOtroUsuario()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-45` | `servidor` | `ListaEsperaServicePruebasCU15Test` | `retirarEntradaNoValida()` | [`ListaEsperaServicePruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/listasespera/ListaEsperaServicePruebasCU15Test.java) |
| `CP-CU15-46` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `falloInesperadoYOperacionDesconocida()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `listarConFiltros()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `servidor` | `OperacionesListasEsperaPruebasCU15Test` | `numeroDeArgumentosIncorrecto()` | [`OperacionesListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `comun` | `ProtocoloListasEsperaPruebasCU15Test` | `asignacion()` | [`ProtocoloListasEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `comun` | `ProtocoloListasEsperaPruebasCU15Test` | `entradaAsignadaYRetirada()` | [`ProtocoloListasEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `comun` | `ProtocoloListasEsperaPruebasCU15Test` | `entradaIdaYVuelta()` | [`ProtocoloListasEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `comun` | `ProtocoloListasEsperaPruebasCU15Test` | `errores()` | [`ProtocoloListasEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `comun` | `ProtocoloListasEsperaPruebasCU15Test` | `huecos()` | [`ProtocoloListasEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `comun` | `ProtocoloListasEsperaPruebasCU15Test` | `listaDeEntradas()` | [`ProtocoloListasEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `comun` | `ProtocoloListasEsperaPruebasCU15Test` | `peticiones()` | [`ProtocoloListasEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `comun` | `ProtocoloListasEsperaPruebasCU15Test` | `respuestasMalFormadas()` | [`ProtocoloListasEsperaPruebasCU15Test.java`](../blob/develop/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloListasEsperaPruebasCU15Test.java) |
| `CP-CU15-46` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `asignarHueco()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-46` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `buscar()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-46` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `cambiarPrioridad()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-46` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `consultarHuecos()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-46` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `errorDelServidor()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-46` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `errorSinDetalle()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-46` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `registrar()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-46` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `respuestaNoValida()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-46` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `retirar()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-47` | `servidor` | `ServidorListasEsperaPruebasCU15Test` | `cicloCompletoPorSockets()` | [`ServidorListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorListasEsperaPruebasCU15Test.java) |
| `CP-CU15-48` | `cliente` | `FormatosYMensajesListasEsperaPruebasCU15Test` | `mensajeGeneral()` | [`FormatosYMensajesListasEsperaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesListasEsperaPruebasCU15Test.java) |
| `CP-CU15-48` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `sinConexion()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-48` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `servidorCierraSinResponder()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-48` | `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | `sinServidor()` | [`ServicioListasEsperaSocketPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaSocketPruebasCU15Test.java) |
| `CP-CU15-48` | `servidor` | `ServidorListasEsperaPruebasCU15Test` | `reinicioConservaLasEntradas()` | [`ServidorListasEsperaPruebasCU15Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorListasEsperaPruebasCU15Test.java) |
| `CP-CU15-49` | `cliente` | `FabricaServicioListasEsperaPruebasCU15Test` | `configuracionNoValida()` | [`FabricaServicioListasEsperaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioListasEsperaPruebasCU15Test.java) |
| `CP-CU15-49` | `cliente` | `FabricaServicioListasEsperaPruebasCU15Test` | `seleccionaElServicio()` | [`FabricaServicioListasEsperaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioListasEsperaPruebasCU15Test.java) |
| `CP-CU15-49` | `cliente` | `GestorListasEsperaClientePruebasCU15Test` | `catalogosConError()` | [`GestorListasEsperaClientePruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorListasEsperaClientePruebasCU15Test.java) |
| `CP-CU15-49` | `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | `datosDeEjemplo()` | [`ServicioListasEsperaEnMemoriaPruebasCU15Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioListasEsperaEnMemoriaPruebasCU15Test.java) |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** DAO en memoria, pacientes, solicitudes, citas y agendas falsos para `ListaEsperaService`; servicio doble para `OperacionesListasEspera`; servicio doble para `GestorListasEsperaCliente`; servidor falso de un solo uso (`ServerSocket(0)`) para `ServicioListasEsperaSocket`. Todo en Java puro, sin Mockito.
- **Base de datos:** H2 en memoria con `MODE=MySQL` (`DEC-093`) y los mismos scripts SQL que MySQL para `ListaEsperaDAO` y para el servidor completo.
- **Fixtures y determinismo:** `Clock.fixed` (miércoles 02/12/2026 10:00) en servicio y cliente en memoria. En el test de servidor completo por sockets (`ServidorListasEsperaPruebasCU15Test`) se usa el reloj del sistema, así que los días se calculan a partir de hoy más 400 días, en día laborable, sin agenda de ejemplo (`DEC-044`).
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` (`PantallaListasEspera`, `FormularioEntradaEspera`, `TareaListasEspera`, JavaFX) excluida del cálculo de cobertura (`DEC-060`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire)

Resultado tras corregir el defecto `DEF-CU15-01`. En la primera ejecución falló 1 test (ver 4.4).

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `EntradaListaEsperaPruebasCU15Test` | 6 | 6 | 0 | 0 | 0 | 0.014 |
| `comun` | `ProtocoloListasEsperaPruebasCU15Test` | 8 | 8 | 0 | 0 | 0 | 0.018 |
| `servidor` | `ListaEsperaDAOPruebasCU15Test` | 13 | 13 | 0 | 0 | 0 | 0.071 |
| `servidor` | `ListaEsperaServicePruebasCU15Test` | 57 | 57 | 0 | 0 | 0 | 0.049 |
| `servidor` | `OperacionesListasEsperaPruebasCU15Test` | 20 | 20 | 0 | 0 | 0 | 0.022 |
| `servidor` | `ServidorListasEsperaPruebasCU15Test` | 4 | 4 | 0 | 0 | 0 | 0.070 |
| `cliente` | `FabricaServicioListasEsperaPruebasCU15Test` | 2 | 2 | 0 | 0 | 0 | 0.006 |
| `cliente` | `FormatosYMensajesListasEsperaPruebasCU15Test` | 7 | 7 | 0 | 0 | 0 | 0.016 |
| `cliente` | `GestorListasEsperaClientePruebasCU15Test` | 24 | 24 | 0 | 0 | 0 | 0.033 |
| `cliente` | `ServicioListasEsperaEnMemoriaPruebasCU15Test` | 16 | 16 | 0 | 0 | 0 | 0.017 |
| `cliente` | `ServicioListasEsperaSocketPruebasCU15Test` | 12 | 12 | 0 | 0 | 0 | 0.041 |
| **Total** | — | **169** | **169** | **0** | **0** | **0** | **0.357** |

`mvn verify` en local: `BUILD SUCCESS` en los cuatro módulos y `jacoco:check` cumplido.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`). Se muestran las clases de CU15 (`jacoco.csv` de cada módulo).

| Módulo | Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `AltaListaEsperaRequestDTO` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `EntradaListaEspera` | `13 / 15` | `86.7 %` | `95.5 %` | `98.0 %` | ✅ |
| `comun` | `EstadoListaEspera` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `FiltroListaEsperaDTO` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `ProtocoloListasEspera` | `38 / 46` | `82.6 %` | `93.1 %` | `94.1 %` | ✅ |
| `servidor` | `ListaEsperaDAO` | `33 / 38` | `86.8 %` | `86.8 %` | `89.4 %` | ✅ |
| `servidor` | `ListaEsperaException` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `ListaEsperaService` | `101 / 104` | `97.1 %` | `98.2 %` | `97.9 %` | ✅ |
| `servidor` | `OperacionesListasEspera` | `8 / 8` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `ExcepcionServicioListasEspera` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `FabricaServicioListasEspera` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `FormatosListasEspera` | `14 / 14` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `GestorListasEsperaCliente` | `79 / 81` | `97.5 %` | `100.0 %` | `99.5 %` | ✅ |
| `cliente` | `GestorListasEsperaCliente.Errores` | `12 / 12` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `MensajesListasEspera` | `42 / 42` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `ResultadoListaEspera` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `ServicioListasEsperaEnMemoria` | `120 / 128` | `93.8 %` | `98.9 %` | `98.7 %` | ✅ |
| `cliente` | `ServicioListasEsperaSocket` | `4 / 4` | `100.0 %` | `90.5 %` | `89.5 %` | ✅ |
| **Resumen clases CU15** | **`comun`** | **`53 / 63`** | **`84.1 %`** | **`93.8 %`** | **`95.2 %`** | ✅ |
| **Resumen clases CU15** | **`servidor`** | **`144 / 152`** | **`94.7 %`** | **`94.9 %`** | **`95.8 %`** | ✅ |
| **Resumen clases CU15** | **`cliente`** | **`275 / 285`** | **`96.5 %`** | **`98.7 %`** | **`98.3 %`** | ✅ |

No se han necesitado casos adicionales de caja blanca: las clases de CU15 superan el umbral con los 49 casos aprobados.

### 4.4 Defectos / No conformidades detectadas

| ID | Caso | Esperado | Obtenido | Dónde | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DEF-CU15-01` (#157) | `CP-CU15-14` (cliente en memoria, `registrarSolicitudNoPositiva`) | `CAMPO_NO_VALIDO` en `idSolicitud` al registrar con id 0 o negativo (`FA-01`, igual que el servidor) | `SOLICITUD_NO_ENCONTRADA` | `ServicioListasEsperaEnMemoria.registrarEntrada` (no comprobaba que el id fuese positivo) | Corregido en el commit `fix(CU15)` de este PR; el test pasa |

Corrección: se añade la comprobación `idSolicitud <= 0` antes de las demás, con el mismo código y detalle que el servidor. Impacto leve: `GestorListasEsperaCliente` ya rechaza esos valores antes de llamar al servicio, así que el usuario no lo veía.

**Observaciones (no son defectos, sin test en rojo):**
- `consultarHuecos` nunca devuelve el código `SIN_HUECOS_DISPONIBLES`: devuelve una lista vacía y el cliente muestra el mensaje «No hay huecos disponibles…» (`FA-07` se cumple en la pantalla).
- Los huecos se calculan desde el inicio de cada franja avanzando de `duración` en `duración`, así que no se ofrece tiempo libre que quede entre citas no alineadas.
- `consultarHuecos` rechaza un recurso inexistente con `CAMPO_NO_VALIDO`, un caso que la ficha no menciona.
- Por lectura del código, sin test: `FabricaServicioListasEspera.crear((Properties) null)` lanza `NullPointerException`, a diferencia de `FabricaServicioCitasPaciente`, que acepta `null`. No lo exige la ficha.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `<modulo>/target/site/surefire.html`
- **JaCoCo:** `<modulo>/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU22: Guardar estado de operaciones en curso</strong></summary>

- **Caso de uso:** CU22 — Guardar estado de operaciones en curso (autor: Alberto)
- **Probado por:** Álvaro (pruebas cruzadas, DEC-052, reparto del Acta 8)
- **Módulos probados:** `comun`, `servidor` y `cliente` (el cliente entró en develop con la PR #152).
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, DEC-033 / DEC-060)
- **Fecha:** 2026-12-10

> **Numeración:** Alberto ya usa `CP-CU22-01` a `CP-CU22-66` en sus pruebas unitarias. Para no mezclarlos, los casos de las pruebas cruzadas empiezan en **`CP-CU22-101`**.

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU22/CU22_Guardar_estado_operaciones.pdf` (flujos 6.1-6.5, FA-01..09, RN-01..10, CA-01..13)
- Decisiones: DEC-110 a DEC-116, DEC-033, DEC-052, DEC-060
- Clases bajo prueba: `ValidadorOperacionEnCurso`, `TipoOperacion`, `ProtocoloOperaciones` (comun); `OperacionEnCursoService`, `EjecutorAltaPaciente`, `EjecutorProgramarCita`, `EjecutorReprogramarCitas`, `red.OperacionesEnCurso` (servidor); `GestorOperacionesCliente`, `MensajesOperaciones`, `ServicioOperacionesEnMemoria`, `ServicioOperacionesSocket`, `FabricaServicioOperaciones` (cliente). Las pantallas JavaFX (`presentacion`) se prueban a mano (excluidas de la cobertura, DEC-060).

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación: `guardar(idUsuario, id, tipo, datos)` (flujos 6.1 y 6.2)

| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos (`AVL-V`) | Clases inválidas (`CEI`) | Límites inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idUsuario` | `CEV-1`: texto normal (`recepcion1`)<br>`CEV-2`: con espacios alrededor (`" recepcion1 "`), se recorta | `AVL-V1`: 1 carácter<br>`AVL-V2`: 20 caracteres | `CEI-1`: nulo<br>`CEI-2`: solo espacios | `AVL-I1`: 21 caracteres |
| `id` (operación) | `CEV-3`: vacío → crea una nueva<br>`CEV-4`: suya, `EN_CURSO` y sin caducar → la actualiza | `AVL-V3`: guardada hace 23 h 59 min (aún vale) | `CEI-3`: no existe<br>`CEI-4`: de otro usuario<br>`CEI-5`: `CONFIRMADA`<br>`CEI-6`: `DESCARTADA` | `AVL-I2`: guardada hace justo 24 h (caducada) |
| `tipo` | `CEV-5`: `ALTA_PACIENTE`<br>`CEV-6`: `PROGRAMAR_CITA`<br>`CEV-7`: `REPROGRAMAR_CITAS` | — | `CEI-7`: vacío<br>`CEI-8`: no existe (`ALTA`)<br>`CEI-9`: en minúsculas (`alta_paciente`)<br>`CEI-10`: distinto del guardado al actualizar (RN-08) | — |
| `datos` | `CEV-8`: un solo dato (operación a medias)<br>`CEV-9`: todos los datos del tipo<br>`CEV-10`: contenido incorrecto (DNI mal escrito, fecha pasada) (RN-03)<br>`CEV-11`: algún dato vacío (no se guarda) | `AVL-V4`: un dato de 2000 caracteres<br>`AVL-V5`: 4000 caracteres en total | `CEI-11`: sin datos<br>`CEI-12`: todos los datos vacíos<br>`CEI-13`: un dato que no es del tipo | `AVL-I3`: un dato de 2001 caracteres<br>`AVL-I4`: 4001 caracteres en total<br>`AVL-I5`: 21 datos |

#### Operaciones: `recuperar`, `listar`, `confirmar`, `descartar` (flujos 6.3-6.5)

| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos | Clases inválidas (`CEI`) | Límites inválidos |
| :--- | :--- | :--- | :--- | :--- |
| Estado de la operación | `CEV-12`: `EN_CURSO` sin caducar<br>`CEV-13`: `CONFIRMADA` o `DESCARTADA` al **recuperar** (se puede ver, RN-09) | `AVL-V3` | `CEI-5`, `CEI-6` al confirmar/descartar (RN-05)<br>`CEI-14`: otra petición la cambió a la vez (FA-08) | `AVL-I2` |
| Propietario | `CEV-14`: la operación es suya | — | `CEI-3`, `CEI-4` (RN-02: mismo error, no se revela) | — |
| Filtro `tipo` en `listar` | `CEV-15`: vacío = todos<br>`CEV-16`: un tipo concreto | — | `CEI-8` | — |
| Resultado de la operación real al confirmar | `CEV-17`: la acepta | `AVL-V6`: texto de 255 caracteres | `CEI-15`: la rechaza (p. ej. `DNI_DUPLICADO`) (RN-06) | `AVL-I6`: texto de 256 caracteres (se recorta a 255) |

#### Ejecutores (al confirmar)

| Variable | Clases válidas | Límites válidos | Clases inválidas | Límites inválidos |
| :--- | :--- | :--- | :--- | :--- |
| Lote `citas` (REPROGRAMAR_CITAS) | `CEV-18`: varias líneas correctas<br>`CEV-19`: con huecos vacíos (lo vacío no cambia)<br>`CEV-20`: con líneas en blanco entre medias | `AVL-V7`: una sola línea | `CEI-16`: una cita del lote la rechaza CU13<br>`CEI-17`: línea con 3 partes<br>`CEI-18`: línea con solo el id<br>`CEI-19`: id no numérico o fecha mal escrita<br>`CEI-20`: cita que no existe | `AVL-I7`: lote vacío |
| Datos de `PROGRAMAR_CITA` | `CEV-21`: correctos, sin duración | — | `CEI-21`: `idRecurso` no numérico<br>`CEI-22`: `inicio` mal escrito<br>`CEI-23`: CU13 la rechaza (`SOLAPE_RECURSO`) | — |
| Datos de `ALTA_PACIENTE` | `CEV-22`: correctos | — | `CEI-24`: CU12 la rechaza (`DNI_DUPLICADO`) | — |

#### Protocolo y red

| Variable | Clases válidas | Clases inválidas |
| :--- | :--- | :--- |
| Valores con caracteres especiales | `CEV-23`: `;`, `\` y saltos de línea en los datos (el lote de citas lleva saltos de línea) | — |
| Lista | `CEV-24`: con operaciones<br>`CEV-25`: vacía (`OK;0`) | — |
| Número de argumentos | `CEV-26`: el correcto | `CEI-25`: de más o de menos (`PETICION_NO_VALIDA`) |
| `id` en la petición | `CEV-27`: número | `CEI-26`: vacío en recuperar (`CAMPO_OBLIGATORIO;id`)<br>`CEI-27`: no numérico (`CAMPO_NO_VALIDO;id`) |

#### Cliente (`GestorOperacionesCliente`, servicios y fábrica)

| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos | Clases inválidas (`CEI`) | Límites inválidos |
| :--- | :--- | :--- | :--- | :--- |
| Usuario del cliente | `CEV-28`: `" recepcion1 "` (se recorta) | `AVL-V2` | `CEI-28`: nulo / vacío → no se llama al servidor | `AVL-I1` |
| Datos al guardar | `CEV-29`: forma correcta → se envían normalizados | — | `CEI-29`: sin datos → no se llama al servidor<br>`CEI-30`: dato de 2001 caracteres → no se llama | `AVL-I3` |
| Respuesta del servidor | `CEV-30`: OK (guardar, listar con y sin operaciones, recuperar, confirmar, descartar) | — | `CEI-31`: error de CU22 (`OPERACION_NO_ENCONTRADA`, `_CADUCADA`, `_NO_EN_CURSO`)<br>`CEI-32`: error de CU12/CU13 al confirmar (`DNI_DUPLICADO`, `SOLAPE_RECURSO;citas:2`)<br>`CEI-33`: respuesta mal formada (`RESPUESTA_NO_VALIDA`) | — |
| Conexión | `CEV-31`: servidor en marcha | — | `CEI-34`: nadie escucha en el puerto / cierra sin responder (FA-07) | — |
| Configuración (`FabricaServicioOperaciones`) | `CEV-32`: modo `memoria`<br>`CEV-33`: modo `socket` con host y puerto<br>`CEV-34`: sin usuario → `recepcion1` | `AVL-V8`: puerto 1 y 65535 | `CEI-35`: modo desconocido<br>`CEI-36`: puerto no numérico | `AVL-I8`: puerto 0 y 65536 |
| Confirmar en modo memoria | `CEV-35`: datos imprescindibles rellenos | — | `CEI-37`: falta uno imprescindible (p. ej. `telefono` en un alta) | — |

### 1.3 Reglas de negocio y flujos alternativos cubiertos
- **RN-01** guardar no ejecuta nada · **RN-02** cada usuario solo ve lo suyo · **RN-03** solo se valida la forma · **RN-04** caducidad de 24 h que se renueva · **RN-05** solo `EN_CURSO` se cambia/confirma/descarta · **RN-06** si la operación real falla no cambia nada · **RN-07** lote todo o nada · **RN-08** no cambia de tipo · **RN-09** no se borra nada
- **FA-01** a **FA-08** con pruebas automáticas (FA-07 en el cliente). **FA-09** y **CA-11** dependen de la pantalla JavaFX: se prueban a mano (apartado 2.4).

---

## 2. Combinarlos

### 2.1 Casos válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU22-101` | `OperacionEnCursoService.guardar` | — | `recepcion1`, id vacío, `ALTA_PACIENTE`, solo `dni=12345678Z` | `CEV-1`, `CEV-3`, `CEV-5`, `CEV-8`, RN-01 | `EN_CURSO`, caduca a las 24 h; el ejecutor **no** se llama |
| `CP-CU22-102` | `guardar` | — | 20 caracteres, id vacío, `PROGRAMAR_CITA`, los 5 datos | `AVL-V2`, `CEV-6`, `CEV-9` | `EN_CURSO` con los 5 datos |
| `CP-CU22-103` | `guardar` | — | `" recepcion1 "`, id vacío, `REPROGRAMAR_CITAS`, lote de 2 líneas | `CEV-2`, `CEV-7` | Se guarda con usuario `recepcion1` (recortado) |
| `CP-CU22-104` | `guardar` | — | `r` (1 carácter), `ALTA_PACIENTE`, `dni=1234`, `fechaNacimiento=1800-01-01` | `AVL-V1`, `CEV-10`, RN-03 | Se guarda (no se valida el contenido) |
| `CP-CU22-105` | `guardar` | — | `ALTA_PACIENTE`, `dni=12345678Z`, `nombre="  "` | `CEV-11` | Se guarda solo `dni`; `nombre` no aparece |
| `CP-CU22-106` | `guardar` | — | `ALTA_PACIENTE`, `direccion` de 2000 caracteres | `AVL-V4` | Se guarda |
| `CP-CU22-107` | `guardar` | — | `ALTA_PACIENTE`, `nombre` y `apellidos` de 2000 cada uno | `AVL-V5` | Se guarda |
| `CP-CU22-108` | `guardar` (actualizar) | Suya, `EN_CURSO`, guardada hace 23 h 59 min | mismo id y tipo, datos nuevos | `CEV-4`, `AVL-V3`, RN-04, CA-02 | Mismo id, datos sustituidos, caducidad renovada (+24 h desde ahora); sigue habiendo 1 sola |
| `CP-CU22-109` | `recuperar` | Suya, `EN_CURSO` | su id | `CEV-12`, `CEV-14`, CA-03 | Devuelve todos sus datos |
| `CP-CU22-110` | `recuperar` | Suya, `CONFIRMADA` hace más de 24 h | su id | `CEV-13`, RN-09 | Se puede ver, con su resultado |
| `CP-CU22-111` | `listar` | 3 suyas en curso (guardadas a horas distintas), 1 confirmada, 1 descartada, 1 caducada y 1 de otro usuario | tipo vacío | `CEV-15`, RN-02, RN-04, RN-09 | Solo las 3 en curso, de la más reciente a la más antigua |
| `CP-CU22-112` | `listar` | Las mismas | `PROGRAMAR_CITA` | `CEV-16` | Solo las de ese tipo |
| `CP-CU22-113` | `confirmar` | Suya, `EN_CURSO`, ejecutor acepta | su id | `CEV-17`, CA-05 | `CONFIRMADA` con el texto del ejecutor; el ejecutor se llama 1 vez con los datos guardados |
| `CP-CU22-114` | `confirmar` | Ejecutor devuelve un texto de 256 caracteres | su id | `AVL-V6` / `AVL-I6` | El resultado guardado tiene 255 caracteres |
| `CP-CU22-115` | `descartar` | Suya, `EN_CURSO` | su id | CA-10 | `DESCARTADA`; ya no sale en la lista |
| `CP-CU22-116` | `EjecutorReprogramarCitas` | 3 citas existentes | 3 líneas, una con huecos vacíos y una línea en blanco en medio | `CEV-18`, `CEV-19`, `CEV-20` | «3 citas reprogramadas»; lo vacío no cambia |
| `CP-CU22-117` | `EjecutorReprogramarCitas` | 1 cita | 1 línea | `AVL-V7` | «1 cita reprogramada» |
| `CP-CU22-118` | `EjecutorProgramarCita` | — | datos correctos sin duración | `CEV-21` | «Cita N programada»; duración nula pasa a CU13 |
| `CP-CU22-119` | `EjecutorAltaPaciente` | — | 9 datos correctos | `CEV-22` | «Paciente 12345678Z dado de alta» |
| `CP-CU22-120` | `ProtocoloOperaciones` | — | operación con `;`, `\` y saltos de línea en los datos | `CEV-23` | Petición y respuesta se leen igual al otro lado (ida y vuelta) |
| `CP-CU22-121` | `ProtocoloOperaciones` / `TipoOperacion.resumir` | — | lista con un alta, una cita y un lote de 3 líneas; y lista vacía | `CEV-24`, `CEV-25` | Resúmenes «12345678Z Ana López», «12345678Z 2026-12-10T09:30», «3 citas»; lista vacía = `OK;0` |
| `CP-CU22-122` | `red.OperacionesEnCurso` | Servicio real con DAO en memoria | `GUARDAR_OPERACION` y luego `RECUPERAR_OPERACION` por el socket lógico | `CEV-26`, `CEV-27` | `OK;…` con la misma operación |

### 2.2 Casos inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada (resto válidos) | Prueba | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU22-123` | `guardar` | — | usuario nulo | `CEI-1` | `CAMPO_OBLIGATORIO;idUsuario` |
| `CP-CU22-124` | `guardar` | — | usuario `"   "` | `CEI-2` | `CAMPO_OBLIGATORIO;idUsuario` |
| `CP-CU22-125` | `guardar` | — | usuario de 21 caracteres | `AVL-I1` | `CAMPO_NO_VALIDO;idUsuario` |
| `CP-CU22-126` | `guardar` | — | tipo vacío | `CEI-7` | `CAMPO_OBLIGATORIO;tipo` |
| `CP-CU22-127` | `guardar` | — | tipo `ALTA` | `CEI-8` | `CAMPO_NO_VALIDO;tipo` |
| `CP-CU22-128` | `guardar` | — | tipo `alta_paciente` | `CEI-9` | `CAMPO_NO_VALIDO;tipo` |
| `CP-CU22-129` | `guardar` | — | sin datos | `CEI-11`, FA-01 | `CAMPO_OBLIGATORIO;datos` |
| `CP-CU22-130` | `guardar` | — | todos los datos vacíos | `CEI-12`, FA-01 | `CAMPO_OBLIGATORIO;datos` |
| `CP-CU22-131` | `guardar` | — | `ALTA_PACIENTE` con dato `citas` | `CEI-13`, FA-01 | `CAMPO_NO_VALIDO;citas` |
| `CP-CU22-132` | `guardar` | — | un dato de 2001 caracteres | `AVL-I3` | `CAMPO_NO_VALIDO;<ese dato>` |
| `CP-CU22-133` | `guardar` | — | 4001 caracteres en total | `AVL-I4` | `CAMPO_NO_VALIDO;datos` |
| `CP-CU22-134` | `ValidadorOperacionEnCurso.validarDatos` | — | 21 datos | `AVL-I5` | `CAMPO_NO_VALIDO;datos` |
| `CP-CU22-135` | `guardar` (actualizar) | No existe | id 999 | `CEI-3`, FA-02 | `OPERACION_NO_ENCONTRADA` |
| `CP-CU22-136` | `guardar` (actualizar) | Es de `recepcion2` | su id | `CEI-4`, FA-02, RN-02 | `OPERACION_NO_ENCONTRADA` (no se cambia nada) |
| `CP-CU22-137` | `guardar` (actualizar) | Guardada hace justo 24 h | su id | `AVL-I2`, FA-03 | `OPERACION_CADUCADA` |
| `CP-CU22-138` | `guardar` (actualizar) | `CONFIRMADA` | su id | `CEI-5`, FA-04 | `OPERACION_NO_EN_CURSO` |
| `CP-CU22-139` | `guardar` (actualizar) | `EN_CURSO` de tipo `ALTA_PACIENTE` | tipo `PROGRAMAR_CITA` | `CEI-10`, RN-08 | `CAMPO_NO_VALIDO;tipo` |
| `CP-CU22-140` | `recuperar` | Guardada hace justo 24 h | su id | `AVL-I2`, RN-04 | `OPERACION_CADUCADA` |
| `CP-CU22-141` | `recuperar` | Es de otro usuario / no existe | su id / 999 | `CEI-4`, `CEI-3` | `OPERACION_NO_ENCONTRADA` en los dos (mismo error) |
| `CP-CU22-142` | `listar` | — | tipo `ALTA` | `CEI-8` | `CAMPO_NO_VALIDO;tipo` |
| `CP-CU22-143` | `confirmar` | Ejecutor rechaza con `DNI_DUPLICADO;dni` | su id | `CEI-15`, FA-05, RN-06 | Mismo error; sigue `EN_CURSO` con sus datos y su caducidad |
| `CP-CU22-144` | `confirmar` dos veces | Primera vez bien | su id | `CEI-5`, RN-05, CA-07 | La 2.ª: `OPERACION_NO_EN_CURSO`; el ejecutor solo se llamó 1 vez |
| `CP-CU22-145` | `confirmar` | Guardada hace justo 24 h | su id | `AVL-I2`, CA-08 | `OPERACION_CADUCADA`; el ejecutor **no** se llama |
| `CP-CU22-146` | `confirmar` | Es de otro usuario | su id | `CEI-4`, CA-09 | `OPERACION_NO_ENCONTRADA`; el ejecutor no se llama |
| `CP-CU22-147` | `confirmar` | Otra petición se adelantó (la actualización no se aplica) | su id | `CEI-14`, FA-08 | `OPERACION_NO_EN_CURSO` |
| `CP-CU22-148` | `descartar` | Ya `DESCARTADA` | su id | `CEI-6`, RN-05 | `OPERACION_NO_EN_CURSO` |
| `CP-CU22-149` | `confirmar` | `DESCARTADA` | su id | `CEI-6`, CA-10 | `OPERACION_NO_EN_CURSO`; el ejecutor no se llama |
| `CP-CU22-150` | `EjecutorReprogramarCitas` | 3 citas; CU13 rechaza la 2.ª (`SOLAPE_RECURSO`) | 3 líneas | `CEI-16`, RN-07, CA-06 | Error `SOLAPE_RECURSO;citas:2`; la 1.ª vuelve a su recurso, inicio y duración; la 3.ª no se toca |
| `CP-CU22-151` | `EjecutorReprogramarCitas` | 2 citas | línea 2 con 3 partes | `CEI-17` | `CAMPO_NO_VALIDO;citas:2`; no se toca ninguna cita |
| `CP-CU22-152` | `EjecutorReprogramarCitas` | — | línea `15,,,` | `CEI-18` | `CAMPO_OBLIGATORIO;citas:1` |
| `CP-CU22-153` | `EjecutorReprogramarCitas` | — | `x,2,2026-12-10T09:30,20` y `15,2,10/12/2026,20` | `CEI-19` | `CAMPO_NO_VALIDO;citas:1` en los dos |
| `CP-CU22-154` | `EjecutorReprogramarCitas` | La cita de la línea 1 no existe | 1 línea | `CEI-20` | Código de CU13 (`CITA_NO_ENCONTRADA`) con `citas:1` |
| `CP-CU22-155` | `EjecutorReprogramarCitas` | — | `citas` vacío o solo líneas en blanco | `AVL-I7` | `CAMPO_OBLIGATORIO;citas` |
| `CP-CU22-156` | `EjecutorProgramarCita` | — | `idRecurso=dos` / `inicio=10/12/2026 9:30` | `CEI-21`, `CEI-22` | `CAMPO_NO_VALIDO;idRecurso` / `CAMPO_NO_VALIDO;inicio`; CU13 no se llama |
| `CP-CU22-157` | `EjecutorProgramarCita` | CU13 responde `SOLAPE_RECURSO;idRecurso` | datos correctos | `CEI-23` | Mismo código y detalle |
| `CP-CU22-158` | `EjecutorAltaPaciente` | CU12 responde `DNI_DUPLICADO` en `dni` | 9 datos | `CEI-24` | `DNI_DUPLICADO;dni` |
| `CP-CU22-159` | `red.OperacionesEnCurso` | — | `RECUPERAR_OPERACION;recepcion1` (falta el id) y con un argumento de más | `CEI-25` | `ERROR;PETICION_NO_VALIDA` |
| `CP-CU22-160` | `red.OperacionesEnCurso` | — | `RECUPERAR_OPERACION;recepcion1;` y `…;abc` | `CEI-26`, `CEI-27` | `ERROR;CAMPO_OBLIGATORIO;id` / `ERROR;CAMPO_NO_VALIDO;id` |

### 2.3 Cliente (casos automáticos)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU22-161` | `GestorOperacionesCliente.guardar` | Servicio en memoria | usuario `" recepcion1 "`, id nulo, `ALTA_PACIENTE`, `dni=12345678Z` | `CEV-28`, `CEV-29`, `CEV-30` | Éxito, mensaje «Operación guardada…24 horas», `idUsuario()` = `recepcion1` |
| `CP-CU22-162` | `GestorOperacionesCliente.listar` | Sin operaciones / con 2 | tipo nulo | `CEV-30`, `CEV-25` | Vacía: éxito con «No tienes operaciones guardadas.»; con 2: éxito y mensaje vacío |
| `CP-CU22-163` | `recuperar`, `confirmar`, `descartar` | Operación suya en curso | su id | `CEV-30`, CA-03, CA-05, CA-10 | Éxito; al confirmar el mensaje es el resultado de la operación; al descartar «Operación descartada.» |
| `CP-CU22-164` | `ServicioOperacionesSocket` + `GestorOperacionesCliente` | Servidor de prueba que responde `OK` | guardar y listar | `CEV-31`, CA-12 | La petición sale con el protocolo de DEC-114 y la respuesta se lee bien |
| `CP-CU22-165` | `FabricaServicioOperaciones.crear` / `usuario` | — | modo `memoria`; modo `socket` con puerto 1 y 65535; sin usuario | `CEV-32`, `CEV-33`, `CEV-34`, `AVL-V8` | Servicio en memoria / socket con ese host y puerto / usuario `recepcion1` |
| `CP-CU22-166` | `GestorOperacionesCliente` (todas las operaciones) | Servicio que cuenta llamadas | usuario nulo y usuario vacío | `CEI-28` | Error «Falta el dato obligatorio «Usuario».», campo `idUsuario`; el servicio **no** se llama |
| `CP-CU22-167` | `GestorOperacionesCliente.guardar` | Servicio que cuenta llamadas | usuario de 21 caracteres | `AVL-I1` | Error «El dato «Usuario» no es válido…20 caracteres.»; no se llama |
| `CP-CU22-168` | `GestorOperacionesCliente.guardar` | Servicio que cuenta llamadas | sin datos | `CEI-29`, FA-01 | «No hay ningún dato que guardar: rellena al menos uno.», campo `datos`; no se llama |
| `CP-CU22-169` | `GestorOperacionesCliente.guardar` | Servicio que cuenta llamadas | `direccion` de 2001 caracteres | `CEI-30`, `AVL-I3` | Error en «Dirección» (campo `direccion`); no se llama |
| `CP-CU22-170` | `GestorOperacionesCliente.recuperar` | Operación de otro usuario | su id | `CEI-31`, FA-02 | «Esa operación guardada no existe o no es tuya.», sin campo |
| `CP-CU22-171` | `GestorOperacionesCliente.confirmar` | Guardada hace 24 h (reloj fijo) | su id | `CEI-31`, FA-03 | «Esa operación ha caducado…» |
| `CP-CU22-172` | `GestorOperacionesCliente.descartar` | Ya confirmada | su id | `CEI-31`, FA-04 | «Esa operación ya se ha confirmado o descartado…» |
| `CP-CU22-173` | `GestorOperacionesCliente.confirmar` | El servicio responde `DNI_DUPLICADO;dni` | su id | `CEI-32`, FA-05 | «Ya existe un paciente con ese DNI/NIE.», campo `dni` |
| `CP-CU22-174` | `GestorOperacionesCliente.confirmar` | El servicio responde `SOLAPE_RECURSO;citas:2` | su id | `CEI-32`, RN-07 | Mensaje que empieza por «Línea 2: », campo `citas` |
| `CP-CU22-175` | `MensajesOperaciones.campoAfectado` | — | `FECHA_PASADA` sin detalle, `TARJETA_DUPLICADA` sin detalle, `OPERACION_CADUCADA` | `CEI-32` | `inicio`, `tarjetaSanitaria` y `null` |
| `CP-CU22-176` | `ServicioOperacionesSocket` + `GestorOperacionesCliente` | Nadie escucha en el puerto | guardar | `CEI-34`, FA-07 | `sinConexion` = true, éxito = false, «No hay conexión con el servidor…» |
| `CP-CU22-177` | `ServicioOperacionesSocket` | El servidor cierra sin responder | recuperar | `CEI-34`, FA-07 | `SIN_CONEXION` |
| `CP-CU22-178` | `ServicioOperacionesSocket` | El servidor responde `HOLA` / `OK;x` en una lista | recuperar / listar | `CEI-33` | `RESPUESTA_NO_VALIDA` |
| `CP-CU22-179` | `FabricaServicioOperaciones.crear` | — | modo `nube`; puerto `abc`; puerto 0; puerto 65536 | `CEI-35`, `CEI-36`, `AVL-I8` | `IllegalArgumentException` en los cuatro |
| `CP-CU22-180` | `ServicioOperacionesEnMemoria.confirmar` | Alta guardada sin `telefono` | su id | `CEI-37` | `CAMPO_OBLIGATORIO;telefono`; sigue `EN_CURSO` |

### 2.4 Casos manuales (pantalla JavaFX)

Se ejecutan con `cd cliente; mvn javafx:run "-Dradiodiagnostico.modo=memoria" "-Dradiodiagnostico.rol=administrativo"` (PM-02 con `"-Dradiodiagnostico.modo=socket"` y sin arrancar el servidor), en la pestaña «Operaciones guardadas (CU22)».

| ID | Qué se hace | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- |
| `PM-CU22-01` | Empezar un formulario nuevo sin guardarlo y pulsar «Descartar» | FA-09 | Solo se limpia el formulario; no aparece ningún error ni cambia la lista |
| `PM-CU22-02` | Modo `socket` sin servidor: escribir datos y pulsar «Guardar» | FA-07, CA-11 | Mensaje de falta de conexión; lo escrito sigue en el formulario |
| `PM-CU22-03` | Confirmar un alta a la que le falta el teléfono (modo memoria) | CA-11, FA-05 | Mensaje de error, se señala el campo y lo escrito no se pierde |

**Total: 80 casos automáticos** (27 válidos y 53 inválidos o de excepción) **+ 3 manuales**.

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU22-101` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `guardarNueva()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-102` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `usuarioLimiteYTodosLosDatos()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-103` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `usuarioRecortado()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-104` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `contenidoNoSeValida()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-105` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `datoVacioNoSeGuarda()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-106` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `datoDe2000()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-107` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `total4000()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-108` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `actualizarRenuevaCaducidad()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-109` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `recuperarPropia()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-110` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `recuperarConfirmadaAntigua()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-111` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `listarTodas()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-112` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `listarPorTipo()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-113` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `confirmar()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-114` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `resultadoRecortado()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-115` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `descartar()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-116` | `servidor` | `EjecutoresPruebasCU22Test` | `loteCorrecto()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-117` | `servidor` | `EjecutoresPruebasCU22Test` | `loteDeUnaLinea()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-118` | `servidor` | `EjecutoresPruebasCU22Test` | `programarCita()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-119` | `servidor` | `EjecutoresPruebasCU22Test` | `altaPaciente()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-120` | `comun` | `ProtocoloOperacionesPruebasCU22Test` | `caracteresEspeciales()` | [`ProtocoloOperacionesPruebasCU22Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloOperacionesPruebasCU22Test.java) |
| `CP-CU22-121` | `comun` | `ProtocoloOperacionesPruebasCU22Test` | `listaYResumenes()` | [`ProtocoloOperacionesPruebasCU22Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloOperacionesPruebasCU22Test.java) |
| `CP-CU22-122` | `servidor` | `OperacionesEnCursoPruebasCU22Test` | `guardarYRecuperar()` | [`OperacionesEnCursoPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEnCursoPruebasCU22Test.java) |
| `CP-CU22-123` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `usuarioNulo()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-124` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `usuarioEnBlanco()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-125` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `usuarioLargo()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-126` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `tipoVacio()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-127` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `tipoInexistente()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-128` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `tipoMinusculas()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-129` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `sinDatos()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-130` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `datosTodosVacios()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-131` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `datoDeOtroTipo()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-132` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `datoDe2001()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-133` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `total4001()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-134` | `comun` | `ValidadorOperacionEnCursoPruebasCU22Test` | `veintiunDatos()` | [`ValidadorOperacionEnCursoPruebasCU22Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorOperacionEnCursoPruebasCU22Test.java) |
| `CP-CU22-135` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `actualizarInexistente()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-136` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `actualizarAjena()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-137` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `actualizarCaducada()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-138` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `actualizarConfirmada()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-139` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `actualizarCambiandoTipo()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-140` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `recuperarCaducada()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-141` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `recuperarAjenaOInexistente()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-142` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `listarTipoInexistente()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-143` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `confirmarFalla()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-144` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `confirmarDosVeces()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-145` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `confirmarCaducada()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-146` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `confirmarAjena()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-147` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `confirmarConCambioSimultaneo()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-148` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `descartarDosVeces()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-149` | `servidor` | `OperacionEnCursoServicePruebasCU22Test` | `confirmarDescartada()` | [`OperacionEnCursoServicePruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/OperacionEnCursoServicePruebasCU22Test.java) |
| `CP-CU22-150` | `servidor` | `EjecutoresPruebasCU22Test` | `loteSeDeshace()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-151` | `servidor` | `EjecutoresPruebasCU22Test` | `lineaConTresPartes()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-152` | `servidor` | `EjecutoresPruebasCU22Test` | `lineaSoloId()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-153` | `servidor` | `EjecutoresPruebasCU22Test` | `lineaMalEscrita()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-154` | `servidor` | `EjecutoresPruebasCU22Test` | `citaInexistente()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-155` | `servidor` | `EjecutoresPruebasCU22Test` | `loteVacio()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-156` | `servidor` | `EjecutoresPruebasCU22Test` | `programarDatosMalEscritos()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-157` | `servidor` | `EjecutoresPruebasCU22Test` | `programarRechazada()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-158` | `servidor` | `EjecutoresPruebasCU22Test` | `altaRechazada()` | [`EjecutoresPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/operaciones/EjecutoresPruebasCU22Test.java) |
| `CP-CU22-159` | `servidor` | `OperacionesEnCursoPruebasCU22Test` | `numeroDeArgumentos()` | [`OperacionesEnCursoPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEnCursoPruebasCU22Test.java) |
| `CP-CU22-160` | `servidor` | `OperacionesEnCursoPruebasCU22Test` | `idDeLaPeticion()` | [`OperacionesEnCursoPruebasCU22Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEnCursoPruebasCU22Test.java) |
| `CP-CU22-161` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `guardar()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-162` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `listar()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-163` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `recuperarConfirmarDescartar()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-164` | `cliente` | `ServicioOperacionesPruebasCU22Test` | `guardarYListarPorSocket()` | [`ServicioOperacionesPruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioOperacionesPruebasCU22Test.java) |
| `CP-CU22-165` | `cliente` | `FabricaServicioOperacionesPruebasCU22Test` | `configuracionValida()` | [`FabricaServicioOperacionesPruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioOperacionesPruebasCU22Test.java) |
| `CP-CU22-166` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `sinUsuario()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-167` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `usuarioLargo()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-168` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `guardarSinDatos()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-169` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `datoDemasiadoLargo()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-170` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `recuperarAjena()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-171` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `confirmarCaducada()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-172` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `descartarConfirmada()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-173` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `confirmarDniDuplicado()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-174` | `cliente` | `GestorOperacionesClientePruebasCU22Test` | `confirmarLoteConLinea()` | [`GestorOperacionesClientePruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOperacionesClientePruebasCU22Test.java) |
| `CP-CU22-175` | `cliente` | `MensajesOperacionesPruebasCU22Test` | `campoAfectadoSinDetalle()` | [`MensajesOperacionesPruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/MensajesOperacionesPruebasCU22Test.java) |
| `CP-CU22-176` | `cliente` | `ServicioOperacionesPruebasCU22Test` | `sinServidor()` | [`ServicioOperacionesPruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioOperacionesPruebasCU22Test.java) |
| `CP-CU22-177` | `cliente` | `ServicioOperacionesPruebasCU22Test` | `servidorCierraSinResponder()` | [`ServicioOperacionesPruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioOperacionesPruebasCU22Test.java) |
| `CP-CU22-178` | `cliente` | `ServicioOperacionesPruebasCU22Test` | `respuestaMalFormada()` | [`ServicioOperacionesPruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioOperacionesPruebasCU22Test.java) |
| `CP-CU22-179` | `cliente` | `FabricaServicioOperacionesPruebasCU22Test` | `configuracionNoValida()` | [`FabricaServicioOperacionesPruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioOperacionesPruebasCU22Test.java) |
| `CP-CU22-180` | `cliente` | `ServicioOperacionesPruebasCU22Test` | `memoriaConfirmarSinTelefono()` | [`ServicioOperacionesPruebasCU22Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioOperacionesPruebasCU22Test.java) |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** ejecutores falsos que cuentan llamadas y pueden fallar (servidor); CU12 y CU13 simulados con clases propias (`CitasSimuladas`, `PacientesSimulados`) que apuntan cada llamada; DAO en memoria (el del autor, `DaoEnMemoria`, en `operaciones`, y uno propio en `red`); en el cliente, un servicio que cuenta llamadas (`ServicioQueCuenta`) y un servidor TCP de prueba (`ServidorDePrueba`) que responde lo que se le indica. Sin Mockito ni dependencias nuevas.
- **Fixtures y determinismo:** relojes ajustables a mano o `Clock.fixed(...)` (caducidad de 24 h probada al minuto y en el límite exacto); puertos efímeros (`new ServerSocket(0)`).
- **Clases nuevas:** todas las pruebas van en clases `*PruebasCU22Test` nuevas; no se modifican los tests de Alberto ni el código de producción.
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`); FA-09 y CA-11 se cubren con los casos manuales PM-CU22-01..03.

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
| `comun` | `ValidadorOperacionEnCursoPruebasCU22Test` | 1 | 1 | 0 | 0 | 0 | 0.006 |
| `comun` | `ProtocoloOperacionesPruebasCU22Test` | 2 | 2 | 0 | 0 | 0 | 0.006 |
| `servidor` | `EjecutoresPruebasCU22Test` | 13 | 13 | 0 | 0 | 0 | 0.027 |
| `servidor` | `OperacionEnCursoServicePruebasCU22Test` | 41 | 41 | 0 | 0 | 0 | 0.064 |
| `servidor` | `OperacionesEnCursoPruebasCU22Test` | 3 | 3 | 0 | 0 | 0 | 0.006 |
| `cliente` | `GestorOperacionesClientePruebasCU22Test` | 12 | 12 | 0 | 0 | 0 | 0.021 |
| `cliente` | `MensajesOperacionesPruebasCU22Test` | 1 | 1 | 0 | 0 | 0 | 0.001 |
| `cliente` | `FabricaServicioOperacionesPruebasCU22Test` | 2 | 2 | 0 | 0 | 0 | 0.004 |
| `cliente` | `ServicioOperacionesPruebasCU22Test` | 5 | 5 | 0 | 0 | 0 | 0.020 |
| **Total** | — | **80** | **80** | **0** | **0** | **0** | **0.155** |

El build completo (`mvn verify`) pasa en verde con estas pruebas incluidas: 346 tests en `comun`, 1010 en `servidor` y 747 en `cliente`, 0 fallos, 0 errores y 0 omitidos.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`). Datos del build completo (tests del autor + pruebas cruzadas).

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `dominio.ValidadorOperacionEnCurso` | `43 / 44` | `97.7 %` | `100.0 %` | `98.9 %` | ✅ |
| `comun` | `dominio.TipoOperacion` | `16 / 17` | `94.1 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `dominio.OperacionEnCurso` | `10 / 10` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `protocolo.ProtocoloOperaciones` | `33 / 34` | `97.1 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`678 / 721`** | **`94.0 %`** | **`98.1 %`** | **`97.8 %`** | ✅ |
| `servidor` | `operaciones.OperacionEnCursoService` | `27 / 28` | `96.4 %` | `100.0 %` | `99.4 %` | ✅ |
| `servidor` | `operaciones.EjecutorAltaPaciente` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `operaciones.EjecutorProgramarCita` | `6 / 8` | `75.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `operaciones.EjecutorReprogramarCitas` | `27 / 28` | `96.4 %` | `98.1 %` | `99.7 %` | ✅ |
| `servidor` | `red.OperacionesEnCurso` | `8 / 8` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`992 / 1093`** | **`90.8 %`** | **`94.8 %`** | **`95.7 %`** | ✅ |
| `cliente` | `logica.GestorOperacionesCliente` | `14 / 14` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.MensajesOperaciones` | `55 / 57` | `96.5 %` | `100.0 %` | `99.0 %` | ✅ |
| `cliente` | `logica.FormatosOperaciones` | `9 / 9` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.ResultadoOperaciones` | `0 / 0` | `N/A (0 ramas)` | `80.0 %` | `91.8 %` | ✅ |
| `cliente` | `servicio.ServicioOperacionesEnMemoria` | `36 / 37` | `97.3 %` | `98.7 %` | `99.7 %` | ✅ |
| `cliente` | `servicio.ServicioOperacionesSocket` | `4 / 4` | `100.0 %` | `97.3 %` | `95.3 %` | ✅ |
| `cliente` | `servicio.FabricaServicioOperaciones` | `12 / 12` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ExcepcionServicioOperaciones` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente`** | **`1867 / 1947`** | **`95.9 %`** | **`99.3 %`** | **`99.2 %`** | ✅ |

### 4.4 Defectos / No conformidades detectadas
- **DEF-CU22-01** (caso manual `PM-CU22-03`, issue #167): en `PantallaOperaciones`, después de guardar, confirmar o descartar se recarga la lista con `actualizar()` y la barra de mensajes se queda en «Conectando con el servidor…», tapando el mensaje de error o de éxito. Esperado: «Falta el dato obligatorio «Teléfono».». Obtenido: el campo se marca en rojo y lo escrito se conserva, pero no se ve ningún mensaje. Archivo: `cliente/src/main/java/es/uclm/esi/iso2/cliente/presentacion/PantallaOperaciones.java` (`guardar`, `confirmar`, `descartar` → `actualizar` → `ocupado`). Estado: **corregido** por Alberto en la PR #168 (issue #167 cerrada, 10/12/2026); PM-CU22-03 repetido después del arreglo y ya pasa.
- Los 80 casos automáticos pasan en verde (la capa de presentación no tiene tests automáticos, DEC-060).
- Observación (no es defecto según la especificación): si la operación real se ejecuta pero el cambio de estado no se puede guardar porque otra petición se adelantó (FA-08, `CP-CU22-147`), el servicio responde `OPERACION_NO_EN_CURSO` aunque CU12/CU13 ya hayan hecho la operación.

### 4.5 Casos manuales (pantalla JavaFX)

| ID | Resultado |
| :--- | :--- |
| `PM-CU22-01` | ✅ Se limpia solo el formulario, la lista sigue igual (3 operaciones) y no sale ningún error |
| `PM-CU22-02` | ✅ Sale «No hay conexión con el servidor. Comprueba que está en marcha e inténtalo de nuevo.» y el DNI y el nombre escritos siguen en el formulario |
| PM-CU22-03 | ✅ (tras el arreglo de la PR #168) Sale «Falta el dato obligatorio «Teléfono».» y lo escrito se conserva. En la primera ejecución falló (DEF-CU22-01, issue #167) |

### 4.6 Rutas a los informes HTML generados
- **Surefire:** `comun/target/reports/surefire.html`, `servidor/target/reports/surefire.html`, `cliente/target/reports/surefire.html`
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU14: Administrar agendas</strong></summary>

- **Caso de uso:** CU14 — Administrar agendas (RF14)
- **Responsable de las pruebas:** Héctor Espinosa Navarro (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Pablo Pardo Sánchez.
- **Módulos probados:** `servidor` (con `comun`) y `cliente` *(excluyendo `es.uclm.esi.iso2.cliente.presentacion` según `DEC-060`)*
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`) · H2 en memoria en modo MySQL (`DEC-093`)
- **Fecha:** 2026-12-11
- **Rama / PR:** `feature/pruebas-CU14` · PR #170 · issue #169

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU14/CU14_Administrar_agendas.pdf`: flujos 6.1–6.5, FA-01 a FA-08, RN-01 a RN-09, CA-01 a CA-13.
- Decisiones aplicables: `DEC-033`, `DEC-039`, `DEC-044`, `DEC-052`, `DEC-060`, `DEC-093`, `DEC-096`, `DEC-108`, `DEC-117` a `DEC-123`.
- Clases bajo prueba: `AgendaService` (servidor, que usa `AgendaDAO` contra H2), la integración de la agenda en `CitaService` (`DEC-122`) y `GestorAgendasCliente` (cliente, que usa `MensajesAgendas` y `FormatosAgendas`).
- Pruebas ya existentes del autor (`AgendaServiceTest`, `AgendaDAOTest`, `CitaServiceAgendaTest`, `GestorAgendasClienteTest`…): no se modifican. Estas pruebas cruzadas van en clases nuevas para que el diseño sea independiente del del autor.
- Fuera de alcance: RN-01 (solo el personal administrativo administra agendas) depende de la autenticación de CU23, que el servicio todavía no comprueba.
- Momento actual fijo en los tests: **miércoles 2026-12-02 a las 10:00** (`Clock.fixed`).
- Agenda de ejemplo (`02_datos.sql`, `DEC-121`): agenda nº 1 del recurso 1 para el miércoles 09/12/2026, de 08:00 a 20:00, con cinco franjas: F1 08–10 `DISPONIBLE`, F2 10–11 `BLOQUEADA` («Mantenimiento»), F3 11–14 `DISPONIBLE`, F4 14–15 `BLOQUEADA` («Comida») y F5 15–20 `DISPONIBLE`.

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación: `crearAgenda(datos)` (flujo 6.2) y `GestorAgendasCliente.crear(entrada)`

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idRecurso` | `CEV-1`: recurso existente del catálogo de CU13 | — | `CEI-1`: nulo · `CEI-2`: inexistente (99) | — |
| `fecha` | `CEV-2`: futura | `AVL-V1`: hoy (02/12/2026) | `CEI-3`: nula o vacía · `CEI-4`: formato no válido (`31/02/2026`) | `AVL-I1`: ayer (01/12/2026) |
| `apertura` / `cierre` | `CEV-3`: apertura < cierre | `AVL-V2`: cierre = apertura + 1 min | `CEI-5`: apertura nula o en blanco · `CEI-6`: cierre nulo · `CEI-7`: apertura > cierre · `CEI-8`: formato no válido (`24:00`) | `AVL-I2`: apertura = cierre |
| `observaciones` | `CEV-4`: nulas · `CEV-5`: texto | `AVL-V3`: 500 caracteres | — | `AVL-I3`: 501 caracteres |
| Unicidad (RN-03) | `CEV-6`: sin agenda previa · `CEV-7`: mismo recurso con otra fecha, u otro recurso con la misma fecha | — | `CEI-9`: ya hay agenda de ese recurso y fecha | — |
| `datos` | — | — | `CEI-10`: `null` | — |

#### Operación: franjas (`anadirFranja`, `modificarFranja`, `bloquearFranja`, `desbloquearFranja`) (flujo 6.3)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `inicio` / `fin` | `CEV-8`: dentro de la jornada, inicio < fin | `AVL-V4`: franja igual a la jornada · `AVL-V5`: adyacente a otra (fin = inicio de la otra) · `AVL-V6`: duración de 1 min | `CEI-11`: inicio nulo · `CEI-12`: fin nulo · `CEI-13`: inicio > fin · `CEI-14`: solape parcial · `CEI-15`: franja contenida en otra | `AVL-I4`: inicio = fin · `AVL-I5`: apertura − 1 min · `AVL-I6`: cierre + 1 min · `AVL-I7`: solape de 1 min |
| `estado` | `CEV-9`: nulo (pasa a `DISPONIBLE`) · `CEV-10`: `DISPONIBLE` · `CEV-11`: `BLOQUEADA` | — | — | — |
| `motivo` | `CEV-12`: texto (se quitan los espacios) · `CEV-13`: en `DISPONIBLE` se descarta | `AVL-V7`: 1 carácter · `AVL-V8`: 255 caracteres | `CEI-16`: nulo · `CEI-17`: en blanco | `AVL-I8`: 256 caracteres |
| Agenda | `CEV-14`: existe y está `ABIERTA` | — | `CEI-18`: `CERRADA` · `CEI-19`: inexistente | — |
| Franja | `CEV-15`: existe en la agenda | — | `CEI-20`: inexistente · `CEI-21`: pertenece a otra agenda | — |
| Campos nulos al modificar | `CEV-16`: se conserva el valor actual | — | — | — |

#### Operación: consultas (`buscarAgenda`, `buscarAgendas`, `consultarDisponibilidad`) y `comprobar` (flujos 6.1, 6.5 y RN-09)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Rango de fechas | `CEV-17`: filtros nulos · `CEV-18`: rango con agendas | `AVL-V9`: desde = hasta | `CEI-22`: hasta < desde | — |
| Resultado | `CEV-19`: agendas con franjas `DISPONIBLE` · `CEV-20`: sin agendas · `CEV-21`: agenda con todas sus franjas bloqueadas | — | — | — |
| Cita en `comprobar` | `CEV-22`: cabe en una franja `DISPONIBLE` · `CEV-23`: sin agenda (`SIN_AGENDA`) | `AVL-V10`: coincide exactamente con la franja | `CEI-23`: cae en una franja `BLOQUEADA` · `CEI-24`: cruza dos franjas `DISPONIBLE` · `CEI-25`: agenda `CERRADA` · `CEI-26`: termina otro día | `AVL-I9`: fin de la franja + 1 min · `AVL-I10`: inicio de la jornada − 1 min |

#### Cliente: `GestorAgendasCliente` (con un servicio falso)

Además de las clases anteriores, en el cliente se prueban: la traducción de cada error del servidor a un mensaje y a los campos que hay que marcar, la conexión perdida (`SIN_CONEXION`, FA-08), que en los rechazos locales **no se llama al servidor**, los mensajes de recuento (0, 1 y varias agendas o franjas), la carga del catálogo de recursos y `puedeAdministrar` (agenda abierta, cerrada o nula).

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **FA-01** falta un dato obligatorio · **FA-02** recurso inexistente · **FA-03** fecha pasada al crear · **FA-04 / RN-03** agenda duplicada · **FA-05 / RN-04** franjas solapadas · **FA-06** no hay agenda · **FA-07** no hay disponibilidad · **FA-08** sin conexión.
- **RN-02**: la agenda es diaria y de un único recurso.
- **RN-05 / CA-07**: una franja bloqueada no está disponible.
- **CA-08**: desbloquear una franja la vuelve a dejar disponible.
- **RN-06 / CA-04**: no se crea una agenda en fecha pasada.
- **RN-07 / CA-09 / CA-10**: la disponibilidad solo incluye franjas `DISPONIBLE` de agendas abiertas.
- **RN-09 / CA-13**: integración blanda con CU13 (`DEC-117`, `DEC-122`): si hay agenda, la cita debe caber en una única franja `DISPONIBLE`; si no la hay, se aplica `DEC-044`.
- **CA-11**: los datos se conservan al «reiniciar» (servicio nuevo sobre la misma base de datos).

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio combinándolos con valores válidos nominales en el resto de parámetros.

**Agenda nominal**, usada en los casos de creación: recurso `2` (Ecógrafo 1), miércoles `09/12/2026`, de 08:00 a 20:00, sin observaciones.

**Agenda A2**, usada en los casos de franjas: recurso `2`, jueves `10/12/2026`, de 08:00 a 14:00, sin franjas. En los casos de modificación tiene F1 08–10 `DISPONIBLE` y F2 10–11 `BLOQUEADA` («Reunión»).

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU14-01` | `AgendaService.crearAgenda` | BD inicial | Agenda nominal (recurso 2, mismo día que la de ejemplo) | `CEV-1`, `CEV-2`, `CEV-3`, `CEV-4`, `CEV-6`, `CEV-7` | Agenda `ABIERTA`, observaciones vacías y sin franjas (CA-01) |
| `CP-CU14-02` | `AgendaService.crearAgenda` | — | Recurso 2, `02/12/2026`, 09:00–09:01, «Jornada reducida» | `AVL-V1`, `AVL-V2`, `CEV-5` | Agenda `ABIERTA` |
| `CP-CU14-03` | `AgendaService.crearAgenda` | Ya hay agenda del recurso 1 el 09/12 | Recurso 1, `10/12/2026`, observaciones de 500 caracteres | `AVL-V3`, `CEV-7` | Agenda `ABIERTA`; el recurso 1 tiene 2 agendas |
| `CP-CU14-04` | `AgendaService.crearAgenda` + servicio nuevo | — | Agenda nominal; se busca con otro `AgendaService` sobre la misma BD | CA-11 | Se encuentra con los mismos datos |
| `CP-CU14-16` | `AgendaService.buscarAgenda` | — | Recurso 1, `09/12/2026` | 6.1, RN-05 | Agenda nº 1 con 5 franjas ordenadas; F2 y F4 `BLOQUEADA` |
| `CP-CU14-20` | `AgendaService.buscarAgendas` | — | Recurso 1, desde = hasta = `09/12/2026` | `AVL-V9` | 1 agenda |
| `CP-CU14-21` | `AgendaService.buscarAgendas` | Además, A2 | Sin filtros | `CEV-17` | 2 agendas ordenadas por fecha |
| `CP-CU14-23` | `AgendaService.cerrarAgenda` | Agenda nº 1 abierta | `1` | 6.4 | `CERRADA`; conserva sus 5 franjas |
| `CP-CU14-26` | `AgendaService.eliminarAgenda` | Agenda nº 1 | `1` | 6.4, `DEC-121` | Ya no existe, sus franjas se borran en cascada y se puede volver a crear |
| `CP-CU14-28` | `AgendaService.anadirFranja` | A2 vacía | 08:00–14:00, estado `null` | `AVL-V4`, `CEV-9` | 1 franja `DISPONIBLE` sin motivo |
| `CP-CU14-29` | `AgendaService.anadirFranja` | A2 con 08–10 | 10:00–11:00 `BLOQUEADA` «R» | `AVL-V5`, `AVL-V7`, `CEV-11` | 2 franjas, sin solape |
| `CP-CU14-30` | `AgendaService.anadirFranja` | A2 con 08–10 | 11:00–11:01 `BLOQUEADA`, motivo de 255 | `AVL-V6`, `AVL-V8` | Se añade |
| `CP-CU14-31` | `AgendaService.anadirFranja` | A2 vacía | 12:00–13:00 `DISPONIBLE` «ignorado» | `CEV-10`, `CEV-13` | Motivo vacío |
| `CP-CU14-47` | `AgendaService.modificarFranja` | A2 con F1 y F2 | F1 a 08:00–09:30, estado `null` | `CEV-8`, `CEV-16` | F1 08:00–09:30 y sigue `DISPONIBLE` |
| `CP-CU14-48` | `AgendaService.modificarFranja` | A2 con F1 y F2 | F1 con su mismo rango (08:00–10:00) | `CEV-15` | Correcto: no se solapa consigo misma |
| `CP-CU14-49` | `AgendaService.modificarFranja` | A2 con F1 y F2 | F2 con todos los campos `null` | `CEV-16` | F2 sin cambios (10–11 `BLOQUEADA` «Reunión») |
| `CP-CU14-50` | `AgendaService.modificarFranja` | A2 con F1 y F2 | F2 a `DISPONIBLE` | `CEV-10` | `DISPONIBLE` y motivo vacío |
| `CP-CU14-51` | `AgendaService.modificarFranja` | A2 con F1 y F2 | F1 a `BLOQUEADA` «Avería» | `CEV-11`, `CEV-12` | `BLOQUEADA` «Avería» |
| `CP-CU14-60` | `AgendaService.bloquearFranja` | Agenda nº 1 | F1, «Avería» | CA-07 | F1 `BLOQUEADA`; la disponibilidad solo devuelve F3 y F5 |
| `CP-CU14-61` | `AgendaService.bloquearFranja` | Agenda nº 1 | F1, motivo de 255 | `AVL-V8` | `BLOQUEADA` |
| `CP-CU14-68` | `AgendaService.desbloquearFranja` | Agenda nº 1 | F2 | CA-08 | F2 `DISPONIBLE` sin motivo; la disponibilidad devuelve F1, F2, F3 y F5 |
| `CP-CU14-69` | `AgendaService.desbloquearFranja` | Agenda nº 1 | F1 (ya disponible) | `CEV-15` | Sigue `DISPONIBLE` |
| `CP-CU14-72` | `AgendaService.consultarDisponibilidad` | Además, agenda del recurso 2 el 09/12 | Recurso 1, `09/12`–`09/12` | CA-09, `CEV-19` | Solo la agenda nº 1, con F1, F3 y F5 |
| `CP-CU14-73` | `AgendaService.consultarDisponibilidad` | Además, A2 y una agenda `CERRADA` del recurso 3 | Sin recurso, `01/12`–`31/12` | `CEV-17`, `DEC-119` | 2 agendas (recursos 1 y 2); la cerrada no sale |
| `CP-CU14-74` | `AgendaService.consultarDisponibilidad` | — | Recurso 2, `01/12`–`31/12` | FA-07, `CEV-20` | Lista vacía |
| `CP-CU14-75` | `AgendaService.consultarDisponibilidad` | A2 con una sola franja `BLOQUEADA` | Recurso 2, sin fechas | `CEV-21` | La agenda, sin franjas |
| `CP-CU14-77` | `AgendaService.comprobar` | Agenda nº 1 | Recurso 1, 09/12 08:00–10:00 | `AVL-V10` | `DISPONIBLE` |
| `CP-CU14-78` | `AgendaService.comprobar` | Agenda nº 1 | Recurso 1, 09/12 11:30–12:00 | `CEV-22` | `DISPONIBLE` |
| `CP-CU14-79` | `AgendaService.comprobar` | — | Recurso 2, 09/12 10:00–10:30 | `CEV-23` | `SIN_AGENDA` |
| `CP-CU14-80` | `AgendaService.comprobar` | — | Inicio `null` | `CEV-23` | `SIN_AGENDA` |
| `CP-CU14-87` | `CitaService.asignarCita` | Agenda nº 1 | Recurso 1, 09/12 09:00 (tipo 1, 15 min) | RN-09, `CEV-22` | Cita `PROGRAMADA` |
| `CP-CU14-89` | `CitaService.asignarCita` | Recurso 2 sin agenda | Miércoles 09/12 10:00 | `DEC-044` | Cita `PROGRAMADA` |
| `CP-CU14-91` | `CitaService.asignarCita` | Agenda del recurso 2 el sábado 12/12, franja 09–12 | Sábado 12/12 10:00 | `DEC-117` | Cita `PROGRAMADA`: la agenda tiene prioridad sobre `DEC-044` |
| `CP-CU14-93` | `CitaService.asignarCita` | Agenda nº 1 eliminada | Recurso 1, 09/12 10:15 | `DEC-122` | Cita `PROGRAMADA`: vuelve a `DEC-044` |
| `CP-CU14-96` | `GestorAgendasCliente.crear` | Recursos cargados | Ecógrafo 1, `09/12/2026`, `08:00`, `20:00` | `CEV-1` a `CEV-4` | «Agenda nº 7 del 09/12/2026 para Ecógrafo 1 creada.»; se envían los datos convertidos |
| `CP-CU14-97` | `GestorAgendasCliente.crear` | Recursos sin cargar | `02/12/2026`, « 09:00 », `09:01`, 500 caracteres | `AVL-V1`, `AVL-V2`, `AVL-V3` | Correcto, con «Recurso nº 2» |
| `CP-CU14-110` | `GestorAgendasCliente.buscar` | Recursos cargados | Sala de rayos X 1, `09/12/2026` | 6.1 | «Agenda del 09/12/2026 para Sala de rayos X 1 (Abierta).» |
| `CP-CU14-113` | `GestorAgendasCliente.buscarRango` | El servidor devuelve 0 | Fechas vacías | `CEV-17` | Se envían fechas `null`; «No hay ninguna agenda con esos filtros.» |
| `CP-CU14-114` | `GestorAgendasCliente.buscarRango` | El servidor devuelve 1 | desde = hasta | `AVL-V9` | «Se ha encontrado 1 agenda.» |
| `CP-CU14-115` | `GestorAgendasCliente.buscarRango` | El servidor devuelve 3 | `01/12/2026`–`31/12/2026` | `CEV-18` | «Se han encontrado 3 agendas.» |
| `CP-CU14-117` | `GestorAgendasCliente.cerrar` | — | `7` | 6.4 | «Agenda nº 7 cerrada: ya no admite citas ni cambios.» |
| `CP-CU14-119` | `GestorAgendasCliente.eliminar` | — | `7` | 6.4 | «Agenda nº 7 eliminada.» |
| `CP-CU14-121` | `GestorAgendasCliente.anadirFranja` | — | `08:00`–`10:00`, estado `null` | `CEV-9` | Se envía `DISPONIBLE` sin motivo; «Franja añadida a la agenda del 09/12/2026.» |
| `CP-CU14-122` | `GestorAgendasCliente.anadirFranja` | — | `BLOQUEADA`, «  Reunión  » | `CEV-12` | Se envía «Reunión» |
| `CP-CU14-123` | `GestorAgendasCliente.anadirFranja` | — | `BLOQUEADA`, motivo de 255 | `AVL-V8` | Correcto |
| `CP-CU14-124` | `GestorAgendasCliente.anadirFranja` | — | `DISPONIBLE`, «x» | `CEV-13` | Se envía el motivo vacío |
| `CP-CU14-132` | `GestorAgendasCliente.modificarFranja` | — | Agenda 7, franja 3, `11:00`–`12:00` | `CEV-8` | Se envían los dos ids y los datos; «Franja modificada en la agenda del 09/12/2026.» |
| `CP-CU14-135` | `GestorAgendasCliente.bloquearFranja` | — | «  Avería » | `CEV-12`, CA-07 | Se envía «Avería»; «Franja bloqueada.» |
| `CP-CU14-136` | `GestorAgendasCliente.bloquearFranja` | — | Motivo de 255 | `AVL-V8` | Correcto |
| `CP-CU14-140` | `GestorAgendasCliente.desbloquearFranja` | — | Agenda 7, franja 3 | CA-08 | «Franja desbloqueada.» |
| `CP-CU14-142` | `GestorAgendasCliente.consultarDisponibilidad` | 1 agenda sin franjas | Sala de rayos X 1, `09/12/2026` | FA-07 | «No hay ninguna franja disponible para citar en ese rango.» |
| `CP-CU14-143` | `GestorAgendasCliente.consultarDisponibilidad` | 1 franja | — | `CEV-19` | «Hay 1 franja disponible para citar.» |
| `CP-CU14-144` | `GestorAgendasCliente.consultarDisponibilidad` | 2 agendas con 2 y 3 franjas | `01/12/2026`–`31/12/2026` | CA-09, CA-10 | «Hay 5 franjas disponibles para citar.» |
| `CP-CU14-149` | `GestorAgendasCliente.cargarRecursos` | El servidor devuelve 2 | — | — | «Recursos cargados.»; quedan guardados |
| `CP-CU14-150` | `GestorAgendasCliente.cargarRecursos` | El servidor devuelve 0 | — | — | «No hay recursos disponibles.» |
| `CP-CU14-151` | `GestorAgendasCliente.puedeAdministrar` | — | Agenda `ABIERTA` | `CEV-14` | `true` |
| `CP-CU14-154` | `GestorAgendasCliente.nombreRecurso` | Catálogo sin cargar | `9` | — | «Recurso nº 9» |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU14-05` | `AgendaService.crearAgenda` | — | `datos = null` | `CEI-10` | `CAMPO_OBLIGATORIO` (`idRecurso`) y no se crea nada |
| `CP-CU14-06` | `AgendaService.crearAgenda` | — | Nominal con recurso `null` | `CEI-1`, FA-01 | `CAMPO_OBLIGATORIO` (`idRecurso`) |
| `CP-CU14-07` | `AgendaService.crearAgenda` | — | Nominal con fecha `null` | `CEI-3`, FA-01 | `CAMPO_OBLIGATORIO` (`fecha`) |
| `CP-CU14-08` | `AgendaService.crearAgenda` | — | Nominal con apertura `null` | `CEI-5`, FA-01 | `CAMPO_OBLIGATORIO` (`apertura`) |
| `CP-CU14-09` | `AgendaService.crearAgenda` | — | Nominal con cierre `null` | `CEI-6`, FA-01 | `CAMPO_OBLIGATORIO` (`cierre`) |
| `CP-CU14-10` | `AgendaService.crearAgenda` | — | Recurso 99 | `CEI-2`, FA-02, CA-03 | `CAMPO_NO_VALIDO` (`idRecurso`) |
| `CP-CU14-11` | `AgendaService.crearAgenda` | — | `01/12/2026` | `AVL-I1`, FA-03, RN-06, CA-04 | `FECHA_PASADA` (`fecha`) |
| `CP-CU14-12` | `AgendaService.crearAgenda` | — | 09:00–09:00 | `AVL-I2` | `CAMPO_NO_VALIDO` (`apertura`) |
| `CP-CU14-13` | `AgendaService.crearAgenda` | — | 20:00–08:00 | `CEI-7` | `CAMPO_NO_VALIDO` (`apertura`) |
| `CP-CU14-14` | `AgendaService.crearAgenda` | — | Observaciones de 501 | `AVL-I3` | `CAMPO_NO_VALIDO` (`observaciones`) |
| `CP-CU14-15` | `AgendaService.crearAgenda` | Ya hay agenda del recurso 1 el 09/12 | Recurso 1, `09/12/2026` | `CEI-9`, FA-04, RN-03, CA-05 | `AGENDA_YA_EXISTE`; sigue habiendo una sola |
| `CP-CU14-17` | `AgendaService.buscarAgenda` | — | Recurso 1, `10/12/2026` | FA-06 | `AGENDA_NO_ENCONTRADA` |
| `CP-CU14-18` | `AgendaService.buscarAgenda` | — | Recurso `null` | `CEI-1` | `CAMPO_OBLIGATORIO` (`idRecurso`) |
| `CP-CU14-19` | `AgendaService.buscarAgenda` | — | Fecha `null` | `CEI-3` | `CAMPO_OBLIGATORIO` (`fecha`) |
| `CP-CU14-22` | `AgendaService.buscarAgendas` | — | `10/12`–`09/12` | `CEI-22` | `CAMPO_NO_VALIDO` (`hasta`) |
| `CP-CU14-24` | `AgendaService.cerrarAgenda` | Agenda nº 1 ya cerrada | `1` | `CEI-18` | `AGENDA_CERRADA` |
| `CP-CU14-25` | `AgendaService.cerrarAgenda` | — | `999` | `CEI-19` | `AGENDA_NO_ENCONTRADA` |
| `CP-CU14-27` | `AgendaService.eliminarAgenda` | — | `999` | `CEI-19` | `AGENDA_NO_ENCONTRADA` |
| `CP-CU14-32` | `AgendaService.anadirFranja` | A2 | `datos = null` | — | `CAMPO_OBLIGATORIO` (`inicio`) |
| `CP-CU14-33` | `AgendaService.anadirFranja` | A2 | Inicio `null` | `CEI-11` | `CAMPO_OBLIGATORIO` (`inicio`) |
| `CP-CU14-34` | `AgendaService.anadirFranja` | A2 | Fin `null` | `CEI-12` | `CAMPO_OBLIGATORIO` (`fin`) |
| `CP-CU14-35` | `AgendaService.anadirFranja` | A2 | 09:00–09:00 | `AVL-I4` | `CAMPO_NO_VALIDO` (`inicio`) |
| `CP-CU14-36` | `AgendaService.anadirFranja` | A2 | 10:00–09:00 | `CEI-13` | `CAMPO_NO_VALIDO` (`inicio`) |
| `CP-CU14-37` | `AgendaService.anadirFranja` | A2 | 07:59–09:00 | `AVL-I5` | `CAMPO_NO_VALIDO` (`inicio`) |
| `CP-CU14-38` | `AgendaService.anadirFranja` | A2 | 13:00–14:01 | `AVL-I6` | `CAMPO_NO_VALIDO` (`inicio`: el servidor usa ese campo para los dos extremos) |
| `CP-CU14-39` | `AgendaService.anadirFranja` | A2 con 08–10 | 09:30–10:30 | `CEI-14`, FA-05, RN-04, CA-06 | `FRANJA_SOLAPADA`; no se guarda |
| `CP-CU14-40` | `AgendaService.anadirFranja` | A2 con 08–10 | 09:59–11:00 | `AVL-I7` | `FRANJA_SOLAPADA` |
| `CP-CU14-41` | `AgendaService.anadirFranja` | A2 con 08–10 | 08:30–09:00 | `CEI-15` | `FRANJA_SOLAPADA` |
| `CP-CU14-42` | `AgendaService.anadirFranja` | A2 | `BLOQUEADA`, motivo `null` | `CEI-16` | `CAMPO_OBLIGATORIO` (`motivo`) |
| `CP-CU14-43` | `AgendaService.anadirFranja` | A2 | `BLOQUEADA`, motivo «   » | `CEI-17` | `CAMPO_OBLIGATORIO` (`motivo`) |
| `CP-CU14-44` | `AgendaService.anadirFranja` | A2 | `BLOQUEADA`, motivo de 256 | `AVL-I8` | `CAMPO_NO_VALIDO` (`motivo`) |
| `CP-CU14-45` | `AgendaService.anadirFranja` | A2 `CERRADA` | 09:00–10:00 | `CEI-18` | `AGENDA_CERRADA` |
| `CP-CU14-46` | `AgendaService.anadirFranja` | — | Agenda 999 | `CEI-19` | `AGENDA_NO_ENCONTRADA` |
| `CP-CU14-52` | `AgendaService.modificarFranja` | A2 con F1 y F2 | `datos = null` | — | `CAMPO_OBLIGATORIO` (`inicio`) |
| `CP-CU14-53` | `AgendaService.modificarFranja` | A2 con F1 y F2 | Franja 999 | `CEI-20` | `FRANJA_NO_ENCONTRADA` |
| `CP-CU14-54` | `AgendaService.modificarFranja` | A2 con F1 y F2 | F1 a 08:00–10:30 | `CEI-14`, FA-05 | `FRANJA_SOLAPADA`; F1 no cambia |
| `CP-CU14-55` | `AgendaService.modificarFranja` | A2 con F1 y F2 | F1 a `BLOQUEADA` sin motivo | `CEI-16` | `CAMPO_OBLIGATORIO` (`motivo`) |
| `CP-CU14-56` | `AgendaService.modificarFranja` | A2 con F1 y F2 | F2 con fin 14:01 | `AVL-I6` | `CAMPO_NO_VALIDO` (`inicio`) |
| `CP-CU14-57` | `AgendaService.modificarFranja` | A2 con F1 y F2 | F1 con inicio 10:30 y fin `null` (conserva 10:00) | `CEI-13`, `CEV-16` | `CAMPO_NO_VALIDO` (`inicio`) |
| `CP-CU14-58` | `AgendaService.modificarFranja` | A2 `CERRADA` | F1 | `CEI-18` | `AGENDA_CERRADA` |
| `CP-CU14-59` | `AgendaService.modificarFranja` | A2 | Franja 1, que es de la agenda nº 1 | `CEI-21` | `FRANJA_NO_ENCONTRADA` |
| `CP-CU14-62` | `AgendaService.bloquearFranja` | Agenda nº 1 | F1, motivo `null` | `CEI-16` | `CAMPO_OBLIGATORIO` (`motivo`); F1 sigue disponible |
| `CP-CU14-63` | `AgendaService.bloquearFranja` | Agenda nº 1 | F1, motivo «   » | `CEI-17` | `CAMPO_OBLIGATORIO` (`motivo`) |
| `CP-CU14-64` | `AgendaService.bloquearFranja` | Agenda nº 1 | F1, motivo de 256 | `AVL-I8` | `CAMPO_NO_VALIDO` (`motivo`) |
| `CP-CU14-65` | `AgendaService.bloquearFranja` | Agenda nº 1 | Franja 99 | `CEI-20` | `FRANJA_NO_ENCONTRADA` |
| `CP-CU14-66` | `AgendaService.bloquearFranja` | Agenda nº 1 `CERRADA` | F1 | `CEI-18` | `AGENDA_CERRADA` |
| `CP-CU14-67` | `AgendaService.bloquearFranja` | — | Agenda 999 | `CEI-19` | `AGENDA_NO_ENCONTRADA` |
| `CP-CU14-70` | `AgendaService.desbloquearFranja` | Agenda nº 1 | Franja 99 | `CEI-20` | `FRANJA_NO_ENCONTRADA` |
| `CP-CU14-71` | `AgendaService.desbloquearFranja` | Agenda nº 1 `CERRADA` | F2 | `CEI-18` | `AGENDA_CERRADA` |
| `CP-CU14-76` | `AgendaService.consultarDisponibilidad` | — | `10/12`–`09/12` | `CEI-22` | `CAMPO_NO_VALIDO` (`hasta`) |
| `CP-CU14-81` | `AgendaService.comprobar` | Agenda nº 1 | 10:00–10:30 (F2) | `CEI-23`, RN-05 | `NO_DISPONIBLE` |
| `CP-CU14-82` | `AgendaService.comprobar` | Agenda nº 1 | 08:00–10:01 | `AVL-I9` | `NO_DISPONIBLE` |
| `CP-CU14-83` | `AgendaService.comprobar` | Agenda nº 1 | 07:59–08:30 | `AVL-I10` | `NO_DISPONIBLE` |
| `CP-CU14-84` | `AgendaService.comprobar` | A2 con 08–09 y 09–10 `DISPONIBLE` | 08:30–09:30 | `CEI-24`, `DEC-122` | `NO_DISPONIBLE` |
| `CP-CU14-85` | `AgendaService.comprobar` | Agenda nº 1 `CERRADA` | 08:00–09:00 | `CEI-25` | `NO_DISPONIBLE` |
| `CP-CU14-86` | `AgendaService.comprobar` | Agenda nº 1 | 09/12 19:00 – 10/12 08:00 | `CEI-26` | `NO_DISPONIBLE` |
| `CP-CU14-88` | `CitaService.asignarCita` | Agenda nº 1 | Recurso 1, 09/12 10:15 (F2) | `CEI-23`, RN-09 | `FUERA_DE_AGENDA` (`inicio`) |
| `CP-CU14-90` | `CitaService.asignarCita` | Recurso 2 sin agenda | Sábado 12/12 10:00 | `DEC-044`, CA-13 | `FUERA_DE_HORARIO` (`inicio`) |
| `CP-CU14-92` | `CitaService.asignarCita` | Agenda nº 1 `CERRADA` | Recurso 1, 09/12 09:00 | `CEI-25`, `DEC-122` | `FUERA_DE_AGENDA` (`inicio`) |
| `CP-CU14-94` | `CitaService.asignarCita` | F1 bloqueada con `bloquearFranja` | Recurso 1, 09/12 09:00 | CA-07 | `FUERA_DE_AGENDA` (`inicio`) |
| `CP-CU14-95` | `CitaService.reprogramarCita` | Cita `PROGRAMADA` el 09/12 a las 09:00 | Nuevo inicio 14:15 (F4) | RN-09 | `FUERA_DE_AGENDA`; la cita no cambia |
| `CP-CU14-98` | `GestorAgendasCliente.crear` | — | Recurso `null` | `CEI-1`, FA-01, CA-02 | «Falta el campo obligatorio «Recurso».»; marca `idRecurso`; no llama al servidor |
| `CP-CU14-99` | `GestorAgendasCliente.crear` | — | Fecha vacía | `CEI-3` | Falta «Fecha» |
| `CP-CU14-100` | `GestorAgendasCliente.crear` | — | `31/02/2026` | `CEI-4` | «El campo «Fecha» no es válido: …» |
| `CP-CU14-101` | `GestorAgendasCliente.crear` | — | Apertura «   » | `CEI-5` | Falta «Apertura» |
| `CP-CU14-102` | `GestorAgendasCliente.crear` | — | Cierre `null` | `CEI-6` | Falta «Cierre» |
| `CP-CU14-103` | `GestorAgendasCliente.crear` | — | Apertura `24:00` | `CEI-8` | «Apertura» no válida |
| `CP-CU14-104` | `GestorAgendasCliente.crear` | — | `09:00`–`09:00` | `AVL-I2` | «Apertura» no válida |
| `CP-CU14-105` | `GestorAgendasCliente.crear` | — | Observaciones de 501 | `AVL-I3` | «Observaciones» no válidas |
| `CP-CU14-106` | `GestorAgendasCliente.crear` | — | Recurso `null` y apertura `25:00` | Varios errores | Mensaje del primero que falta + «Revisa también los demás campos marcados.»; marca los dos |
| `CP-CU14-107` | `GestorAgendasCliente.crear` | El servidor responde `AGENDA_YA_EXISTE` | Nominal | FA-04 | «Ya existe una agenda para ese recurso y ese día.»; marca recurso y fecha |
| `CP-CU14-108` | `GestorAgendasCliente.crear` | El servidor responde `CAMPO_NO_VALIDO` (`idRecurso`) | Nominal | FA-02 | «El campo «Recurso» no es válido: debe ser uno de los de la lista.» |
| `CP-CU14-109` | `GestorAgendasCliente.crear` | El servidor responde `SIN_CONEXION` | Nominal | FA-08 | «No hay conexión con el servidor. Comprueba que está en marcha e inténtalo de nuevo.» |
| `CP-CU14-111` | `GestorAgendasCliente.buscar` | El servidor responde `AGENDA_NO_ENCONTRADA` | `10/12/2026` | FA-06 | «No existe ninguna agenda para ese recurso y ese día.» |
| `CP-CU14-112` | `GestorAgendasCliente.buscar` | — | Recurso `null`, fecha vacía | `CEI-1`, `CEI-3` | Marca los dos campos |
| `CP-CU14-116` | `GestorAgendasCliente.buscarRango` | — | `10/12/2026`–`09/12/2026` | `CEI-22` | «Hasta» no válido |
| `CP-CU14-118` | `GestorAgendasCliente.cerrar` | El servidor responde `AGENDA_CERRADA` | `7` | `CEI-18` | «La agenda está cerrada: no admite cambios ni citas.» |
| `CP-CU14-120` | `GestorAgendasCliente.eliminar` | El servidor responde `AGENDA_NO_ENCONTRADA` | `99` | `CEI-19` | Mensaje de agenda no encontrada |
| `CP-CU14-125` | `GestorAgendasCliente.anadirFranja` | — | Inicio vacío | `CEI-11` | Falta «Inicio» |
| `CP-CU14-126` | `GestorAgendasCliente.anadirFranja` | — | Fin `10.00` | Formato | «Fin» no válido |
| `CP-CU14-127` | `GestorAgendasCliente.anadirFranja` | — | `09:00`–`09:00` | `AVL-I4` | «Inicio» no válido |
| `CP-CU14-128` | `GestorAgendasCliente.anadirFranja` | — | `BLOQUEADA`, motivo `null` | `CEI-16` | Falta «Motivo de bloqueo» |
| `CP-CU14-129` | `GestorAgendasCliente.anadirFranja` | — | `BLOQUEADA`, motivo de 256 | `AVL-I8` | «Motivo de bloqueo» no válido |
| `CP-CU14-130` | `GestorAgendasCliente.anadirFranja` | El servidor responde `FRANJA_SOLAPADA` | `09:30`–`10:30` | FA-05 | «La franja se solapa con otra de la misma agenda.»; marca inicio y fin |
| `CP-CU14-131` | `GestorAgendasCliente.anadirFranja` | El servidor responde `AGENDA_CERRADA` | `08:00`–`10:00` | `CEI-18` | Mensaje de agenda cerrada |
| `CP-CU14-133` | `GestorAgendasCliente.modificarFranja` | — | `11:00`–`10:00` | `CEI-13` | «Inicio» no válido |
| `CP-CU14-134` | `GestorAgendasCliente.modificarFranja` | El servidor responde `FRANJA_NO_ENCONTRADA` | Franja 99 | `CEI-20` | «No existe esa franja en la agenda.» |
| `CP-CU14-137` | `GestorAgendasCliente.bloquearFranja` | — | Motivo «   » | `CEI-17` | Falta «Motivo de bloqueo» |
| `CP-CU14-138` | `GestorAgendasCliente.bloquearFranja` | — | Motivo `null` | `CEI-16` | Falta «Motivo de bloqueo» |
| `CP-CU14-139` | `GestorAgendasCliente.bloquearFranja` | — | Motivo de 256 | `AVL-I8` | «Motivo de bloqueo» no válido |
| `CP-CU14-141` | `GestorAgendasCliente.desbloquearFranja` | El servidor responde `FRANJA_NO_ENCONTRADA` | Franja 99 | `CEI-20` | Mensaje de franja no encontrada |
| `CP-CU14-145` | `GestorAgendasCliente.consultarDisponibilidad` | — | Recurso `null` | `CEI-1` | Falta «Recurso» |
| `CP-CU14-146` | `GestorAgendasCliente.consultarDisponibilidad` | — | Desde `32/12/2026` | Formato | «Desde» no válido |
| `CP-CU14-147` | `GestorAgendasCliente.consultarDisponibilidad` | — | `10/12/2026`–`09/12/2026` | `CEI-22` | «Hasta» no válido |
| `CP-CU14-148` | `GestorAgendasCliente.consultarDisponibilidad` | El servidor responde `SIN_CONEXION` | — | FA-08 | Mensaje de sin conexión |
| `CP-CU14-152` | `GestorAgendasCliente.puedeAdministrar` | — | Agenda `CERRADA` | `CEI-18` | `false` |
| `CP-CU14-153` | `GestorAgendasCliente.puedeAdministrar` | — | `null` | `CEI-19` | `false` |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

Cada test lleva su ID en el `@DisplayName`, así que el ID sale también en el informe de Surefire.

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU14-01` | `servidor` | `AgendaServicePruebasCU14Test` | `cp01CrearNominal()` | [`AgendaServicePruebasCU14Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/agendas/AgendaServicePruebasCU14Test.java) |
| `CP-CU14-02` | `servidor` | `AgendaServicePruebasCU14Test` | `cp02CrearHoyJornadaMinima()` | ídem |
| `CP-CU14-03` | `servidor` | `AgendaServicePruebasCU14Test` | `cp03CrearMismoRecursoOtroDia500()` | ídem |
| `CP-CU14-04` | `servidor` | `AgendaServicePruebasCU14Test` | `cp04Persistencia()` | ídem |
| `CP-CU14-05` | `servidor` | `AgendaServicePruebasCU14Test` | `cp05CrearDatosNulos()` | ídem |
| `CP-CU14-06` | `servidor` | `AgendaServicePruebasCU14Test` | `cp06CrearSinRecurso()` | ídem |
| `CP-CU14-07` | `servidor` | `AgendaServicePruebasCU14Test` | `cp07CrearSinFecha()` | ídem |
| `CP-CU14-08` | `servidor` | `AgendaServicePruebasCU14Test` | `cp08CrearSinApertura()` | ídem |
| `CP-CU14-09` | `servidor` | `AgendaServicePruebasCU14Test` | `cp09CrearSinCierre()` | ídem |
| `CP-CU14-10` | `servidor` | `AgendaServicePruebasCU14Test` | `cp10CrearRecursoInexistente()` | ídem |
| `CP-CU14-11` | `servidor` | `AgendaServicePruebasCU14Test` | `cp11CrearFechaAyer()` | ídem |
| `CP-CU14-12` | `servidor` | `AgendaServicePruebasCU14Test` | `cp12CrearAperturaIgualCierre()` | ídem |
| `CP-CU14-13` | `servidor` | `AgendaServicePruebasCU14Test` | `cp13CrearAperturaPosterior()` | ídem |
| `CP-CU14-14` | `servidor` | `AgendaServicePruebasCU14Test` | `cp14CrearObservaciones501()` | ídem |
| `CP-CU14-15` | `servidor` | `AgendaServicePruebasCU14Test` | `cp15CrearDuplicada()` | ídem |
| `CP-CU14-16` | `servidor` | `AgendaServicePruebasCU14Test` | `cp16BuscarAgenda()` | ídem |
| `CP-CU14-17` | `servidor` | `AgendaServicePruebasCU14Test` | `cp17BuscarSinAgenda()` | ídem |
| `CP-CU14-18` | `servidor` | `AgendaServicePruebasCU14Test` | `cp18BuscarSinRecurso()` | ídem |
| `CP-CU14-19` | `servidor` | `AgendaServicePruebasCU14Test` | `cp19BuscarSinFecha()` | ídem |
| `CP-CU14-20` | `servidor` | `AgendaServicePruebasCU14Test` | `cp20BuscarRangoUnDia()` | ídem |
| `CP-CU14-21` | `servidor` | `AgendaServicePruebasCU14Test` | `cp21BuscarSinFiltros()` | ídem |
| `CP-CU14-22` | `servidor` | `AgendaServicePruebasCU14Test` | `cp22BuscarRangoInvertido()` | ídem |
| `CP-CU14-23` | `servidor` | `AgendaServicePruebasCU14Test` | `cp23Cerrar()` | ídem |
| `CP-CU14-24` | `servidor` | `AgendaServicePruebasCU14Test` | `cp24CerrarYaCerrada()` | ídem |
| `CP-CU14-25` | `servidor` | `AgendaServicePruebasCU14Test` | `cp25CerrarInexistente()` | ídem |
| `CP-CU14-26` | `servidor` | `AgendaServicePruebasCU14Test` | `cp26Eliminar()` | ídem |
| `CP-CU14-27` | `servidor` | `AgendaServicePruebasCU14Test` | `cp27EliminarInexistente()` | ídem |
| `CP-CU14-28` | `servidor` | `AgendaServicePruebasCU14Test` | `cp28AnadirFranjaJornadaCompleta()` | ídem |
| `CP-CU14-29` | `servidor` | `AgendaServicePruebasCU14Test` | `cp29AnadirFranjaAdyacente()` | ídem |
| `CP-CU14-30` | `servidor` | `AgendaServicePruebasCU14Test` | `cp30AnadirFranjaMinimaMotivo255()` | ídem |
| `CP-CU14-31` | `servidor` | `AgendaServicePruebasCU14Test` | `cp31AnadirDisponibleConMotivo()` | ídem |
| `CP-CU14-32` | `servidor` | `AgendaServicePruebasCU14Test` | `cp32AnadirDatosNulos()` | ídem |
| `CP-CU14-33` | `servidor` | `AgendaServicePruebasCU14Test` | `cp33AnadirSinInicio()` | ídem |
| `CP-CU14-34` | `servidor` | `AgendaServicePruebasCU14Test` | `cp34AnadirSinFin()` | ídem |
| `CP-CU14-35` | `servidor` | `AgendaServicePruebasCU14Test` | `cp35AnadirInicioIgualFin()` | ídem |
| `CP-CU14-36` | `servidor` | `AgendaServicePruebasCU14Test` | `cp36AnadirInicioPosterior()` | ídem |
| `CP-CU14-37` | `servidor` | `AgendaServicePruebasCU14Test` | `cp37AnadirAntesApertura()` | ídem |
| `CP-CU14-38` | `servidor` | `AgendaServicePruebasCU14Test` | `cp38AnadirDespuesCierre()` | ídem |
| `CP-CU14-39` | `servidor` | `AgendaServicePruebasCU14Test` | `cp39AnadirSolapeParcial()` | ídem |
| `CP-CU14-40` | `servidor` | `AgendaServicePruebasCU14Test` | `cp40AnadirSolapeUnMinuto()` | ídem |
| `CP-CU14-41` | `servidor` | `AgendaServicePruebasCU14Test` | `cp41AnadirFranjaContenida()` | ídem |
| `CP-CU14-42` | `servidor` | `AgendaServicePruebasCU14Test` | `cp42AnadirBloqueadaSinMotivo()` | ídem |
| `CP-CU14-43` | `servidor` | `AgendaServicePruebasCU14Test` | `cp43AnadirBloqueadaMotivoBlanco()` | ídem |
| `CP-CU14-44` | `servidor` | `AgendaServicePruebasCU14Test` | `cp44AnadirBloqueadaMotivo256()` | ídem |
| `CP-CU14-45` | `servidor` | `AgendaServicePruebasCU14Test` | `cp45AnadirAgendaCerrada()` | ídem |
| `CP-CU14-46` | `servidor` | `AgendaServicePruebasCU14Test` | `cp46AnadirAgendaInexistente()` | ídem |
| `CP-CU14-47` | `servidor` | `AgendaServicePruebasCU14Test` | `cp47ModificarHoras()` | ídem |
| `CP-CU14-48` | `servidor` | `AgendaServicePruebasCU14Test` | `cp48ModificarMismoRango()` | ídem |
| `CP-CU14-49` | `servidor` | `AgendaServicePruebasCU14Test` | `cp49ModificarTodoNulo()` | ídem |
| `CP-CU14-50` | `servidor` | `AgendaServicePruebasCU14Test` | `cp50ModificarADisponible()` | ídem |
| `CP-CU14-51` | `servidor` | `AgendaServicePruebasCU14Test` | `cp51ModificarABloqueada()` | ídem |
| `CP-CU14-52` | `servidor` | `AgendaServicePruebasCU14Test` | `cp52ModificarDatosNulos()` | ídem |
| `CP-CU14-53` | `servidor` | `AgendaServicePruebasCU14Test` | `cp53ModificarFranjaInexistente()` | ídem |
| `CP-CU14-54` | `servidor` | `AgendaServicePruebasCU14Test` | `cp54ModificarSolape()` | ídem |
| `CP-CU14-55` | `servidor` | `AgendaServicePruebasCU14Test` | `cp55ModificarBloqueadaSinMotivo()` | ídem |
| `CP-CU14-56` | `servidor` | `AgendaServicePruebasCU14Test` | `cp56ModificarFueraJornada()` | ídem |
| `CP-CU14-57` | `servidor` | `AgendaServicePruebasCU14Test` | `cp57ModificarInicioPosteriorAlFinConservado()` | ídem |
| `CP-CU14-58` | `servidor` | `AgendaServicePruebasCU14Test` | `cp58ModificarAgendaCerrada()` | ídem |
| `CP-CU14-59` | `servidor` | `AgendaServicePruebasCU14Test` | `cp59ModificarFranjaDeOtraAgenda()` | ídem |
| `CP-CU14-60` | `servidor` | `AgendaServicePruebasCU14Test` | `cp60Bloquear()` | ídem |
| `CP-CU14-61` | `servidor` | `AgendaServicePruebasCU14Test` | `cp61BloquearMotivo255()` | ídem |
| `CP-CU14-62` | `servidor` | `AgendaServicePruebasCU14Test` | `cp62BloquearSinMotivo()` | ídem |
| `CP-CU14-63` | `servidor` | `AgendaServicePruebasCU14Test` | `cp63BloquearMotivoBlanco()` | ídem |
| `CP-CU14-64` | `servidor` | `AgendaServicePruebasCU14Test` | `cp64BloquearMotivo256()` | ídem |
| `CP-CU14-65` | `servidor` | `AgendaServicePruebasCU14Test` | `cp65BloquearFranjaInexistente()` | ídem |
| `CP-CU14-66` | `servidor` | `AgendaServicePruebasCU14Test` | `cp66BloquearAgendaCerrada()` | ídem |
| `CP-CU14-67` | `servidor` | `AgendaServicePruebasCU14Test` | `cp67BloquearAgendaInexistente()` | ídem |
| `CP-CU14-68` | `servidor` | `AgendaServicePruebasCU14Test` | `cp68Desbloquear()` | ídem |
| `CP-CU14-69` | `servidor` | `AgendaServicePruebasCU14Test` | `cp69DesbloquearYaDisponible()` | ídem |
| `CP-CU14-70` | `servidor` | `AgendaServicePruebasCU14Test` | `cp70DesbloquearFranjaInexistente()` | ídem |
| `CP-CU14-71` | `servidor` | `AgendaServicePruebasCU14Test` | `cp71DesbloquearAgendaCerrada()` | ídem |
| `CP-CU14-72` | `servidor` | `AgendaServicePruebasCU14Test` | `cp72DisponibilidadRecursoYDia()` | ídem |
| `CP-CU14-73` | `servidor` | `AgendaServicePruebasCU14Test` | `cp73DisponibilidadSinCerradas()` | ídem |
| `CP-CU14-74` | `servidor` | `AgendaServicePruebasCU14Test` | `cp74DisponibilidadVacia()` | ídem |
| `CP-CU14-75` | `servidor` | `AgendaServicePruebasCU14Test` | `cp75DisponibilidadTodoBloqueado()` | ídem |
| `CP-CU14-76` | `servidor` | `AgendaServicePruebasCU14Test` | `cp76DisponibilidadRangoInvertido()` | ídem |
| `CP-CU14-77` | `servidor` | `AgendaServicePruebasCU14Test` | `cp77ComprobarLimitesFranja()` | ídem |
| `CP-CU14-78` | `servidor` | `AgendaServicePruebasCU14Test` | `cp78ComprobarInterior()` | ídem |
| `CP-CU14-79` | `servidor` | `AgendaServicePruebasCU14Test` | `cp79ComprobarSinAgenda()` | ídem |
| `CP-CU14-80` | `servidor` | `AgendaServicePruebasCU14Test` | `cp80ComprobarSinInicio()` | ídem |
| `CP-CU14-81` | `servidor` | `AgendaServicePruebasCU14Test` | `cp81ComprobarFranjaBloqueada()` | ídem |
| `CP-CU14-82` | `servidor` | `AgendaServicePruebasCU14Test` | `cp82ComprobarFinMasUno()` | ídem |
| `CP-CU14-83` | `servidor` | `AgendaServicePruebasCU14Test` | `cp83ComprobarInicioMenosUno()` | ídem |
| `CP-CU14-84` | `servidor` | `AgendaServicePruebasCU14Test` | `cp84ComprobarCruzaDosFranjas()` | ídem |
| `CP-CU14-85` | `servidor` | `AgendaServicePruebasCU14Test` | `cp85ComprobarAgendaCerrada()` | ídem |
| `CP-CU14-86` | `servidor` | `AgendaServicePruebasCU14Test` | `cp86ComprobarOtroDia()` | ídem |
| `CP-CU14-87` | `servidor` | `CitaServiceAgendaPruebasCU14Test` | `cp87CitaEnFranjaDisponible()` | [`CitaServiceAgendaPruebasCU14Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/citas/CitaServiceAgendaPruebasCU14Test.java) |
| `CP-CU14-88` | `servidor` | `CitaServiceAgendaPruebasCU14Test` | `cp88CitaEnFranjaBloqueada()` | ídem |
| `CP-CU14-89` | `servidor` | `CitaServiceAgendaPruebasCU14Test` | `cp89SinAgendaLaborable()` | ídem |
| `CP-CU14-90` | `servidor` | `CitaServiceAgendaPruebasCU14Test` | `cp90SinAgendaSabado()` | ídem |
| `CP-CU14-91` | `servidor` | `CitaServiceAgendaPruebasCU14Test` | `cp91AgendaEnSabado()` | ídem |
| `CP-CU14-92` | `servidor` | `CitaServiceAgendaPruebasCU14Test` | `cp92AgendaCerrada()` | ídem |
| `CP-CU14-93` | `servidor` | `CitaServiceAgendaPruebasCU14Test` | `cp93TrasEliminarAgenda()` | ídem |
| `CP-CU14-94` | `servidor` | `CitaServiceAgendaPruebasCU14Test` | `cp94TrasBloquearFranja()` | ídem |
| `CP-CU14-95` | `servidor` | `CitaServiceAgendaPruebasCU14Test` | `cp95ReprogramarAFranjaBloqueada()` | ídem |
| `CP-CU14-96` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp96CrearNominal()` | [`GestorAgendasClientePruebasCU14Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorAgendasClientePruebasCU14Test.java) |
| `CP-CU14-97` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp97CrearLimitesValidos()` | ídem |
| `CP-CU14-98` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp98CrearSinRecurso()` | ídem |
| `CP-CU14-99` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp99CrearSinFecha()` | ídem |
| `CP-CU14-100` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp100CrearFechaInexistente()` | ídem |
| `CP-CU14-101` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp101CrearAperturaBlanco()` | ídem |
| `CP-CU14-102` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp102CrearSinCierre()` | ídem |
| `CP-CU14-103` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp103CrearAperturaFormato()` | ídem |
| `CP-CU14-104` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp104CrearAperturaIgualCierre()` | ídem |
| `CP-CU14-105` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp105CrearObservaciones501()` | ídem |
| `CP-CU14-106` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp106CrearVariosErrores()` | ídem |
| `CP-CU14-107` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp107CrearYaExiste()` | ídem |
| `CP-CU14-108` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp108CrearRecursoInexistente()` | ídem |
| `CP-CU14-109` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp109CrearSinConexion()` | ídem |
| `CP-CU14-110` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp110Buscar()` | ídem |
| `CP-CU14-111` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp111BuscarSinAgenda()` | ídem |
| `CP-CU14-112` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp112BuscarSinDatos()` | ídem |
| `CP-CU14-113` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp113BuscarRangoSinFechas()` | ídem |
| `CP-CU14-114` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp114BuscarRangoUnDia()` | ídem |
| `CP-CU14-115` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp115BuscarRangoVarias()` | ídem |
| `CP-CU14-116` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp116BuscarRangoInvertido()` | ídem |
| `CP-CU14-117` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp117Cerrar()` | ídem |
| `CP-CU14-118` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp118CerrarYaCerrada()` | ídem |
| `CP-CU14-119` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp119Eliminar()` | ídem |
| `CP-CU14-120` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp120EliminarInexistente()` | ídem |
| `CP-CU14-121` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp121AnadirFranja()` | ídem |
| `CP-CU14-122` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp122AnadirBloqueada()` | ídem |
| `CP-CU14-123` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp123AnadirMotivo255()` | ídem |
| `CP-CU14-124` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp124AnadirDisponibleConMotivo()` | ídem |
| `CP-CU14-125` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp125AnadirSinInicio()` | ídem |
| `CP-CU14-126` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp126AnadirFinFormato()` | ídem |
| `CP-CU14-127` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp127AnadirInicioIgualFin()` | ídem |
| `CP-CU14-128` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp128AnadirBloqueadaSinMotivo()` | ídem |
| `CP-CU14-129` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp129AnadirMotivo256()` | ídem |
| `CP-CU14-130` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp130AnadirSolapada()` | ídem |
| `CP-CU14-131` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp131AnadirAgendaCerrada()` | ídem |
| `CP-CU14-132` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp132Modificar()` | ídem |
| `CP-CU14-133` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp133ModificarInicioPosterior()` | ídem |
| `CP-CU14-134` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp134ModificarFranjaInexistente()` | ídem |
| `CP-CU14-135` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp135Bloquear()` | ídem |
| `CP-CU14-136` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp136BloquearMotivo255()` | ídem |
| `CP-CU14-137` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp137BloquearMotivoBlanco()` | ídem |
| `CP-CU14-138` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp138BloquearSinMotivo()` | ídem |
| `CP-CU14-139` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp139BloquearMotivo256()` | ídem |
| `CP-CU14-140` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp140Desbloquear()` | ídem |
| `CP-CU14-141` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp141DesbloquearFranjaInexistente()` | ídem |
| `CP-CU14-142` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp142DisponibilidadSinFranjas()` | ídem |
| `CP-CU14-143` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp143DisponibilidadUnaFranja()` | ídem |
| `CP-CU14-144` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp144DisponibilidadVariasAgendas()` | ídem |
| `CP-CU14-145` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp145DisponibilidadSinRecurso()` | ídem |
| `CP-CU14-146` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp146DisponibilidadDesdeFormato()` | ídem |
| `CP-CU14-147` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp147DisponibilidadRangoInvertido()` | ídem |
| `CP-CU14-148` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp148DisponibilidadSinConexion()` | ídem |
| `CP-CU14-149` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp149CargarRecursos()` | ídem |
| `CP-CU14-150` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp150CargarRecursosVacio()` | ídem |
| `CP-CU14-151` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp151PuedeAdministrarAbierta()` | ídem |
| `CP-CU14-152` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp152PuedeAdministrarCerrada()` | ídem |
| `CP-CU14-153` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp153PuedeAdministrarNula()` | ídem |
| `CP-CU14-154` | `cliente` | `GestorAgendasClientePruebasCU14Test` | `cp154NombreRecursoDesconocido()` | ídem |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** en el cliente, `ServicioFalso` (clase interna) implementa `ServicioAgendas`, cuenta las llamadas, guarda lo que recibe en cada operación y lanza la `ExcepcionServicioAgendas` que pida el caso (`fallarCon(código, detalle)`). En el servidor no hace falta ningún doble: se usan `AgendaService`, `AgendaDAO` y `CitaService` reales. Sin Mockito ni dependencias nuevas.
- **Fixtures y determinismo:** BD H2 nueva en memoria por test (`BaseDatosAgendas.nueva()` y `BaseDatosCitas.nueva()`, modo MySQL) creada con `/sql/01_esquema.sql` y `/sql/02_datos.sql`, así que la agenda de ejemplo es la misma que en MySQL; `Clock.fixed` al miércoles 2026-12-02 a las 10:00 para los límites de «hoy»; helpers `crearA2()`, `crearA2ConDosFranjas()`, `datosAgenda(...)`, `franja(...)` y `assertCreacionRechazada(...)` para aislar cada clase inválida. CA-11 se comprueba creando un segundo `AgendaService` sobre la misma base de datos.
- **Integración con CU13:** `CitaServiceAgendaPruebasCU14Test` usa el constructor completo de `CitaService` con un `AgendaService` real sobre la misma base de datos (`DEC-122`) y los `PacientesSimulados` del autor de CU13.
- **Independencia:** no se modifica ningún test del autor ni código de producción; las clases de test son nuevas. Solo se reutilizan, sin cambiarlas, las clases de apoyo `BaseDatosAgendas`, `BaseDatosCitas` y `PacientesSimulados`.
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`). RN-01 (roles) queda fuera porque depende de CU23.

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn verify
mvn surefire-report:report-only
mvn clean test jacoco:report -Dtest='*PruebasCU14Test' -Dsurefire.failIfNoSpecifiedTests=false
```

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `servidor` | `AgendaServicePruebasCU14Test` | 86 | 86 | 0 | 0 | 0 | 3.504 |
| `servidor` | `CitaServiceAgendaPruebasCU14Test` | 9 | 9 | 0 | 0 | 0 | 0.350 |
| `cliente` | `GestorAgendasClientePruebasCU14Test` | 59 | 59 | 0 | 0 | 0 | 0.255 |
| **Total pruebas cruzadas CU14** | — | **154** | **154** | **0** | **0** | **0** | **4.109** |

Build completo (`mvn verify`, todos los tests del proyecto): 2279 tests (`comun` 346, `servidor` 1118, `cliente` 815), 0 fallos y 0 errores.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`).

Resultado de `mvn verify` (todos los tests del módulo):

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `dominio.Agenda` | `10 / 10` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `dominio.FranjaAgenda` | `8 / 8` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`678 / 721`** | **`94.0 %`** | **`98.1 %`** | **`97.8 %`** | ✅ |
| `servidor` | `agendas.AgendaService` | `82 / 90` | `91.1 %` | `94.7 %` | `95.4 %` | ✅ |
| `servidor` | `agendas.AgendaDAO` | `44 / 60` | `73.3 %` | `89.9 %` | `89.9 %` | ⚠️ |
| `servidor` | `agendas.AgendaException` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `citas.CitaService` | `74 / 78` | `94.9 %` | `95.4 %` | `95.6 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`1011 / 1113`** | **`90.8 %`** | **`94.8 %`** | **`95.7 %`** | ✅ |
| `cliente` | `logica.GestorAgendasCliente` | `88 / 91` | `96.7 %` | `100.0 %` | `99.7 %` | ✅ |
| `cliente` | `logica.MensajesAgendas` | `35 / 35` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.FormatosAgendas` | `7 / 8` | `87.5 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.EntradaAgenda` / `EntradaFranja` / `ResultadoAgendas` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente` *(sin `presentacion`)*** | **`1927 / 2065`** | **`93.3 %`** | **`97.5 %`** | **`97.1 %`** | ✅ |

`AgendaDAO` queda en un 73,3 % como clase, pero el umbral se exige por módulo y el `servidor` está en un 90,8 %. Sus ramas sin cubrir son de manejo de errores de SQL y de las transacciones (`SQLException`, rollback), que no se pueden provocar con H2 sin un doble de la conexión.

Ejecutando **solo** las pruebas cruzadas (`-Dtest='*PruebasCU14Test'`), las clases del CU14 quedan así: `AgendaService` 82/90 ramas (91,1 %), `GestorAgendasCliente` 86/91 (94,5 %) y `AgendaDAO` 34/60 (56,7 %), porque las consultas con filtros parciales y los errores de SQL los cubren las pruebas del autor (`AgendaDAOTest`). `CitaService` (35,9 %) solo se prueba aquí en su parte de agendas: el resto es de CU13. No se añadieron casos de caja blanca porque los tres módulos superan el 75 %.

Las 8 ramas de `AgendaService` que no cubre nadie son:
- buscar agendas o disponibilidad con «desde» pero sin «hasta» (`AgendaService.java:83` y `177`);
- `comprobar` con inicio pero sin fin (`AgendaService.java:190`);
- que el DAO no modifique ninguna fila justo después de haber encontrado la agenda o la franja (`AgendaService.java:95`, `104`, `146`, `158` y `169`). Solo pasaría si otro puesto la borra a la vez (concurrencia).

### 4.4 Defectos / No conformidades detectadas
- Ninguno: los 154 casos aprobados pasan en verde, sin tocar código de producción.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `servidor/target/reports/surefire.html` y `cliente/target/reports/surefire.html`
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html` y `cliente/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU08: Gestionar solicitudes de pruebas</strong></summary>

- **Caso de uso:** CU08 — Gestionar solicitudes de pruebas (RF08).
- **Responsable de las pruebas:** Pablo Pardo Sánchez (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Héctor Espinosa Navarro.
- **Módulos probados:** `comun`, `servidor` y `cliente`.
- **Criterio de diseño:** Clases de Equivalencia (CE) + Análisis de Valores Límite (AVL) + combinación **Each Use**, con aislamiento individual de las clases inválidas.
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`) · sockets locales mediante `ServerSocket(0)`.
- **Fecha:** 2026-12-11.
- **Rama / issue / PR:** `feature/pruebas-CU08` · issue #114 · PR pendiente.

---

## 1. Valores de prueba

### 1.1. Alcance y fuentes consultadas

- **Especificación:** `docs/casos-de-uso/CU08/CU08_Gestionar_solicitudes_de_pruebas.docx` (v0.1, 07/12/2026): flujos 6.1–6.3, FA-01 a FA-08, apartado 8 (datos y filtros), RN-01 a RN-07 y CA-01 a CA-10.
- **Decisiones aplicables:** `DEC-013`, `DEC-014`, `DEC-033`, `DEC-039`, `DEC-046`, `DEC-047`, `DEC-052`, `DEC-057`, `DEC-059`, `DEC-060`, `DEC-072`, `DEC-081`, `DEC-083`, `DEC-084`, `DEC-087`, `DEC-089`, `DEC-093`, `DEC-095`, `DEC-096`, `DEC-098`, `DEC-108`, `DEC-109` y `DEC-124`.
- **Clases bajo prueba:**
  - `comun`: `ProtocoloGestionSolicitudes` y `DetalleSolicitud`.
  - `servidor`: `GestionSolicitudesService` y `OperacionesGestionSolicitudes`.
  - `cliente`: `GestorGestionSolicitudesCliente`, `MensajesGestionSolicitudes`, `FabricaServicioGestionSolicitudes`, `ServicioGestionSolicitudesSocket` y `ServicioGestionSolicitudesEnMemoria`.
- **Clases reutilizadas de CU06 y CU13:** `SolicitudService`, `CitaService`, `CatalogoPruebas`, `ProtocoloSolicitudes`, `ProtocoloCitas`, `ValidadorSolicitud` y `ValidadorPaciente`. No se modifican.
- **Pruebas existentes:** no se modifican las pruebas ya existentes (`GestionSolicitudesServiceTest`, `OperacionesGestionSolicitudesTest`, `ProtocoloGestionSolicitudesTest`, `GestorGestionSolicitudesClienteTest`, `ServicioGestionSolicitudesEnMemoriaTest`, si existe, ni las pruebas de CU06/CU13). Las pruebas cruzadas se implementan en clases nuevas `*PruebasCU08Test`.
- La búsqueda por protocolo `BUSCAR_SOLICITUDES` y el catálogo `LISTAR_TIPOS_PRUEBA_ACTIVOS` son operaciones de CU06. No se duplican sus pruebas de protocolo; de CU08 se prueba el gestor cliente y el servicio reutilizado.
- **Fecha fija en los tests:** 2026-12-11, con `Clock.fixed(...)` y zona `Europe/Madrid` en el servicio en memoria.

**Fixtures principales:**

| Fixture | Estado y características |
| :--- | :--- |
| `S1` | Solicitud de `medico1`, `PENDIENTE_DE_CITAR`, sin cita, DNI `12345678Z`, tipo 1, prioridad `URGENTE`, fecha `2026-12-11T09:00`. |
| `S2` | Solicitud de `medico1`, `CITADA`, cita `C1` (`PROGRAMADA`, `2026-12-15T10:00`, recurso 2), DNI `X1234567L`, tipo 2. |
| `S3` | Solicitud de `medico1`, `REALIZADA`, cita `C2` (`REALIZADA`), DNI `12345678Z`, tipo 4. |
| `S4` | Solicitud de `medico2`, `PENDIENTE_DE_CITAR`, DNI `12345678Z`, tipo 3. |
| `S6` | Solicitud de `medico1`, `CANCELADA`, sin cita, DNI `12345678Z`, tipo 5. |
| `C1` | Cita de `S2`, `PROGRAMADA`, recurso 2, fecha `2026-12-15T10:00`. |
| `C2` | Cita de `S3`, `REALIZADA`, recurso 4. |

Se utiliza el helper `s1Con(campo, valor)` para aislar cada valor inválido.

**Dobles de prueba iniciales:**

- **Servidor:** `ICitaService` falso para lanzar `CitaException` al cancelar y comprobar que la solicitud no cambia.
- **Cliente:** `ServicioFalso`, que implementa `ServicioGestionSolicitudes`, registra las llamadas y lanza la `ExcepcionServicioSolicitudes` solicitada por cada caso. No se utilizan Mockito ni dependencias nuevas.

**Exclusiones:**

- La capa JavaFX (`es.uclm.esi.iso2.cliente.presentacion`) queda fuera de las pruebas JUnit (`DEC-060`).
- `FA-05` (no confirmar la cancelación) pertenece a la capa JavaFX y se verifica manualmente.
- La consulta de agendas de CU14 queda fuera de CU08 (`DEC-108`).

### 1.2. Variables, clases de equivalencia y valores límite

Leyenda: **CEV / CEI** = clase de equivalencia válida / inválida · **AVL-V / AVL-I** = valor límite válido / inválido · **CG** = conjetura de errores. Cada etiqueta está cubierta por exactamente un caso (Each Use).

| Clase bajo prueba | Clases válidas | Clases inválidas |
| :--- | :--- | :--- |
| `ProtocoloGestionSolicitudes` (`comun`) | `CEV-1`: detalle sin cita (12 campos).<br>`CEV-2`: detalle con cita (22 campos).<br>`CEV-3`: petición de detalle.<br>`CEV-4` (CG): petición de cancelar con `;` en el médico.<br>`CEV-5` (CG): textos nulos. | `AVL-I1`: detalle con 11 campos.<br>`CEI-1`: `n = 0` con campos de cita de más.<br>`CEI-2`: `n = 1` sin campos de cita.<br>`CEI-3`: indicador distinto de 0 y 1.<br>`CEI-4`: id de solicitud no numérico.<br>`CEI-5`: id de cita no numérico.<br>`CEI-6` (CG): solicitud nula. |
| `GestionSolicitudesService` (`servidor`) | `CEV-6`: detalle pendiente.<br>`CEV-7`: detalle citado.<br>`CEV-8` (CG): recurso fuera de catálogo.<br>`CEV-9`: cancelar pendiente.<br>`CEV-10`: cancelar citada.<br>`CEV-11` (CG): citada sin `idCita`. | `CEI-7`: solicitud inexistente.<br>`CEI-8`: solicitud de otro médico.<br>`CEI-9` / `AVL-I2`: médico vacío.<br>`CEI-10` / `AVL-I3`: médico de 21 caracteres.<br>`CEI-11`: tipo de prueba inexistente.<br>`CEI-12`: cita inexistente.<br>`CEI-13`: error de cita (conserva código).<br>`CEI-14`: solicitud `REALIZADA`.<br>`CEI-15`: solicitud `CANCELADA`.<br>`CEI-16`: cita no cancelable.<br>`CEI-17`: `CITADA` con cita inexistente.<br>`CEI-18`: error al marcar cancelada. |
| `OperacionesGestionSolicitudes` (`servidor`) | `CEV-12`: detalle.<br>`CEV-13`: cancelar.<br>`CEV-14`: id con espacios. | `CEI-19`: error del servicio → `ERROR;código;detalle`.<br>`CEI-20`: id vacío.<br>`CEI-21`: id no numérico.<br>`CEI-22` / `AVL-I4`: un argumento de menos.<br>`CEI-23` / `AVL-I5`: un argumento de más.<br>`CEI-24`: operación desconocida.<br>`CEI-25` (CG): escape incompleto. |
| `GestorGestionSolicitudesCliente` (`cliente`) | `CEV-15`: cargar tipos.<br>`CEV-16`: buscar sin filtros.<br>`CEV-17`: buscar con filtros válidos.<br>`CEV-18`: detalle.<br>`CEV-19`: cancelar.<br>`CEV-20`: `esCancelable`.<br>`CEV-21`: confirmación sin cita.<br>`CEV-22`: confirmación con cita.<br>`CEV-23`: texto de cita vacía.<br>`CEV-24`: texto de cita con recurso.<br>`CEV-25` (CG): recurso sin nombre.<br>`CEV-26`: identificador del médico. | `CEI-26`: DNI no válido.<br>`CEI-27`: «Desde» no válida.<br>`CEI-28`: «Hasta» no válida.<br>`CEI-29`: «Hasta» < «Desde».<br>`CEI-30`: error de campo del servidor.<br>`CEI-31`: error de negocio.<br>`CEI-32`: sin conexión.<br>`CEI-33`: error de catálogo.<br>`CEI-34`: campo obligatorio sin detalle. |
| `MensajesGestionSolicitudes` (`cliente`) | `CEV-27`: `SOLICITUD_NO_ENCONTRADA`.<br>`CEV-28`: `SOLICITUD_NO_MODIFICABLE`.<br>`CEV-29`: `CITA_NO_MODIFICABLE`.<br>`CEV-30`: códigos delegados en CU06. | — |
| `FabricaServicioGestionSolicitudes` (`cliente`) | `CEV-31`: modo memoria.<br>`CEV-32`: valores por defecto.<br>`CEV-33` / `AVL-V1`: puertos 1 y 65535.<br>`CEV-34`: médico por defecto. | `CEI-35`: modo desconocido.<br>`CEI-36` / `AVL-I6`: puerto no numérico, 0 o 65536. |
| `ServicioGestionSolicitudesSocket` (`cliente`) | `CEV-35`: detalle sin cita.<br>`CEV-36`: detalle con cita.<br>`CEV-37`: solicitud cancelada.<br>`CEV-38`: listar tipos (CU06).<br>`CEV-39`: buscar (CU06).<br>`CEV-40`: host y puerto. | `CEI-37`: respuesta `ERROR`.<br>`CEI-38`: respuesta fuera de protocolo.<br>`CEI-39`: el servidor cierra sin responder.<br>`CEI-40`: detalle con campo de menos.<br>`CEI-41`: cita con datos no válidos.<br>`CEI-42`: sin servidor. |
| `ServicioGestionSolicitudesEnMemoria` (`cliente`) | `CEV-41`: catálogo.<br>`CEV-42`: datos de ejemplo.<br>`CEV-43`: detalle pendiente.<br>`CEV-44`: detalle citado.<br>`CEV-45` (CG): tipo desconocido.<br>`CEV-46` (CG): cita no cargada.<br>`CEV-47`: cancelar pendiente.<br>`CEV-48`: cancelar citada.<br>`CEV-49` (CG): `CITADA` sin `idCita`.<br>`CEV-50`: acceso a citas (existente / ausente). | `CEI-43`: solicitud de otro médico.<br>`CEI-44`: solicitud inexistente.<br>`CEI-45` / `AVL-I7`: sin médico.<br>`CEI-46` / `AVL-I8`: médico de 21 caracteres.<br>`CEI-47`: solicitud `REALIZADA`.<br>`CEI-48`: cita `CANCELADA`.<br>`CEI-49`: cita `REALIZADA`.<br>`CEI-50`: cita ya iniciada.<br>`CEI-51`: `CITADA` sin cita en memoria.<br>`CEI-52`: cita de otro médico.<br>`CEI-53`: cancelar solicitud inexistente. |

### 1.3. Reglas de negocio y flujos alternativos / excepción cubiertos

- **RN-01:** un médico solo consulta y cancela sus solicitudes; las ajenas se tratan como inexistentes (CP-20, CP-90, CP-102).
- **RN-03:** solo se cancelan `PENDIENTE_DE_CITAR` y `CITADA` (CP-26, CP-27, CP-46, CP-97).
- **RN-04 / DEC-109:** al cancelar una solicitud `CITADA` se cancela su cita con el motivo «Solicitud cancelada por el médico» (CP-17, CP-48, CP-95).
- **RN-07 / DEC-108:** las agendas quedan fuera de CU08.
- **FA-04:** solicitud inexistente o ajena (CP-19, CP-20, CP-62, CP-91).
- **FA-05:** no confirmar la cancelación pertenece a la capa JavaFX; se verifica manualmente.
- **FA-06:** solicitud `REALIZADA` o `CANCELADA` no cancelable (CP-26, CP-27, CP-58, CP-63).
- **FA-07:** si la cita no se puede cancelar, la solicitud no cambia (CP-25, CP-28, CP-64, CP-100).
- **FA-08:** sin conexión el cliente devuelve `sinConexion` (CP-59, CP-77, CP-82).
- Los filtros de búsqueda (FA-01 a FA-03) se validan en el gestor cliente (CP-42, CP-43, CP-53 a CP-56); la búsqueda en servidor es de CU06 y no se prueba aquí.

---

## 2. Combinarlos

Se aplica **Each Use** sobre las clases y límites válidos. Cada clase o límite inválido se ejecuta en un caso aislado, con el resto de parámetros válidos. Cada etiqueta de 1.2 aparece en un único caso: **50 casos válidos y 54 inválidos, 104 en total**. El resultado esperado figura en la descripción de cada caso.

### 2.1. Casos de prueba válidos (Each Use)

| ID | Clase / método | Caso y resultado esperado | Cubre |
| :--- | :--- | :--- | :--- |
| `CP-CU08-01` | `ProtocoloGestionSolicitudes` | El detalle sin cita ocupa 12 campos y se lee igual que se envió | `CEV-1` |
| `CP-CU08-02` | `ProtocoloGestionSolicitudes` | El detalle con cita ocupa 22 campos e incluye cita y recurso | `CEV-2` |
| `CP-CU08-03` | `ProtocoloGestionSolicitudes` | La petición de detalle lleva operación, médico y solicitud | `CEV-3` |
| `CP-CU08-04` | `ProtocoloGestionSolicitudes` | La petición de cancelar escapa el punto y coma del médico | `CEV-4` (CG) |
| `CP-CU08-05` | `ProtocoloGestionSolicitudes` | Los textos nulos del detalle se guardan como cadena vacía | `CEV-5` (CG) |
| `CP-CU08-13` | `GestionSolicitudesService.obtenerDetalle` | Solicitud pendiente: trae el tipo y no tiene cita | `CEV-6` |
| `CP-CU08-14` | `GestionSolicitudesService.obtenerDetalle` | Solicitud citada: trae la cita y el recurso | `CEV-7` |
| `CP-CU08-15` | `GestionSolicitudesService.obtenerDetalle` | Recurso fuera del catálogo: el nombre queda vacío | `CEV-8` (CG) |
| `CP-CU08-16` | `GestionSolicitudesService.cancelarSolicitud` | Solicitud pendiente: queda cancelada sin tocar citas | `CEV-9` |
| `CP-CU08-17` | `GestionSolicitudesService.cancelarSolicitud` | Solicitud citada: cancela la cita con el motivo de RN-04 | `CEV-10` |
| `CP-CU08-18` | `GestionSolicitudesService.cancelarSolicitud` | `CITADA` sin `idCita`: se cancela sin llamar a CU13 | `CEV-11` (CG) |
| `CP-CU08-31` | `OperacionesGestionSolicitudes` | `OBTENER_DETALLE_SOLICITUD` devuelve el detalle del servicio | `CEV-12` |
| `CP-CU08-32` | `OperacionesGestionSolicitudes` | `CANCELAR_SOLICITUD` devuelve la solicitud cancelada | `CEV-13` |
| `CP-CU08-35` | `OperacionesGestionSolicitudes` | Un identificador con espacios se recorta antes de usarlo | `CEV-14` |
| `CP-CU08-41` | `GestorGestionSolicitudesCliente` | Cargar los tipos devuelve el catálogo sin mensaje | `CEV-15` |
| `CP-CU08-42` | `GestorGestionSolicitudesCliente.buscar` | Sin filtros usa el médico y un filtro vacío | `CEV-16` |
| `CP-CU08-43` | `GestorGestionSolicitudesCliente.buscar` | Con filtros válidos normaliza DNI y fechas | `CEV-17` |
| `CP-CU08-44` | `GestorGestionSolicitudesCliente.obtenerDetalle` | Devuelve la solicitud y su cita | `CEV-18` |
| `CP-CU08-45` | `GestorGestionSolicitudesCliente.cancelar` | Devuelve el mensaje de confirmación | `CEV-19` |
| `CP-CU08-46` | `GestorGestionSolicitudesCliente.esCancelable` | Solo son cancelables las pendientes o citadas | `CEV-20` |
| `CP-CU08-47` | `GestorGestionSolicitudesCliente.confirmacionCancelar` | Sin cita solo pregunta por la solicitud | `CEV-21` |
| `CP-CU08-48` | `GestorGestionSolicitudesCliente.confirmacionCancelar` | Con cita añade fecha y motivo | `CEV-22` |
| `CP-CU08-49` | `GestorGestionSolicitudesCliente.textoCita` | Sin cita el texto es un guion | `CEV-23` |
| `CP-CU08-50` | `GestorGestionSolicitudesCliente.textoCita` | Incluye fecha, hora y recurso | `CEV-24` |
| `CP-CU08-51` | `GestorGestionSolicitudesCliente.textoCita` | Sin nombre de recurso muestra su identificador | `CEV-25` (CG) |
| `CP-CU08-52` | `GestorGestionSolicitudesCliente` | El gestor conserva el identificador del médico | `CEV-26` |
| `CP-CU08-62` | `MensajesGestionSolicitudes` | `SOLICITUD_NO_ENCONTRADA` usa el mensaje de FA-04 | `CEV-27` |
| `CP-CU08-63` | `MensajesGestionSolicitudes` | `SOLICITUD_NO_MODIFICABLE` usa el mensaje de FA-06 | `CEV-28` |
| `CP-CU08-64` | `MensajesGestionSolicitudes` | `CITA_NO_MODIFICABLE` usa el mensaje de FA-07 | `CEV-29` |
| `CP-CU08-65` | `MensajesGestionSolicitudes` | Los demás códigos se delegan en CU06 | `CEV-30` |
| `CP-CU08-66` | `FabricaServicioGestionSolicitudes` | El modo memoria crea el servicio con los datos del médico | `CEV-31` |
| `CP-CU08-67` | `FabricaServicioGestionSolicitudes` | Por defecto crea un servicio socket en `localhost:5050` | `CEV-32` |
| `CP-CU08-68` | `FabricaServicioGestionSolicitudes` | Los puertos 1 y 65535 son válidos y el host se recorta | `CEV-33`, `AVL-V1` |
| `CP-CU08-69` | `FabricaServicioGestionSolicitudes` | El médico por defecto es `medico1` y se puede cambiar | `CEV-34` |
| `CP-CU08-72` | `ServicioGestionSolicitudesSocket` | Por socket llega el detalle sin cita | `CEV-35` |
| `CP-CU08-73` | `ServicioGestionSolicitudesSocket` | Por socket llega el detalle con cita y recurso | `CEV-36` |
| `CP-CU08-74` | `ServicioGestionSolicitudesSocket` | Por socket llega la solicitud cancelada | `CEV-37` |
| `CP-CU08-80` | `ServicioGestionSolicitudesSocket` | Listar tipos de prueba delega en CU06 | `CEV-38` |
| `CP-CU08-81` | `ServicioGestionSolicitudesSocket` | Buscar solicitudes delega en CU06 | `CEV-39` |
| `CP-CU08-83` | `ServicioGestionSolicitudesSocket` | El servicio conserva host y puerto | `CEV-40` |
| `CP-CU08-84` | `ServicioGestionSolicitudesEnMemoria` | El catálogo en memoria tiene los cinco tipos activos | `CEV-41` |
| `CP-CU08-85` | `ServicioGestionSolicitudesEnMemoria` | Los datos de ejemplo dejan tres solicitudes al médico y una fuera | `CEV-42` |
| `CP-CU08-86` | `ServicioGestionSolicitudesEnMemoria.obtenerDetalle` | Detalle pendiente: nombre del tipo y sin cita | `CEV-43` |
| `CP-CU08-87` | `ServicioGestionSolicitudesEnMemoria.obtenerDetalle` | Detalle citado: cita y nombre del recurso | `CEV-44` |
| `CP-CU08-88` | `ServicioGestionSolicitudesEnMemoria.obtenerDetalle` | Tipo desconocido: nombre del tipo vacío | `CEV-45` (CG) |
| `CP-CU08-89` | `ServicioGestionSolicitudesEnMemoria.obtenerDetalle` | Cita no cargada en memoria: detalle sin cita | `CEV-46` (CG) |
| `CP-CU08-94` | `ServicioGestionSolicitudesEnMemoria.cancelar` | Solicitud pendiente: queda cancelada | `CEV-47` |
| `CP-CU08-95` | `ServicioGestionSolicitudesEnMemoria.cancelar` | Solicitud citada: cancela la cita con el motivo (RN-04) | `CEV-48` |
| `CP-CU08-96` | `ServicioGestionSolicitudesEnMemoria.cancelar` | `CITADA` sin `idCita`: se cancela sin tocar citas | `CEV-49` (CG) |
| `CP-CU08-104` | `ServicioGestionSolicitudesEnMemoria.cita` | El acceso a citas distingue entre existente y ausente | `CEV-50` |

### 2.2. Casos de prueba inválidos y de excepción (aislados)

| ID | Clase / método | Caso y resultado esperado | Cubre |
| :--- | :--- | :--- | :--- |
| `CP-CU08-06` | `ProtocoloGestionSolicitudes` | Un detalle con 11 campos no se puede leer | `AVL-I1` |
| `CP-CU08-07` | `ProtocoloGestionSolicitudes` | `n = 0` con campos de cita de más no se puede leer | `CEI-1` |
| `CP-CU08-08` | `ProtocoloGestionSolicitudes` | `n = 1` sin los campos de la cita no se puede leer | `CEI-2` |
| `CP-CU08-09` | `ProtocoloGestionSolicitudes` | Un indicador de cita distinto de 0 y 1 no se puede leer | `CEI-3` |
| `CP-CU08-10` | `ProtocoloGestionSolicitudes` | Un identificador de solicitud no numérico no se puede leer | `CEI-4` |
| `CP-CU08-11` | `ProtocoloGestionSolicitudes` | Una cita con identificador no numérico no se puede leer | `CEI-5` |
| `CP-CU08-12` | `ProtocoloGestionSolicitudes` | Una solicitud nula no puede formar un detalle | `CEI-6` (CG) |
| `CP-CU08-19` | `GestionSolicitudesService` | Solicitud inexistente: `SOLICITUD_NO_ENCONTRADA` | `CEI-7`, FA-04 |
| `CP-CU08-20` | `GestionSolicitudesService` | Solicitud de otro médico: se trata como inexistente | `CEI-8`, RN-01 |
| `CP-CU08-21` | `GestionSolicitudesService` | Sin identificador de médico no se consulta nada | `CEI-9`, `AVL-I2` |
| `CP-CU08-22` | `GestionSolicitudesService` | Identificador de médico de 21 caracteres no válido | `CEI-10`, `AVL-I3` |
| `CP-CU08-23` | `GestionSolicitudesService` | Tipo de prueba inexistente: `TIPO_PRUEBA_NO_ENCONTRADO` | `CEI-11` |
| `CP-CU08-24` | `GestionSolicitudesService` | Cita inexistente: `CITA_NO_ENCONTRADA` | `CEI-12` |
| `CP-CU08-25` | `GestionSolicitudesService` | Un error de la cita conserva su código y detalle | `CEI-13`, FA-07 |
| `CP-CU08-26` | `GestionSolicitudesService` | Solicitud `REALIZADA` no se puede cancelar | `CEI-14`, RN-03 |
| `CP-CU08-27` | `GestionSolicitudesService` | Solicitud `CANCELADA` no se puede volver a cancelar | `CEI-15`, RN-03 |
| `CP-CU08-28` | `GestionSolicitudesService` | Si la cita no se puede cancelar, la solicitud no cambia | `CEI-16`, FA-07 |
| `CP-CU08-29` | `GestionSolicitudesService` | Si la cita de una `CITADA` no existe, no se cancela la solicitud | `CEI-17` |
| `CP-CU08-30` | `GestionSolicitudesService` | Un error al marcar cancelada se propaga sin cambiar la solicitud | `CEI-18` |
| `CP-CU08-33` | `OperacionesGestionSolicitudes` | Un error del servicio se convierte en `ERROR;código;detalle` | `CEI-19` |
| `CP-CU08-34` | `OperacionesGestionSolicitudes` | Identificador vacío: falta y no llega al servicio | `CEI-20` |
| `CP-CU08-36` | `OperacionesGestionSolicitudes` | Identificador no numérico no válido | `CEI-21` |
| `CP-CU08-37` | `OperacionesGestionSolicitudes` | Petición con un argumento de menos no válida | `CEI-22`, `AVL-I4` |
| `CP-CU08-38` | `OperacionesGestionSolicitudes` | Petición con un argumento de más no válida | `CEI-23`, `AVL-I5` |
| `CP-CU08-39` | `OperacionesGestionSolicitudes` | Operación desconocida no válida | `CEI-24` |
| `CP-CU08-40` | `OperacionesGestionSolicitudes` | Escape incompleto: no es una petición válida | `CEI-25` (CG) |
| `CP-CU08-53` | `GestorGestionSolicitudesCliente` | DNI no válido: se marca sin llamar al servicio | `CEI-26` |
| `CP-CU08-54` | `GestorGestionSolicitudesCliente` | «Desde» no válida: se marca sin llamar al servicio | `CEI-27` |
| `CP-CU08-55` | `GestorGestionSolicitudesCliente` | «Hasta» no válida: se marca sin llamar al servicio | `CEI-28` |
| `CP-CU08-56` | `GestorGestionSolicitudesCliente` | «Hasta» anterior a «Desde»: se marca sin llamar al servicio | `CEI-29`, FA-03 |
| `CP-CU08-57` | `GestorGestionSolicitudesCliente` | Un error de campo del servidor marca el campo indicado | `CEI-30` |
| `CP-CU08-58` | `GestorGestionSolicitudesCliente` | Un error de negocio usa el mensaje de CU08 | `CEI-31`, FA-06 |
| `CP-CU08-59` | `GestorGestionSolicitudesCliente` | Sin conexión devuelve `sinConexion` | `CEI-32`, FA-08 |
| `CP-CU08-60` | `GestorGestionSolicitudesCliente` | Un error de catálogo se traduce a su mensaje | `CEI-33` |
| `CP-CU08-61` | `GestorGestionSolicitudesCliente` | Campo obligatorio sin detalle usa el mensaje general | `CEI-34` |
| `CP-CU08-70` | `FabricaServicioGestionSolicitudes` | Un modo desconocido no es válido | `CEI-35` |
| `CP-CU08-71` | `FabricaServicioGestionSolicitudes` | Puerto no numérico, 0 o 65536 no válido | `CEI-36`, `AVL-I6` |
| `CP-CU08-75` | `ServicioGestionSolicitudesSocket` | Una respuesta de error conserva código y detalle | `CEI-37` |
| `CP-CU08-76` | `ServicioGestionSolicitudesSocket` | Respuesta fuera de protocolo: `RESPUESTA_NO_VALIDA` | `CEI-38` |
| `CP-CU08-77` | `ServicioGestionSolicitudesSocket` | Si el servidor cierra sin responder: `SIN_CONEXION` | `CEI-39`, FA-08 |
| `CP-CU08-78` | `ServicioGestionSolicitudesSocket` | Detalle con un campo de menos: `RESPUESTA_NO_VALIDA` | `CEI-40` |
| `CP-CU08-79` | `ServicioGestionSolicitudesSocket` | Cita con datos no válidos: `RESPUESTA_NO_VALIDA` | `CEI-41` |
| `CP-CU08-82` | `ServicioGestionSolicitudesSocket` | Sin servidor: `SIN_CONEXION` | `CEI-42`, FA-08 |
| `CP-CU08-90` | `ServicioGestionSolicitudesEnMemoria` | La solicitud de otro médico no existe para este médico | `CEI-43`, RN-01 |
| `CP-CU08-91` | `ServicioGestionSolicitudesEnMemoria` | Una solicitud inexistente no se encuentra | `CEI-44`, FA-04 |
| `CP-CU08-92` | `ServicioGestionSolicitudesEnMemoria` | Sin identificador de médico no se consulta nada | `CEI-45`, `AVL-I7` |
| `CP-CU08-93` | `ServicioGestionSolicitudesEnMemoria` | Un médico de 21 caracteres no es válido | `CEI-46`, `AVL-I8` |
| `CP-CU08-97` | `ServicioGestionSolicitudesEnMemoria` | Una solicitud `REALIZADA` no se puede cancelar | `CEI-47`, RN-03 |
| `CP-CU08-98` | `ServicioGestionSolicitudesEnMemoria` | Una cita `CANCELADA` no se puede cancelar otra vez | `CEI-48` |
| `CP-CU08-99` | `ServicioGestionSolicitudesEnMemoria` | Una cita `REALIZADA` no se puede cancelar | `CEI-49` |
| `CP-CU08-100` | `ServicioGestionSolicitudesEnMemoria` | Una cita que ya empezó no se puede cancelar | `CEI-50`, FA-07 |
| `CP-CU08-101` | `ServicioGestionSolicitudesEnMemoria` | Si falta la cita de una `CITADA`, no se cancela la solicitud | `CEI-51` |
| `CP-CU08-102` | `ServicioGestionSolicitudesEnMemoria` | La cita de otro médico se trata como inexistente | `CEI-52`, RN-01 |
| `CP-CU08-103` | `ServicioGestionSolicitudesEnMemoria` | Cancelar una solicitud inexistente no la encuentra | `CEI-53` |

### 2.3. Casos adicionales de caja blanca

El diseño inicial aprobado contenía 97 casos. Durante la implementación se añadieron 7 (`CP-CU08-98` a `CP-CU08-104`) para ejercitar ramas de `ServicioGestionSolicitudesEnMemoria` no cubiertas por los casos de caja negra. El total final es de **104 casos**.

---

## 3. Escribir el test

### 3.1. Trazabilidad entre casos de prueba y tests JUnit 6

La auditoría final comprobó la existencia, unicidad y trazabilidad de los 104 identificadores de caso de prueba. Cada método incluye un `@DisplayName("CP-CU08-nn: ...")` para identificar el caso asociado.

**Archivos de referencia:**

| Referencia | Archivo | Ruta en el repositorio |
| :--- | :--- | :--- |
| F1 | `ProtocoloGestionSolicitudesPruebasCU08Test.java` | `comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloGestionSolicitudesPruebasCU08Test.java` |
| F2 | `GestionSolicitudesServicePruebasCU08Test.java` | `servidor/src/test/java/es/uclm/esi/iso2/servidor/gestionsolicitudes/GestionSolicitudesServicePruebasCU08Test.java` |
| F3 | `OperacionesGestionSolicitudesPruebasCU08Test.java` | `servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesGestionSolicitudesPruebasCU08Test.java` |
| F4 | `GestorGestionSolicitudesClientePruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorGestionSolicitudesClientePruebasCU08Test.java` |
| F5 | `MensajesGestionSolicitudesPruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/MensajesGestionSolicitudesPruebasCU08Test.java` |
| F6 | `FabricaServicioGestionSolicitudesPruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioGestionSolicitudesPruebasCU08Test.java` |
| F7 | `ServicioGestionSolicitudesSocketPruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioGestionSolicitudesSocketPruebasCU08Test.java` |
| F8 | `ServicioGestionSolicitudesEnMemoriaPruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioGestionSolicitudesEnMemoriaPruebasCU08Test.java` |

**Trazabilidad auditada:**

| ID de caso | Módulo | Clase de test |
| :--- | :--- | :--- |
| `CP-CU08-01` a `CP-CU08-12` | `comun` | `ProtocoloGestionSolicitudesPruebasCU08Test` |
| `CP-CU08-13` a `CP-CU08-30` | `servidor` | `GestionSolicitudesServicePruebasCU08Test` |
| `CP-CU08-31` a `CP-CU08-40` | `servidor` | `OperacionesGestionSolicitudesPruebasCU08Test` |
| `CP-CU08-41` a `CP-CU08-61` | `cliente` | `GestorGestionSolicitudesClientePruebasCU08Test` |
| `CP-CU08-62` a `CP-CU08-65` | `cliente` | `MensajesGestionSolicitudesPruebasCU08Test` |
| `CP-CU08-66` a `CP-CU08-71` | `cliente` | `FabricaServicioGestionSolicitudesPruebasCU08Test` |
| `CP-CU08-72` a `CP-CU08-83` | `cliente` | `ServicioGestionSolicitudesSocketPruebasCU08Test` |
| `CP-CU08-84` a `CP-CU08-104` | `cliente` | `ServicioGestionSolicitudesEnMemoriaPruebasCU08Test` |


### 3.2. Dobles de prueba, fixtures y notas de implementación

- **Dobles y stubs propios:**
  - `SolicitudesFalsas`, `CitasFalsas` y `CatalogoFalso` en el test de `GestionSolicitudesService`, implementando `ISolicitudService`, `ICitaService` e `ICatalogoPruebas`.
  - `ServicioFalso` en los tests de `OperacionesGestionSolicitudes` y `GestorGestionSolicitudesCliente`, implementando `ServicioGestionSolicitudes`.
  - `ServidorDePrueba` con `ServerSocket(0)` y respuestas guionizadas en el test del servicio por sockets.
  - No se utilizan Mockito ni dependencias nuevas.
- **Fixtures y determinismo:**
  - Fechas fijas: 2026-12-11 a las 09:00 en servidor y 2026-12-11 a las 10:00 en el servicio en memoria.
  - `Clock.fixed(...)` con zona `Europe/Madrid` en el servicio en memoria.
  - Solicitudes y citas nominales reutilizables, sin dependencia de red externa ni del orden de ejecución.
  - Los datos nominales son equivalentes a los incluidos en `02_datos.sql`.
  - Los tests nuevos de servicio y cliente no levantan H2 para no duplicar la integración ya existente.
- **Exclusiones:** `es.uclm.esi.iso2.cliente.presentacion` queda excluido del cálculo de cobertura por `DEC-060`.
- **Casos adicionales:** el test del servicio en memoria incluye los siete casos añadidos, `CP-CU08-98` a `CP-CU08-104`.

---

## 4. Informes

### 4.1. Comandos ejecutados

```bash
mvn -B clean verify
mvn -B surefire-report:report-only
```

La ejecución auditada de `mvn -B clean verify` se realizó el **11/12/2026 a las 20:06:49**, con una duración de **26,111 segundos**, y terminó con `BUILD SUCCESS`.

### 4.2. Resultados de ejecución (Maven Surefire)

**Clases de test de CU08:**

| Módulo | Clase de test |
| :--- | :--- |
| `comun` | `ProtocoloGestionSolicitudesPruebasCU08Test` |
| `servidor` | `GestionSolicitudesServicePruebasCU08Test` |
| `servidor` | `OperacionesGestionSolicitudesPruebasCU08Test` |
| `cliente` | `GestorGestionSolicitudesClientePruebasCU08Test` |
| `cliente` | `MensajesGestionSolicitudesPruebasCU08Test` |
| `cliente` | `FabricaServicioGestionSolicitudesPruebasCU08Test` |
| `cliente` | `ServicioGestionSolicitudesSocketPruebasCU08Test` |
| `cliente` | `ServicioGestionSolicitudesEnMemoriaPruebasCU08Test` |

La auditoría confirma que los **104 casos de CU08 pasan**. Los totales de ejecución de la compilación completa, para todos los tests del proyecto, son:

| Módulo | Tests ejecutados |
| :--- | ---: |
| `comun` | 358 |
| `servidor` | 1051 |
| `cliente` | 820 |
| **Total del proyecto** | **2229** |

El informe Surefire auditado no proporciona un desglose numérico separado de ejecutados, pasados, fallidos, errores y omitidos para las ocho clases de CU08; por ello no se atribuyen cifras individuales que no aparecen en los resultados disponibles.

**Incidencia de recuento en servidor:** el XML de `CitaServiceTest` declara `tests="35"`, pero contiene 36 nodos `<testcase>` (8 + 3 + 3 + 5 + 17). Maven cuenta los 36 casos ejecutados, por lo que el total correcto del módulo servidor es **1051**, no 1050.

### 4.3. Cobertura de código (JaCoCo)

El umbral mínimo exigido es **≥ 75 % de cobertura de ramas (`BRANCH`) por módulo**, de acuerdo con `DEC-033` y `DEC-060`.

Los porcentajes siguientes corresponden a **la cobertura global de cada módulo**, calculada con todos los tests del proyecto, y no exclusivamente a CU08.

| Módulo | Ramas cubiertas | Cobertura de ramas | Umbral mínimo | Estado |
| :--- | ---: | ---: | ---: | :---: |
| `comun` | 682 / 721 | **94,59 %** | 75 % | ✅ |
| `servidor` | 1012 / 1113 | **90,93 %** | 75 % | ✅ |
| `cliente` | 1968 / 2065 | **95,30 %** | 75 % | ✅ |

Los porcentajes anteriores corresponden al resumen global de cada módulo. Las clases que participan en CU08 son:

| Módulo | Paquete / clase bajo prueba |
| :--- | :--- |
| `comun` | `comun.protocolo.ProtocoloGestionSolicitudes` |
| `comun` | `comun.dominio.DetalleSolicitud` |
| `servidor` | `servidor.gestionsolicitudes.GestionSolicitudesService` |
| `servidor` | `servidor.red.OperacionesGestionSolicitudes` |
| `cliente` | `cliente.logica.GestorGestionSolicitudesCliente` |
| `cliente` | `cliente.logica.MensajesGestionSolicitudes` |
| `cliente` | `cliente.servicio.FabricaServicioGestionSolicitudes` |
| `cliente` | `cliente.servicio.ServicioGestionSolicitudesSocket` |
| `cliente` | `cliente.servicio.ServicioGestionSolicitudesEnMemoria` |

La clase con menor cobertura de ramas es `ServicioGestionSolicitudesEnMemoria`, con **40 de 52 ramas cubiertas (76,92 %)**. Aunque es la clase más ajustada, supera el 75 %. El `BUNDLE` del módulo `cliente` alcanza el 95,30 %.

La capa `es.uclm.esi.iso2.cliente.presentacion` está excluida del cálculo por `DEC-060`.

### 4.4. Defectos / No conformidades detectadas

**Defectos funcionales bloqueantes:** ninguno. Los 104 casos de CU08 pasan y la ejecución completa termina con `BUILD SUCCESS`.

**Hallazgo H-CU08-01 — divergencia entre el servicio en memoria y el servidor con datos inconsistentes.**

| Situación | Comportamiento del servidor |
| :--- | :--- |
| Tipo de prueba inexistente en el detalle | `TIPO_PRUEBA_NO_ENCONTRADO`. |
| Cita inexistente en el detalle | `CITA_NO_ENCONTRADA`. |
| Cita inexistente al cancelar una solicitud `CITADA` | `CITA_NO_ENCONTRADA`. |

Con datos válidos, ambas implementaciones cumplen `CA-04`, `RN-01`, `RN-03` y `FA-07`. La divergencia afecta a estados inconsistentes: tipo inexistente o cita inexistente.

`solicitud.id_cita` no tiene clave ajena (`01_esquema.sql:86-87,98`), por lo que una cita ausente es posible si los datos se corrompen, aunque el flujo normal mantiene la coherencia.

El servicio en memoria documenta que aplica «las mismas reglas y devuelve los mismos errores que el servidor», pero en estos tres casos no lo hace.

**Calificación:** hallazgo menor de paridad y defensa, no bloqueante. No se ha demostrado un incumplimiento directo de CA/RN con datos válidos. Si se exige paridad estricta, se debe alinear una de las dos implementaciones o documentar explícitamente el comportamiento ante datos inconsistentes. No se ha corregido durante esta auditoría porque se estableció la restricción de no modificar código ni tests.

### 4.5. Rutas a los informes HTML generados

**Maven Surefire:**

- `comun/target/reports/surefire.html`
- `servidor/target/reports/surefire.html`
- `cliente/target/reports/surefire.html`

**JaCoCo:**

- `comun/target/site/jacoco/index.html`
- `servidor/target/site/jacoco/index.html`
- `cliente/target/site/jacoco/index.html`

</details>
<details>
<summary><strong>Informe de pruebas — CU21: Generar estadísticas globales</strong></summary>

- **Caso de uso:** CU21 — Generar estadísticas globales (RF21)
- **Responsable de las pruebas:** Óscar Carrasco Ramírez (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Carla Dacuña Fernández.
- **Módulos probados:** `comun`, `servidor` y `cliente` *(capa `cliente.presentacion` excluida según `DEC-060`)*
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`) · H2 en memoria en modo MySQL (`DEC-093`)
- **Fecha:** 2026-12-13
- **Rama / PR:** `feature/pruebas-CU21` · PR #<n> · issue #197

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU21/CU21_Generar_estadisticas_globales.pdf`
- Decisiones aplicables: `DEC-133`, `DEC-134`, `DEC-135`, `DEC-136`, `DEC-033`, `DEC-039`, `DEC-052`, `DEC-059`, `DEC-060`, `DEC-072`, `DEC-093`, `DEC-129`
- Clases bajo prueba:
  - `comun`: `LineaUsoMedico`, `ProtocoloEstadisticasGlobales`
  - `servidor`: `EstadisticasGlobalesService`, `UsoMedicosDAO`, `EstadisticasDAO` (modo global `idMedico == null`), `OperacionesEstadisticasGlobales`
  - `cliente`: `GestorEstadisticasGlobalesCliente`, `ServicioEstadisticasGlobalesSocket`, `ServicioEstadisticasGlobalesEnMemoria`, `FabricaServicioEstadisticas.crearGlobales`

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación: `LineaUsoMedico` (`total`, `adherencia`, `LineaUsoMedico.total`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Contadores (`pendientes`, `citadas`, `realizadas`, `canceladas`) | `CEV-1`: `realizadas > 0` y `canceladas > 0` | `AVL-V1`: sin terminadas (`0, 0` → adherencia vacía, `FA-06`)<br>`AVL-V2`: solo realizadas (`100 %`)<br>`AVL-V3`: solo canceladas (`0 %`) | — | — |
| Lista de líneas (`total`) | `CEV-2`: varias líneas de médicos distintos | `AVL-V4`: lista vacía (`[]`)<br>`AVL-V5`: 1 sola línea | — | — |

#### Operación: `ProtocoloEstadisticasGlobales` (`peticion`, `respuestaMedicos`, `medicosDesdeCampos`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `operacion` / fechas / `idTipoPrueba` | `CEV-3`: las 4 operaciones globales<br>`CEV-4`: fechas válidas<br>`CEV-5`: `idTipoPrueba` entero positivo | `AVL-V6`: `desde == hasta` (1 día)<br>`AVL-V7`: `idTipoPrueba == null` | — | — |
| `campos` en `medicosDesdeCampos` | `CEV-6`: 1 o más líneas válidas (incl. `;`, `\`, `\n` escapados en `idMedico`) | `AVL-V8`: 0 líneas (`OK;0`) | `CEI-1`: lista vacía `[]`<br>`CEI-2`: `n` o contador no numérico | `AVL-I1`: `n` negativo (`-1`)<br>`AVL-I2`: cardinalidad incompatible con `1 + 5*n`<br>`AVL-I3`: contador negativo (`-1`) en cualquier estado |

#### Operación: `EstadisticasGlobalesService`, `UsoMedicosDAO`, `EstadisticasDAO` y `OperacionesEstadisticasGlobales`

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `desde` / `hasta` | `CEV-7`: `desde < hasta`<br>`CEV-8`: `hasta` válida<br>`CEV-9`: `hasta` futura | `AVL-V9` / `AVL-V10`: `desde == hasta` | `CEI-3`: `desde == null`<br>`CEI-4`: `hasta == null`<br>`CEI-7`: vacío en protocolo<br>`CEI-8`: fecha no ISO o inexistente | `AVL-I4`: `hasta = desde - 1 día` (`FA-02`) |
| `idTipoPrueba` | `CEV-10`: existente activo<br>`CEV-11`: existente inactivo (apdo. 8) | `AVL-V11`: `null` (todos los tipos) | `CEI-5`: inexistente (`99`, `999`)<br>`CEI-9`: no numérico en protocolo | `AVL-I5`: `0` y `-1` (`FA-03`) |
| Estado de BD / red | `CEV-12`: solicitudes de varios médicos<br>`CEV-13`: 3 argumentos exactos en protocolo | `AVL-V12`: 0 solicitudes (`FA-04`)<br>`AVL-V13`: solicitudes sin citas activas (`FA-05`)<br>`AVL-V14`: límites exactos `[00:00:00, 23:59:59]` (`RN-02`) | `CEI-6`: fallo SQL en DAO (`ErrorPersistencia`) | `AVL-I6`: 2 argumentos (`< 3`)<br>`AVL-I7`: 4 argumentos (`> 3`) |

#### Operación: `GestorEstadisticasGlobalesCliente`, `ServicioEstadisticasGlobales*` y `FabricaServicioEstadisticas.crearGlobales`

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Fechas texto (`dd/mm/aaaa`) | `CEV-16`: fechas válidas con `desde <= hasta` | `AVL-V15`: `desdeTexto == hastaTexto` | `CEI-10`: nulo / vacío / espacios<br>`CEI-11`: formato ISO o fecha inexistente (`29/02/2026`, `31/02/2026`, `31/04/2026`) | `AVL-I8`: `hastaTexto` 1 día anterior a `desdeTexto` |
| Servicio / conectividad | `CEV-17`: datos devueltos (con `Total` en solicitudes y médicos) | `AVL-V16`: lista vacía (sin `Total`, `SIN_DATOS_GLOBAL` / `SIN_CITAS_GLOBAL`) | `CEI-12`: `SIN_CONEXION` (`FA-07`)<br>`CEI-13`: `RESPUESTA_NO_VALIDA`<br>`CEI-14`: error de campo o `ERROR_INTERNO` | — |
| Propiedades de `crearGlobales` | `CEV-18`: `memoria` o `socket` válidos | `AVL-V17`: por defecto (`localhost:5050`)<br>`AVL-V18`: puertos `1` y `65535` | `CEI-15`: modo desconocido<br>`CEI-16`: puerto no numérico | `AVL-I9`: puertos `-1`, `0`, `65536` |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-02:** Solicitudes de todos los médicos dentro del periodo inclusivo `[desde 00:00:00, hasta 23:59:59]`.
- **RN-03:** Esperas en días naturales sin horas, nunca negativas (`>= 0`), separadas por grupo (hasta cita, hasta prueba, sin citar hasta hoy).
- **RN-04:** Uso de recursos cuenta solo citas no canceladas y suma su duración.
- **RN-05 / FA-06:** Adherencia `realizadas / (realizadas + canceladas)`; vacía (guion) si no hay terminadas.
- **RN-06:** Uso por médico agrupado y ordenado lexicográficamente por `idMedico`.
- **RN-07 / CA-08:** Consultas de solo lectura (`SELECT`) sin modificar tablas ni exponer DNI/datos personales de pacientes.
- **RN-08 / CA-07:** Consistencia total entre los agregados de CU21 y la suma por médico de `EstadisticasService` (CU11).
- **FA-01 a FA-07:** Periodo incompleto/inválido, invertido, tipo inexistente, sin solicitudes, sin citas, sin terminadas y sin conexión.

---

## 2. Combinarlos

La batería completa del CU21 integra las pruebas unitarias base (`CP-CU21-01` a `CP-CU21-55`) con las pruebas cruzadas complementarias (`CP-CU21-56` a `CP-CU21-80`) diseñadas con **Each Use** y **aislamiento individual de inválidas** (sin solapamiento de IDs).

### 2.1 Casos de prueba válidos (Each Use — batería cruzada `CP-CU21-56..80` + base `01..55`)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU21-01..05` | `LineaUsoMedico` | Base unitaria | Adherencia nominal, vacía, fórmula CU11, total múltiple y vacío | `CEV-1`, `AVL-V1`, `CEV-2`, `AVL-V4`, `RN-08` | Cálculos exactos y equivalentes a `LineaSolicitudesMedico` |
| `CP-CU21-56` | `LineaUsoMedico` | — | `("medico1",2,1,4,0)`, `("medico2",1,0,0,3)` y `total([cien])` | `AVL-V2`, `AVL-V3`, `AVL-V5` | Adherencia `100 %`, `0 %` y línea `Total` con 1 elemento |
| `CP-CU21-06..09` | `ProtocoloEstadisticasGlobales` | Base unitaria | Peticiones con/sin tipo, ida y vuelta `0..2` líneas y `;` | `CEV-3..6`, `AVL-V7`, `AVL-V8` | Mensajes y deserialización exactos |
| `CP-CU21-57` | `ProtocoloEstadisticasGlobales.peticion` | — | 4 operaciones con `2026-12-10` a `2026-12-10`, `idTipo` `1`/`2`/`null` | `CEV-3`, `AVL-V6`, `AVL-V7` | Cadenas de petición con formato exacto |
| `CP-CU21-58` | `ProtocoloEstadisticasGlobales` | — | `idMedico` con `\` y `\n` | `CEV-6` | Ida y vuelta sin pérdida de caracteres escapados |
| `CP-CU21-14..20` | `EstadisticasGlobalesService` | Base unitaria | Suma 2 médicos, espera hoy, recurso compartido, uso médico, filtro, vacío, equivalencia CU11 | `CEV-7`, `CEV-8`, `CEV-10`, `CEV-12`, `AVL-V12`, `RN-08` | Agregados correctos y coherentes con CU11 |
| `CP-CU21-61` | `EstadisticasGlobalesService` | 2 solicitudes en días consecutivos | `desde == hasta` (`2026-12-10`) y `hasta` futura (`2027-02-01`) | `AVL-V9`, `AVL-V10`, `CEV-9` | Acepta periodo de 1 día y fecha futura |
| `CP-CU21-62` | `EstadisticasGlobalesService` | Catálogo con tipo 3 inactivo | `idTipoPrueba=3` en las 4 operaciones | `CEV-11`, apdo. 8 | Permite filtrar por tipo inactivo en las 4 estadísticas |
| `CP-CU21-63` | `EstadisticasGlobalesService.esperas` | `Clock.fixed` `2026-12-20`; solicitud futura y realizada mismo día | `desde=2026-12-01`, `hasta=2026-12-31`, `idTipoPrueba=1` | `RN-03`, `CA-03` | Esperas `0` (nunca negativas) en los 3 grupos |
| `CP-CU21-64` | `EstadisticasGlobalesService.recursos` | Solicitudes pendientes y canceladas sin citas | `desde=2026-12-01`, `hasta=2026-12-31`, `idTipoPrueba=null` | `AVL-V13`, `FA-05`, `RN-04` | Devuelve lista vacía |
| `CP-CU21-68` | `EstadisticasGlobalesService` vs `EstadisticasService` | 3 médicos, 2 tipos | Filtro `idTipoPrueba=1` en `recursos` | `RN-08`, `CA-07` | Citas y minutos globales coinciden con la suma por médico en CU11 |
| `CP-CU21-21..27,29` | `EstadisticasDAO` y `UsoMedicosDAO` | BD H2 en memoria | Todos/un médico, límites, filtro, solo lectura, vacío | `CEV-12`, `AVL-V12`, `AVL-V14`, `RN-06`, `RN-07` | Consultas exactas y solo lectura |
| `CP-CU21-69` | `UsoMedicosDAO` y `EstadisticasDAO` | H2 con citas `CANCELADA`, prueba `CANCELADA` y límites `±1 s` | `2026-12-05` a `2026-12-10`, `idTipoPrueba=1` | `AVL-V14`, `RN-02`, `RN-04`, `RN-07` | Excluye límites externos y citas/pruebas canceladas; tablas intactas |
| `CP-CU21-30,36,73` | `OperacionesEstadisticasGlobales` | BD H2 en memoria | Las 4 operaciones válidas (incl. recursos) | `CEV-13..15`, `RN-07`, `CA-08` | Respuestas `OK;...` sin DNI del paciente |
| `CP-CU21-37..38,41..43,45..46,49..51,55` | Cliente (gestor, socket, memoria, fábrica) | Base unitaria | 4 operaciones, catálogo, memoria, fábrica y mensajes | `CEV-16..18`, `AVL-V16`, `AVL-V17`, `CA-11` | Resultados, línea `Total` y mensajes correctos |
| `CP-CU21-74` | `GestorEstadisticasGlobalesCliente.medicos` | Datos de ejemplo | `"09/12/2026"` a `"09/12/2026"`, `idTipoPrueba=1` | `AVL-V15`, `FA-06`, `CA-06` | Líneas del día con `Total` y adherencia vacía |
| `CP-CU21-80` *(válidos)* | `FabricaServicioEstadisticas.crearGlobales` | Propiedades socket | `puerto="1"` y `puerto="65535"` | `AVL-V18` | Crea `ServicioEstadisticasGlobalesSocket` con el puerto indicado |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU21-10,59,60` | `ProtocoloEstadisticasGlobales.medicosDesdeCampos` | — | `[]`, `["abc"]`, `["-1"]`, contadores no numéricos/negativos en cada estado, campo extra | `CEI-1`, `CEI-2`, `AVL-I1`, `AVL-I2`, `AVL-I3` | Lanza `IllegalArgumentException` |
| `CP-CU21-11..13,65,66` | `EstadisticasGlobalesService` | Catálogo cargado | `desde=null`, `hasta=null`, `hasta = desde - 1 día` en las 4 operaciones | `CEI-3`, `CEI-4`, `AVL-I4`, `FA-01`, `FA-02` | `EstadisticasException` (`CAMPO_OBLIGATORIO` / `CAMPO_NO_VALIDO`) sin consultar DAOs |
| `CP-CU21-67` | `EstadisticasGlobalesService` | Catálogo cargado | `idTipoPrueba` en `{-1, 0, 999}` en las 4 operaciones | `CEI-5`, `AVL-I5`, `FA-03` | `EstadisticasException(CAMPO_NO_VALIDO, "idTipoPrueba")` sin consultar DAOs |
| `CP-CU21-28` | `UsoMedicosDAO.usoMedicos` | Conexión con fallo SQL | Periodo válido | `CEI-6` | Lanza `ErrorPersistencia` |
| `CP-CU21-31..35,70,71,72` | `OperacionesEstadisticasGlobales` | Manejador registrado | 2 y 4 argumentos; `desde`/`hasta` vacías o mal formadas (`01/12/2026`, `2026-02-30`); invertido; `idTipo` `"TAC"`, `-1`, `0`, `999` | `AVL-I6`, `AVL-I7`, `CEI-7`, `CEI-8`, `CEI-9`, `AVL-I4`, `AVL-I5` | `ERROR;PETICION_NO_VALIDA` o `ERROR;CAMPO_OBLIGATORIO/CAMPO_NO_VALIDO;<campo>` |
| `CP-CU21-47,48,75,76,77` | `GestorEstadisticasGlobalesCliente` | Servicio stub que falla si se llama | `desde` nulo/vacío/espacios; fechas `29/02/2026`, `31/02/2026`, `31/04/2026`, `2026-12-01`; `hasta` 1 día anterior en las 4 operaciones | `CEI-10`, `CEI-11`, `AVL-I8`, `FA-01`, `FA-02` | Error en el campo correspondiente sin invocar al servicio |
| `CP-CU21-39,40,52..54,78` | `GestorEstadisticasGlobalesCliente` y `ServicioEstadisticasGlobalesSocket` | Servidor simulado / stub con error | `idTipoPrueba` inexistente, `SIN_CONEXION`, respuesta vacía/mal formada, `ERROR_INTERNO` | `CEI-12`, `CEI-13`, `CEI-14`, `FA-03`, `FA-07` | Traduce el error de campo, marca `sinConexion` o devuelve fallo general |
| `CP-CU21-44,79` | `ServicioEstadisticasGlobalesEnMemoria` | `conDatosDeEjemplo()` | `desde=null`, `hasta=null`, invertido, `idTipoPrueba` `99`/`0`, día vacío | `CEI-3`, `CEI-4`, `AVL-I4`, `CEI-5`, `AVL-V16` | Lanza `ExcepcionServicioEstadisticas` con código y campo exactos |
| `CP-CU21-46,80` *(inválidos)* | `FabricaServicioEstadisticas.crearGlobales` | Propiedades inválidas | `modo=fichero`, `puerto=abc`, `puerto=-1`, `puerto=0`, `puerto=65536` | `CEI-15`, `CEI-16`, `AVL-I9` | Lanza `IllegalArgumentException` |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU21-01..05` | `comun` | `LineaUsoMedicoTest` | `adherencia()`, `sinAdherencia()`, `mismaFormulaQueCu11()`, `total()`, `totalVacio()` | [`LineaUsoMedicoTest.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineaUsoMedicoTest.java) |
| `CP-CU21-56` | `comun` | `LineaUsoMedicoPruebasCU21Test` | `limitesAdherenciaYTotalUnaLinea()` | [`LineaUsoMedicoPruebasCU21Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineaUsoMedicoPruebasCU21Test.java) |
| `CP-CU21-06..10` | `comun` | `ProtocoloEstadisticasGlobalesTest` | `peticionConTipo()`, `peticionSinTipo()`, `idaYVuelta()`, `identificadorConPuntoYComa()`, `respuestaMalFormada()` | [`ProtocoloEstadisticasGlobalesTest.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasGlobalesTest.java) |
| `CP-CU21-57..60` | `comun` | `ProtocoloEstadisticasGlobalesPruebasCU21Test` | `peticionesCuatroOperacionesPeriodoUnDia(...)`, `idaYVueltaCaracteresEscapables()`, `medicosCamposVaciosONInvalido()`, `medicosContadoresInvalidos(...)` | [`ProtocoloEstadisticasGlobalesPruebasCU21Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasGlobalesPruebasCU21Test.java) |
| `CP-CU21-11..20` | `servidor` | `EstadisticasGlobalesServiceTest` | `periodoInvertido()` .. `coincideConCu11()` | [`EstadisticasGlobalesServiceTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticasglobales/EstadisticasGlobalesServiceTest.java) |
| `CP-CU21-61..68` | `servidor` | `EstadisticasGlobalesServicePruebasCU21Test` | `periodoUnDiaYFechaFutura()`, `filtroTipoPruebaInactivo()`, `esperasNoNegativasYSeparadas()`, `recursosSinCitasActivas()`, `hastaNuloEnLasCuatroOperaciones()`, `desdeNuloYPeriodoInvertidoUnDia()`, `idTipoPruebaInvalidoEnCuatroOperaciones(...)`, `equivalenciaRecursosConCu11ConFiltro()` | [`EstadisticasGlobalesServicePruebasCU21Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticasglobales/EstadisticasGlobalesServicePruebasCU21Test.java) |
| `CP-CU21-21..23` | `servidor` | `EstadisticasDAOGlobalTest` | `todosLosMedicos()`, `unMedico()`, `limitesDelPeriodo()` | [`EstadisticasDAOGlobalTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasDAOGlobalTest.java) |
| `CP-CU21-24..29` | `servidor` | `UsoMedicosDAOTest` | `cuentaPorMedicoYEstado()` .. `sinSolicitudes()` | [`UsoMedicosDAOTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticasglobales/UsoMedicosDAOTest.java) |
| `CP-CU21-69` | `servidor` | `UsoMedicosDAOPruebasCU21Test` | `limitesCitasCanceladasYSoloLectura()` | [`UsoMedicosDAOPruebasCU21Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticasglobales/UsoMedicosDAOPruebasCU21Test.java) |
| `CP-CU21-30..36` | `servidor` | `OperacionesEstadisticasGlobalesTest` | `peticionesCorrectas()` .. `sinDatosPersonales()` | [`OperacionesEstadisticasGlobalesTest.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasGlobalesTest.java) |
| `CP-CU21-70..73` | `servidor` | `OperacionesEstadisticasGlobalesPruebasCU21Test` | `faltanArgumentos(...)`, `hastaVaciaYDesdeInvalida()`, `tipoPruebaInexistenteOLimite(...)`, `recursosSinDatosPersonales()` | [`OperacionesEstadisticasGlobalesPruebasCU21Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasGlobalesPruebasCU21Test.java) |
| `CP-CU21-37..40` | `cliente` | `ServicioEstadisticasGlobalesSocketTest` | `lasCuatroEstadisticas()`, `tiposDePrueba()`, `errorDelServidor()`, `fallosDeConexion()` | [`ServicioEstadisticasGlobalesSocketTest.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasGlobalesSocketTest.java) |
| `CP-CU21-41..44` | `cliente` | `ServicioEstadisticasGlobalesEnMemoriaTest` | `todoDiciembre()`, `unDiaYUnTipo()`, `usoPorMedico()`, `errores()` | [`ServicioEstadisticasGlobalesEnMemoriaTest.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasGlobalesEnMemoriaTest.java) |
| `CP-CU21-45..46` | `cliente` | `FabricaServicioEstadisticasTest` | `globalesEnMemoria()`, `globalesPorDefectoYNoValido()` | [`FabricaServicioEstadisticasTest.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioEstadisticasTest.java) |
| `CP-CU21-79..80` | `cliente` | `ServicioEstadisticasGlobalesPruebasCU21Test` | `enMemoriaHastaNuloTipoInexistenteYPeriodoVacio()`, `fabricaPuertosLimiteValidos(...)`, `fabricaPuertosLimiteInvalidos(...)` | [`ServicioEstadisticasGlobalesPruebasCU21Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasGlobalesPruebasCU21Test.java) |
| `CP-CU21-47..55` | `cliente` | `GestorEstadisticasGlobalesClienteTest` | `desdeInexistente()` .. `esperasYRecursos()` | [`GestorEstadisticasGlobalesClienteTest.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasGlobalesClienteTest.java) |
| `CP-CU21-74..78` | `cliente` | `GestorEstadisticasGlobalesClientePruebasCU21Test` | `periodoUnDiaConFiltro()`, `desdeVacioONulo(...)`, `fechasLimiteInexistentesOFormatoIso(...)`, `hastaUnDiaAnteriorEnCuatroOperaciones()`, `errorInternoEnCuatroOperaciones()` | [`GestorEstadisticasGlobalesClientePruebasCU21Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasGlobalesClientePruebasCU21Test.java) |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** `DaoStub` (implementa `IEstadisticasDAO` e `IUsoMedicosDAO` en memoria con contador de invocaciones), proxy dinámico sobre `ICitaService` (catálogo con tipo activo e inactivo y recursos), `ServicioProhibido` y `ServicioConError` sobre `ServicioEstadisticasGlobales` en Java puro sin dependencias externas.
- **Fixtures y determinismo:** `Clock.fixed(...)` para fechas/esperas deterministas, `BaseDatosEstadisticas` (H2 en memoria modo MySQL con nombre único por prueba, `DEC-093`) y `ServidorSimuladoEstadisticas` en puerto efímero (`new ServerSocket(0)`).
- **Exclusiones:** Capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire — clases de CU21)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `LineaUsoMedicoTest` | 5 | 5 | 0 | 0 | 0 | 0.017 |
| `comun` | `LineaUsoMedicoPruebasCU21Test` | 1 | 1 | 0 | 0 | 0 | 0.006 |
| `comun` | `ProtocoloEstadisticasGlobalesTest` | 5 | 5 | 0 | 0 | 0 | 0.010 |
| `comun` | `ProtocoloEstadisticasGlobalesPruebasCU21Test` | 12 | 12 | 0 | 0 | 0 | 0.026 |
| `servidor` | `EstadisticasDAOGlobalTest` | 3 | 3 | 0 | 0 | 0 | 0.073 |
| `servidor` | `EstadisticasGlobalesServiceTest` | 10 | 10 | 0 | 0 | 0 | 0.029 |
| `servidor` | `EstadisticasGlobalesServicePruebasCU21Test` | 10 | 10 | 0 | 0 | 0 | 0.069 |
| `servidor` | `UsoMedicosDAOTest` | 6 | 6 | 0 | 0 | 0 | 0.080 |
| `servidor` | `UsoMedicosDAOPruebasCU21Test` | 1 | 1 | 0 | 0 | 0 | 0.031 |
| `servidor` | `OperacionesEstadisticasGlobalesTest` | 7 | 7 | 0 | 0 | 0 | 0.042 |
| `servidor` | `OperacionesEstadisticasGlobalesPruebasCU21Test` | 9 | 9 | 0 | 0 | 0 | 0.055 |
| `cliente` | `GestorEstadisticasGlobalesClienteTest` | 9 | 9 | 0 | 0 | 0 | 0.044 |
| `cliente` | `GestorEstadisticasGlobalesClientePruebasCU21Test` | 9 | 9 | 0 | 0 | 0 | 0.118 |
| `cliente` | `FabricaServicioEstadisticasTest` | 5 | 5 | 0 | 0 | 0 | 0.011 |
| `cliente` | `ServicioEstadisticasGlobalesEnMemoriaTest` | 4 | 4 | 0 | 0 | 0 | 0.007 |
| `cliente` | `ServicioEstadisticasGlobalesSocketTest` | 4 | 4 | 0 | 0 | 0 | 0.032 |
| `cliente` | `ServicioEstadisticasGlobalesPruebasCU21Test` | 6 | 6 | 0 | 0 | 0 | 0.015 |
| **Total CU21** | — | **106** | **106** | **0** | **0** | **0** | **0.665** |

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`).

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `es.uclm.esi.iso2.comun.dominio.LineaUsoMedico` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `es.uclm.esi.iso2.comun.protocolo.ProtocoloEstadisticasGlobales` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`730 / 867`** | **`84.2 %`** | **`88.2 %`** | **`88.5 %`** | ✅ |
| `servidor` | `es.uclm.esi.iso2.servidor.estadisticasglobales.EstadisticasGlobalesService` | `6 / 6` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `es.uclm.esi.iso2.servidor.estadisticasglobales.UsoMedicosDAO` | `6 / 6` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `es.uclm.esi.iso2.servidor.estadisticas.EstadisticasDAO` | `18 / 18` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `es.uclm.esi.iso2.servidor.red.OperacionesEstadisticasGlobales` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`1165 / 1390`** | **`83.8 %`** | **`87.2 %`** | **`88.3 %`** | ✅ |
| `cliente` | `es.uclm.esi.iso2.cliente.logica.GestorEstadisticasGlobalesCliente` | `22 / 22` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `es.uclm.esi.iso2.cliente.servicio.ServicioEstadisticasGlobalesEnMemoria` | `14 / 14` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `es.uclm.esi.iso2.cliente.servicio.ServicioEstadisticasGlobalesSocket` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `es.uclm.esi.iso2.cliente.servicio.FabricaServicioEstadisticas` | `13 / 14` | `92.9 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente`** | **`2243 / 2511`** | **`89.3 %`** | **`92.1 %`** | **`92.2 %`** | ✅ |

### 4.4 Defectos / No conformidades detectadas
- Ninguno detectado — todos los casos diseñados y ejecutados (tanto la batería base `CP-CU21-01..55` como la batería cruzada `CP-CU21-56..80`) pasaron en verde y cumplen con la especificación de CU21 y `DEC-133` a `DEC-136`.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `comun/target/reports/surefire.html`, `servidor/target/reports/surefire.html`, `cliente/target/reports/surefire.html` *(o `target/site/surefire.html` según versión del plugin)*
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`

</details>

<html>
<body>
<!--StartFragment--><html><head></head><body><p>&lt;details&gt;&lt;summary&gt;&lt;strong&gt;CU11 · Consultar estadísticas&lt;/strong&gt;&lt;/summary&gt;</p>
<h1>Informe de pruebas — CU11: Consultar estadísticas</h1>
<ul>
<li><strong>Caso de uso:</strong> CU11 — Consultar estadísticas (RF11)</li>
<li><strong>Responsable de las pruebas:</strong> Alberto Calvo De Mora Riballo (pruebas cruzadas, <code>DEC-052</code> / <code>DEC-096</code>). Implementación: Álvaro Braojos Martín.</li>
<li><strong>Módulos probados:</strong> <code>comun</code>, <code>servidor</code>, <code>cliente</code> (sin la capa <code>presentacion</code>)</li>
<li><strong>Criterio de diseño:</strong> Clases de Equivalencia + Valores Límite (AVL) + Combinación <strong>Each Use</strong> (con aislamiento de clases inválidas)</li>
<li><strong>Herramientas:</strong> JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, <code>DEC-033</code> / <code>DEC-060</code>)</li>
<li><strong>Fecha:</strong> 2026-12-13</li>
<li><strong>Rama / PR:</strong> <code>feature/pruebas-CU11</code> · PR #XX · issue #217</li>
</ul>
<hr>
<h2>1. Valores de prueba</h2>
<h3>1.1 Alcance y fuentes consultadas</h3>
<ul>
<li>Especificación: <code>docs/casos-de-uso/CU11/CU11_Consultar_estadisticas.pdf</code></li>
<li>Decisiones aplicables: <code>DEC-129</code> a <code>DEC-132</code>, <code>DEC-039</code>, <code>DEC-057</code>, <code>DEC-072</code>, <code>DEC-089</code>, <code>DEC-033</code>, <code>DEC-052</code>, <code>DEC-060</code></li>
<li>Clases bajo prueba: <code>ValidadorEstadisticas</code>, <code>ProtocoloEstadisticas</code>, <code>LineaSolicitudesMedico</code>, <code>LineaUsoRecurso</code>, <code>DatosEspera</code> (comun); <code>CalculadoraEstadisticas</code>, <code>EstadisticasService</code>, <code>EstadisticasDAO</code> (a través del servicio) y <code>OperacionesEstadisticas</code> (servidor); <code>GestorEstadisticasCliente</code>, <code>FormatosEstadisticas</code>, <code>MensajesEstadisticas</code>, <code>ServicioEstadisticasSocket</code> y <code>ServicioEstadisticasEnMemoria</code> (cliente)</li>
<li><strong>Pruebas ya existentes de Álvaro (<code>CP-CU11-01</code> a <code>CP-CU11-74</code>): no se modifican.</strong> Las pruebas cruzadas van en clases nuevas <code>*PruebasCU11Test</code>, con identificadores desde <code>CP-CU11-75</code>, y se centran en lo que las existentes no cubren: fronteras del periodo y de los campos, aislamiento de cada error, reglas RN-01 a RN-06 con datos reales en H2, flujos FA-04 a FA-07 en el cliente y robustez del protocolo.</li>
<li>Fecha de «hoy» fija en los tests: 2026-12-14 (<code>Clock.fixed</code>).</li>
</ul>
<h3>1.2 Variables, clases de equivalencia y valores límite</h3>
<h4>Operaciones: <code>solicitudes</code>, <code>esperas</code>, <code>recursos</code> (<code>idMedico, desde, hasta, idTipoPrueba</code>)</h4>

Variable / Precondición | Clases válidas (CEV) | Valores límite válidos (AVL-V) | Clases inválidas (CEI) | Valores límite inválidos (AVL-I)
-- | -- | -- | -- | --
idMedico | CEV-1: texto de 1 a 20 caracteres, con o sin espacios alrededor | AVL-V1: 1 carácter; AVL-V2: 20 caracteres | CEI-1: vacío o solo espacios | AVL-I1: 21 caracteres
desde | CEV-2: fecha aaaa-mm-dd (en pantalla dd/mm/aaaa) | AVL-V3: 29/02 de año bisiesto; AVL-V4: igual que hasta | CEI-2: ausente; CEI-3: formato no válido (01-12-2026, 1/12/2026, 2026-12-01 en pantalla…); CEI-4: día inexistente (29/02/2026, 00/12/2026, mes 13) | —
hasta | CEV-3: fecha igual o posterior a desde, también futura | AVL-V5: igual a desde; AVL-V6: futura (2099) | CEI-5: ausente; CEI-6: formato no válido o día inexistente | AVL-I2: un día antes de desde (también al cruzar de año)
idTipoPrueba | CEV-4: vacío (todos); CEV-5: tipo del catálogo, también inactivo | AVL-V7: con espacios alrededor | CEI-7: no numérico (abc, 1.0); CEI-8: numérico que no existe (0, -1, 99, fuera de int) | —
Solicitudes del periodo (RN-01, RN-02) | CEV-6: solicitudes del propio médico con fecha en el periodo, en cualquier estado | AVL-V8: 00:00:00 de desde y 23:59:59 de hasta | CEI-9: solicitudes de otro médico; CEI-10: fuera del periodo | AVL-I3: 23:59:59 del día anterior a desde; AVL-I4: 00:00:00 del día siguiente a hasta
Cita de la solicitud (RN-03, RN-04) | CEV-7: cita no cancelada; CEV-8: sin cita | AVL-V9: cita el mismo día (0 días); AVL-V10: cita al día siguiente con menos de 24 h de diferencia (1 día) | CEI-11: cita cancelada (no cuenta) | AVL-I5: cita anterior a la solicitud (0 días, nunca negativo)
Prueba de la solicitud (RN-03) | CEV-9: prueba REALIZADA | — | CEI-12: prueba no realizada (no cuenta) | —
Argumentos de la petición (DEC-131) | CEV-10: exactamente 4 | — | CEI-13: 0, 3 o 5 | —


<h3>4.4 Defectos / No conformidades detectadas</h3>
<p><strong>Código:</strong> no se ha detectado ningún defecto en la implementación de CU11; los 67 casos pasan.</p>
<p><strong>Observación (no es un defecto):</strong> el orden de los errores cuando una petición por sockets tiene <strong>varios a la vez</strong>.
<code>OperacionesEstadisticas</code> convierte <code>desde</code>, <code>hasta</code> y el tipo de prueba al armar la llamada, antes de que el servicio valide el médico y el periodo. Por eso, con varios errores a la vez, el campo informado no siempre es el primero según el orden documentado en <code>ValidadorEstadisticas</code> (médico, desde, hasta). Ejemplos:</p>
<ul>
<li><code>ESTADISTICAS_SOLICITUDES;;xx;2026-12-31;</code> (médico vacío y <code>desde</code> mal escrita) → <code>ERROR;CAMPO_NO_VALIDO;desde</code>.</li>
<li><code>ESTADISTICAS_SOLICITUDES;;2026-12-01;2026-12-31;abc</code> (médico vacío y tipo no numérico) → <code>ERROR;CAMPO_NO_VALIDO;idTipoPrueba</code>.</li>
<li><code>ESTADISTICAS_SOLICITUDES;medico1;2026-12-31;2026-12-01;abc</code> (periodo invertido y tipo no numérico) → <code>ERROR;CAMPO_NO_VALIDO;idTipoPrueba</code>.</li>
</ul>
<p>La especificación no fija qué error sale primero cuando hay varios, y con un solo error siempre sale el correcto (<code>CP-CU11-116</code> a <code>118</code>). Por eso no se ha escrito ningún test que exija un orden concreto por sockets.</p>
<p><strong>Documentación (especificación <code>CU11_Consultar_estadisticas</code>)</strong>, para que la corrija su autor:</p>
<ul>
<li>En la ficha, el campo «Issue» sigue con el texto de plantilla <code>[#padre (sub-issues #servidor y #cliente)]</code>.</li>
</ul>
<p><strong>No verificable automáticamente:</strong></p>
<ul>
<li><strong>CA-08</strong> (el cliente opera siempre por sockets, sin acceder a la base de datos): es una restricción de diseño; el cliente solo contiene servicios por sockets y en memoria.</li>
<li><strong>La pantalla JavaFX</strong> (<code>PantallaEstadisticas</code>): excluida de la cobertura por <code>DEC-060</code>; su lógica está en <code>GestorEstadisticasCliente</code>, que sí se prueba.</li>
</ul>
<h3>4.5 Rutas a los informes HTML generados</h3>
<ul>
<li><strong>Surefire:</strong> <code>&lt;modulo&gt;/target/reports/surefire.html</code> <em>(o <code>target/site/surefire.html</code>)</em></li>
<li><strong>JaCoCo:</strong> <code>&lt;modulo&gt;/target/site/jacoco/index.html</code></li>
</ul>
<p>&lt;/details&gt;</p></body></html><!--EndFragment-->
</body>
</html><details><summary><strong>CU11 · Consultar estadísticas</strong></summary>

# Informe de pruebas — CU11: Consultar estadísticas

- **Caso de uso:** CU11 — Consultar estadísticas (RF11)
- **Responsable de las pruebas:** Alberto Calvo De Mora Riballo (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Álvaro Braojos Martín.
- **Módulos probados:** `comun`, `servidor`, `cliente` (sin la capa `presentacion`)
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-13
- **Rama / PR:** `feature/pruebas-CU11` · PR #XX · issue #217

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU11/CU11_Consultar_estadisticas.pdf`
- Decisiones aplicables: `DEC-129` a `DEC-132`, `DEC-039`, `DEC-057`, `DEC-072`, `DEC-089`, `DEC-033`, `DEC-052`, `DEC-060`
- Clases bajo prueba: `ValidadorEstadisticas`, `ProtocoloEstadisticas`, `LineaSolicitudesMedico`, `LineaUsoRecurso`, `DatosEspera` (comun); `CalculadoraEstadisticas`, `EstadisticasService`, `EstadisticasDAO` (a través del servicio) y `OperacionesEstadisticas` (servidor); `GestorEstadisticasCliente`, `FormatosEstadisticas`, `MensajesEstadisticas`, `ServicioEstadisticasSocket` y `ServicioEstadisticasEnMemoria` (cliente)
- **Pruebas ya existentes de Álvaro (`CP-CU11-01` a `CP-CU11-74`): no se modifican.** Las pruebas cruzadas van en clases nuevas `*PruebasCU11Test`, con identificadores desde `CP-CU11-75`, y se centran en lo que las existentes no cubren: fronteras del periodo y de los campos, aislamiento de cada error, reglas RN-01 a RN-06 con datos reales en H2, flujos FA-04 a FA-07 en el cliente y robustez del protocolo.
- Fecha de «hoy» fija en los tests: 2026-12-14 (`Clock.fixed`).

### 1.2 Variables, clases de equivalencia y valores límite

#### Operaciones: `solicitudes`, `esperas`, `recursos` (`idMedico, desde, hasta, idTipoPrueba`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idMedico` | `CEV-1`: texto de 1 a 20 caracteres, con o sin espacios alrededor | `AVL-V1`: 1 carácter; `AVL-V2`: 20 caracteres | `CEI-1`: vacío o solo espacios | `AVL-I1`: 21 caracteres |
| `desde` | `CEV-2`: fecha `aaaa-mm-dd` (en pantalla `dd/mm/aaaa`) | `AVL-V3`: 29/02 de año bisiesto; `AVL-V4`: igual que `hasta` | `CEI-2`: ausente; `CEI-3`: formato no válido (`01-12-2026`, `1/12/2026`, `2026-12-01` en pantalla…); `CEI-4`: día inexistente (`29/02/2026`, `00/12/2026`, mes 13) | — |
| `hasta` | `CEV-3`: fecha igual o posterior a `desde`, también futura | `AVL-V5`: igual a `desde`; `AVL-V6`: futura (2099) | `CEI-5`: ausente; `CEI-6`: formato no válido o día inexistente | `AVL-I2`: un día antes de `desde` (también al cruzar de año) |
| `idTipoPrueba` | `CEV-4`: vacío (todos); `CEV-5`: tipo del catálogo, **también inactivo** | `AVL-V7`: con espacios alrededor | `CEI-7`: no numérico (`abc`, `1.0`); `CEI-8`: numérico que no existe (`0`, `-1`, `99`, fuera de `int`) | — |
| Solicitudes del periodo (RN-01, RN-02) | `CEV-6`: solicitudes del propio médico con fecha en el periodo, en cualquier estado | `AVL-V8`: 00:00:00 de `desde` y 23:59:59 de `hasta` | `CEI-9`: solicitudes de otro médico; `CEI-10`: fuera del periodo | `AVL-I3`: 23:59:59 del día anterior a `desde`; `AVL-I4`: 00:00:00 del día siguiente a `hasta` |
| Cita de la solicitud (RN-03, RN-04) | `CEV-7`: cita no cancelada; `CEV-8`: sin cita | `AVL-V9`: cita el mismo día (0 días); `AVL-V10`: cita al día siguiente con menos de 24 h de diferencia (1 día) | `CEI-11`: cita cancelada (no cuenta) | `AVL-I5`: cita anterior a la solicitud (0 días, nunca negativo) |
| Prueba de la solicitud (RN-03) | `CEV-9`: prueba `REALIZADA` | — | `CEI-12`: prueba no realizada (no cuenta) | — |
| Argumentos de la petición (`DEC-131`) | `CEV-10`: exactamente 4 | — | `CEI-13`: 0, 3 o 5 | — |

#### Respuestas del protocolo (`respuesta…` / `…DesdeCampos`)

| Variable | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Número de líneas `n` | `CEV-11`: `n` ≥ 0 que cuadra con los campos | `AVL-V11`: `n = 0` (`OK;0`) | `CEI-14`: vacío o no numérico | `AVL-I6`: negativo; campos que sobran o faltan para `n` |
| Números de una línea | `CEV-12`: enteros ≥ 0 | `AVL-V12`: `long` mayor que `int` en días y minutos | `CEI-15`: decimal, negativo o fuera de `int` | — |
| Prioridad | `CEV-13`: `URGENTE`, `PREFERENTE`, `ORDINARIO` | — | `CEI-16`: minúsculas o vacía | — |
| Texto (médico, tipo, recurso) | `CEV-14`: con `;` y `\` (se escapan) | — | — | — |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01 a RN-06:** solo lo suyo; periodo con días completos; esperas en días naturales sin horas, nunca negativas y sin mezclar los tres grupos; uso de recursos solo con citas no canceladas; adherencia = realizadas / (realizadas + canceladas); sin datos del paciente.
- **FA-01 a FA-03:** campo ausente, periodo invertido, tipo inexistente. **FA-04 y FA-05:** tabla vacía con su mensaje. **FA-06:** adherencia con guion. **FA-07:** sin conexión.
- **CA-05:** filtro por tipo en las tres estadísticas (incluido un tipo inactivo). **CA-06:** nada de otros médicos ni de pacientes. **CA-07:** error con el campo. **CA-09:** sin conexión.
- **DEC-129 (consecuencias):** una solicitud realizada cuenta en la espera hasta la cita y hasta la prueba; si la cita se cancela y la solicitud vuelve a pendiente, pasa a «sin cita».
- **Sin cubrir en automático:** CA-08 (el cliente solo opera por sockets; es una restricción de diseño que ya cumple la arquitectura) y la pantalla JavaFX (excluida por `DEC-060`).

---

## 2. Combinarlos

Se aplica **Each Use** sobre las clases válidas y **aislamiento** de cada clase inválida con valores nominales válidos en el resto (médico `medico1`, periodo 01/12/2026–31/12/2026, sin filtro).

### 2.1 Casos válidos (Each Use)

| ID | Operación / Clase | Valores de entrada | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU11-75` | `ValidadorEstadisticas.validar` | médico `a`; 01/12–31/12/2026 | `CEV-1`, `AVL-V1` | sin error |
| `CP-CU11-76` | `ValidadorEstadisticas.validar` | médico de 20 caracteres; 28/02/2028–01/03/2028 | `AVL-V2`, `AVL-V3` | sin error |
| `CP-CU11-77` | `ValidadorEstadisticas.validar` | médico de 20 caracteres con espacios alrededor; `hasta` 31/12/2099 | `CEV-1`, `AVL-V6` | sin error (se recorta; `hasta` futura permitida) |
| `CP-CU11-81` | `ProtocoloEstadisticas.peticion` | fechas y tipo nulos | `CEV-4` | `ESTADISTICAS_ESPERAS;medico1;;;` |
| `CP-CU11-82` | `ProtocoloEstadisticas.peticion` | médico `me;d\ico` | `CEV-14` | se escapa y se recupera igual con 4 argumentos |
| `CP-CU11-83` | `respuesta…` y `…DesdeCampos` | 0 líneas | `AVL-V11` | `OK;0`; listas vacías |
| `CP-CU11-87` | `respuestaEsperas` / `recursos` y lectura | días y minutos mayores que `int` | `AVL-V12` | se conservan |
| `CP-CU11-89` | `LineaSolicitudesMedico.adherencia` | solo canceladas (0 realizadas, 2 canceladas) | RN-05 | 0 % presente (no guion) |
| `CP-CU11-90` | `LineaSolicitudesMedico.adherencia` | solo realizadas | RN-05 | 100 % |
| `CP-CU11-91` | `LineaSolicitudesMedico.adherencia` | 10 pendientes, 5 citadas, 1 realizada, 1 cancelada | RN-05 | 50 % (pendientes y citadas no cuentan) |
| `CP-CU11-92` | `LineaSolicitudesMedico.total` | línea A 1R/0C y línea B 1R/3C | RN-05, CA-02 | Total 2R/3C → 40 % (no la media de 100 y 25) |
| `CP-CU11-93` | `LineaUsoRecurso.porcentajeDe` | recursos de 20, 30 y 50 min; otro de 0 min | RN-04 | 20, 30 y 50 %; el de 0 min, 0 % |
| `CP-CU11-94` | `DatosEspera.media` | (3, 7, 5); (1, 0, 0); (0, 0, 0) | RN-03 | 2,33; 0,0 presente; vacío |
| `CP-CU11-95` | `CalculadoraEstadisticas.solicitudes` | tipos en orden 2, 1 y un tipo sin solicitudes | CA-01 | una línea por tipo con solicitudes, en el orden recibido |
| `CP-CU11-96` | `CalculadoraEstadisticas.esperas` | un tipo con prioridades ORDINARIO, URGENTE, PREFERENTE | CA-03 | líneas URGENTE, PREFERENTE, ORDINARIO; sin las vacías |
| `CP-CU11-97` | `CalculadoraEstadisticas.esperas` | realizada con cita y prueba; pendiente sin cita; citada; cancelada sin cita | RN-03, DEC-129 | los tres grupos no se mezclan (ver detalle en 3.1) |
| `CP-CU11-98` | `CalculadoraEstadisticas.esperas` | pendiente con la cita cancelada (`diaCita` nulo) | DEC-129, DEC-089 | cuenta en «sin cita» y no en «hasta la cita» |
| `CP-CU11-99` | `CalculadoraEstadisticas.esperas` | pendiente solicitada hoy; pendiente solicitada «mañana» | `AVL-V9`, `AVL-I5` | 0 días en ambas, `numero` = 1 |
| `CP-CU11-100` | `CalculadoraEstadisticas.esperas` | tres citas a 0, 1 y 5 días | RN-03 | número 3, total 6, máxima 5 |
| `CP-CU11-101` | `CalculadoraEstadisticas.recursos` | citas de 30 y 45 min en un recurso; cita en un recurso que no está en la lista; recurso sin citas | RN-04 | una línea (2 citas, 75 min); el resto no aparece |
| `CP-CU11-102` | `CalculadoraEstadisticas` (3 métodos) | lista de datos vacía | FA-04, FA-05 | tres listas vacías |
| `CP-CU11-103` | `EstadisticasService.solicitudes` | 4 solicitudes: 30/11 23:59:59, 01/12 00:00:00, 31/12 23:59:59, 01/01 00:00:00 | RN-02, `AVL-V8`, `AVL-I3`, `AVL-I4` | solo cuentan las 2 del periodo |
| `CP-CU11-104` | `EstadisticasService` (3 estadísticas) | `desde` = `hasta` = 10/12 con solicitudes a las 00:00 y 23:59 de los días 9, 10 y 11 | `AVL-V4`, `AVL-V5` | solo las del día 10 |
| `CP-CU11-105` | `EstadisticasService` (3 estadísticas) | dos médicos con solicitudes y citas | RN-01, CA-06 | cada uno ve solo sus cuentas en las tres estadísticas |
| `CP-CU11-106` | `EstadisticasService.solicitudes` | médico `  medico1  ` | `CEV-1` | se recorta y devuelve sus datos |
| `CP-CU11-107` | `EstadisticasService` (3 estadísticas) | tipo 3 con `activo = FALSE` y solicitudes | `CEV-5`, CA-05 | el tipo aparece y se puede usar de filtro |
| `CP-CU11-108` | `EstadisticasService.recursos` | filtro por tipo 1 con citas de tipos 1 y 2 | CA-05 | solo las citas de las solicitudes del tipo 1 |
| `CP-CU11-109` | `EstadisticasService.esperas` | realizada, cita a 3 días y prueba a 5 días | DEC-129 | cuenta en «hasta la cita» (3) y «hasta la prueba» (5); no en «sin cita» |
| `CP-CU11-110` | `EstadisticasService.esperas` y `recursos` | pendiente con cita `CANCELADA` | DEC-089, RN-04, `CEI-11` | «sin cita» 13 días; 0 citas en recursos |
| `CP-CU11-111` | `EstadisticasService.esperas` | solicitud 01/12 23:59:59 con cita 02/12 00:01; solicitud 03/12 08:00 con cita 03/12 20:00 | RN-03, `AVL-V10`, `AVL-V9` | 1 día y 0 días (las horas no cuentan) |
| `CP-CU11-112` | `EstadisticasService.esperas` | «hoy» 14/12 a las 00:05 y a las 23:55 | RN-03 | 13 días en ambos |
| `CP-CU11-113` | `EstadisticasService.recursos` | un recurso con una cita cancelada (60 min) y otra programada (30 min) | RN-04 | 1 cita y 30 min |
| `CP-CU11-114` | `EstadisticasService.solicitudes` | `hasta` 31/12/2027 (futura) | `AVL-V6` | se acepta |
| `CP-CU11-120` | `OperacionesEstadisticas` (3 operaciones) | paciente con DNI y datos en la base | RN-06, CA-06 | ninguna respuesta contiene el DNI |
| `CP-CU11-121` | `OperacionesEstadisticas` + `…DesdeCampos` | tipo y recurso con `;` y `\` en el nombre | `CEV-14` | el cliente lee los mismos nombres |
| `CP-CU11-122` | `OperacionesEstadisticas` (3 operaciones) | misma consulta dos veces | RN-06 (solo lectura) | misma respuesta y mismas filas en `solicitud`, `cita` y `prueba` |
| `CP-CU11-123` | `GestorEstadisticasCliente` (3 operaciones) | tipo nulo y tipo 4 | `CEV-4`, `CEV-5` | el servicio recibe el médico de la sesión, las fechas convertidas y el tipo |
| `CP-CU11-124` | `GestorEstadisticasCliente` | `" 01/12/2026 "` y `29/02/2028`; `hasta` = `desde`; `hasta` 31/12/2099 | `AVL-V3` a `AVL-V6` | se llama al servicio |
| `CP-CU11-128` | `GestorEstadisticasCliente` | servicio con listas vacías | FA-04, FA-05 | correcto, tabla vacía, `SIN_DATOS` (solicitudes y esperas) y `SIN_CITAS` (recursos) |
| `CP-CU11-129` | `GestorEstadisticasCliente.solicitudes` | tipo A sin terminadas; tipo B con 3R/1C | FA-06, CA-02 | A sin adherencia (guion); «Total» con 75 % e `idTipoPrueba` 0 |
| `CP-CU11-132` | `GestorEstadisticasCliente.tiposPrueba` | catálogo con un tipo inactivo | CA-05 | devuelve todos y mensaje vacío |
| `CP-CU11-133` | `FormatosEstadisticas.porcentaje` | 0, 100, 100/3, 200/3 y vacío | FA-06 | `0,0 %`, `100,0 %`, `33,3 %`, `66,7 %`, `—` |
| `CP-CU11-134` | `FormatosEstadisticas.espera` | (2, 7, 5), (1, 0, 0), (0, 0, 0) | RN-03 | `3,5 días (2)`, `0,0 días (1)`, `—` |
| `CP-CU11-135` | `FormatosEstadisticas.esperaMaxima` | grupo vacío; máxima 0, 1 y 5 | RN-03 | `—`, `0 días`, `1 día`, `5 días` |
| `CP-CU11-136` | `FormatosEstadisticas.duracion` | 0, 59, 60, 61, 135 y 1440 min | RN-04 | `0 min`, `59 min`, `1 h`, `1 h 1 min`, `2 h 15 min`, `24 h` |
| `CP-CU11-137` | `MensajesEstadisticas` | los 4 campos, un campo nulo o desconocido, y los mensajes fijos | CA-07 | mensaje con etiqueta y formato esperado de cada campo; general sin campo |
| `CP-CU11-138` | `ServicioEstadisticasSocket` | médico `me;d\ico` | `CEV-14` | la petición enviada lo lleva escapado |
| `CP-CU11-139` | `ServicioEstadisticasSocket` (3 operaciones) | respuesta `OK;0` | `AVL-V11` | listas vacías |
| `CP-CU11-141` | `ServicioEstadisticasEnMemoria` | periodos 02/12–02/12, 03/12–08/12 y 09/12–09/12; médico con espacios | `AVL-V4`, `AVL-V5` | los extremos del periodo se incluyen; sin muestras → vacío |

### 2.2 Casos inválidos y de excepción (aislados)

| ID | Operación / Clase | Valores de entrada | Clase / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU11-78` | `ValidadorEstadisticas.validar` | médico `"   "` | `CEI-1` | `CAMPO_OBLIGATORIO` en `idMedico` |
| `CP-CU11-79` | `ValidadorEstadisticas.validar` | `desde` y `hasta` ausentes a la vez | `CEI-2`, FA-01 | `CAMPO_OBLIGATORIO` en `desde` (el primero) |
| `CP-CU11-80` | `ValidadorEstadisticas.validar` | `desde` 01/01/2027, `hasta` 31/12/2026 | `AVL-I2`, FA-02 | `CAMPO_NO_VALIDO` en `hasta` |
| `CP-CU11-84` | `…DesdeCampos` (3 respuestas) | `n` vacío, `x`, `-1`; `n = 1` sin campos; `n = 0` con un campo de más | `CEI-14`, `AVL-I6` | `IllegalArgumentException` |
| `CP-CU11-85` | `…DesdeCampos` | `2147483648`, `1.5`, `-1` en un número de la línea | `CEI-15` | `IllegalArgumentException` |
| `CP-CU11-86` | `esperasDesdeCampos` | prioridad `urgente` o vacía | `CEI-16` | `IllegalArgumentException` |
| `CP-CU11-88` | `…DesdeCampos` | línea de esperas con 11 campos; de recursos con 3; de solicitudes con 5 | `AVL-I6` | `IllegalArgumentException` |
| `CP-CU11-115` | `EstadisticasService` (3 operaciones) | médico vacío con tipo inexistente; periodo invertido con tipo inexistente | FA-02, FA-03 | el primer campo que falla (`idMedico`, `hasta`), sin consultar la base |
| `CP-CU11-116` | `OperacionesEstadisticas` (3 operaciones × 6) | médico vacío; médico de 21 caracteres; sin `desde`; sin `hasta`; `hasta` anterior; tipo 99 (y, como límite válido, médico de 20 caracteres → `OK;0`) | `CEI-1`, `AVL-I1`, `CEI-2`, `CEI-5`, `AVL-I2`, `CEI-8`, `AVL-V2` | `ERROR;CAMPO_OBLIGATORIO` o `CAMPO_NO_VALIDO` con su campo |
| `CP-CU11-117` | `OperacionesEstadisticas` | `desde` o `hasta`: `2026-13-01`, `2026-02-30`, `01/12/2026`, `2026-1-5`, `20261201`, `2026-12-01T00:00` | `CEI-3`, `CEI-4`, `CEI-6` | `CAMPO_NO_VALIDO` con `desde` o `hasta` |
| `CP-CU11-118` | `OperacionesEstadisticas` | tipo `abc`, `1.0`, `-1`, `0`, `99999999999`; y tipo ` 1 ` | `CEI-7`, `CEI-8`, `AVL-V7` | `CAMPO_NO_VALIDO` en `idTipoPrueba`; ` 1 ` se acepta |
| `CP-CU11-119` | `OperacionesEstadisticas` (3 operaciones) | 0, 3 y 5 argumentos | `CEI-13` | `ERROR;PETICION_NO_VALIDA` |
| `CP-CU11-125` | `GestorEstadisticasCliente` | `desde`: `29/02/2026`, `1/12/2026`, `01-12-2026`, `2026-12-01`, `01/13/2026`, `00/12/2026`, `texto` | `CEI-3`, `CEI-4` | error en «Desde»; el servicio no se llama |
| `CP-CU11-126` | `GestorEstadisticasCliente` | `desde` y `hasta` mal escritas; `desde` vacía y `hasta` mal escrita | FA-01 | se marca «Desde» (`CAMPO_NO_VALIDO` / `CAMPO_OBLIGATORIO`) |
| `CP-CU11-127` | `GestorEstadisticasCliente` | `hasta` un día antes de `desde` | `AVL-I2`, FA-02 | error en «Hasta»; el servicio no se llama |
| `CP-CU11-130` | `GestorEstadisticasCliente` (3 operaciones + filtro) | servicio con `SIN_CONEXION` | FA-07, CA-09 | `sinConexion`, sin campo marcado, con mensaje |
| `CP-CU11-131` | `GestorEstadisticasCliente` | servicio que responde `CAMPO_NO_VALIDO;hasta`, `CAMPO_OBLIGATORIO;idTipoPrueba` y `PETICION_NO_VALIDA` | CA-07 | mensaje con la etiqueta del campo; el último, sin campo |
| `CP-CU11-140` | `ServicioEstadisticasSocket` | `desde` nulo y respuesta `ERROR;CAMPO_OBLIGATORIO;desde` | `CEI-2`, FA-01 | petición con el campo vacío y excepción con código y campo |

*(Las variantes de un mismo identificador, como las 3 operaciones de `CP-CU11-116`, se comprueban en tests parametrizados con su `CP` en el nombre.)*

---

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU11-75` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp75MedicoDeUnCaracter()` | [`[ValidadorEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-76` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp76MedicoDeVeinteCaracteresYBisiesto()` | [`[ValidadorEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-77` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp77MedicoConEspaciosYHastaFutura()` | [`[ValidadorEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-78` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp78MedicoSoloEspacios()` | [`[ValidadorEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-79` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp79FaltanLasDosFechas()` | [`[ValidadorEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-80` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp80HastaUnDiaAntesAlCruzarMesOAnio()` | [`[ValidadorEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-81` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp81PeticionConCamposVacios()` | [`[ProtocoloEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-82` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp82MedicoConCaracteresDeEscape()` | [`[ProtocoloEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-83` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp83RespuestasSinLineas()` | [`[ProtocoloEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-84` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp84NumeroDeLineasNoValido()` | [`[ProtocoloEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-85` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp85NumeroDeLineaNoValido()` | [`[ProtocoloEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-86` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp86PrioridadNoValida()` | [`[ProtocoloEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-87` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp87NumerosMayoresQueInt()` | [`[ProtocoloEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-88` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp88LineaConNumeroDeCamposIncorrecto()` | [`[ProtocoloEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-89` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp89SoloCanceladasEsCeroPorCiento()` | [`[LineasEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-90` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp90SoloRealizadasEsCienPorCiento()` | [`[LineasEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-91` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp91PendientesYCitadasNoCuentan()` | [`[LineasEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-92` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp92AdherenciaDelTotalSaleDeLaSuma()` | [`[LineasEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-93` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp93RepartoPorRecurso()` | [`[LineasEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-94` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp94MediaDeEspera()` | [`[LineasEstadisticasPruebasCU11Test.java](https://claude.ai/chat/comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java)`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-95` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp95OrdenDeLosTiposYTiposSinSolicitudes()` | [`[CalculadoraEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-96` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp96OrdenDeLasPrioridades()` | [`[CalculadoraEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-97` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp97LosGruposDeEsperaNoSeMezclan()` | [`[CalculadoraEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-98` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp98PendienteConCitaCanceladaVaASinCita()` | [`[CalculadoraEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-99` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp99EsperaNuncaNegativaEnLasPendientes()` | [`[CalculadoraEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-100` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp100MediaYMaximaDeVariasCitas()` | [`[CalculadoraEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-101` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp101UsoDeRecursos()` | [`[CalculadoraEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-102` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp102SinDatos()` | [`[CalculadoraEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-103` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp103LimitesDelPeriodoConSegundos()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-104` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp104UnSoloDiaEnLasTresEstadisticas()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-105` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp105CadaMedicoVeSoloLoSuyo()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-106` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp106MedicoConEspaciosSeRecorta()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-107` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp107TipoInactivoEntraYSePuedeFiltrar()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-108` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp108FiltroPorTipoEnElUsoDeRecursos()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-109` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp109RealizadaCuentaEnLasDosEsperas()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-110` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp110PendienteConCitaCanceladaVaASinCita()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-111` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp111LasHorasNoCuentan()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-112` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp112HoyNoDependeDeLaHora()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-113` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp113CitaCanceladaNoCuentaEnElRecurso()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-114` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp114HastaFuturaSeAcepta()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-115` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp115PrimerCampoQueFalla()` | [`[EstadisticasServicePruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-116` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp116CadaErrorDeCampoAisladoEnLasTresOperaciones()` | [`[OperacionesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-117` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp117FechasNoValidas()` | [`[OperacionesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-118` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp118TipoDePruebaNoValido()` | [`[OperacionesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-119` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp119NumeroDeArgumentosIncorrecto()` | [`[OperacionesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-120` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp120SinDatosPersonalesEnLasTresRespuestas()` | [`[OperacionesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-121` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp121NombresConCaracteresDeEscape()` | [`[OperacionesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-122` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp122ConsultarNoCambiaNada()` | [`[OperacionesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java)`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-123` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp123LlamadaAlServicio()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-124` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp124FechasValidas()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-125` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp125DesdeNoValida()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-126` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp126SeMarcaPrimeroDesde()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-127` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp127HastaAnteriorADesde()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-128` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp128TablasVaciasConSuMensaje()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-129` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp129GuionYAdherenciaDelTotal()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-130` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp130SinConexionEnTodasLasOperaciones()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-131` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp131ErroresDelServidor()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-132` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp132TiposDePruebaParaElFiltro()` | [`[GestorEstadisticasClientePruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-133` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp133Porcentajes()` | [`[FormatosYMensajesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-134` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp134EsperaMedia()` | [`[FormatosYMensajesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-135` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp135EsperaMaxima()` | [`[FormatosYMensajesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-136` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp136Duracion()` | [`[FormatosYMensajesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-137` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp137Mensajes()` | [`[FormatosYMensajesEstadisticasPruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-138` | `cliente` | `ServicioEstadisticasPruebasCU11Test` | `cp138MedicoConCaracteresDeEscape()` | [`[ServicioEstadisticasPruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java) |
| `CP-CU11-139` | `cliente` | `ServicioEstadisticasPruebasCU11Test` | `cp139RespuestasSinLineas()` | [`[ServicioEstadisticasPruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java) |
| `CP-CU11-140` | `cliente` | `ServicioEstadisticasPruebasCU11Test` | `cp140ErrorDeCampoDelServidor()` | [`[ServicioEstadisticasPruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java) |
| `CP-CU11-141` | `cliente` | `ServicioEstadisticasPruebasCU11Test` | `cp141ExtremosDelPeriodoEnMemoria()` | [`[ServicioEstadisticasPruebasCU11Test.java](https://claude.ai/chat/cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java)`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java) |

Los casos con varios valores (por ejemplo `CP-CU11-116` a `118`) recorren sus valores en un bucle dentro del mismo método e indican el valor y la operación en el mensaje de cada aserción.

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles propios (Java puro):** `ServicioRegistrador` (servicio de estadísticas que anota con qué datos lo llama el gestor y devuelve lo que se le indique o lanza el error pedido), y `ServidorSimuladoEstadisticas` de Álvaro, reutilizado sin modificar.
- **Fixtures y determinismo:** H2 en memoria con el esquema de MySQL (`BaseDatosEstadisticas`, de Álvaro, sin modificar) y `Clock.fixed` el 14/12/2026 (a las 10:00, y a las 00:05 y 23:55 en `CP-CU11-112`).
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` fuera de la cobertura (`DEC-060`).
- **No se tocan** los tests ni el código de Álvaro (`DEC-052`). Los tests nuevos están en clases `*PruebasCU11Test`.

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn clean verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `ValidadorEstadisticasPruebasCU11Test` | 6 | 6 | 0 | 0 | 0 | 0.022 |
| `comun` | `ProtocoloEstadisticasPruebasCU11Test` | 8 | 8 | 0 | 0 | 0 | 0.020 |
| `comun` | `LineasEstadisticasPruebasCU11Test` | 6 | 6 | 0 | 0 | 0 | 0.020 |
| `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | 8 | 8 | 0 | 0 | 0 | 0.027 |
| `servidor` | `EstadisticasServicePruebasCU11Test` | 13 | 13 | 0 | 0 | 0 | 0.131 |
| `servidor` | `OperacionesEstadisticasPruebasCU11Test` | 7 | 7 | 0 | 0 | 0 | 0.060 |
| `cliente` | `GestorEstadisticasClientePruebasCU11Test` | 10 | 10 | 0 | 0 | 0 | 0.028 |
| `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | 5 | 5 | 0 | 0 | 0 | 0.016 |
| `cliente` | `ServicioEstadisticasPruebasCU11Test` | 4 | 4 | 0 | 0 | 0 | 0.015 |
| **Total CU11 (pruebas cruzadas)** | — | **67** | **67** | **0** | **0** | **0** | **0.339** |

Totales de cada módulo (incluyen los tests ya existentes):

| Módulo | Ejecutados | Fallidos | Errores | Omitidos |
| :--- | ---: | ---: | ---: | ---: |
| `comun` | 458 | 0 | 0 | 0 |
| `servidor` | 1312 | 0 | 0 | 0 |
| `cliente` | 1029 | 0 | 0 | 0 |

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas** por módulo (`DEC-033`, `DEC-060`). La cobertura es la de todo el módulo con todos sus tests; `cliente` excluye `es.uclm.esi.iso2.cliente.presentacion`.

| Módulo | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `790 / 929` | 85.0 % | 88.8 % | 89.1 % | ✅ |
| `servidor` | `1198 / 1432` | 83.7 % | 87.3 % | 88.4 % | ✅ |
| `cliente` | `2346 / 2614` | 89.7 % | 92.5 % | 92.5 % | ✅ |

### 4.4 Defectos / No conformidades detectadas

**Código:** no se ha detectado ningún defecto en la implementación de CU11; los 67 casos pasan.

**Observación (no es un defecto):** el orden de los errores cuando una petición por sockets tiene **varios a la vez**.
`OperacionesEstadisticas` convierte `desde`, `hasta` y el tipo de prueba al armar la llamada, antes de que el servicio valide el médico y el periodo. Por eso, con varios errores a la vez, el campo informado no siempre es el primero según el orden documentado en `ValidadorEstadisticas` (médico, desde, hasta). Ejemplos:
- `ESTADISTICAS_SOLICITUDES;;xx;2026-12-31;` (médico vacío y `desde` mal escrita) → `ERROR;CAMPO_NO_VALIDO;desde`.
- `ESTADISTICAS_SOLICITUDES;;2026-12-01;2026-12-31;abc` (médico vacío y tipo no numérico) → `ERROR;CAMPO_NO_VALIDO;idTipoPrueba`.
- `ESTADISTICAS_SOLICITUDES;medico1;2026-12-31;2026-12-01;abc` (periodo invertido y tipo no numérico) → `ERROR;CAMPO_NO_VALIDO;idTipoPrueba`.

La especificación no fija qué error sale primero cuando hay varios, y con un solo error siempre sale el correcto (`CP-CU11-116` a `118`). Por eso no se ha escrito ningún test que exija un orden concreto por sockets.

**Documentación (especificación `CU11_Consultar_estadisticas`)**, para que la corrija su autor:
- En la ficha, el campo «Issue» sigue con el texto de plantilla `[#padre (sub-issues #servidor y #cliente)]`.

**No verificable automáticamente:**
- **CA-08** (el cliente opera siempre por sockets, sin acceder a la base de datos): es una restricción de diseño; el cliente solo contiene servicios por sockets y en memoria.
- **La pantalla JavaFX** (`PantallaEstadisticas`): excluida de la cobertura por `DEC-060`; su lógica está en `GestorEstadisticasCliente`, que sí se prueba.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `<modulo>/target/reports/surefire.html` *(o `target/site/surefire.html`)*
- **JaCoCo:** `<modulo>/target/site/jacoco/index.html`

</details>