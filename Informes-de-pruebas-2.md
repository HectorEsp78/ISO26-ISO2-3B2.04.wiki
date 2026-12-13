# Informes de pruebas (continuación)
<details>
<summary><strong>Informe de pruebas — CU04: Registrar incidencias y encuestas</strong></summary>

- **Caso de uso:** CU04 — Registrar incidencias y encuestas (autor: Alberto, issue #206)
- **Probado por:** Álvaro (pruebas cruzadas, DEC-052, reparto del Acta 8)
- **Módulos probados:** `comun`, `servidor` y `cliente` (código en develop con las PR #209, #210, #211 y #213)
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, DEC-033 / DEC-060)
- **Fecha:** 2026-12-13

> Alberto no usa identificadores `CP-CU04-nn` en sus tests, así que los casos de las pruebas cruzadas empiezan en `CP-CU04-01`.

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU04/CU04_Registrar_incidencias_y_encuestas.pdf` (flujos 6.1-6.3, FA-01..08, RN-01..09)
- Decisiones: DEC-137 a DEC-142, DEC-102 (prueba ajena = no encontrada), DEC-033, DEC-052, DEC-060
- Clases bajo prueba: `ValidadorOpinion`, `ProtocoloOpinion` (comun); `OpinionService`, `OpinionDAO`, `red.OperacionesOpinion`, `Servidor` (servidor); `GestorOpinionCliente`, `MensajesOpinion`, `FormatosOpinion`, `ServicioOpinionEnMemoria`, `ServicioOpinionSocket`, `FabricaServicioOpinion` (cliente). La pantalla JavaFX (`PantallaOpinion`) se prueba a mano (excluida de la cobertura, DEC-060).
- Datos de partida (los de `BaseDatosOpinion` de Alberto, H2 en memoria): paciente `12345678Z` con pruebas 1 y 2 REALIZADAS y la 3 CANCELADA; `X1234567L` con la prueba 4 realizada; `00000000T` activo sin pruebas; `87654321X` de baja; `11111111H` no registrado.

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Comunes a las tres operaciones: paciente

| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos (`AVL-V`) | Clases inválidas (`CEI`) | Límites inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` | `CEV-1`: DNI en mayúsculas (`12345678Z`)<br>`CEV-2`: DNI en minúsculas (`12345678z`, se normaliza)<br>`CEV-3`: NIE (`X1234567L`) | — | `CEI-1`: nulo o vacío → `CAMPO_OBLIGATORIO;dni`<br>`CEI-2`: mal escrito (letra incorrecta `12345678A`) → `CAMPO_NO_VALIDO;dni` | — |
| Estado del paciente | `CEV-4`: activo con pruebas<br>`CEV-5`: activo sin pruebas (FA-07) | — | `CEI-3`: no registrado → `PACIENTE_NO_ENCONTRADO`<br>`CEI-4`: de baja → `PACIENTE_DE_BAJA` | — |

#### Operación: `listarPruebasValorables(dni)` (flujo 6.1)

| Variable / Precondición | Clases válidas | Clases inválidas |
| :--- | :--- | :--- |
| Pruebas en la BD | `CEV-6`: solo salen las REALIZADAS del paciente, de la más reciente a la más antigua (RN-02)<br>`CEV-7`: una prueba con encuesta sale como valorada | `CEI-5`: canceladas o de otros pacientes (no deben salir) |

#### Operación: `registrarIncidencia(dni, categoria, idPrueba, descripcion)` (flujo 6.2)

| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos (`AVL-V`) | Clases inválidas (`CEI`) | Límites inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `categoria` | `CEV-8`: `ATENCION`, `ADMINISTRATIVA`, `ESPERA`, `INSTALACIONES`, `OTRA` | — | `CEI-6`: nula / vacía → `CAMPO_OBLIGATORIO;categoria`<br>`CEI-7`: desconocida (`QUEJA`) o en minúsculas en la petición → `CAMPO_NO_VALIDO;categoria` | — |
| `descripcion` | `CEV-9`: texto normal<br>`CEV-10`: con espacios a los lados (se recortan)<br>`CEV-11`: con `;`, barra invertida y salto de línea (viaja bien por el protocolo) | `AVL-V1`: 1 carácter<br>`AVL-V2`: 500 caracteres<br>`AVL-V3`: 500 caracteres + espacios a los lados | `CEI-8`: nula, vacía o solo espacios → `CAMPO_OBLIGATORIO;descripcion` | `AVL-I1`: 501 caracteres → `CAMPO_NO_VALIDO;descripcion` |
| `idPrueba` | `CEV-12`: sin prueba (`null`, servicio en general)<br>`CEV-13`: prueba realizada propia | — | `CEI-9`: no existe (99)<br>`CEI-10`: propia pero CANCELADA (3)<br>`CEI-11`: de otro paciente (4) → las tres `PRUEBA_NO_ENCONTRADA` (RN-04, DEC-102)<br>`CEI-12`: no numérica en la petición → `CAMPO_NO_VALIDO;idPrueba` | — |

#### Operación: `registrarEncuesta(dni, idPrueba, trato, espera, instalaciones, comentario)` (flujo 6.3)

| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos (`AVL-V`) | Clases inválidas (`CEI`) | Límites inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `idPrueba` | `CEV-14`: prueba realizada propia sin encuesta | — | `CEI-9`, `CEI-10`, `CEI-11` → `PRUEBA_NO_ENCONTRADA`<br>`CEI-13`: ya tiene encuesta → `ENCUESTA_YA_EXISTE` y la primera no cambia (RN-06)<br>`CEI-14`: dos envíos a la vez → solo se guarda uno (FA-06)<br>`CEI-15`: sin prueba (vacía en la petición o sin elegir en el cliente) → `CAMPO_OBLIGATORIO;idPrueba` | — |
| `trato`, `espera`, `instalaciones` | `CEV-15`: valor intermedio (3) | `AVL-V4`: 1<br>`AVL-V5`: 5 | `CEI-16`: sin elegir (nulo) → `CAMPO_OBLIGATORIO;<campo>`<br>`CEI-17`: no numérico en la petición (`cinco`) → `CAMPO_NO_VALIDO;<campo>` | `AVL-I2`: 0<br>`AVL-I3`: 6 → `CAMPO_NO_VALIDO;<campo>` |
| `comentario` | `CEV-16`: nulo o vacío (se guarda vacío)<br>`CEV-17`: texto normal | `AVL-V6`: 500 caracteres | — | `AVL-I4`: 501 caracteres → `CAMPO_NO_VALIDO;comentario` |

#### Protocolo, red y cliente

| Variable / Precondición | Clases válidas | Clases inválidas |
| :--- | :--- | :--- |
| Número de argumentos de la petición | `CEV-18`: el correcto (1, 4 y 6) | `CEI-18`: de más o de menos → `PETICION_NO_VALIDA` |
| Conexión con el servidor (cliente) | `CEV-19`: servidor arrancado | `CEI-19`: servidor apagado → `SIN_CONEXION` (FA-08)<br>`CEI-20`: respuesta que no se entiende → `RESPUESTA_NO_VALIDA` |
| Configuración del cliente (`FabricaServicioOpinion`) | `CEV-20`: modo `memoria`<br>`CEV-21`: modo `socket` con host y puerto (o por defecto) | `CEI-21`: modo desconocido<br>`CEI-22`: puerto no numérico, `0` o `65536` |

### 1.3 Reglas de negocio y flujos alternativos cubiertos
- **RN-01 / FA-02 / FA-03:** paciente no registrado o de baja no puede listar, ni registrar incidencias ni encuestas.
- **RN-02:** solo se listan las pruebas REALIZADAS del propio paciente.
- **RN-03 / RN-05 / FA-01:** validación de campos con el campo que falla.
- **RN-04 / FA-04:** prueba inexistente, no realizada o ajena dan el mismo error.
- **RN-06 / FA-05 / FA-06:** una sola encuesta por prueba, también con dos envíos seguidos a la base de datos.
- **RN-07:** la fecha y hora las pone el servidor (reloj fijo, sin fracciones de segundo).
- **RN-08:** orden de validación: campos → paciente → prueba → encuesta repetida.
- **FA-07:** paciente sin pruebas: lista vacía y aviso, pero puede registrar incidencias.
- **FA-08:** sin conexión, el cliente lo indica (que no se borre lo escrito se comprueba a mano).
- **Persistencia:** los datos siguen tras «reiniciar» el servidor (nuevo servicio sobre la misma BD).

---

## 2. Combinarlos

Each Use mínimo sobre las clases y límites válidos, y un caso propio para cada clase/límite inválido o regla, con valores válidos en el resto.

### 2.1 Casos válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU04-01` | `OpinionService.listarPruebasValorables` | Datos de partida | `12345678Z` | `CEV-1`, `CEV-4`, `CEV-6`, `CEI-5` | Pruebas `[2, 1]` (sin la 3 cancelada ni la 4 ajena), ninguna valorada |
| `CP-CU04-02` | `listarPruebasValorables` | Prueba 1 ya con encuesta | `12345678z` | `CEV-2`, `CEV-7` | `[2 pendiente, 1 valorada]` |
| `CP-CU04-03` | `listarPruebasValorables` | Paciente sin pruebas | `00000000T` | `CEV-5` (FA-07) | Lista vacía, sin error |
| `CP-CU04-04` | `listarPruebasValorables` | — | `X1234567L` | `CEV-3` | Solo la prueba 4 |
| `CP-CU04-05` | `OpinionService.registrarIncidencia` | Reloj fijo 01/12/2026 10:15:30,789 | `ATENCION`, sin prueba, `"  Me atendieron tarde  "` | `CEV-8`, `CEV-10`, `CEV-12`, RN-07 | Guardada con id, texto recortado, fecha 10:15:30 (sin milisegundos) |
| `CP-CU04-06` | `registrarIncidencia` | — | `ADMINISTRATIVA`, prueba 2, 1 carácter `"x"` | `CEV-8`, `CEV-13`, `AVL-V1` | Guardada con `idPrueba = 2` |
| `CP-CU04-07` | `registrarIncidencia` | — | `ESPERA`, sin prueba, 500 caracteres | `CEV-8`, `AVL-V2` | Guardada |
| `CP-CU04-08` | `registrarIncidencia` | — | `INSTALACIONES`, prueba 1, 500 caracteres + 3 espacios a cada lado | `CEV-8`, `AVL-V3` | Guardada con 500 caracteres |
| `CP-CU04-09` | `registrarIncidencia` | Paciente sin pruebas | `OTRA`, sin prueba, `00000000T` | `CEV-8`, `CEV-5` (FA-07) | Guardada |
| `CP-CU04-10` | `OpinionService.registrarEncuesta` | — | prueba 2, `3,3,3`, `"Todo bien"` | `CEV-14`, `CEV-15`, `CEV-17` | Guardada; la prueba 2 pasa a valorada |
| `CP-CU04-11` | `registrarEncuesta` | — | prueba 1, `1,1,1`, comentario `null` | `AVL-V4`, `CEV-16` | Guardada con comentario vacío |
| `CP-CU04-12` | `registrarEncuesta` | — | prueba 2, `5,5,5`, comentario de 500 | `AVL-V5`, `AVL-V6` | Guardada |
| `CP-CU04-13` | Persistencia | Incidencia y encuesta guardadas | Servicio nuevo sobre la misma BD | Persistencia | El nuevo servicio ve la prueba como valorada y no deja repetir la encuesta |

### 2.2 Casos inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU04-14` | `listarPruebasValorables` | — | `null` y `""` | `CEI-1` | `CAMPO_OBLIGATORIO;dni` |
| `CP-CU04-15` | `listarPruebasValorables` | — | `12345678A` | `CEI-2` | `CAMPO_NO_VALIDO;dni` |
| `CP-CU04-16` | `listarPruebasValorables` | — | `11111111H` | `CEI-3` (FA-02) | `PACIENTE_NO_ENCONTRADO` |
| `CP-CU04-17` | `listarPruebasValorables` | — | `87654321X` | `CEI-4` (FA-03) | `PACIENTE_DE_BAJA` |
| `CP-CU04-18` | `registrarIncidencia` | — | DNI vacío, resto válido | `CEI-1` | `CAMPO_OBLIGATORIO;dni`, no se guarda nada |
| `CP-CU04-19` | `registrarIncidencia` | — | categoría `null` | `CEI-6` | `CAMPO_OBLIGATORIO;categoria` |
| `CP-CU04-20` | `registrarIncidencia` | — | descripción `null`, `""` y `"   "` | `CEI-8` | `CAMPO_OBLIGATORIO;descripcion` |
| `CP-CU04-21` | `registrarIncidencia` | — | descripción de 501 caracteres | `AVL-I1` | `CAMPO_NO_VALIDO;descripcion` |
| `CP-CU04-22` | `registrarIncidencia` | — | prueba 99 | `CEI-9` (FA-04) | `PRUEBA_NO_ENCONTRADA`, no se guarda nada |
| `CP-CU04-23` | `registrarIncidencia` | — | prueba 3 (cancelada) | `CEI-10` | `PRUEBA_NO_ENCONTRADA` |
| `CP-CU04-24` | `registrarIncidencia` | — | prueba 4 (de otro paciente) | `CEI-11` (DEC-102) | `PRUEBA_NO_ENCONTRADA` (mismo error que 22 y 23) |
| `CP-CU04-25` | `registrarIncidencia` | — | `11111111H` | `CEI-3` | `PACIENTE_NO_ENCONTRADO` |
| `CP-CU04-26` | `registrarIncidencia` | — | `87654321X` | `CEI-4` | `PACIENTE_DE_BAJA` |
| `CP-CU04-27` | `registrarIncidencia` | — | paciente no registrado **y** descripción vacía | RN-08 | `CAMPO_OBLIGATORIO;descripcion` (el campo va antes que el paciente) |
| `CP-CU04-28` | `registrarIncidencia` | — | prueba ajena **y** descripción de 501 | RN-08 | `CAMPO_NO_VALIDO;descripcion` |
| `CP-CU04-29` | `registrarEncuesta` | — | `trato = null` | `CEI-16` | `CAMPO_OBLIGATORIO;trato` |
| `CP-CU04-30` | `registrarEncuesta` | — | `espera = 0` | `AVL-I2` | `CAMPO_NO_VALIDO;espera` |
| `CP-CU04-31` | `registrarEncuesta` | — | `instalaciones = 6` | `AVL-I3` | `CAMPO_NO_VALIDO;instalaciones` |
| `CP-CU04-32` | `registrarEncuesta` | — | comentario de 501 | `AVL-I4` | `CAMPO_NO_VALIDO;comentario` |
| `CP-CU04-33` | `registrarEncuesta` | — | prueba 99, 3 y 4 | `CEI-9`, `CEI-10`, `CEI-11` | `PRUEBA_NO_ENCONTRADA` en los tres |
| `CP-CU04-34` | `registrarEncuesta` | Prueba 1 ya valorada con `5,4,3` | prueba 1, `1,1,1` | `CEI-13` (FA-05) | `ENCUESTA_YA_EXISTE`; la encuesta guardada sigue siendo `5,4,3` |
| `CP-CU04-35` | `OpinionDAO.guardarEncuesta` | Otra petición acaba de guardar la de la prueba 1 | Segundo `INSERT` directo de la prueba 1 | `CEI-14` (FA-06) | `ENCUESTA_YA_EXISTE` (lo frena el `UNIQUE` de la BD); solo hay una encuesta |
| `CP-CU04-36` | `registrarEncuesta` | — | `11111111H` y `87654321X` | `CEI-3`, `CEI-4` | `PACIENTE_NO_ENCONTRADO` y `PACIENTE_DE_BAJA` |
| `CP-CU04-37` | `registrarEncuesta` | La prueba 4 ya tiene encuesta de su dueño | `12345678Z` valora la prueba 4 | RN-04 + RN-08 | `PRUEBA_NO_ENCONTRADA` (no `ENCUESTA_YA_EXISTE`: no da pistas de pruebas ajenas) |
| `CP-CU04-38` | `registrarEncuesta` | — | DNI mal escrito **y** `trato = 9` | RN-08 | `CAMPO_NO_VALIDO;dni` (el DNI es el primer campo) |

### 2.3 Protocolo y red (servidor)

| ID | Operación / Clase | Valores de entrada | Clase / RN | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU04-39` | `OperacionesOpinion` (`REGISTRAR_INCIDENCIA`) | categoría `QUEJA` y `espera` (minúsculas) | `CEI-7` | `ERROR;CAMPO_NO_VALIDO;categoria`, sin llamar al servicio |
| `CP-CU04-40` | `REGISTRAR_INCIDENCIA` | `idPrueba = "abc"` | `CEI-12` | `ERROR;CAMPO_NO_VALIDO;idPrueba` |
| `CP-CU04-41` | `REGISTRAR_ENCUESTA` | `idPrueba` vacío | `CEI-15` | `ERROR;CAMPO_OBLIGATORIO;idPrueba` |
| `CP-CU04-42` | `REGISTRAR_ENCUESTA` | `trato = "cinco"` | `CEI-17` | `ERROR;CAMPO_NO_VALIDO;trato` |
| `CP-CU04-43` | Las tres operaciones | 0, 3 y 7 argumentos | `CEI-18` | `ERROR;PETICION_NO_VALIDA` |
| `CP-CU04-44` | `Servidor` real por sockets (H2 y CU12 real) | Incidencia con `;`, barra invertida y salto de línea en la descripción; después encuesta | `CEV-11`, `CEV-18`, `CEV-19` | La descripción y el comentario llegan idénticos; la encuesta se guarda y la prueba sale valorada |

### 2.4 Cliente

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / RN | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU04-45` | `GestorOpinionCliente.pruebasValorables` | Servicio en memoria | `12345678z` | `CEV-2` | Éxito, sin mensaje; al servicio le llega `12345678Z` |
| `CP-CU04-46` | `pruebasValorables` | Paciente sin pruebas | `X1234567L` | FA-07 | Éxito con lista vacía y mensaje `SIN_PRUEBAS` |
| `CP-CU04-47` | `pruebasValorables` | — | `""` y `12345678A` | `CEI-1`, `CEI-2` | Error en el campo `dni` **sin llamar al servidor** |
| `CP-CU04-48` | `registrarIncidencia` | — | categoría `null`; descripción en blanco; descripción de 501 | `CEI-6`, `CEI-8`, `AVL-I1` | Error en el campo correspondiente, sin llamar al servidor |
| `CP-CU04-49` | `registrarIncidencia` | — | correcta, con prueba y sin prueba | `CEV-12`, `CEV-13` | Éxito con «Hemos registrado tu incidencia…» |
| `CP-CU04-50` | `registrarEncuesta` | — | sin prueba elegida | `CEI-15` | Error `CAMPO_OBLIGATORIO` en `idPrueba` («Falta el campo obligatorio «Prueba»»), sin llamar |
| `CP-CU04-51` | `registrarEncuesta` | — | `trato null`, `espera 0`, `instalaciones 6`, comentario 501 | `CEI-16`, `AVL-I2`, `AVL-I3`, `AVL-I4` | Error en cada campo, sin llamar |
| `CP-CU04-52` | `registrarEncuesta` | Prueba 3 ya valorada (datos de ejemplo) | prueba 3, `4,4,4` | `CEI-13` | Error «Ya has enviado la encuesta de esta prueba…» |
| `CP-CU04-53` | `GestorOpinionCliente` | Servidor que responde `PACIENTE_NO_ENCONTRADO`, `PACIENTE_DE_BAJA` y `PRUEBA_NO_ENCONTRADA` | — | FA-02, FA-03, FA-04 | El mensaje de cada código, sin campo señalado |
| `CP-CU04-54` | `GestorOpinionCliente` | Servicio que lanza `SIN_CONEXION` | Incidencia y encuesta correctas | FA-08 | `sinConexion = true`, `exito = false` |
| `CP-CU04-55` | `ServicioOpinionSocket` | Puerto cerrado | listar | `CEI-19` | `ExcepcionServicioOpinion` con `SIN_CONEXION` |
| `CP-CU04-56` | `ServicioOpinionSocket` | Servidor falso que responde `basura` seguido de una barra invertida | listar | `CEI-20` | `RESPUESTA_NO_VALIDA` |
| `CP-CU04-57` | `FabricaServicioOpinion.crear` | — | modo `memoria`; modo `socket` con `host=srv`, `puerto=6000`; sin nada | `CEV-20`, `CEV-21` | `ServicioOpinionEnMemoria`; `ServicioOpinionSocket` con `srv:6000`; socket `localhost` y puerto por defecto |
| `CP-CU04-58` | `FabricaServicioOpinion.crear` | — | modo `otro`; puerto `abc`, `0`, `65536` | `CEI-21`, `CEI-22` | `IllegalArgumentException` |
| `CP-CU04-59` | `FormatosOpinion` / `MensajesOpinion` | — | fecha nula; prueba valorada/pendiente; las 5 categorías; etiqueta de un campo desconocido | Presentación de datos | `—`, «Enviada»/«Pendiente», nombre legible de cada categoría, etiqueta vacía y mensaje genérico |

### 2.5 Pruebas manuales de la pantalla (JavaFX, fuera de la cobertura por DEC-060)

| ID | Qué se hace | Resultado esperado |
| :--- | :--- | :--- |
| `PM-CU04-01` | Arrancar el cliente en modo memoria, escribir `12345678Z`, «Ver mis pruebas», registrar una incidencia y enviar la encuesta de la prueba 2 | Tabla con 3 pruebas (la más reciente arriba), la 3 «Enviada»; mensajes de confirmación en la barra de estado; la prueba 2 pasa a «Enviada» y el formulario se limpia |
| `PM-CU04-02` | Seleccionar una prueba ya «Enviada» | El formulario de la encuesta y su botón quedan desactivados |
| `PM-CU04-03` | Arrancar en modo socket con el servidor apagado, escribir una incidencia y enviarla | Aviso de que no hay conexión; lo escrito sigue en el formulario (FA-08) |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU04-01` | `servidor` | `OpinionServicePruebasCU04Test` | `cp01ListarPruebasRealizadas()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-02` | `servidor` | `OpinionServicePruebasCU04Test` | `cp02ListarMarcaValoradas()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-03` | `servidor` | `OpinionServicePruebasCU04Test` | `cp03ListarSinPruebas()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-04` | `servidor` | `OpinionServicePruebasCU04Test` | `cp04ListarConNie()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-05` | `servidor` | `OpinionServicePruebasCU04Test` | `cp05IncidenciaSinPrueba()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-06` | `servidor` | `OpinionServicePruebasCU04Test` | `cp06IncidenciaConPruebaUnCaracter()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-07` | `servidor` | `OpinionServicePruebasCU04Test` | `cp07Incidencia500()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-08` | `servidor` | `OpinionServicePruebasCU04Test` | `cp08Incidencia500ConEspacios()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-09` | `servidor` | `OpinionServicePruebasCU04Test` | `cp09IncidenciaPacienteSinPruebas()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-10` | `servidor` | `OpinionServicePruebasCU04Test` | `cp10EncuestaNormal()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-11` | `servidor` | `OpinionServicePruebasCU04Test` | `cp11EncuestaMinimos()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-12` | `servidor` | `OpinionServicePruebasCU04Test` | `cp12EncuestaMaximos()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-13` | `servidor` | `OpinionServicePruebasCU04Test` | `cp13Persistencia()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-14` | `servidor` | `OpinionServicePruebasCU04Test` | `cp14ListarDniVacio()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-15` | `servidor` | `OpinionServicePruebasCU04Test` | `cp15ListarDniMal()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-16` | `servidor` | `OpinionServicePruebasCU04Test` | `cp16ListarNoRegistrado()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-17` | `servidor` | `OpinionServicePruebasCU04Test` | `cp17ListarDeBaja()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-18` | `servidor` | `OpinionServicePruebasCU04Test` | `cp18IncidenciaDniVacio()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-19` | `servidor` | `OpinionServicePruebasCU04Test` | `cp19IncidenciaSinCategoria()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-20` | `servidor` | `OpinionServicePruebasCU04Test` | `cp20IncidenciaDescripcionVacia()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-21` | `servidor` | `OpinionServicePruebasCU04Test` | `cp21IncidenciaDescripcion501()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-22` | `servidor` | `OpinionServicePruebasCU04Test` | `cp22IncidenciaPruebaInexistente()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-23` | `servidor` | `OpinionServicePruebasCU04Test` | `cp23IncidenciaPruebaCancelada()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-24` | `servidor` | `OpinionServicePruebasCU04Test` | `cp24IncidenciaPruebaAjena()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-25` | `servidor` | `OpinionServicePruebasCU04Test` | `cp25IncidenciaNoRegistrado()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-26` | `servidor` | `OpinionServicePruebasCU04Test` | `cp26IncidenciaDeBaja()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-27` | `servidor` | `OpinionServicePruebasCU04Test` | `cp27IncidenciaCampoAntesQuePaciente()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-28` | `servidor` | `OpinionServicePruebasCU04Test` | `cp28IncidenciaCampoAntesQuePrueba()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-29` | `servidor` | `OpinionServicePruebasCU04Test` | `cp29EncuestaTratoNulo()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-30` | `servidor` | `OpinionServicePruebasCU04Test` | `cp30EncuestaEsperaCero()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-31` | `servidor` | `OpinionServicePruebasCU04Test` | `cp31EncuestaInstalacionesSeis()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-32` | `servidor` | `OpinionServicePruebasCU04Test` | `cp32EncuestaComentario501()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-33` | `servidor` | `OpinionServicePruebasCU04Test` | `cp33EncuestaPruebaNoPropia()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-34` | `servidor` | `OpinionServicePruebasCU04Test` | `cp34EncuestaRepetida()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-35` | `servidor` | `OpinionServicePruebasCU04Test` | `cp35EncuestaEnviosSimultaneos()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-36` | `servidor` | `OpinionServicePruebasCU04Test` | `cp36EncuestaPacienteNoValido()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-37` | `servidor` | `OpinionServicePruebasCU04Test` | `cp37EncuestaPruebaAjenaValorada()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-38` | `servidor` | `OpinionServicePruebasCU04Test` | `cp38EncuestaDniAntesQueValoraciones()` | [`OpinionServicePruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/opiniones/OpinionServicePruebasCU04Test.java) |
| `CP-CU04-39` | `servidor` | `OperacionesOpinionPruebasCU04Test` | `cp39CategoriaNoValida()` | [`OperacionesOpinionPruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesOpinionPruebasCU04Test.java) |
| `CP-CU04-40` | `servidor` | `OperacionesOpinionPruebasCU04Test` | `cp40IdPruebaNoNumerico()` | [`OperacionesOpinionPruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesOpinionPruebasCU04Test.java) |
| `CP-CU04-41` | `servidor` | `OperacionesOpinionPruebasCU04Test` | `cp41EncuestaSinPrueba()` | [`OperacionesOpinionPruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesOpinionPruebasCU04Test.java) |
| `CP-CU04-42` | `servidor` | `OperacionesOpinionPruebasCU04Test` | `cp42ValoracionNoNumerica()` | [`OperacionesOpinionPruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesOpinionPruebasCU04Test.java) |
| `CP-CU04-43` | `servidor` | `OperacionesOpinionPruebasCU04Test` | `cp43ArgumentosIncorrectos()` | [`OperacionesOpinionPruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesOpinionPruebasCU04Test.java) |
| `CP-CU04-44` | `servidor` | `OperacionesOpinionPruebasCU04Test` | `cp44PuntaAPuntaConCaracteresEspeciales()` | [`OperacionesOpinionPruebasCU04Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesOpinionPruebasCU04Test.java) |
| `CP-CU04-45` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp45PruebasDniMinusculas()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-46` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp46PacienteSinPruebas()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-47` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp47DniIncorrectoSinLlamar()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-48` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp48IncidenciaValidacionLocal()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-49` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp49IncidenciaCorrecta()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-50` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp50EncuestaSinPrueba()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-51` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp51EncuestaValidacionLocal()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-52` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp52EncuestaYaValorada()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-53` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp53ErroresDelServidor()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-54` | `cliente` | `GestorOpinionClientePruebasCU04Test` | `cp54SinConexion()` | [`GestorOpinionClientePruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorOpinionClientePruebasCU04Test.java) |
| `CP-CU04-55` | `cliente` | `ServicioOpinionSocketPruebasCU04Test` | `cp55ServidorApagado()` | [`ServicioOpinionSocketPruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioOpinionSocketPruebasCU04Test.java) |
| `CP-CU04-56` | `cliente` | `ServicioOpinionSocketPruebasCU04Test` | `cp56RespuestaNoValida()` | [`ServicioOpinionSocketPruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioOpinionSocketPruebasCU04Test.java) |
| `CP-CU04-57` | `cliente` | `FabricaYFormatosOpinionPruebasCU04Test` | `cp57ConfiguracionValida()` | [`FabricaYFormatosOpinionPruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaYFormatosOpinionPruebasCU04Test.java) |
| `CP-CU04-58` | `cliente` | `FabricaYFormatosOpinionPruebasCU04Test` | `cp58ModoDesconocido()` | [`FabricaYFormatosOpinionPruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaYFormatosOpinionPruebasCU04Test.java) |
| `CP-CU04-58` | `cliente` | `FabricaYFormatosOpinionPruebasCU04Test` | `cp58PuertoNoValido()` | [`FabricaYFormatosOpinionPruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaYFormatosOpinionPruebasCU04Test.java) |
| `CP-CU04-59` | `cliente` | `FabricaYFormatosOpinionPruebasCU04Test` | `cp59FormatosYMensajes()` | [`FabricaYFormatosOpinionPruebasCU04Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaYFormatosOpinionPruebasCU04Test.java) |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Base de datos:** H2 en memoria con el esquema real (`01_esquema.sql`) y los datos de ejemplo de `BaseDatosOpinion` (la de los tests de Alberto); cada test usa una base de datos nueva.
- **Dobles / Stubs propios (Java puro, sin Mockito):** comprobación de pacientes simulada de `BaseDatosOpinion`; en el cliente, un envoltorio que anota qué recibe el servicio en memoria (para comprobar que la validación local no llama al servidor y que el DNI llega normalizado) y servicios que siempre fallan con un código (`PACIENTE_NO_ENCONTRADO`, `SIN_CONEXION`…); servidor TCP falso (`ServerSocket(0)`) para respuestas que no se entienden y un puerto cerrado para «servidor apagado».
- **Punta a punta (CP-CU04-44):** `Servidor` real con H2 y la comprobación real de pacientes de CU12, hablando por sockets con el formato de `ProtocoloOpinion`.
- **Envíos a la vez (CP-CU04-35):** se simula llamando dos veces a `OpinionDAO.guardarEncuesta` para la misma prueba, como si las dos peticiones hubieran pasado ya la comprobación previa; el `UNIQUE` de la base de datos frena la segunda.
- **Determinismo:** `Clock.fixed(2026-12-01T10:15:30.789Z)` para comprobar que la hora la pone el servidor y sin fracciones de segundo (RN-07).
- **Exclusiones:** la capa `es.uclm.esi.iso2.cliente.presentacion` (JavaFX) queda fuera de la cobertura (DEC-060) y se prueba a mano (PM-CU04-01..03).
- No se modifica código de producción ni los tests de Alberto: todo va en 5 clases nuevas `*PruebasCU04Test`.

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn clean verify
mvn surefire-report:report-only
```
Ejecutados el 13/12/2026 sobre `develop` (commit `48a8519`, con el CU04 ya fusionado): **BUILD SUCCESS**.

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `servidor` | `OpinionServicePruebasCU04Test` | 38 | 38 | 0 | 0 | 0 | 0.194 |
| `servidor` | `OperacionesOpinionPruebasCU04Test` | 6 | 6 | 0 | 0 | 0 | 0.091 |
| `cliente` | `GestorOpinionClientePruebasCU04Test` | 10 | 10 | 0 | 0 | 0 | 0.026 |
| `cliente` | `ServicioOpinionSocketPruebasCU04Test` | 3 | 3 | 0 | 0 | 0 | 0.006 |
| `cliente` | `FabricaYFormatosOpinionPruebasCU04Test` | 6 | 6 | 0 | 0 | 0 | 0.009 |
| **Total** | — | **63** | **63** | **0** | **0** | **0** | **0.326** |

Son 63 tests para 59 casos porque los casos 56 y 58 son parametrizados (varios valores cada uno). En el build completo pasan además todos los tests del proyecto: `comun` 438, `servidor` 1329 y `cliente` 1029, sin fallos.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`). Datos del build completo (los tests de Alberto y los de estas pruebas juntos).

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `dominio.ValidadorOpinion` | `26 / 26` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `protocolo.ProtocoloOpinion` | `28 / 30` | `93.3 %` | `100.0 %` | `99.1 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`790 / 929`** | **`85.0 %`** | **`88.8 %`** | **`89.1 %`** | ✅ |
| `servidor` | `opiniones.OpinionService` | `10 / 10` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `opiniones.OpinionDAO` | `15 / 20` | `75.0 %` | `87.1 %` | `88.5 %` | ✅ |
| `servidor` | `opiniones.OpinionException` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `red.OperacionesOpinion` | `10 / 10` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`1202 / 1432`** | **`83.9 %`** | **`87.4 %`** | **`88.5 %`** | ✅ |
| `cliente` | `logica.GestorOpinionCliente` | `27 / 28` | `96.4 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.MensajesOpinion` | `30 / 30` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.FormatosOpinion` | `11 / 11` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ServicioOpinionEnMemoria` | `15 / 16` | `93.8 %` | `100.0 %` | `99.4 %` | ✅ |
| `cliente` | `servicio.ServicioOpinionSocket` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.FabricaServicioOpinion` | `12 / 12` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente`** | **`2344 / 2614`** | **`89.7 %`** | **`92.5 %`** | **`92.5 %`** | ✅ |

Las ramas que faltan en `OpinionDAO` son las de errores de la base de datos (`SQLException` distinta de una clave repetida), que no se pueden provocar con H2 sin tocar el código; no hacen falta casos de caja blanca porque todos los módulos superan el 75 %.

### 4.4 Defectos / No conformidades detectadas
- Ninguno: los 59 casos aprobados pasan en verde.

### 4.5 Casos manuales (pantalla JavaFX)

| ID | Resultado |
| :--- | :--- |
| `PM-CU04-01` | ✅ Con `12345678Z` salen 3 pruebas, la más reciente arriba (TAC «Enviada», Ecografía y Radiografía «Pendiente»). La incidencia (Tiempo de espera) muestra «Hemos registrado tu incidencia. Gracias por avisarnos.» y se limpia el formulario. La encuesta de la Ecografía (5, 4, 3) muestra «Hemos registrado tu encuesta. Gracias por tu opinión.» y la Ecografía pasa a «Enviada» |
| `PM-CU04-02` | ✅ Al seleccionar el TAC («Enviada») sale «Ya has enviado la encuesta de esta prueba. Solo se puede valorar una vez.» y las valoraciones, el comentario y «Enviar encuesta» quedan desactivados |
| `PM-CU04-03` | ✅ En modo socket sin servidor, al enviar una incidencia sale «No hay conexión con el servidor. Comprueba que está en marcha e inténtalo de nuevo.» y el DNI, la categoría y la descripción siguen en el formulario |

### 4.6 Rutas a los informes HTML generados
- **Surefire:** `servidor/target/reports/surefire.html`, `cliente/target/reports/surefire.html`
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`

</details>
