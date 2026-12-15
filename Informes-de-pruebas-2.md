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

<details><summary><strong>Informe de pruebas — CU11: Consultar estadísticas</strong></summary>

# Informe de pruebas — CU11: Consultar estadísticas

- **Caso de uso:** CU11 — Consultar estadísticas (RF11)
- **Responsable de las pruebas:** Alberto Calvo De Mora Riballo (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Álvaro Braojos Martín.
- **Módulos probados:** `comun`, `servidor`, `cliente` (sin la capa `presentacion`)
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-13
- **Rama / PR:** `feature/pruebas-CU11` · PR #220 · issue #217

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
| `CP-CU11-75` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp75MedicoDeUnCaracter()` | [`ValidadorEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-76` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp76MedicoDeVeinteCaracteresYBisiesto()` | [`ValidadorEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-77` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp77MedicoConEspaciosYHastaFutura()` | [`ValidadorEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-78` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp78MedicoSoloEspacios()` | [`ValidadorEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-79` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp79FaltanLasDosFechas()` | [`ValidadorEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-80` | `comun` | `ValidadorEstadisticasPruebasCU11Test` | `cp80HastaUnDiaAntesAlCruzarMesOAnio()` | [`ValidadorEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorEstadisticasPruebasCU11Test.java) |
| `CP-CU11-81` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp81PeticionConCamposVacios()` | [`ProtocoloEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-82` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp82MedicoConCaracteresDeEscape()` | [`ProtocoloEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-83` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp83RespuestasSinLineas()` | [`ProtocoloEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-84` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp84NumeroDeLineasNoValido()` | [`ProtocoloEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-85` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp85NumeroDeLineaNoValido()` | [`ProtocoloEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-86` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp86PrioridadNoValida()` | [`ProtocoloEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-87` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp87NumerosMayoresQueInt()` | [`ProtocoloEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-88` | `comun` | `ProtocoloEstadisticasPruebasCU11Test` | `cp88LineaConNumeroDeCamposIncorrecto()` | [`ProtocoloEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloEstadisticasPruebasCU11Test.java) |
| `CP-CU11-89` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp89SoloCanceladasEsCeroPorCiento()` | [`LineasEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-90` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp90SoloRealizadasEsCienPorCiento()` | [`LineasEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-91` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp91PendientesYCitadasNoCuentan()` | [`LineasEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-92` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp92AdherenciaDelTotalSaleDeLaSuma()` | [`LineasEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-93` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp93RepartoPorRecurso()` | [`LineasEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-94` | `comun` | `LineasEstadisticasPruebasCU11Test` | `cp94MediaDeEspera()` | [`LineasEstadisticasPruebasCU11Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/LineasEstadisticasPruebasCU11Test.java) |
| `CP-CU11-95` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp95OrdenDeLosTiposYTiposSinSolicitudes()` | [`CalculadoraEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-96` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp96OrdenDeLasPrioridades()` | [`CalculadoraEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-97` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp97LosGruposDeEsperaNoSeMezclan()` | [`CalculadoraEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-98` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp98PendienteConCitaCanceladaVaASinCita()` | [`CalculadoraEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-99` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp99EsperaNuncaNegativaEnLasPendientes()` | [`CalculadoraEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-100` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp100MediaYMaximaDeVariasCitas()` | [`CalculadoraEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-101` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp101UsoDeRecursos()` | [`CalculadoraEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-102` | `servidor` | `CalculadoraEstadisticasPruebasCU11Test` | `cp102SinDatos()` | [`CalculadoraEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/CalculadoraEstadisticasPruebasCU11Test.java) |
| `CP-CU11-103` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp103LimitesDelPeriodoConSegundos()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-104` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp104UnSoloDiaEnLasTresEstadisticas()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-105` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp105CadaMedicoVeSoloLoSuyo()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-106` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp106MedicoConEspaciosSeRecorta()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-107` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp107TipoInactivoEntraYSePuedeFiltrar()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-108` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp108FiltroPorTipoEnElUsoDeRecursos()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-109` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp109RealizadaCuentaEnLasDosEsperas()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-110` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp110PendienteConCitaCanceladaVaASinCita()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-111` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp111LasHorasNoCuentan()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-112` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp112HoyNoDependeDeLaHora()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-113` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp113CitaCanceladaNoCuentaEnElRecurso()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-114` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp114HastaFuturaSeAcepta()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-115` | `servidor` | `EstadisticasServicePruebasCU11Test` | `cp115PrimerCampoQueFalla()` | [`EstadisticasServicePruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/estadisticas/EstadisticasServicePruebasCU11Test.java) |
| `CP-CU11-116` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp116CadaErrorDeCampoAisladoEnLasTresOperaciones()` | [`OperacionesEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-117` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp117FechasNoValidas()` | [`OperacionesEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-118` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp118TipoDePruebaNoValido()` | [`OperacionesEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-119` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp119NumeroDeArgumentosIncorrecto()` | [`OperacionesEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-120` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp120SinDatosPersonalesEnLasTresRespuestas()` | [`OperacionesEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-121` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp121NombresConCaracteresDeEscape()` | [`OperacionesEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-122` | `servidor` | `OperacionesEstadisticasPruebasCU11Test` | `cp122ConsultarNoCambiaNada()` | [`OperacionesEstadisticasPruebasCU11Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-123` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp123LlamadaAlServicio()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-124` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp124FechasValidas()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-125` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp125DesdeNoValida()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-126` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp126SeMarcaPrimeroDesde()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-127` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp127HastaAnteriorADesde()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-128` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp128TablasVaciasConSuMensaje()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-129` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp129GuionYAdherenciaDelTotal()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-130` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp130SinConexionEnTodasLasOperaciones()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-131` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp131ErroresDelServidor()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-132` | `cliente` | `GestorEstadisticasClientePruebasCU11Test` | `cp132TiposDePruebaParaElFiltro()` | [`GestorEstadisticasClientePruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorEstadisticasClientePruebasCU11Test.java) |
| `CP-CU11-133` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp133Porcentajes()` | [`FormatosYMensajesEstadisticasPruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-134` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp134EsperaMedia()` | [`FormatosYMensajesEstadisticasPruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-135` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp135EsperaMaxima()` | [`FormatosYMensajesEstadisticasPruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-136` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp136Duracion()` | [`FormatosYMensajesEstadisticasPruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-137` | `cliente` | `FormatosYMensajesEstadisticasPruebasCU11Test` | `cp137Mensajes()` | [`FormatosYMensajesEstadisticasPruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesEstadisticasPruebasCU11Test.java) |
| `CP-CU11-138` | `cliente` | `ServicioEstadisticasPruebasCU11Test` | `cp138MedicoConCaracteresDeEscape()` | [`ServicioEstadisticasPruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java) |
| `CP-CU11-139` | `cliente` | `ServicioEstadisticasPruebasCU11Test` | `cp139RespuestasSinLineas()` | [`ServicioEstadisticasPruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java) |
| `CP-CU11-140` | `cliente` | `ServicioEstadisticasPruebasCU11Test` | `cp140ErrorDeCampoDelServidor()` | [`ServicioEstadisticasPruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java) |
| `CP-CU11-141` | `cliente` | `ServicioEstadisticasPruebasCU11Test` | `cp141ExtremosDelPeriodoEnMemoria()` | [`ServicioEstadisticasPruebasCU11Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioEstadisticasPruebasCU11Test.java) |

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

<details>
<summary><strong>Informe de pruebas — CU07: Prescribir prueba de seguimiento</strong></summary>

- **Caso de uso:** CU07 · Prescribir prueba de seguimiento
- **Responsable de las pruebas:** Carla Dacuña Fernández (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Óscar Carrasco Ramírez
- **Módulos probados:** `comun`, `servidor`, `cliente` (`cliente.presentacion` excluido, DEC-060)
- **Criterio de diseño:** caja negra: clases de equivalencia y valores límite, cada uso, un caso aislado por cada clase inválida, RN y flujos alternativos
- **Herramientas:** JUnit 6 con dobles propios, H2 en modo MySQL (DEC-093), `Clock.fixed`, `ServerSocket(0)`, Maven Surefire y JaCoCo
- **Fecha:** 13/12/2026
- **Rama / issues:** `feature/pruebas-CU07` · issue de pruebas #222 · defecto #223 · issue padre #182

## 1. Valores de prueba
Variables: DNI/NIE, médico (1-20), tipo de prueba, indicación y justificación (1-500), prioridad, intervalo y unidad (DIAS 1-365, SEMANAS 1-52, MESES 1-60, ANOS 1-5), primera revisión (≥ hoy), fecha fin (≥ primera), máximo de revisiones (1-100), motivo (1-255), ventana de antelación de 15 días. Cada una con sus clases válidas, inválidas y límites. Detalle en la issue #222.

## 2. Combinarlos
- 2.1 Válidos (Each Use): CP-CU07-01 a 08, 32, 33, 36 a 39, 42 a 46, 49 a 54, 61 a 63, 76, 79, 80, 100, 102, 108, 118, 120 a 125, 127, 128, 130 a 132.
- 2.2 Inválidos, uno por clase o límite: CP-CU07-09 a 31, 34, 35, 40, 41, 47, 48, 55 a 59, 64 a 66, 68, 69, 74, 75, 77, 78, 81 a 85, 92 a 99, 101, 103, 106, 107, 109 a 117, 126, 133, 134.
- 2.3 Caja blanca: no necesaria (ramas ≥ 75 % en los tres módulos).
- Pruebas manuales de pantalla: PM-CU07-01 a 04 (pendientes de ejecutar).

## 3. Escribir el test
**3.1 Trazabilidad (cada test lleva su `CP-CU07-nn` en `@DisplayName`)**

| Casos | Módulo | Clase de test |
|---|---|---|
| CP-CU07-01 a 41 | comun | `ValidadorSeguimientoPruebasCU07Test` |
| CP-CU07-42 a 48 | comun | `ProtocoloSeguimientosPruebasCU07Test` |
| CP-CU07-49 a 69, 73 a 85, 134 | servidor | `SeguimientoServicePruebasCU07Test` |
| CP-CU07-67 (DAO), 70 a 72, 86 a 89, 134 (DAO) | servidor | `SeguimientoDAOPruebasCU07Test` |
| CP-CU07-90 a 99 | servidor | `OperacionesSeguimientosPruebasCU07Test` |
| CP-CU07-100 a 102 | servidor | `PlanificadorSeguimientosPruebasCU07Test` |
| CP-CU07-103 a 119 | cliente | `GestorSeguimientosClientePruebasCU07Test` |
| CP-CU07-120 a 123 | cliente | `FormatosYMensajesSeguimientosPruebasCU07Test` |
| CP-CU07-124 a 126 | cliente | `ServicioSeguimientosSocketPruebasCU07Test` |
| CP-CU07-127 a 130 | cliente | `ServicioSeguimientosEnMemoriaPruebasCU07Test` |
| CP-CU07-131 a 133 | cliente | `FabricaServicioSeguimientosPruebasCU07Test` |

**3.2 Dobles y fixtures:** DAO en memoria, CU12, CU06 y reloj propios para el servicio (sin Mockito); H2 con los scripts reales para el DAO; servidor simulado con `ServerSocket(0)` para el cliente de sockets.

## 4. Informes
**4.1 Comandos:** `mvn verify` y `mvn surefire-report:report-only`.

**4.2 Surefire**

| Módulo | Clase | Tests | Fallos | Errores | Omitidos |
|---|---|---|---|---|---|
| comun | ValidadorSeguimientoPruebasCU07Test | 41 | 0 | 0 | 0 |
| comun | ProtocoloSeguimientosPruebasCU07Test | 7 | 0 | 0 | 0 |
| servidor | SeguimientoServicePruebasCU07Test | 36 | 0 | 0 | 0 |
| servidor | SeguimientoDAOPruebasCU07Test | 9 | 0 | 0 | 0 |
| servidor | OperacionesSeguimientosPruebasCU07Test | 10 | 0 | 0 | 0 |
| servidor | PlanificadorSeguimientosPruebasCU07Test | 3 | 0 | 0 | 0 |
| cliente | GestorSeguimientosClientePruebasCU07Test | 17 | 0 | 0 | 0 |
| cliente | FormatosYMensajesSeguimientosPruebasCU07Test | 4 | 0 | 0 | 0 |
| cliente | ServicioSeguimientosSocketPruebasCU07Test | 3 | 0 | 0 | 0 |
| cliente | ServicioSeguimientosEnMemoriaPruebasCU07Test | 4 | 0 | 0 | 0 |
| cliente | FabricaServicioSeguimientosPruebasCU07Test | 3 | 0 | 0 | 0 |
| **Total** | | **137** | **0** | **0** | **0** |

**4.3 JaCoCo (clases de CU07)**

| Módulo | Ramas | Líneas | Instrucciones |
|---|---|---|---|
| comun | 90,4 % (85/94) | 96,1 % (174/181) | 96,8 % (1162/1200) |
| servidor | 87,1 % (115/132) | 97,2 % (424/436) | 97,7 % (1900/1944) |
| cliente | 90,0 % (153/170) | 97,7 % (298/305) | 97,4 % (1505/1545) |

**4.4 Defectos y observaciones**
- **DEF-CU07-01 (#223), corregido:** `CP-CU07-134` falló en la primera ejecución (esperado 0 seguimientos guardados, obtenido 1). Si CU06 fallaba al prescribir, el seguimiento quedaba guardado, contra el apartado «En caso de fallo» de la especificación. Corregido en un commit aparte (`fix(CU07)`): se elimina el seguimiento si falla la primera solicitud. Tras el arreglo: 137 tests y 0 fallos.
- Observación: si CU06 falla en la revisión automática, la excepción corta la pasada de los demás seguimientos. La especificación no lo define.
- Observación: el día de la próxima revisión se arrastra tras un mes corto (31/01 → 28/02 → 28/03). La especificación no lo define.
- Observación documental: en #182/#184 aparecen la operación `LISTAR_SEGUIMIENTOS` y la tabla `seguimiento`; el código usa `BUSCAR_SEGUIMIENTOS` y `prescripcion_seguimiento` / `ciclo_seguimiento`.

**4.5 Informes HTML:** `<modulo>/target/site/surefire-report.html` y `<modulo>/target/site/jacoco/index.html`.

</details>

<details><summary><strong>Informe de pruebas — CU16: Generar informes operativos</strong></summary>

# Informe de pruebas — CU16: Generar informes operativos
 
- **Caso de uso:** CU16 — Generar informes operativos
- **Módulos probados:** `comun`, `servidor` y `cliente`
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación Each Use (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, DEC-033 / DEC-060)
- **Fecha:** 2026-12-13
 
## 1. Valores de prueba
 
### 1.1 Alcance y fuentes consultadas
 
- **Especificación:** `docs/casos-de-uso/CU16/CU16_Generar_informes_operativos.docx`
- **Diseño:** `docs/diseno/CU16/CU16_Diseno.md`
- **Mockup:** `docs/diagramas/CU16/CU16_Mockup.puml`
- **Decisiones:** DEC-043, DEC-046, DEC-052, DEC-057, DEC-059, DEC-060, DEC-118, DEC-125, DEC-126, DEC-127, DEC-128
- **Clases bajo prueba:** `ValidadorInformeOperativo`, `ProtocoloInformesOperativos`, `LineaOcupacion`, `DatosEspera`, `LineaCancelaciones`, `CalculadoraInformes`, `InformeOperativoService`, `InformeOperativoDAO`, `OperacionesInformesOperativos`, `ServicioInformesOperativos*`, `FabricaServicioInformesOperativos`, `GestorInformesOperativosCliente`, `MensajesInformesOperativos`, `FormatosInformesOperativos`
 
### 1.2 Variables, clases de equivalencia y valores límite
 
| Variable / Precondición | Clases válidas (CEV) | Valores límite válidos (AVL-V) | Clases inválidas (CEI) |
|---|---|---|---|
| `desde`, `hasta` | Ambas fechas y `hasta >= desde` | `hasta == desde`; 29/02 bisiesto; `hasta` futura | `desde` null; `hasta` null; `hasta < desde` |
| Protocolo: líneas y números | n = 0; n >= 1; números >= 0; texto escapado | n = 0; número 0; texto vacío | n negativo/no numérico; campos descuadrados; número no numérico/negativo; enum inválido |
| `LineaOcupacion`, `DatosEspera`, `LineaCancelaciones` | Disponibles > 0; entradas > 0; total > 0 | Ocupados 0; canceladas 0 | Disponibles 0; entradas 0; total 0 |
| `CalculadoraInformes.ocupacion` | Cita dentro de franja; recurso sin agenda; agenda sin franjas | Cita en los bordes; 0 disponibles | Cita en franja bloqueada; cita que abarca dos franjas; cita fuera |
| `CalculadoraInformes.esperas` | Asignadas; en espera; sin entradas | Mismo día → 0 días; 1 día | Resolución futura; resolución anterior a entrada |
| `CalculadoraInformes.cancelaciones` / `grupo` | Cada grupo de motivo; canceladas > 0 | Canceladas = total; canceladas = 0 | Motivo null/vacío/desconocido; tipo sin citas |
| `InformeOperativoService` | Filtro null/existente; periodo válido | `desde == hasta`; filtro existente sin datos | Fechas null; rango invertido; filtro inexistente; DAO con error |
| `InformeOperativoDAO` | Filas en periodo; límites; estados incluidos | 00:00 de `desde`; 23:59 de `hasta`; 00:00 siguiente | Fuera de periodo; cancelada; retirada; `EN_ESPERA` no pendiente; `ASIGNADA` sin resolución; BD caída |
| `OperacionesInformesOperativos` | 3 argumentos; fechas válidas; filtro vacío/numérico | Fecha límite; filtro 0 | 2/4 argumentos; fecha vacía; fecha mal formada; filtro no numérico; error del servicio |
| Cliente (Socket, EnMemoria, Fabrica, Gestor, Formatos, Mensajes) | OK; datos en memoria; fecha y filtro válidos | Listas vacías; valores 0 | Sin conexión; respuesta truncada; ERROR; fecha inválida; filtro inexistente |
 
### 1.3 Reglas de negocio y flujos cubiertos
 
- **RN-02:** solo consultas `SELECT`, sin modificar datos.
- **RN-03 a RN-05:** franjas disponibles, cita que cabe entera y citas fuera de agenda.
- **RN-06 a RN-08:** entradas de lista de espera, estados válidos y días naturales de espera.
- **RN-09 y RN-10:** citas del periodo y agrupación de motivos (`PACIENTE`, `MEDICO`, `BAJA_PACIENTE`, `OTROS`).
- **RN-11:** sin datos personales en las respuestas.
- **FA-01 / FA-02:** periodo obligatorio y rango invertido.
- **FA-03 / FA-04:** recurso o tipo de prueba inexistente.
- **FA-05:** sin agenda o sin franjas disponibles.
- **FA-06:** sin datos en el periodo.
- **FA-07:** errores de conexión y del protocolo.
 
## 2. Combinación de valores
 
Se aplica Each Use mínimo sobre clases válidas y aislamiento individual de cada clase inválida, límite o regla de negocio. Las filas inválidas se ejecutan por separado con `@ParameterizedTest` o métodos independientes.
 
### 2.1 `comun`
 
| ID | Clase / operación | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos |
|---|---|---|---|---|
| CP-CU16-89 | `ValidadorInformeOperativo.validarPeriodo` | — | 29/02/2024 a 29/02/2024 | CEV, AVL-V bisiesto |
| CP-CU16-90 | `ValidadorInformeOperativo.validarPeriodo` | — | 29/02/2024 a 28/02/2024 | CEI invertido, AVL-I |
| CP-CU16-91 | `ValidadorInformeOperativo.validarPeriodo` | — | 13/12/2026 a 13/12/2027 | CEV `hasta` futura |
| CP-CU16-92 | `ProtocoloInformesOperativos` ida/vuelta | 1 línea | nombre con `\`, `;`, `\n`, `\r` | CEV escape |
| CP-CU16-93 | `*DesdeCampos` | OK con datos | n=-1; n=x; n=1 con 5 campos; n=0 con 1 extra | CEI n, AVL-I descuadre |
| CP-CU16-94 | `*DesdeCampos` | 1 línea | id x; minutos -1; total x | CEI número inválido/negativo |
| CP-CU16-95 | `esperasDesdeCampos` / `cancelacionesDesdeCampos` | OK | prioridad `NO_EXISTE`; línea truncada | CEI enum, AVL-I |
| CP-CU16-96 | `respuestaCancelaciones` + lectura | mapa con solo `PACIENTE=2` | grupos ausentes | CEV grupos ausentes = 0 |
| CP-CU16-97 | `LineaOcupacion.porcentaje` | — | (disponibles=0, ocupados=0)<br>(disponibles=120, ocupados=0) | AVL-V 0 disponibles |
| CP-CU16-98 | `DatosEspera.media` | — | (0,7,7); (2,0,0) | CEI 0 entradas; AVL-V total 0 |
| CP-CU16-99 | `LineaCancelaciones.porcentaje` | — | total 0 sin motivos; total 10 sin motivos | AVL-I 0; AVL-V 0 canceladas |
 
### 2.2 `servidor`
 
| ID | Clase / operación | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos |
|---|---|---|---|---|
| CP-CU16-100 | `CalculadoraInformes.ocupacion` | Franja 08:00–10:00 | cita 07:30–08:00; cita 07:59–08:30 | CEI inicio antes; AVL-V borde |
| CP-CU16-101 | `CalculadoraInformes.ocupacion` | Franja 08:00–10:00 | citas 08:00–09:00 y 09:00–10:00 | CEV consecutivas |
| CP-CU16-102 | `CalculadoraInformes.ocupacion` | Franjas 08–09 y 09–10 | cita 08:30–09:30 | CEI abarca dos franjas |
| CP-CU16-103 | `CalculadoraInformes.ocupacion` | `DISPONIBLE` 08–09, `BLOQUEADA` 09–10 | cita 09:15–09:45 | CEI franja bloqueada |
| CP-CU16-104 | `CalculadoraInformes.ocupacion` | Agenda 08–10 sin citas | — | CEV sin citas |
| CP-CU16-105 | `CalculadoraInformes.esperas` | Un tipo | grupos `URGENTE`, `PREFERENTE`, `ORDINARIO` | CEV orden |
| CP-CU16-106 | `CalculadoraInformes.esperas` | Hoy 13/12/2026 | `ASIGNADA` 10/12 → 20/12; `EN_ESPERA` 13/12 → null | CEV, AVL-V mismo día |
| CP-CU16-107 | `CalculadoraInformes.cancelaciones` | Tipo 1 con 3 citas y 0 canceladas; tipo 2 sin citas | Motivos varios | AVL-V 0 canceladas; CEI sin citas |
| CP-CU16-108 | `CalculadoraInformes.grupo` | — | texto fijo exacto; variante con espacios/minúsculas | CEV exacto; CEI variante |
| CP-CU16-109 | `InformeOperativoService` | Servicio real | `desde=null`; `hasta=null`; ambas null | CEI obligatorio; CJ |
| CP-CU16-110 | `InformeOperativoService` | Catálogo con id 1 | filtro 0/-1 en los 3 informes | CEI, AVL-I |
| CP-CU16-111 | `InformeOperativoService` | DAO lanza `ErrorPersistencia` | Los 3 informes | CEI BD |
| CP-CU16-112 | `InformeOperativoService` | Recurso/tipo 1 sin datos | Filtro existente | AVL-V sin datos |
| CP-CU16-113 | `InformeOperativoService` | Catálogo vacío | filtro null | CEI catálogo vacío |
| CP-CU16-114 | `InformeOperativoDAO` | Citas 13/12 y 14/12 | `desde = hasta` = 13/12 | AVL-V un día |
| CP-CU16-115 | `InformeOperativoDAO` | Datos de varios recursos/tipos | filtro 0 en las 4 consultas | CEI inexistente |
| CP-CU16-116 | `InformeOperativoDAO` | `EN_ESPERA` con solicitud `CANCELADA` y `REALIZADA` | Una fila de cada | CEI estado no pendiente |
| CP-CU16-117 | `InformeOperativoDAO` | `ASIGNADA` entrada 10/12, resolución 09/12 | Resolución anterior | AVL-I |
| CP-CU16-118 | `InformeOperativoDAO` | Citas `PROGRAMADA` con motivo null y `""` | Dos filas | CEI motivo ausente |
| CP-CU16-119 | `InformeOperativoDAO` | Agenda con franja 08–09 disponible y 09–10 bloqueada | Misma agenda | CEV varias franjas |
| CP-CU16-120 | `InformeOperativoDAO` | Periodo sin filas | — | CEV vacío |
| CP-CU16-121 | `InformeOperativoDAO` | Conexión caída | Las 4 consultas | CEI BD caída |
| CP-CU16-122 | `OperacionesInformesOperativos` | Manejador real | 2026-02-31 | CEI fecha imposible |
| CP-CU16-123 | `OperacionesInformesOperativos` | Manejador real | filtro `" "` | CEV filtro vacío |
| CP-CU16-124 | `OperacionesInformesOperativos` | Servicio que rechaza | filtro 0 | CEI id 0 |
| CP-CU16-125 | `OperacionesInformesOperativos` | Servicio lanza `ErrorPersistencia` | Cualquier petición | CEI no controlado |
| CP-CU16-126 | `OperacionesInformesOperativos` | Manejador real | 2 argumentos; 4 argumentos | CEI nº args; AVL-I |
 
### 2.3 `cliente`
 
| ID | Clase / operación | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
|---|---|---|---|---|---|
| CP-CU16-127 | `ServicioInformesOperativosSocket` | Servidor simulado | OK sin datos; respuesta truncada | CEI incompleta; AVL-I campos−1 | `RESPUESTA_NO_VALIDA` (CP-32) |
| CP-CU16-128 | `ServicioInformesOperativosSocket` | Servidor simulado | `ERROR;CAMPO_NO_VALIDO;desde` | CEI error de servidor | Excepción con código y detalle (DEC-127) |
| CP-CU16-129 | `ServicioInformesOperativosSocket` | Servidor simulado | `LISTAR_RECURSOS` → `OK;0` | AVL-V lista vacía | Lista vacía (DEC-127) |
| CP-CU16-130 | `ServicioInformesOperativosEnMemoria` | Datos de ejemplo | periodo 2027 sin muestras; filtro 999 | CEV vacío; CEI inexistente | Ocupación con líneas a cero, esperas/cancelaciones vacías; `CAMPO_NO_VALIDO` (DEC-127, DEC-128) |
| CP-CU16-131 | `FabricaServicioInformesOperativos.crear` | Propiedades | modo `MEMORIA` | CEI modo mal escrito | `IllegalArgumentException` (DEC-059) |
| CP-CU16-132 | `GestorInformesOperativosCliente` | Servicio espía | `desde=""` + `hasta` válida; `hasta` 31/02/2026 | CEI obligatorio/formato | Error en campo; 0 llamadas (FA-01, FA-02) |
| CP-CU16-133 | `GestorInformesOperativosCliente` | Memoria | cancelaciones con datos; esperas 2027 | CEV línea Total; CEV sin datos | Última línea Total; mensaje «No hay datos en el periodo» (CP-34, CP-48) |
| CP-CU16-134 | `FormatosInformesOperativos` | — | agendas 0; agendas > 0 y disponibles 0; 90/120; espera máxima 1; 0 entradas | CEV, AVL-V | Sin agenda; Sin franjas disponibles; 75,0 %; 1 día; — (mockup) |
| CP-CU16-135 | `MensajesInformesOperativos` | — | campo desconocido; código genérico | CEI campo raro | Etiqueta `""`; mensaje no vacío (supuesto: solo comportamiento) |
 
## 3. Tests
 
### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6
 
Rutas base:
 
- `comun`: `comun/src/test/java/es/uclm/esi/iso2/comun/`
- `servidor`: `servidor/src/test/java/es/uclm/esi/iso2/servidor/`
- `cliente`: `cliente/src/test/java/es/uclm/esi/iso2/cliente/`
 
| ID de caso | Módulo | Archivo (desde la ruta base) |
|---|---|---|
| CP-CU16-89 a 91 | comun | `dominio/ValidadorInformeOperativoPruebasCU16Test.java` |
| CP-CU16-92 a 96 | comun | `protocolo/ProtocoloInformesOperativosPruebasCU16Test.java` |
| CP-CU16-97 a 99 | comun | `dominio/DatosInformesOperativosPruebasCU16Test.java` |
| CP-CU16-100 a 108 | servidor | `informesoperativos/CalculadoraInformesPruebasCU16Test.java` |
| CP-CU16-109 a 113 | servidor | `informesoperativos/InformeOperativoServicePruebasCU16Test.java` |
| CP-CU16-114 a 121 | servidor | `informesoperativos/InformeOperativoDAOPruebasCU16Test.java` |
| CP-CU16-122 a 126 | servidor | `red/OperacionesInformesOperativosPruebasCU16Test.java` |
| CP-CU16-127 a 129 | cliente | `servicio/ServicioInformesOperativosSocketPruebasCU16Test.java` |
| CP-CU16-130 | cliente | `servicio/ServicioInformesOperativosEnMemoriaPruebasCU16Test.java` |
| CP-CU16-131 | cliente | `servicio/FabricaServicioInformesOperativosPruebasCU16Test.java` |
| CP-CU16-132 a 133 | cliente | `logica/GestorInformesOperativosClientePruebasCU16Test.java` |
| CP-CU16-134 a 135 | cliente | `logica/FormatosYMensajesInformesOperativosPruebasCU16Test.java` |
 
### 3.2 Dobles de prueba, fixtures y notas
 
- **Dobles propios:** `DaoFalso`, `ServicioFalso`, `Espia` y un `Proxy` de `ICitaService` para el catálogo vacío. Sin Mockito.
- **Fixtures:** `BaseDatosInformesOperativos` (H2 `MODE=MySQL`) y `ServidorSimuladoInformes` (TCP de una petición), reutilizados sin modificarlos.
- **Determinismo:** `Clock.fixed(...)` en las pruebas de servicio.
- **Exclusiones:** `es.uclm.esi.iso2.cliente.presentacion` queda fuera de JaCoCo (DEC-060).
 
## 4. Informes
 
### 4.1 Comandos ejecutados
 
```bash
mvn verify
mvn surefire-report:report-only
```
 
### 4.2 Resultados de ejecución (Maven Surefire)
 
| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores |
|---|---|---|---|---|---|
| comun | `DatosEsperaTest` | 2 | 2 | 0 | 0 |
| comun | `DatosInformesOperativosPruebasCU16Test` | 3 | 3 | 0 | 0 |
| comun | `LineaCancelacionesTest` | 2 | 2 | 0 | 0 |
| comun | `LineaOcupacionTest` | 2 | 2 | 0 | 0 |
| comun | `ProtocoloInformesOperativosPruebasCU16Test` | 10 | 10 | 0 | 0 |
| comun | `ProtocoloInformesOperativosTest` | 8 | 8 | 0 | 0 |
| comun | `ValidadorInformeOperativoPruebasCU16Test` | 3 | 3 | 0 | 0 |
| comun | `ValidadorInformeOperativoTest` | 6 | 6 | 0 | 0 |
| **Subtotal** | **comun** | **36** | **36** | **0** | **0** |
| servidor | `CalculadoraInformesPruebasCU16Test` | 10 | 10 | 0 | 0 |
| servidor | `CalculadoraInformesTest` | 12 | 12 | 0 | 0 |
| servidor | `InformeOperativoDAOPruebasCU16Test` | 11 | 11 | 0 | 0 |
| servidor | `InformeOperativoDAOTest` | 9 | 9 | 0 | 0 |
| servidor | `InformeOperativoServicePruebasCU16Test` | 12 | 12 | 0 | 0 |
| servidor | `InformeOperativoServiceTest` | 6 | 6 | 0 | 0 |
| servidor | `OperacionesInformesOperativosPruebasCU16Test` | 6 | 6 | 0 | 0 |
| servidor | `OperacionesInformesOperativosTest` | 7 | 7 | 0 | 0 |
| **Subtotal** | **servidor** | **73** | **73** | **0** | **0** |
| cliente | `FabricaServicioInformesOperativosPruebasCU16Test` | 1 | 1 | 0 | 0 |
| cliente | `FabricaServicioInformesOperativosTest` | 5 | 5 | 0 | 0 |
| cliente | `FormatosInformesOperativosTest` | 5 | 5 | 0 | 0 |
| cliente | `FormatosYMensajesInformesOperativosPruebasCU16Test` | 2 | 2 | 0 | 0 |
| cliente | `GestorInformesOperativosClientePruebasCU16Test` | 2 | 2 | 0 | 0 |
| cliente | `GestorInformesOperativosClienteTest` | 11 | 11 | 0 | 0 |
| cliente | `MensajesInformesOperativosTest` | 3 | 3 | 0 | 0 |
| cliente | `ServicioInformesOperativosEnMemoriaPruebasCU16Test` | 2 | 2 | 0 | 0 |
| cliente | `ServicioInformesOperativosEnMemoriaTest` | 5 | 5 | 0 | 0 |
| cliente | `ServicioInformesOperativosSocketPruebasCU16Test` | 4 | 4 | 0 | 0 |
| cliente | `ServicioInformesOperativosSocketTest` | 10 | 10 | 0 | 0 |
| **Subtotal** | **cliente** | **50** | **50** | **0** | **0** |
| **Total** | — | **159** | **159** | **0** | **0** |
 
### 4.3 Cobertura de código (JaCoCo)
 
Umbral mínimo: ≥ 75 % de ramas por módulo (DEC-033, DEC-060).
 
| Módulo | Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones |
|---|---|---|---|---|---|
| comun | `DatosEspera` | 2 / 2 | 100.0 % | 100.0 % | 100.0 % |
| comun | `GrupoMotivo` | 0 / 0 | N/A | 100.0 % | 100.0 % |
| comun | `LineaCancelaciones` | 6 / 6 | 100.0 % | 100.0 % | 100.0 % |
| comun | `LineaEsperas` | 0 / 0 | N/A | 100.0 % | 100.0 % |
| comun | `LineaOcupacion` | 2 / 2 | 100.0 % | 100.0 % | 100.0 % |
| comun | `ProtocoloInformesOperativos` | 12 / 12 | 100.0 % | 100.0 % | 100.0 % |
| comun | `ValidadorInformeOperativo` | 6 / 6 | 100.0 % | 100.0 % | 100.0 % |
| servidor | `CalculadoraInformes` | 47 / 47 | 100.0 % | 100.0 % | 100.0 % |
| servidor | `DatoCancelacion` | 0 / 0 | N/A | 100.0 % | 100.0 % |
| servidor | `DatoCita` | 0 / 0 | N/A | 100.0 % | 100.0 % |
| servidor | `DatoEspera` | 0 / 0 | N/A | 100.0 % | 100.0 % |
| servidor | `DatoFranja` | 0 / 0 | N/A | 100.0 % | 100.0 % |
| servidor | `InformeOperativoDAO` | 10 / 10 | 100.0 % | 100.0 % | 100.0 % |
| servidor | `InformeOperativoException` | 0 / 0 | N/A | 100.0 % | 100.0 % |
| servidor | `InformeOperativoService` | 6 / 6 | 100.0 % | 100.0 % | 100.0 % |
| cliente | `ExcepcionServicioInformesOperativos` | 2 / 2 | 100.0 % | 75.0 % | 80.6 % |
| cliente | `FabricaServicioInformesOperativos` | 11 / 12 | 91.7 % | 100.0 % | 100.0 % |
| cliente | `FormatosInformesOperativos` | 19 / 19 | 100.0 % | 100.0 % | 100.0 % |
| cliente | `GestorInformesOperativosCliente` | 28 / 30 | 93.3 % | 100.0 % | 99.2 % |
| cliente | `MensajesInformesOperativos` | 21 / 21 | 100.0 % | 100.0 % | 100.0 % |
| cliente | `ResultadoInformesOperativos` | 0 / 0 | N/A | 100.0 % | 100.0 % |
| cliente | `ServicioInformesOperativosEnMemoria` | 36 / 36 | 100.0 % | 98.8 % | 99.1 % |
| cliente | `ServicioInformesOperativosSocket` | 4 / 4 | 100.0 % | 100.0 % | 100.0 % |
| **Resumen módulo** | **comun** | 854 / 1019 | 83.8 % | 89.7 % | 90.0 % |
| **Resumen módulo** | **servidor** | 1249 / 1500 | 83.3 % | 87.6 % | 88.6 % |
| **Resumen módulo** | **cliente** | 2423 / 2710 | 89.4 % | 92.2 % | 92.3 % |
 
### 4.4 Defectos / No conformidades detectadas
 
**0 defectos de producción.**
 
Correcciones de casos de prueba acordadas durante la campaña:
 
| Caso | Problema del caso | Corrección |
|---|---|---|
| CP-CU16-97 | (disponibles=120, ocupados=0) esperaba «sin porcentaje», pero con 120 disponibles sí hay porcentaje (0,0). | Dos iteraciones con el mismo ID: (0,0) → vacío y (120,0) → 0,0. |
| CP-CU16-99 | total=0 con `OTROS=5` es un estado imposible. | Se usa total=0 sin motivos → porcentaje vacío. |
| CP-CU16-101 | Citas solapadas, imposible por DEC-043. | Citas consecutivas 08:00–09:00 y 09:00–10:00 → 120 minutos, 100 %. |
| CP-CU16-103 | Franjas solapadas, imposible por DEC-118 (`DECISIONS.md:3101`). | `DISPONIBLE` 08–09, `BLOQUEADA` 09–10, cita 09:15–09:45 → 60 disponibles, 1 fuera. |
| CP-CU16-106 | Se había supuesto que la espera se limita a 0. | 10/12 → 20/12 son 10 días; solo la entrada en espera del mismo día da 0. |
| CP-CU16-117 | Se había supuesto que una resolución anterior a la entrada se limita a 0. | El DAO solo devuelve la fila; no se fijan los días. |
| CP-CU16-118 | Cita `CANCELADA` sin motivo, imposible por DEC-046 (`DECISIONS.md:774`). | Citas `PROGRAMADA` con motivo null y `""`; no falla y devuelve las filas. |
| CP-CU16-123 | Se había incluido una fecha con espacios, no documentada. | Se elimina ese valor; se mantiene el filtro en blanco → null. |
 
**Supuestos pendientes de validación:**
 
- **CP-CU16-105:** el orden de prioridades `URGENTE` → `PREFERENTE` → `ORDINARIO` no está fijado en la documentación; el mockup agrupa por tipo de prueba.
- **CP-CU16-113:** un catálogo vacío devolviendo listas vacías es un caso defensivo no documentado.
 
### 4.5 Rutas a los informes HTML generados
 
| Módulo | Surefire | JaCoCo |
|---|---|---|
| comun | `comun/target/reports/surefire.html` | `comun/target/site/jacoco/index.html` |
| servidor | `servidor/target/reports/surefire.html` | `servidor/target/site/jacoco/index.html` |
| cliente | `cliente/target/reports/surefire.html` | `cliente/target/site/jacoco/index.html` |

</details>

<details>
<summary><strong>Informe de pruebas — CU05: Consultar pruebas de seguimiento</strong></summary>

- **Caso de uso:** CU05 — Consultar pruebas de seguimiento (RF05)
- **Responsable de las pruebas:** Héctor Espinosa Navarro (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Pablo Pardo Sánchez.
- **Módulos probados:** `servidor` (con `comun`) y `cliente` *(excluyendo `es.uclm.esi.iso2.cliente.presentacion` según `DEC-060`)*
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`) · H2 en memoria en modo MySQL (`DEC-093`)
- **Fecha:** 2026-12-14
- **Rama / PR:** `feature/pruebas-CU05` · PR #228 · issue #227

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU05/CU05_Consultar_pruebas_de_seguimiento.pdf`: flujos 6.1–6.4, FA-01 a FA-11, RN-01 a RN-11, CA-01 a CA-10.
- Decisiones aplicables: `DEC-033`, `DEC-052`, `DEC-055`, `DEC-060`, `DEC-072`, `DEC-093`, `DEC-096` y `DEC-143` a `DEC-146` (sobre todo `DEC-145`: revisión vigente, estado de la próxima revisión y última realización).
- Clases bajo prueba: `ConsultaSeguimientosService` (servidor, con sus colaboradores de CU07, CU12 y CU13 sustituidos por dobles), `ConsultaSeguimientosDAO` (servidor, contra H2), `GestorConsultaSeguimientosCliente` y `FormatosConsultaSeguimientos` (cliente, que usan `MensajesConsultaSeguimientos`).
- Pruebas ya existentes del autor (`ConsultaSeguimientosServiceTest`, `ConsultaSeguimientosDAOTest`, `GestorConsultaSeguimientosClienteTest`…), que usan los IDs `CP-CU05-01` a `CP-CU05-30`: no se modifican. Estas pruebas cruzadas van en clases nuevas y empiezan en `CP-CU05-101` para no mezclar la numeración.
- Momento actual fijo en los tests del servicio: **domingo 2026-12-13 a las 10:00 UTC** (`Clock.fixed`).
- Pacientes de los dobles (los mismos que en `02_datos.sql`): `12345678Z` y `X1234567L` activos, `87654321X` de baja; cualquier otro DNI no existe. Catálogo de recursos de CU13: recurso `2`, «Ecógrafo 1».

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación: `listar(dni)` y `obtener(dni, idSeguimiento)` (flujos 6.1 y 6.2)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dni` | `CEV-1`: DNI válido · `CEV-2`: NIE válido · `CEV-3`: con espacios o minúsculas (se normaliza) | — | `CEI-1`: `null` · `CEI-2`: en blanco · `CEI-3`: letra de control incorrecta | `AVL-I1`: 7 dígitos |
| Paciente (CU12) | `CEV-4`: `ACTIVO` | — | `CEI-4`: no existe · `CEI-5`: de `BAJA` | — |
| Seguimientos del paciente | `CEV-5`: uno o varios · `CEV-6`: ninguno (FA-04) | — | — | — |
| `idSeguimiento` | `CEV-7`: seguimiento propio | `AVL-V1`: `1` | `CEI-6`: inexistente · `CEI-7`: de otro paciente | `AVL-I2`: `0` |
| Acceso a datos | — | — | `CEI-8`: falla la base de datos (FA-11) | — |

#### Estado de la próxima revisión (RN-06, RN-07, `DEC-145`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Revisión vigente (ciclo mayor no `REALIZADA` ni `CANCELADA`) | `CEV-8`: hay una · `CEV-9`: no hay (sin ciclos, o todos realizados o cancelados) · `CEV-10`: varias candidatas, gana la de mayor ciclo | — | — | — |
| Cita de la revisión vigente | `CEV-11`: `PROGRAMADA` → `CON_CITA` · `CEV-12`: sin cita · `CEV-13`: cita `CANCELADA` (cuenta como sin cita) | — | — | — |
| Fecha prevista sin cita | `CEV-14`: vencida → `PENDIENTE_DE_CITA` · `CEV-15`: futura → `SIN_CITA` | `AVL-V2`: hoy → `PENDIENTE_DE_CITA` · `AVL-V3`: mañana → `SIN_CITA` | — | — |
| Estado del seguimiento | `CEV-16`: `ACTIVO` · `CEV-17`: `FINALIZADO` → `FINALIZADO` | — | — | — |
| Recurso de la cita | `CEV-18`: está en el catálogo · `CEV-19`: no está (nombre vacío) | — | — | — |
| Orden (RN-04) | `CEV-20`: `ACTIVO` por fecha ascendente y después `FINALIZADO` por fecha de fin descendente | — | — | — |

#### Operación: `ConsultaSeguimientosDAO` (última realización, RN-08, y revisiones)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Pruebas del seguimiento | `CEV-21`: varias `REALIZADA` → la fecha mayor · `CEV-22`: ninguna → vacío («—») · `CEV-23`: una `CANCELADA` más reciente se ignora · `CEV-24`: una prueba de otro seguimiento no cuenta | — | — | — |
| Revisiones | `CEV-25`: ordenadas por ciclo, con cita y sin cita · `CEV-26`: seguimiento inexistente → lista vacía y tipo vacío | — | — | — |

#### Cliente: `GestorConsultaSeguimientosCliente` (con un servicio falso) y `FormatosConsultaSeguimientos`

Además de las clases anteriores, en el cliente se prueban: la validación local del DNI y del id **sin llamar al servidor**, la traducción de cada error del servidor a un mensaje y al campo que hay que marcar, la conexión perdida (`SIN_CONEXION`, FA-06), el error interno (FA-11), los mensajes informativos (sin seguimientos, sin revisiones) y los formatos de la pantalla: «—» para fechas vacías, singular y plural de la periodicidad y los textos de los estados (CA-04, CA-06).

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **FA-01** DNI vacío · **FA-02** paciente inexistente · **FA-03** paciente de baja · **FA-04** sin seguimientos · **FA-05** seguimiento no encontrado o ajeno · **FA-06** sin conexión · **FA-07** revisión futura sin cita · **FA-09** seguimiento finalizado · **FA-11** error del servidor o de la base de datos.
- **RN-01 / CA-03**: el paciente solo ve sus propios seguimientos.
- **RN-02 / CA-07**: hace falta un DNI/NIE válido de un paciente activo.
- **RN-03 / CA-08**: la consulta es de solo lectura (no se llama a ninguna operación que modifique datos).
- **RN-04**: orden del listado.
- **RN-06 / CA-06**: «pendiente de cita» cuando la fecha prevista es igual o anterior a hoy y no hay cita programada.
- **RN-07 / CA-04**: los seguimientos finalizados se muestran como finalizados.
- **RN-08**: la última realización es la fecha mayor de las pruebas realizadas del seguimiento.
- **RN-10 / CA-05**: no tener seguimientos no es un error.

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio combinándolos con valores válidos nominales en el resto de parámetros.

**Seguimiento nominal**, usado en los casos del servicio: seguimiento `1` del paciente `12345678Z`, `ACTIVO`, tipo de prueba «TAC craneal», cada 6 meses y con última realización el 15/06/2026.

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU05-101` | `ConsultaSeguimientosService.listar` | Seguimiento nominal; revisión vigente `CITADA` con cita `PROGRAMADA` el 20/12 a las 09:00 en el recurso 2 | `12345678Z` | `CEV-1`, `CEV-4`, `CEV-5`, `CEV-8`, `CEV-11`, `CEV-16`, `CEV-18` | `CON_CITA` con fecha, hora y «Ecógrafo 1»; tipo de prueba y última realización; la fecha mostrada es la prevista (CA-01, CA-02) |
| `CP-CU05-102` | `ConsultaSeguimientosService.listar` | Seguimiento 2 del NIE | `X1234567L` | `CEV-2` | Su seguimiento |
| `CP-CU05-103` | `ConsultaSeguimientosService.listar` | Seguimiento nominal | `" 12345678z "` | `CEV-3` | CU12 y CU07 reciben `12345678Z` |
| `CP-CU05-104` | `ConsultaSeguimientosService.listar` | Paciente sin seguimientos | `12345678Z` | `CEV-6`, FA-04, CA-05 | Lista vacía, sin error |
| `CP-CU05-105` | `ConsultaSeguimientosService.listar` | Revisión vigente el 12/12, sin cita | `12345678Z` | `CEV-12`, `CEV-14`, CA-06 | `PENDIENTE_DE_CITA` |
| `CP-CU05-106` | `ConsultaSeguimientosService.listar` | Revisión vigente el **13/12 (hoy)**, sin cita | `12345678Z` | `AVL-V2`, RN-06 | `PENDIENTE_DE_CITA` |
| `CP-CU05-107` | `ConsultaSeguimientosService.listar` | Revisión vigente el **14/12**, sin cita | `12345678Z` | `AVL-V3`, `CEV-15`, FA-07 | `SIN_CITA`, sin cita asociada |
| `CP-CU05-108` | `ConsultaSeguimientosService.listar` | Revisión vigente el 10/12 con la cita `CANCELADA` | `12345678Z` | `CEV-13` | `PENDIENTE_DE_CITA`, sin cita asociada |
| `CP-CU05-109` | `ConsultaSeguimientosService.listar` | `ACTIVO` sin ciclos; próxima revisión de CU07 el 01/02/2027 | `12345678Z` | `CEV-9` | `NO_GENERADA` con fecha 01/02/2027 |
| `CP-CU05-110` | `ConsultaSeguimientosService.listar` | `ACTIVO` con el ciclo 1 `REALIZADA` y el 2 `CANCELADA` | `12345678Z` | `CEV-9` | `NO_GENERADA` |
| `CP-CU05-111` | `ConsultaSeguimientosService.listar` | Ciclo 1 `REALIZADA`, ciclo 2 pendiente el 20/12 | `12345678Z` | `CEV-10` | Revisión vigente: ciclo 2 (20/12, `SIN_CITA`) |
| `CP-CU05-112` | `ConsultaSeguimientosService.listar` | Ciclo 1 pendiente el 01/12, ciclo 2 `CANCELADA` | `12345678Z` | `CEV-10` | Revisión vigente: ciclo 1, `PENDIENTE_DE_CITA` |
| `CP-CU05-113` | `ConsultaSeguimientosService.listar` | Seguimiento `FINALIZADO` con un ciclo vencido sin cita | `12345678Z` | `CEV-17`, FA-09, RN-07, CA-04 | `FINALIZADO`, no `PENDIENTE_DE_CITA` |
| `CP-CU05-114` | `ConsultaSeguimientosService.listar` | A `ACTIVO` (20/12), B `ACTIVO` (15/12), C `FINALIZADO` el 01/11, D `FINALIZADO` el 01/12 | `12345678Z` | `CEV-20`, RN-04 | Orden B, A, D, C |
| `CP-CU05-115` | `ConsultaSeguimientosService.listar` | Cita `PROGRAMADA` en el recurso 9, que no está en el catálogo | `12345678Z` | `CEV-19` | `CON_CITA` con el nombre del recurso vacío |
| `CP-CU05-116` | `ConsultaSeguimientosService.listar` | Sin ninguna realización | `12345678Z` | `CEV-22`, RN-08 | Última realización vacía |
| `CP-CU05-117` | `listar` + `obtener` | Dobles que anotan las llamadas | `12345678Z`, `1` | RN-03, CA-08 | Solo se llama a `comprobar`, `listarSeguimientosPaciente` y `listarRecursos` |
| `CP-CU05-118` | `ConsultaSeguimientosService.obtener` | Seguimiento **1** propio con 2 revisiones | `12345678Z`, `1` | `CEV-7`, `AVL-V1`, 6.2 | Detalle con el seguimiento y las 2 revisiones, con el nombre del recurso |
| `CP-CU05-119` | `ConsultaSeguimientosService.obtener` | Seguimiento `FINALIZADO` con motivo | `12345678Z`, `1` | 6.4 | `FINALIZADO`, con el motivo y la fecha de finalización |
| `CP-CU05-131` | `ConsultaSeguimientosDAO.ultimaRealizacion` | 2 ciclos con pruebas `REALIZADA` el 15/06 y el 10/11 | `1` | `CEV-21`, RN-08 | 10/11/2026 |
| `CP-CU05-132` | `ConsultaSeguimientosDAO.ultimaRealizacion` | Además, una prueba `CANCELADA` el 01/12 | `1` | `CEV-23` | Sigue siendo 10/11/2026 |
| `CP-CU05-133` | `ConsultaSeguimientosDAO.ultimaRealizacion` | Seguimiento sin pruebas | `1` | `CEV-22` | Vacío |
| `CP-CU05-134` | `ConsultaSeguimientosDAO.ultimaRealizacion` | Prueba `REALIZADA` más reciente, pero de otro seguimiento | `1` | `CEV-24` | 15/06/2026: la otra no cuenta |
| `CP-CU05-135` | `ConsultaSeguimientosDAO.listarRevisiones` | Ciclo 2 sin cita (insertado primero) y ciclo 1 con cita `PROGRAMADA` | `1` | `CEV-25`, 6.2 | Ciclos 1 y 2 por orden; el 1 con su cita y el 2 sin cita |
| `CP-CU05-136` | `ConsultaSeguimientosDAO.datosSeguimiento` | — | `99` | `CEV-26` | Tipo vacío, sin revisiones y sin última realización |
| `CP-CU05-137` | `GestorConsultaSeguimientosCliente.listar` | El servidor devuelve 2 seguimientos | `12345678Z` | `CEV-1`, CA-01 | Correcto, sin mensaje, con la lista del servidor |
| `CP-CU05-138` | `GestorConsultaSeguimientosCliente.listar` | — | `" x1234567l "` | `CEV-2`, `CEV-3` | El servidor recibe `X1234567L` |
| `CP-CU05-139` | `GestorConsultaSeguimientosCliente.listar` | El servidor devuelve una lista vacía | `12345678Z` | FA-04, CA-05 | Correcto, con «No tienes seguimientos de pruebas.» |
| `CP-CU05-147` | `GestorConsultaSeguimientosCliente.obtener` | Detalle con una revisión | `12345678Z`, **`1`** | `CEV-7`, `AVL-V1` | Correcto, sin mensaje |
| `CP-CU05-148` | `GestorConsultaSeguimientosCliente.obtener` | Detalle sin revisiones | `12345678Z`, `1` | 6.2 | «Este seguimiento todavía no tiene revisiones generadas.» |
| `CP-CU05-153` | `FormatosConsultaSeguimientos.fecha` / `fechaHora` | — | `null` | RN-08 | «—» |
| `CP-CU05-154` | `FormatosConsultaSeguimientos.fecha` / `fechaHora` | — | 20/12/2026 y 20/12/2026 09:05 | — | «20/12/2026» y «20/12/2026 09:05» |
| `CP-CU05-155` | `FormatosConsultaSeguimientos.periodicidad` | — | `1`, `MESES` | singular | «Cada 1 mes» |
| `CP-CU05-156` | `FormatosConsultaSeguimientos.periodicidad` | — | `2`, `ANOS` | plural | «Cada 2 años» |
| `CP-CU05-157` | `FormatosConsultaSeguimientos.estadoRevision` | — | `PENDIENTE_DE_CITA` / `FINALIZADO` | CA-06, CA-04 | «Pendiente de cita» / «Finalizado» |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase inválida aislada | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU05-120` | `ConsultaSeguimientosService.listar` | — | `null` | `CEI-1`, FA-01 | `CAMPO_OBLIGATORIO` en `dni`; no se consulta CU12 |
| `CP-CU05-121` | `ConsultaSeguimientosService.listar` | — | `"   "` | `CEI-2` | `CAMPO_OBLIGATORIO` en `dni` |
| `CP-CU05-122` | `ConsultaSeguimientosService.listar` | — | `12345678A` | `CEI-3`, CA-07 | `CAMPO_NO_VALIDO` en `dni`; no se consulta CU12 |
| `CP-CU05-123` | `ConsultaSeguimientosService.listar` | — | `1234567Z` | `AVL-I1` | `CAMPO_NO_VALIDO` en `dni` |
| `CP-CU05-124` | `ConsultaSeguimientosService.listar` | CU12 no conoce el DNI | `11111111H` | `CEI-4`, FA-02 | `PACIENTE_NO_ENCONTRADO`; no se consulta CU07 |
| `CP-CU05-125` | `ConsultaSeguimientosService.listar` | — | `87654321X` | `CEI-5`, FA-03 | `PACIENTE_DE_BAJA`; no se consulta CU07 |
| `CP-CU05-126` | `ConsultaSeguimientosService.obtener` | Seguimiento nominal | `12345678Z`, **`0`** | `AVL-I2` | `CAMPO_NO_VALIDO` en `idSeguimiento` |
| `CP-CU05-127` | `ConsultaSeguimientosService.obtener` | Seguimiento nominal | `12345678Z`, `99` | `CEI-6`, FA-05 | `SEGUIMIENTO_NO_ENCONTRADO` |
| `CP-CU05-128` | `ConsultaSeguimientosService.obtener` | El seguimiento 2 es del NIE | `12345678Z`, `2` | `CEI-7`, RN-01, CA-03 | `SEGUIMIENTO_NO_ENCONTRADO` |
| `CP-CU05-129` | `ConsultaSeguimientosService.obtener` | — | `87654321X`, `1` | `CEI-5` | `PACIENTE_DE_BAJA` |
| `CP-CU05-130` | `ConsultaSeguimientosService.listar` | El DAO lanza `ErrorPersistencia` | `12345678Z` | `CEI-8`, FA-11 | Se propaga el error, sin devolver un listado parcial |
| `CP-CU05-140` | `GestorConsultaSeguimientosCliente.listar` | — | `""` | `CEI-2`, FA-01 | «Falta el campo obligatorio «DNI/NIE».», campo `dni`; no se llama al servidor |
| `CP-CU05-141` | `GestorConsultaSeguimientosCliente.listar` | — | `12345678A` | `CEI-3`, CA-07 | «El campo «DNI/NIE» no es válido: …», campo `dni`; no se llama al servidor |
| `CP-CU05-142` | `GestorConsultaSeguimientosCliente.listar` | Servidor: `PACIENTE_NO_ENCONTRADO` | `11111111H` | `CEI-4`, FA-02 | «No hay ningún paciente registrado con ese DNI/NIE.», sin campo marcado |
| `CP-CU05-143` | `GestorConsultaSeguimientosCliente.listar` | Servidor: `PACIENTE_DE_BAJA` | `87654321X` | `CEI-5`, FA-03 | «Ese paciente está dado de baja y no puede consultar sus seguimientos.» |
| `CP-CU05-144` | `GestorConsultaSeguimientosCliente.listar` | Servidor: `SIN_CONEXION` | `12345678Z` | FA-06 | `sinConexion` = `true`, con el mensaje de sin conexión |
| `CP-CU05-145` | `GestorConsultaSeguimientosCliente.listar` | Servidor: `ERROR_INTERNO` | `12345678Z` | `CEI-8`, FA-11 | «Se ha producido un error en el servidor. …», sin datos |
| `CP-CU05-146` | `GestorConsultaSeguimientosCliente.listar` | Servidor: `CAMPO_NO_VALIDO` en `dni` | `12345678Z` | `CEI-3` | Campo `dni` marcado |
| `CP-CU05-149` | `GestorConsultaSeguimientosCliente.obtener` | — | `12345678Z`, **`0`** | `AVL-I2` | «El campo «Seguimiento» no es válido: debe ser un número positivo.»; no se llama al servidor |
| `CP-CU05-150` | `GestorConsultaSeguimientosCliente.obtener` | — | `""`, `1` | `CEI-2` | Error en `dni`; no se llama al servidor |
| `CP-CU05-151` | `GestorConsultaSeguimientosCliente.obtener` | Servidor: `SEGUIMIENTO_NO_ENCONTRADO` | `12345678Z`, `99` | `CEI-6`, FA-05 | «Ese seguimiento no está entre los tuyos.» |
| `CP-CU05-152` | `GestorConsultaSeguimientosCliente.obtener` | Servidor: `SIN_CONEXION` | `12345678Z`, `1` | FA-06 | `sinConexion` = `true` |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

Cada test lleva su ID en el `@DisplayName`, así que el ID sale también en el informe de Surefire.

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU05-101` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp101ListarConCita()` | [`ConsultaSeguimientosServicePruebasCU05Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/seguimientos/ConsultaSeguimientosServicePruebasCU05Test.java) |
| `CP-CU05-102` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp102ListarNie()` | ídem |
| `CP-CU05-103` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp103ListarDniNormalizado()` | ídem |
| `CP-CU05-104` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp104ListarSinSeguimientos()` | ídem |
| `CP-CU05-105` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp105PendienteVencida()` | ídem |
| `CP-CU05-106` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp106PendienteHoy()` | ídem |
| `CP-CU05-107` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp107SinCitaManana()` | ídem |
| `CP-CU05-108` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp108CitaCancelada()` | ídem |
| `CP-CU05-109` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp109SinCiclos()` | ídem |
| `CP-CU05-110` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp110CiclosCerrados()` | ídem |
| `CP-CU05-111` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp111VigenteCicloMayor()` | ídem |
| `CP-CU05-112` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp112VigenteSaltaCancelado()` | ídem |
| `CP-CU05-113` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp113Finalizado()` | ídem |
| `CP-CU05-114` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp114Orden()` | ídem |
| `CP-CU05-115` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp115RecursoDesconocido()` | ídem |
| `CP-CU05-116` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp116SinUltimaRealizacion()` | ídem |
| `CP-CU05-117` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp117SoloLectura()` | ídem |
| `CP-CU05-118` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp118Detalle()` | ídem |
| `CP-CU05-119` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp119DetalleFinalizado()` | ídem |
| `CP-CU05-120` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp120DniNulo()` | ídem |
| `CP-CU05-121` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp121DniBlanco()` | ídem |
| `CP-CU05-122` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp122DniLetraIncorrecta()` | ídem |
| `CP-CU05-123` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp123DniCorto()` | ídem |
| `CP-CU05-124` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp124PacienteNoExiste()` | ídem |
| `CP-CU05-125` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp125PacienteDeBaja()` | ídem |
| `CP-CU05-126` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp126IdCero()` | ídem |
| `CP-CU05-127` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp127SeguimientoInexistente()` | ídem |
| `CP-CU05-128` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp128SeguimientoAjeno()` | ídem |
| `CP-CU05-129` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp129DetallePacienteDeBaja()` | ídem |
| `CP-CU05-130` | `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | `cp130FalloBaseDatos()` | ídem |
| `CP-CU05-131` | `servidor` | `ConsultaSeguimientosDAOPruebasCU05Test` | `cp131UltimaRealizacionMaxima()` | [`ConsultaSeguimientosDAOPruebasCU05Test.java`](../blob/develop/servidor/src/test/java/es/uclm/esi/iso2/servidor/seguimientos/ConsultaSeguimientosDAOPruebasCU05Test.java) |
| `CP-CU05-132` | `servidor` | `ConsultaSeguimientosDAOPruebasCU05Test` | `cp132CanceladaNoCuenta()` | ídem |
| `CP-CU05-133` | `servidor` | `ConsultaSeguimientosDAOPruebasCU05Test` | `cp133SinPruebas()` | ídem |
| `CP-CU05-134` | `servidor` | `ConsultaSeguimientosDAOPruebasCU05Test` | `cp134OtroSeguimiento()` | ídem |
| `CP-CU05-135` | `servidor` | `ConsultaSeguimientosDAOPruebasCU05Test` | `cp135RevisionesOrdenadas()` | ídem |
| `CP-CU05-136` | `servidor` | `ConsultaSeguimientosDAOPruebasCU05Test` | `cp136SeguimientoInexistente()` | ídem |
| `CP-CU05-137` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp137ListarCorrecto()` | [`GestorConsultaSeguimientosClientePruebasCU05Test.java`](../blob/develop/cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConsultaSeguimientosClientePruebasCU05Test.java) |
| `CP-CU05-138` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp138NieNormalizado()` | ídem |
| `CP-CU05-139` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp139SinSeguimientos()` | ídem |
| `CP-CU05-140` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp140DniVacio()` | ídem |
| `CP-CU05-141` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp141DniNoValido()` | ídem |
| `CP-CU05-142` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp142PacienteNoEncontrado()` | ídem |
| `CP-CU05-143` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp143PacienteDeBaja()` | ídem |
| `CP-CU05-144` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp144ListarSinConexion()` | ídem |
| `CP-CU05-145` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp145ErrorInterno()` | ídem |
| `CP-CU05-146` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp146ErrorDeCampoDelServidor()` | ídem |
| `CP-CU05-147` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp147DetalleCorrecto()` | ídem |
| `CP-CU05-148` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp148DetalleSinRevisiones()` | ídem |
| `CP-CU05-149` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp149IdCero()` | ídem |
| `CP-CU05-150` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp150DetalleDniVacio()` | ídem |
| `CP-CU05-151` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp151SeguimientoNoEncontrado()` | ídem |
| `CP-CU05-152` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp152DetalleSinConexion()` | ídem |
| `CP-CU05-153` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp153FechasNulas()` | ídem |
| `CP-CU05-154` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp154FormatoFechas()` | ídem |
| `CP-CU05-155` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp155PeriodicidadSingular()` | ídem |
| `CP-CU05-156` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp156PeriodicidadPlural()` | ídem |
| `CP-CU05-157` | `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | `cp157EstadosRevision()` | ídem |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** en el servidor, `SeguimientosFalsos` (`ISeguimientoService`), `PacientesFalsos` (`IPacienteService`), `CitasFalsas` (`ICitaService`) y `DaoFalso` (`IConsultaSeguimientosDAO`) son clases internas escritas a mano. Las tres primeras anotan en una lista cada llamada que reciben (para comprobar RN-03 y que los rechazos no consultan a otros casos de uso), y `DaoFalso` puede simular un fallo de la base de datos. En el cliente, `ServicioFalso` implementa `IServicioConsultaSeguimientos`, cuenta las llamadas, guarda el DNI y el id que recibe y lanza la `ExcepcionServicioConsultaSeguimientos` que pida el caso. Sin Mockito ni `java.lang.reflect.Proxy`, y sin dependencias nuevas.
- **Fixtures y determinismo:** `Clock.fixed` al domingo 2026-12-13 a las 10:00 UTC para los límites de «hoy» (RN-06); helpers `seguimiento(...)`, `activo(...)`, `finalizado(...)`, `revision(...)`, `cita(...)` y `assertRechazo(...)` para aislar cada clase inválida. El DAO se prueba con una BD H2 nueva en memoria por test (modo MySQL) creada con `/sql/01_esquema.sql`, con helpers `ciclo(...)`, `cita(...)` y `prueba(...)` que insertan solo los datos de cada caso.
- **Independencia:** no se modifica ningún test del autor ni código de producción; las tres clases de test son nuevas.
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn clean verify
mvn surefire-report:report-only
mvn clean verify -Dtest='*PruebasCU05Test' -Dsurefire.failIfNoSpecifiedTests=false
```

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `servidor` | `ConsultaSeguimientosServicePruebasCU05Test` | 30 | 30 | 0 | 0 | 0 | 0.038 |
| `servidor` | `ConsultaSeguimientosDAOPruebasCU05Test` | 6 | 6 | 0 | 0 | 0 | 0.070 |
| `cliente` | `GestorConsultaSeguimientosClientePruebasCU05Test` | 21 | 21 | 0 | 0 | 0 | 0.104 |
| **Total pruebas cruzadas CU05** | — | **57** | **57** | **0** | **0** | **0** | **0.212** |

Build completo (`mvn clean verify`, todos los tests del proyecto): 3096 tests (`comun` 516, `servidor` 1468, `cliente` 1112), 0 fallos y 0 errores.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`).

Resultado de `mvn clean verify` (todos los tests del módulo):

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `dominio.ValidadorConsultaSeguimientos` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`943 / 1019`** | **`92.5 %`** | **`97.7 %`** | **`97.4 %`** | ✅ |
| `servidor` | `seguimientos.ConsultaSeguimientosService` | `33 / 34` | `97.1 %` | `98.8 %` | `99.7 %` | ✅ |
| `servidor` | `seguimientos.ConsultaSeguimientosDAO` | `11 / 22` | `50.0 %` | `89.1 %` | `83.3 %` | ⚠️ |
| `servidor` | `seguimientos.ConsultaSeguimientosException` | `3 / 4` | `75.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`1364 / 1502`** | **`90.8 %`** | **`95.5 %`** | **`96.3 %`** | ✅ |
| `cliente` | `logica.GestorConsultaSeguimientosCliente` | `17 / 18` | `94.4 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.MensajesConsultaSeguimientos` | `16 / 20` | `80.0 %` | `85.0 %` | `90.3 %` | ✅ |
| `cliente` | `logica.FormatosConsultaSeguimientos` | `30 / 34` | `88.2 %` | `100.0 %` | `94.6 %` | ✅ |
| `cliente` | `logica.ResultadoConsultaSeguimientos` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente` *(sin `presentacion`)*** | **`2584 / 2710`** | **`95.4 %`** | **`98.6 %`** | **`98.6 %`** | ✅ |

`ConsultaSeguimientosDAO` queda en un 50 % como clase, pero el umbral se exige por módulo y el `servidor` está en un 90,8 %. Sus ramas sin cubrir (`ConsultaSeguimientosDAO.java:82`, `88`, `89`, `100`, `146` y `151`) son los `catch` de `SQLException` y las columnas nulas al leer fechas, que no se pueden provocar con H2 sin un doble de la conexión.

Ejecutando **solo** las pruebas cruzadas (`-Dtest='*PruebasCU05Test'`), las clases del CU05 quedan así: `ConsultaSeguimientosService` 33/34 ramas (97,1 %), `GestorConsultaSeguimientosCliente` 17/18 (94,4 %), `MensajesConsultaSeguimientos` 16/20 (80,0 %), `ConsultaSeguimientosDAO` 10/22 (45,5 %) y `FormatosConsultaSeguimientos` 12/34 (35,3 %), porque el resto de unidades de periodicidad y de prioridades los cubren las pruebas del autor. No se añadieron casos de caja blanca porque los tres módulos superan el 75 %.

La única rama de `ConsultaSeguimientosService` que no cubre nadie (`ConsultaSeguimientosService.java:130`) es el caso «sin revisión vigente y seguimiento no `ACTIVO`». No se puede alcanzar: `EstadoSeguimiento` solo tiene `ACTIVO` y `FINALIZADO`, y los `FINALIZADO` ya salen dos líneas antes.

### 4.4 Defectos / No conformidades detectadas
- Ninguno: los 57 casos aprobados pasan en verde, sin tocar código de producción.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `servidor/target/reports/surefire.html` y `cliente/target/reports/surefire.html`
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html` y `cliente/target/site/jacoco/index.html`

</details>

<details>
<summary><strong>Informe de pruebas — CU17: Configurar parámetros del sistema</strong></summary>

- **Caso de uso:** CU17 — Configurar parámetros del sistema (autor: Alberto, issue padre #236)
- **Probado por:** Álvaro (pruebas cruzadas, DEC-052, reparto del Acta 8), issue #264
- **Módulos probados:** `comun`, `servidor` y `cliente` (código en develop con las PR #244 y #246)
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, DEC-033 / DEC-060)
- **Fecha:** 2026-12-14

> Alberto no usa identificadores `CP-CU17-nn` en sus tests, así que los casos de las pruebas cruzadas empiezan en `CP-CU17-01`.

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU17/CU17_Configurar_parametros_del_sistema.pdf` (flujos 6.1-6.6, FA-01..09, RN-01..11, CA-01..)
- Decisiones: DEC-147 a DEC-152, DEC-033, DEC-052, DEC-060
- Clases bajo prueba: `ValidadorTipoPrueba`, `ValidadorHorario`, `ProtocoloConfiguracion` (comun); `ConfiguracionService`, `ConfiguracionDAO`, `red.OperacionesConfiguracion` (servidor) y `CatalogoPruebasDAO` de CU06 (solo lectura, para CA-07); `GestorConfiguracionCliente`, `MensajesConfiguracion`, `FormatosConfiguracion`, `ServicioConfiguracionEnMemoria`, `ServicioConfiguracionSocket`, `FabricaServicioConfiguracion` (cliente). La pantalla JavaFX (`PantallaConfiguracion`) se prueba a mano (excluida de la cobertura, DEC-060).
- Datos de partida (los de `BaseDatosConfiguracion` de Alberto, H2 en memoria): tipos 1 «Radiografía de tórax» (15 min), 2 «Ecografía abdominal» (30), 3 «TAC craneal» (30, contraste y consentimiento) y 4 «Gammagrafía» (45, **desactivado**); horario de lunes a viernes de 08:00 a 20:00, sábado y domingo cerrados.

### 1.2 Tipos de prueba: crear y modificar

| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos (`AVL-V`) | Clases inválidas (`CEI`) | Límites inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `nombre` | `CEV-1`: texto normal (`Densitometría ósea`)<br>`CEV-2`: con espacios en los extremos (se quitan) | `AVL-V1`: 1 carácter<br>`AVL-V2`: 100 caracteres<br>`AVL-V3`: 100 caracteres + espacios en los extremos | `CEI-1`: nulo → `CAMPO_OBLIGATORIO;nombre`<br>`CEI-2`: solo espacios → `CAMPO_OBLIGATORIO;nombre` | `AVL-I1`: 101 caracteres → `CAMPO_NO_VALIDO;nombre` |
| Nombre frente a los demás (RN-03) | `CEV-3`: nombre libre<br>`CEV-4`: (modificar) el propio nombre, con otras mayúsculas | — | `CEI-3`: igual a otro sin distinguir mayúsculas ni espacios → `TIPO_PRUEBA_DUPLICADO`<br>`CEI-4`: igual al de un tipo **desactivado** → `TIPO_PRUEBA_DUPLICADO`<br>`CEI-5`: alta simultánea que salta la comprobación previa (FA-06) → `TIPO_PRUEBA_DUPLICADO` por la restricción UNIQUE | — |
| `duracionMinutos` | `CEV-5`: múltiplo de 5 entre 5 y 480 (`20`) | `AVL-V4`: 5<br>`AVL-V5`: 480 | `CEI-6`: nula → `CAMPO_OBLIGATORIO;duracionMinutos`<br>`CEI-7`: no múltiplo de 5 (`7`)<br>`CEI-8`: negativa (`-5`) | `AVL-I2`: 0<br>`AVL-I3`: 4<br>`AVL-I4`: 481<br>`AVL-I5`: 485 (todos → `CAMPO_NO_VALIDO;duracionMinutos`) |
| `preparacion` | `CEV-6`: texto (`Sin calcio 24 h`)<br>`CEV-7`: vacía o nula (opcional) | `AVL-V6`: 500 caracteres<br>`AVL-V7`: 500 + espacios en los extremos | — | `AVL-I6`: 501 → `CAMPO_NO_VALIDO;preparacion` |
| `requiereContraste`, `requiereConsentimiento` | `CEV-8`: `true`<br>`CEV-9`: `false` | — | (protocolo) `CEI-9`: vacío → `CAMPO_OBLIGATORIO`<br>`CEI-10`: `si` → `CAMPO_NO_VALIDO` | — |
| `id` (modificar / estado) | `CEV-10`: tipo existente activo<br>`CEV-11`: tipo existente desactivado | — | `CEI-11`: nulo → `CAMPO_OBLIGATORIO;idTipoPrueba`<br>`CEI-12`: no existe (`99`) → `TIPO_PRUEBA_NO_ENCONTRADO`<br>`CEI-13`: (protocolo) no numérico → `CAMPO_NO_VALIDO;idTipoPrueba` | — |
| Estado pedido (activar / desactivar) | `CEV-12`: distinto del actual (cambia)<br>`CEV-13`: igual al actual (FA-05, no es error) | — | — | — |

### 1.3 Horario del centro: guardar un día

| Variable / Precondición | Clases válidas (`CEV`) | Límites válidos (`AVL-V`) | Clases inválidas (`CEI`) | Límites inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `dia` | `CEV-14`: día abierto (lunes)<br>`CEV-15`: día cerrado (sábado) | `AVL-V8`: 1<br>`AVL-V9`: 7 | `CEI-14`: nulo → `CAMPO_OBLIGATORIO;dia`<br>`CEI-15`: (protocolo) no numérico → `CAMPO_NO_VALIDO;dia` | `AVL-I7`: 0<br>`AVL-I8`: 8 (→ `CAMPO_NO_VALIDO;dia`) |
| Número de tramos | `CEV-16`: 1 o 2 tramos<br>`CEV-17`: 0 tramos (cierra el día, FA-09) | `AVL-V10`: 4 tramos | `CEI-16`: lista nula → `CAMPO_OBLIGATORIO;tramos` | `AVL-I9`: 5 tramos → `CAMPO_NO_VALIDO;tramos` |
| Cada tramo (RN-08) | `CEV-18`: `HH:mm` en múltiplos de 5, apertura < cierre | `AVL-V11`: `00:00-00:05`<br>`AVL-V12`: `23:50-23:55` | `CEI-17`: apertura o cierre nulos → `CAMPO_OBLIGATORIO;tramos`<br>`CEI-18`: minutos no múltiplos de 5 (`08:03`)<br>`CEI-19`: con segundos (`08:00:30`)<br>`CEI-20`: apertura posterior al cierre | `AVL-I10`: apertura = cierre (todos → `CAMPO_NO_VALIDO;tramos`) |
| Tramos entre sí (RN-07) | `CEV-19`: separados<br>`CEV-20`: escritos desordenados (se ordenan) | `AVL-V13`: dos tramos que solo se tocan (`08:00-14:00`, `14:00-20:00`) | `CEI-21`: solape parcial, escritos desordenados → `HORARIO_SOLAPADO;tramos`<br>`CEI-22`: un tramo dentro de otro → `HORARIO_SOLAPADO;tramos` | `AVL-I11`: solape de 5 minutos (`08:00-14:05`, `14:00-20:00`) → `HORARIO_SOLAPADO` |
| Protocolo `GUARDAR_HORARIO_DIA` | `CEV-21`: `n` cuadra con los pares | — | `CEI-23`: `n` no cuadra → `PETICION_NO_VALIDA`<br>`CEI-24`: `n` negativo → `PETICION_NO_VALIDA`<br>`CEI-25`: hora mal escrita (`8:00`, `24:00`) → `CAMPO_NO_VALIDO;tramos` | — |

### 1.4 Cliente: lo que escribe el administrador

| Variable / Precondición | Clases válidas (`CEV`) | Clases inválidas (`CEI`) |
| :--- | :--- | :--- |
| Duración escrita | `CEV-22`: número con espacios (` 30 `) | `CEI-26`: no numérica (`treinta`) → `CAMPO_NO_VALIDO`, sin llamar al servidor<br>`CEI-27`: vacía → `CAMPO_OBLIGATORIO` |
| Tipo elegido en la tabla | `CEV-23`: un tipo | `CEI-28`: ninguno (`null`) → «Falta el campo obligatorio «Tipo de prueba»» |
| Tramos escritos | `CEV-24`: `08:00-14:00, 16:00-20:00`<br>`CEV-25`: con raya `–` y `;`<br>`CEV-26`: vacío o `Cerrado` (cierra el día) | `CEI-29`: hora sin cero (`8:00-14:00`)<br>`CEI-30`: coma final (`08:00-14:00,`)<br>`CEI-31`: solapados (se detecta antes de enviar) |
| Respuesta del servidor | `CEV-27`: correcta | `CEI-32`: sin conexión (FA-08) → `sinConexion`<br>`CEI-33`: error con campo (`CAMPO_NO_VALIDO;preparacion`)<br>`CEI-34`: tipo que ya no existe (FA-03)<br>`CEI-35`: respuesta que no se entiende → `RESPUESTA_NO_VALIDA`<br>`CEI-36`: el servidor cierra sin responder → `SIN_CONEXION` |
| Configuración del cliente | `CEV-28`: modo `memoria`<br>`CEV-29`: modo por defecto (socket a `localhost`) | `CEI-37`: modo desconocido<br>`CEI-38`: puerto no numérico · `AVL-V`: 1 y 65535 · `AVL-I`: 0 y 65536 |

### 1.5 Reglas de negocio y flujos que se comprueban
- **RN-01..04** (datos del tipo), **RN-05** (no se borra, se desactiva; pedir el mismo estado no es error), **RN-06** (modificar no cambia el estado), **RN-07/08** (tramos), **RN-09** (sustituir el día entero en una transacción: o todo o nada), **RN-10** (primero los campos, después la base de datos).
- **FA-01..09** y los criterios **CA-01** (se ven también los desactivados, por nombre), **CA-07** (CU06 deja de ofrecer un tipo desactivado sin cambiar su código) y **«los datos se conservan tras reiniciar»**.

---

## 2. Combinarlos (Each Use con aislamiento de inválidas)

### 2.1 Servidor: `ConfiguracionServicePruebasCU17Test` (servicio + DAO con H2)

| ID | Operación | Precondición | Valores de entrada | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CP-CU17-01 | crear | Datos de partida | `Densitometría ósea`, 20, `Sin calcio 24 h`, contraste `false`, consentimiento `true` | CEV-1, 3, 5, 6, 8, 9 | Creado **activo** con id nuevo; aparece en el listado |
| CP-CU17-02 | crear | — | `X`, 5, preparación vacía | AVL-V1, V4, CEV-7 | Creado; preparación `""` |
| CP-CU17-03 | crear | — | 100 caracteres, 480, 500 caracteres | AVL-V2, V5, V6 | Creado |
| CP-CU17-04 | crear | — | `"  " + 100 caracteres + "  "`, 30, `"  " + 500 + "  "` | CEV-2, AVL-V3, V7 | Creado sin los espacios de los extremos |
| CP-CU17-05 | crear | — | nombre `null` | CEI-1 | `CAMPO_OBLIGATORIO;nombre`; no se guarda nada |
| CP-CU17-06 | crear | — | nombre `"   "` | CEI-2 | `CAMPO_OBLIGATORIO;nombre` |
| CP-CU17-07 | crear | — | nombre de 101 caracteres | AVL-I1 | `CAMPO_NO_VALIDO;nombre` |
| CP-CU17-08 | crear | — | duración `null` | CEI-6 | `CAMPO_OBLIGATORIO;duracionMinutos` |
| CP-CU17-09 | crear | — | duración 0 / 4 / 481 / 485 / 7 / -5 (uno por ejecución) | AVL-I2..I5, CEI-7, CEI-8 | `CAMPO_NO_VALIDO;duracionMinutos`; no se guarda nada |
| CP-CU17-10 | crear | — | preparación de 501 caracteres | AVL-I6 | `CAMPO_NO_VALIDO;preparacion` |
| CP-CU17-11 | crear | Existe «Ecografía abdominal» | `"  ecografía ABDOMINAL "` | CEI-3 (FA-02) | `TIPO_PRUEBA_DUPLICADO`; sigue habiendo 4 tipos |
| CP-CU17-12 | crear | «Gammagrafía» está desactivado | `GAMMAGRAFÍA` | CEI-4 | `TIPO_PRUEBA_DUPLICADO` |
| CP-CU17-13 | crear | Existe «TAC craneal» | `TAC craneal` y duración 3 | RN-10 | `CAMPO_NO_VALIDO;duracionMinutos` (el dato mal escrito va antes que el duplicado) |
| CP-CU17-14 | DAO `insertarTipo` | Existe «TAC craneal» (alta que ya pasó la comprobación previa) | `TAC craneal` directamente al DAO | CEI-5 (FA-06) | `TIPO_PRUEBA_DUPLICADO` por la restricción UNIQUE |
| CP-CU17-15 | modificar | Tipo 3 activo | `TAC craneal con contraste`, 45, `Ayuno 4 h`, `false`, `true` | CEV-10 | Cambian los datos; **sigue activo** |
| CP-CU17-16 | modificar | Tipo 4 desactivado | `Gammagrafía ósea`, 60 | CEV-11, RN-06 | Cambian los datos; **sigue desactivado** |
| CP-CU17-17 | modificar | Tipo 3 | `tac CRANEAL` (su propio nombre con otras mayúsculas) | CEV-4 | Válido, guarda `tac CRANEAL` |
| CP-CU17-18 | modificar | Tipo 3 | `Radiografía de tórax` (nombre del tipo 1) | CEI-3 | `TIPO_PRUEBA_DUPLICADO`; el tipo 3 no cambia |
| CP-CU17-19 | modificar | — | id `null` | CEI-11 | `CAMPO_OBLIGATORIO;idTipoPrueba` |
| CP-CU17-20 | modificar | — | id 99 | CEI-12 (FA-03) | `TIPO_PRUEBA_NO_ENCONTRADO` |
| CP-CU17-21 | modificar | — | id 99 y duración 3 | RN-10 | `CAMPO_NO_VALIDO;duracionMinutos` (antes que «no encontrado») |
| CP-CU17-22 | modificar | Tipo 2 | nombre vacío | CEI-2 | `CAMPO_OBLIGATORIO;nombre`; no cambia |
| CP-CU17-23 | estado | Tipo 1 activo, ofrecido por CU06 | desactivar y después activar | CEV-12, RN-05, CA-07 | Desactivado: datos iguales y `CatalogoPruebasDAO.listarActivos()` (CU06) ya no lo ofrece; activado: vuelve a ofrecerlo |
| CP-CU17-24 | estado | Tipo 4 ya desactivado | desactivar | CEV-13 (FA-05) | No es error; sigue desactivado y sin cambios |
| CP-CU17-25 | estado | — | id `null` / id 99 | CEI-11, CEI-12 | `CAMPO_OBLIGATORIO;idTipoPrueba` / `TIPO_PRUEBA_NO_ENCONTRADO` |
| CP-CU17-26 | listar | Datos de partida | — | CA-01 | Los 4 tipos, **también el desactivado**, por nombre |
| CP-CU17-27 | listar | Base de datos sin tipos | — | FA-07 | Lista vacía |
| CP-CU17-28 | horario | Datos de partida | — | 6.5 | 5 tramos (lunes a viernes, 08:00-20:00) |
| CP-CU17-29 | guardar día | Lunes abierto | `08:00-14:00`, `14:00-20:00` | CEV-14, 16, AVL-V8, V13 | Guardado; el lunes tiene 2 tramos y los otros días siguen igual |
| CP-CU17-30 | guardar día | Domingo cerrado | 4 tramos desordenados: `23:50-23:55`, `00:00-00:05`, `12:00-18:00`, `06:00-12:00` | AVL-V9, V10, V11, V12, CEV-20 | Guardado y devuelto en orden |
| CP-CU17-31 | guardar día | Miércoles abierto | lista vacía | CEV-17 (FA-09) | El miércoles queda cerrado; los demás igual |
| CP-CU17-32 | guardar día | Sábado cerrado | `09:00-13:00` | CEV-15 | El sábado queda abierto |
| CP-CU17-33 | guardar día | — | día `null` | CEI-14 | `CAMPO_OBLIGATORIO;dia` |
| CP-CU17-34 | guardar día | — | día 0 / día 8 | AVL-I7, I8 | `CAMPO_NO_VALIDO;dia` |
| CP-CU17-35 | guardar día | — | tramos `null` | CEI-16 | `CAMPO_OBLIGATORIO;tramos` |
| CP-CU17-36 | guardar día | — | 5 tramos sin solapes | AVL-I9 | `CAMPO_NO_VALIDO;tramos` |
| CP-CU17-37 | guardar día | — | tramo con apertura `null` | CEI-17 | `CAMPO_OBLIGATORIO;tramos` |
| CP-CU17-38 | guardar día | — | `08:03-14:00` / `08:00:30-14:00` / `14:00-08:00` / `08:00-08:00` | CEI-18, 19, 20, AVL-I10 | `CAMPO_NO_VALIDO;tramos`; el día no cambia |
| CP-CU17-39 | guardar día | Lunes 08:00-20:00 | `14:00-20:00`, `08:00-15:00` (desordenados) | CEI-21 (FA-04) | `HORARIO_SOLAPADO;tramos`; el lunes sigue igual |
| CP-CU17-40 | guardar día | — | `08:00-20:00`, `10:00-12:00` | CEI-22 | `HORARIO_SOLAPADO;tramos` |
| CP-CU17-41 | guardar día | — | `08:00-14:05`, `14:00-20:00` | AVL-I11 | `HORARIO_SOLAPADO;tramos` |
| CP-CU17-42 | DAO `reemplazarDia` | Lunes 08:00-20:00 | dos tramos con la misma apertura (los rechaza la BD a mitad) | RN-09 | Error de persistencia y **el lunes sigue con su tramo** (no se queda a medias) |
| CP-CU17-43 | reinicio | Se crea un tipo y se guarda el sábado | nuevo servicio y DAO sobre la misma BD | «se conservan tras reiniciar» | El tipo y el horario siguen ahí |

### 2.2 Servidor: `OperacionesConfiguracionPruebasCU17Test` (protocolo con el servicio real y H2)

| ID | Petición | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- |
| CP-CU17-44 | `CREAR_TIPO_PRUEBA` con nombre `Eco; doppler\venoso` | CEV-1 (caracteres del protocolo) | `OK` y el tipo se lee igual en `LISTAR_TODOS_TIPOS_PRUEBA` |
| CP-CU17-45 | `CREAR_TIPO_PRUEBA` con duración `abc` | protocolo | `ERROR;CAMPO_NO_VALIDO;duracionMinutos` |
| CP-CU17-46 | `CREAR_TIPO_PRUEBA` con duración vacía | CEI-6 | `ERROR;CAMPO_OBLIGATORIO;duracionMinutos` |
| CP-CU17-47 | `CREAR_TIPO_PRUEBA` con contraste `si` | CEI-10 | `ERROR;CAMPO_NO_VALIDO;requiereContraste` |
| CP-CU17-48 | `CREAR_TIPO_PRUEBA` con consentimiento vacío | CEI-9 | `ERROR;CAMPO_OBLIGATORIO;requiereConsentimiento` |
| CP-CU17-49 | `CREAR_TIPO_PRUEBA` con 4 argumentos | protocolo | `ERROR;PETICION_NO_VALIDA` |
| CP-CU17-50 | `CAMBIAR_ESTADO_TIPO_PRUEBA` con id `x` | CEI-13 | `ERROR;CAMPO_NO_VALIDO;idTipoPrueba` |
| CP-CU17-51 | `GUARDAR_HORARIO_DIA` con día `lunes` | CEI-15 | `ERROR;CAMPO_NO_VALIDO;dia` |
| CP-CU17-52 | `GUARDAR_HORARIO_DIA;1;2;08:00;14:00` (`n` no cuadra) / `n` = `-1` | CEI-23, CEI-24 | `ERROR;PETICION_NO_VALIDA` |
| CP-CU17-53 | `GUARDAR_HORARIO_DIA` con `8:00` / `24:00` | CEI-25 | `ERROR;CAMPO_NO_VALIDO;tramos` |

### 2.3 Cliente: `GestorConfiguracionClientePruebasCU17Test` (gestor con el servicio en memoria y con un doble que cuenta llamadas)

| ID | Operación | Entrada | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| CP-CU17-54 | crearTipo | `Densitometría`, `" 30 "`, preparación con espacios | CEV-22, CEV-27 | Éxito, «Tipo de prueba creado.» |
| CP-CU17-55 | crearTipo | duración `treinta` | CEI-26 | Error en `duracionMinutos` con «…entre 5 y 480, de 5 en 5»; **no llama al servicio** |
| CP-CU17-56 | crearTipo | duración vacía | CEI-27 | «Falta el campo obligatorio «Duración».» |
| CP-CU17-57 | crearTipo | nombre vacío y duración `abc` | orden del formulario | Error en `nombre` |
| CP-CU17-58 | crearTipo | `radiografía DE TÓRAX` (ya existe) | CEI-3 | «Ya hay un tipo de prueba con ese nombre.», campo `nombre` |
| CP-CU17-59 | modificarTipo / cambiarEstado | ningún tipo elegido | CEI-28 | «Falta el campo obligatorio «Tipo de prueba».»; no llama al servicio |
| CP-CU17-60 | cambiarEstado | desactivar tipo 1 y activar tipo 6 | CEV-12 | Mensajes de desactivado y activado |
| CP-CU17-61 | modificarTipo | el servicio responde `TIPO_PRUEBA_NO_ENCONTRADO` | CEI-34 (FA-03) | «Ese tipo de prueba ya no existe. Actualiza la lista.» |
| CP-CU17-62 | tiposPrueba | servicio sin tipos | FA-07 | Éxito con «No hay ningún tipo de prueba configurado.» |
| CP-CU17-63 | crearTipo y guardarHorarioDia | el servicio lanza `SIN_CONEXION` | CEI-32 (FA-08) | `sinConexion = true` y el mensaje de falta de conexión |
| CP-CU17-64 | crearTipo | el servidor responde `CAMPO_NO_VALIDO;preparacion` | CEI-33 | Campo `preparacion`, mensaje con «Preparación» |
| CP-CU17-65 | guardarHorarioDia | día `null` | CEI-14 | «Falta el campo obligatorio «Día».» |
| CP-CU17-66 | guardarHorarioDia | miércoles, `08:00-14:00, 16:00-20:00` | CEV-24 | «Horario del miércoles guardado.» y el horario con los 2 tramos |
| CP-CU17-67 | guardarHorarioDia | sábado, `""` / `cerrado` | CEV-26 | «El sábado queda cerrado.» |
| CP-CU17-68 | guardarHorarioDia | lunes, `08:00–14:00; 16:00-20:00` | CEV-25 | Guardado con 2 tramos |
| CP-CU17-69 | guardarHorarioDia | `8:00-14:00` / `08:00-14:00,` | CEI-29, CEI-30 | Error en `tramos` (formato); no llama al servicio |
| CP-CU17-70 | guardarHorarioDia | `08:00-14:00, 13:00-20:00` | CEI-31 | «Hay tramos que se solapan…»; no llama al servicio |

### 2.4 Cliente: `ServicioConfiguracionSocketPruebasCU17Test` (con un servidor falso)

| ID | Situación | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- |
| CP-CU17-71 | Servidor apagado (puerto cerrado) | CEI-32 | `SIN_CONEXION` |
| CP-CU17-72 | El servidor acepta y cierra sin responder | CEI-36 | `SIN_CONEXION` |
| CP-CU17-73 | Respuestas `OK;1;x` y `OK;1;1;08:00;20:00` (faltan campos) | CEI-35 | `RESPUESTA_NO_VALIDA` |
| CP-CU17-74 | Respuesta `ERROR;HORARIO_SOLAPADO;tramos` | CEI-33 | Excepción con ese código y detalle `tramos` |
| CP-CU17-75 | Crear tipo con `;` en el nombre | CEV-27 | La petición enviada es la de `ProtocoloConfiguracion` y el tipo devuelto se lee bien |

### 2.5 Cliente: `FabricaYFormatosConfiguracionPruebasCU17Test`

| ID | Operación | Entrada | Cubre | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| CP-CU17-76 | fábrica | modo `memoria` | CEV-28 | Servicio en memoria con 6 tipos (uno desactivado) y horario L-V |
| CP-CU17-77 | fábrica | sin propiedades / puertos `1` y `65535` | CEV-29, AVL-V | Socket a `localhost` y el puerto indicado |
| CP-CU17-78 | fábrica | modo `xyz` / puerto `abc`, `0`, `65536` | CEI-37, CEI-38, AVL-I | `IllegalArgumentException` |
| CP-CU17-79 | formatos | `nombreDia(1)`, `(7)`, `(0)`, `(8)`; `horarioDelDia` de un día sin tramos; `accionEstado` | — | `Lunes`, `Domingo`, `""`, `""`; `Cerrado`; `Desactivar`/`Activar` |

### 2.6 Pruebas manuales de la pantalla (JavaFX, fuera de la cobertura por DEC-060)

Se arranca el cliente en modo memoria con la pantalla de configuración: `mvn javafx:run "-Dradiodiagnostico.modo=memoria" "-Dradiodiagnostico.pantalla=configuracion" "-Dradiodiagnostico.rol=administrador"`.

| ID | Qué se hace | Resultado esperado |
| :--- | :--- | :--- |
| PM-CU17-01 | Crear un tipo nuevo y, después, uno con duración `7` | Se crea y aparece en la tabla; con 7 sale el mensaje de la duración y **lo escrito sigue en el formulario** |
| PM-CU17-02 | Seleccionar un tipo y desactivarlo, y luego activarlo | La columna Estado cambia y el botón pasa de «Desactivar» a «Activar» |
| PM-CU17-03 | Pestaña del horario: guardar el sábado `09:00-13:00`, cerrar el lunes y probar `08:00-14:00, 13:00-20:00` | El sábado sale abierto, el lunes «Cerrado» y lo solapado da el aviso sin cambiar nada |
| PM-CU17-04 | Arrancar en modo socket sin servidor y crear un tipo | Mensaje de falta de conexión y el formulario no pierde lo escrito (FA-08) |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU17-01` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp01CrearValido()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-02` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp02LimitesMinimos()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-03` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp03LimitesMaximos()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-04` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp04EspaciosEnLosExtremos()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-05` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp05NombreNulo()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-06` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp06NombreEnBlanco()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-07` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp07NombreDemasiadoLargo()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-08` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp08DuracionNula()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-09` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp09DuracionNoValida()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-10` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp10PreparacionDemasiadoLarga()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-11` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp11NombreDuplicado()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-12` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp12NombreDeTipoDesactivado()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-13` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp13OrdenDeValidacionAlCrear()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-14` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp14AltaSimultanea()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-15` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp15ModificarActivo()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-16` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp16ModificarDesactivado()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-17` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp17PropioNombre()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-18` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp18ModificarConNombreDeOtro()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-19` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp19ModificarSinId()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-20` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp20ModificarInexistente()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-21` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp21OrdenDeValidacionAlModificar()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-22` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp22ModificarNombreVacio()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-23` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp23DesactivarYActivar()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-24` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp24MismoEstado()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-25` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp25EstadoIdNoValido()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-26` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp26Listar()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-27` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp27ListarSinTipos()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-28` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp28ObtenerHorario()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-29` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp29TramosQueSeTocan()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-30` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp30CuatroTramosEnLosLimites()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-31` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp31CerrarUnDia()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-32` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp32AbrirUnDiaCerrado()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-33` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp33DiaNulo()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-34` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp34DiaFueraDeRango()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-35` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp35TramosNulos()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-36` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp36CincoTramos()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-37` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp37TramoSinApertura()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-38` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp38TramoNoValido()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-39` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp39SolapeParcial()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-40` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp40TramoContenido()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-41` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp41SolapeMinimo()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-42` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp42GuardarEsTodoONada()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-43` | `servidor` | `ConfiguracionServicePruebasCU17Test` | `cp43DatosTrasReiniciar()` | [`ConfiguracionServicePruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/configuracion/ConfiguracionServicePruebasCU17Test.java) |
| `CP-CU17-44` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp44CaracteresDelProtocolo()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-45` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp45DuracionNoNumerica()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-46` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp46DuracionVacia()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-47` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp47BooleanoNoValido()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-48` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp48BooleanoVacio()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-49` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp49NumeroDeArgumentos()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-50` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp50IdNoNumerico()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-51` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp51DiaNoNumerico()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-52` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp52NumeroDeTramosNoCuadra()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-53` | `servidor` | `OperacionesConfiguracionPruebasCU17Test` | `cp53HoraMalEscrita()` | [`OperacionesConfiguracionPruebasCU17Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesConfiguracionPruebasCU17Test.java) |
| `CP-CU17-54` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp54CrearValido()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-55` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp55DuracionNoNumerica()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-56` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp56DuracionVacia()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-57` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp57OrdenDelFormulario()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-58` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp58NombreDuplicado()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-59` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp59SinTipoElegido()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-60` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp60ActivarYDesactivar()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-61` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp61TipoQueYaNoExiste()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-62` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp62SinTipos()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-63` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp63SinConexion()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-64` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp64ErrorDeCampoDelServidor()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-65` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp65SinDia()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-66` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp66GuardarMiercoles()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-67` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp67CerrarDia()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-68` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp68RayaYPuntoYComa()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-69` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp69TramosMalEscritos()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-70` | `cliente` | `GestorConfiguracionClientePruebasCU17Test` | `cp70Solapados()` | [`GestorConfiguracionClientePruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorConfiguracionClientePruebasCU17Test.java) |
| `CP-CU17-71` | `cliente` | `ServicioConfiguracionSocketPruebasCU17Test` | `cp71ServidorApagado()` | [`ServicioConfiguracionSocketPruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioConfiguracionSocketPruebasCU17Test.java) |
| `CP-CU17-72` | `cliente` | `ServicioConfiguracionSocketPruebasCU17Test` | `cp72CierraSinResponder()` | [`ServicioConfiguracionSocketPruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioConfiguracionSocketPruebasCU17Test.java) |
| `CP-CU17-73` | `cliente` | `ServicioConfiguracionSocketPruebasCU17Test` | `cp73RespuestaNoValida()` | [`ServicioConfiguracionSocketPruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioConfiguracionSocketPruebasCU17Test.java) |
| `CP-CU17-74` | `cliente` | `ServicioConfiguracionSocketPruebasCU17Test` | `cp74ErrorConDetalle()` | [`ServicioConfiguracionSocketPruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioConfiguracionSocketPruebasCU17Test.java) |
| `CP-CU17-75` | `cliente` | `ServicioConfiguracionSocketPruebasCU17Test` | `cp75CrearTipoPorSocket()` | [`ServicioConfiguracionSocketPruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioConfiguracionSocketPruebasCU17Test.java) |
| `CP-CU17-76` | `cliente` | `FabricaYFormatosConfiguracionPruebasCU17Test` | `cp76ModoMemoria()` | [`FabricaYFormatosConfiguracionPruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaYFormatosConfiguracionPruebasCU17Test.java) |
| `CP-CU17-77` | `cliente` | `FabricaYFormatosConfiguracionPruebasCU17Test` | `cp77ModoSocket()` | [`FabricaYFormatosConfiguracionPruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaYFormatosConfiguracionPruebasCU17Test.java) |
| `CP-CU17-78` | `cliente` | `FabricaYFormatosConfiguracionPruebasCU17Test` | `cp78ConfiguracionNoValida()` | [`FabricaYFormatosConfiguracionPruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaYFormatosConfiguracionPruebasCU17Test.java) |
| `CP-CU17-79` | `cliente` | `FabricaYFormatosConfiguracionPruebasCU17Test` | `cp79Formatos()` | [`FabricaYFormatosConfiguracionPruebasCU17Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaYFormatosConfiguracionPruebasCU17Test.java) |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Base de datos:** H2 en memoria con el esquema real (`01_esquema.sql`) y los datos de ejemplo de `BaseDatosConfiguracion` (la de los tests de Alberto); cada test usa una base de datos nueva. Para FA-07 (CP-CU17-27) se crea una H2 solo con el esquema, sin tipos.
- **Integración con CU06 (CP-CU17-23):** se usa el `CatalogoPruebasDAO` real de CU06 (solo lectura) para comprobar que deja de ofrecer un tipo desactivado y lo vuelve a ofrecer al activarlo, sin tocar su código (CA-07).
- **Altas a la vez (CP-CU17-14):** se llama directamente a `ConfiguracionDAO.insertarTipo` con un nombre que ya existe, como si la petición hubiera pasado ya la comprobación previa; la restricción `UNIQUE` de la base de datos la frena y se traduce a `TIPO_PRUEBA_DUPLICADO` (FA-06).
- **Todo o nada (CP-CU17-42):** se llama a `ConfiguracionDAO.reemplazarDia` con dos tramos con la misma apertura; la base de datos rechaza el segundo y la transacción deshace también el borrado, así que el lunes sigue con su tramo (RN-09).
- **Protocolo (CP-CU17-44..53):** `ManejadorPeticiones` real con las operaciones de Alberto y el servicio real; las peticiones mal formadas se escriben a mano con `Protocolo.componer`.
- **Dobles / Stubs propios (Java puro, sin Mockito):** en el cliente, un envoltorio del servicio en memoria que cuenta las llamadas (para comprobar que lo que se valida en el cliente no llega al servidor) y que puede lanzar un error a propósito (`SIN_CONEXION`, `CAMPO_NO_VALIDO;preparacion`); servidor TCP falso (`ServerSocket(0)`) que guarda la petición recibida y responde una línea fija o ninguna; un puerto cerrado para «servidor apagado».
- **Determinismo:** no hay fechas ni horas del sistema en CU17; los datos se crean en cada test.
- **Exclusiones:** la capa `es.uclm.esi.iso2.cliente.presentacion` (JavaFX) queda fuera de la cobertura (DEC-060) y se prueba a mano (PM-CU17-01..04).
- No se modifica código de producción ni los tests de Alberto: todo va en 5 clases nuevas `*PruebasCU17Test`.

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn clean verify
mvn surefire-report:report-only
```
Ejecutados el 14/12/2026 sobre `develop` (commit `709ab83`, con el CU17 ya fusionado): **BUILD SUCCESS**.

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `servidor` | `ConfiguracionServicePruebasCU17Test` | 52 | 52 | 0 | 0 | 0 | 0.371 |
| `servidor` | `OperacionesConfiguracionPruebasCU17Test` | 12 | 12 | 0 | 0 | 0 | 0.074 |
| `cliente` | `GestorConfiguracionClientePruebasCU17Test` | 23 | 23 | 0 | 0 | 0 | 0.035 |
| `cliente` | `ServicioConfiguracionSocketPruebasCU17Test` | 7 | 7 | 0 | 0 | 0 | 0.014 |
| `cliente` | `FabricaYFormatosConfiguracionPruebasCU17Test` | 9 | 9 | 0 | 0 | 0 | 0.055 |
| **Total** | — | **103** | **103** | **0** | **0** | **0** | **0.549** |

Son 103 tests para 79 casos porque los casos 09, 34, 38, 52, 53, 67, 69, 73, 77 y 78 son parametrizados (varios valores cada uno). En el build completo pasan además todos los tests del proyecto: `comun` 590, `servidor` 1649 y `cliente` 1238, sin fallos.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`). Datos del build completo (los tests de Alberto y los de estas pruebas juntos).

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `dominio.ValidadorTipoPrueba` | `26 / 26` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `dominio.ValidadorHorario` | `36 / 36` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `protocolo.ProtocoloConfiguracion` | `22 / 22` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`1091 / 1167`** | **`93.5 %`** | **`97.9 %`** | **`97.7 %`** | ✅ |
| `servidor` | `configuracion.ConfiguracionService` | `10 / 12` | `83.3 %` | `94.6 %` | `94.9 %` | ✅ |
| `servidor` | `configuracion.ConfiguracionDAO` | `20 / 22` | `90.9 %` | `88.9 %` | `90.6 %` | ✅ |
| `servidor` | `configuracion.ConfiguracionException` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `red.OperacionesConfiguracion` | `21 / 22` | `95.5 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`1480 / 1622`** | **`91.2 %`** | **`95.6 %`** | **`96.4 %`** | ✅ |
| `cliente` | `logica.GestorConfiguracionCliente` | `35 / 38` | `92.1 %` | `100.0 %` | `98.8 %` | ✅ |
| `cliente` | `logica.MensajesConfiguracion` | `33 / 33` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `logica.FormatosConfiguracion` | `26 / 26` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.ServicioConfiguracionEnMemoria` | `13 / 14` | `92.9 %` | `100.0 %` | `99.5 %` | ✅ |
| `cliente` | `servicio.ServicioConfiguracionSocket` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `servicio.FabricaServicioConfiguracion` | `12 / 12` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente`** | **`2821 / 2952`** | **`95.6 %`** | **`98.7 %`** | **`98.7 %`** | ✅ |

Las 2 ramas que faltan en `ConfiguracionService` son las de un tipo que se borra entre la comprobación y el `UPDATE` (no puede pasar, porque los tipos no se borran), y las de `ConfiguracionDAO` son errores de la base de datos que H2 no deja provocar sin tocar el código. No hacen falta casos de caja blanca porque todos los módulos superan el 75 %.

### 4.4 Defectos / No conformidades detectadas
- Ninguno: los 79 casos aprobados pasan en verde.
- Observación (no es un defecto del código): la issue #236 llama a la operación de listar `LISTAR_TIPOS_PRUEBA`, pero en el código y en DEC-150 es `LISTAR_TODOS_TIPOS_PRUEBA` (`LISTAR_TIPOS_PRUEBA` ya existía para CU13). Solo hay que corregir el texto de la issue.

### 4.5 Casos manuales (pantalla JavaFX)

| ID | Resultado |
| :--- | :--- |
| `PM-CU17-01` | ✅ «Densitometría ósea» (20 min, con consentimiento) se crea con «Tipo de prueba creado.», sale arriba de la tabla como Activo y se limpia el formulario. Con «Ortopantomografía» y duración `7` sale «El campo «Duración» no es válido: debe ser un número de minutos entre 5 y 480, de 5 en 5.», la duración se marca en rojo y el nombre, la duración y la preparación siguen escritos |
| `PM-CU17-02` | ✅ Al seleccionar «Radiografía de tórax» y pulsar «Desactivar», el estado pasa a Inactivo, el botón cambia a «Activar» y sale «Tipo de prueba desactivado: no se podrá solicitar, pero lo ya solicitado no cambia.». Al pulsar «Activar» vuelve a Activo con «Tipo de prueba activado: ya se puede solicitar.» |
| `PM-CU17-03` | ✅ La pestaña «Horario del centro» muestra lunes a viernes 08:00-20:00 y sábado y domingo «Cerrado». Sábado `09:00-13:00` → «Horario del sábado guardado.»; lunes vacío → «El lunes queda cerrado.»; martes `08:00-14:00, 13:00-20:00` → «Hay tramos que se solapan en ese día. Corrígelos y vuelve a guardar.», el campo en rojo y el martes sigue 08:00-20:00 |
| `PM-CU17-04` | ✅ En modo socket sin servidor, al abrir la pestaña la tabla dice «No hay tipos de prueba.» y abajo «No hay conexión con el servidor. Comprueba que está en marcha e inténtalo de nuevo.». Al rellenar «Densitometría ósea», 20 y la preparación y pulsar «Crear tipo», se mantiene ese mensaje y el nombre, la duración y la preparación siguen escritos en el formulario (FA-08) |

### 4.6 Rutas a los informes HTML generados
- **Surefire:** `servidor/target/reports/surefire.html`, `cliente/target/reports/surefire.html`
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`

</details>
<details>
<summary><strong>Informe de pruebas — CU23: Autenticarse</strong> </summary>

# Informe de pruebas — CU23: Autenticarse

- **Caso de uso:** CU23 — Autenticarse (`RF23`, It23, Bloque 4)
- **Módulos probados:** `comun`, `servidor`, `cliente` *(capa `cliente.presentacion` excluida por `DEC-060`)*
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-15

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación y diseño: `docs/diseno/CU23/CU23_Diseno.md` y diagramas en `docs/diagramas/CU23/`
- Decisiones aplicables: `DEC-160`, `DEC-161`, `DEC-162`, `DEC-163`, `DEC-033`, `DEC-052`, `DEC-060`, `DEC-096`
- Clases bajo prueba:
  - `comun`: `ValidadorAcceso`, `DatosAcceso`, `ProtocoloAcceso`
  - `servidor`: `HasheadorContrasenas`, `SesionService`, `AutenticacionService`, `CredencialDAO`, `OperacionesAcceso` (con `ManejadorPeticiones.exigirSesion`)
  - `cliente`: `GestorAccesoCliente`, `MensajesAcceso`, `SesionCliente`, `ServicioAccesoEnMemoria`, `ServicioAccesoSocket`, `FabricaServicioAcceso`

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### Operación: `ValidadorAcceso.validar(DatosAcceso)` (`comun`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `datos` | `CEV-1`: `DatosAcceso` no nulo | — | `CEI-1`: `null` | — |
| `identificador` | `CEV-2`: texto no vacío de 1..20 caracteres (`"admin1"`) | `AVL-V1`: longitud 1 (`"a"`)<br>`AVL-V2`: longitud 20 (`"a"*20`) | `CEI-2`: `null`<br>`CEI-3`: vacío `""` o solo espacios `"   "` | `AVL-I1`: longitud 21 (`"a"*21`) |
| `contrasena` | `CEV-3`: texto no vacío de 1..128 caracteres (`"Radio2026!"`), incluidos espacios sin recortar (`" "`) | `AVL-V3`: longitud 1 (`"x"`)<br>`AVL-V4`: longitud 128 (`"x"*128`) | `CEI-4`: `null`<br>`CEI-5`: vacía `""` | `AVL-I2`: longitud 129 (`"x"*129`) |

#### Operación: `ProtocoloAcceso` (`comun`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `datos` / `token` / `peticion` | `CEV-4`: credenciales y petición con `;` y `\` escapados | — | — | — |
| `campos` en `sesionDesdeCampos` | `CEV-5`: 3 campos válidos `[token, idUsuario, rol]` para los 4 roles | — | `CEI-6`: rol desconocido (`"SUPERADMIN"`) | `AVL-I3`: 2 campos (3-1)<br>`AVL-I4`: 4 campos (3+1) |

#### Operación: `HasheadorContrasenas` y `SesionService` (`servidor`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `iteraciones` | `CEV-6`: entero ≥ 1 (`1000`) | `AVL-V5`: `1` | `CEI-7`: negativo (`-5`) | `AVL-I5`: `0` |
| `contrasena` vs `hashGuardado` | `CEV-7`: misma contraseña y misma sal → `true` | — | `CEI-8`: otra contraseña u otra sal → `false` | — |
| `token` en `SesionService` | `CEV-8`: token creado y no cerrado | — | `CEI-9`: `null`, `""`, inexistente o ya cerrado → `SESION_NO_VALIDA` | — |

#### Operación: `AutenticacionService.iniciarSesion` y `CredencialDAO` (`servidor`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Existencia de cuenta | `CEV-9`: usuario existente en `usuario` + `credencial` | — | `CEI-10`: usuario inexistente → `CREDENCIALES_INCORRECTAS` | — |
| Bloqueo (`bloqueadoHasta` vs `ahora`) | `CEV-10`: `null`<br>`CEV-11`: `bloqueadoHasta <= ahora` | `AVL-V6`: `bloqueadoHasta == ahora` | `CEI-11`: `bloqueadoHasta > ahora` → `CUENTA_BLOQUEADA` | `AVL-I6`: `ahora + 1s` → `"1"` minuto |
| Contraseña | `CEV-12`: coincide con hash | — | `CEI-12`: no coincide → `CREDENCIALES_INCORRECTAS` | `AVL-I7`: 4.º fallo (sin bloqueo)<br>`AVL-I8`: 5.º fallo → bloqueo 15 min |
| Estado (`activo`) | `CEV-13`: `true` | — | `CEI-13`: `false` con contraseña correcta → `CUENTA_DESACTIVADA` | — |
| Intentos previos | `CEV-14`: 0 fallos<br>`CEV-15`: > 0 fallos o bloqueo expirado (reinicia a 0) | — | — | — |

#### Operación: `OperacionesAcceso` y `ManejadorPeticiones.exigirSesion` (`servidor`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Pública (`PING`, `INICIAR_SESION`, `CERRAR_SESION`) | `CEV-16`: aceptada sin sobre `SESION` | — | `CEI-14`: número de argumentos incorrecto → `PETICION_NO_VALIDA` | — |
| Protegida (`OP_DEMO`) | `CEV-17`: envuelta en `SESION;tokenValido;OP_DEMO;...` | — | `CEI-15`: sin sobre<br>`CEI-16`: token inválido/cerrado<br>`CEI-17`: sobre truncado | — |

#### Operación: `GestorAccesoCliente`, `MensajesAcceso`, `SesionCliente`, `ServicioAcceso*` y `FabricaServicioAcceso` (`cliente`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Login y cierre cliente | `CEV-18`: login válido (recorta ID, conserva contraseña)<br>`CEV-19`: cierre con sesión<br>`CEV-20`: cierre sin sesión | — | `CEI-18`: error local<br>`CEI-19`: errores de negocio/red<br>`CEI-20`: fallo de red al cerrar (limpia sesión igual) | — |
| `FabricaServicioAcceso` | `CEV-21`: modo `memoria` y `socket` | `AVL-V7`: puerto `1` y `65535` | `CEI-21`: modo desconocido, puerto no numérico | `AVL-I9`: puerto `0` y `65536` |
| `ServicioAccesoSocket` | `CEV-22`: respuestas `OK` | — | `CEI-22`: `SIN_CONEXION`, `RESPUESTA_NO_VALIDA`, `ERROR;...` | — |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01:** validación común de identificador (1–20) y contraseña (1–128 sin recortar); `DatosAcceso.toString()` oculta la contraseña.
- **RN-02:** usuario inexistente y contraseña incorrecta devuelven `CREDENCIALES_INCORRECTAS` sin revelar cuál falla.
- **RN-03:** bloqueo de 15 minutos tras 5 fallos consecutivos; comprobación previa al hash; reinicio de contador tras expirar el bloqueo.
- **RN-04:** `CUENTA_DESACTIVADA` solo se revela cuando la contraseña es correcta.
- **RN-05:** un login correcto tras fallos previos o bloqueo expirado reinicia `intentos_fallidos = 0` y `bloqueado_hasta = NULL`.
- **RN-06:** sobre `SESION;token;...` obligatorio en operaciones protegidas; `CERRAR_SESION` idempotente y limpieza local garantizada en cliente.

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio combinándolos con valores válidos nominales en el resto de parámetros.

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU23-01` | `ValidadorAcceso.validar` + `DatosAcceso` | Sin estado previo | `("admin1", "Radio2026!")` | `CEV-1`, `CEV-2`, `CEV-3` | Lista vacía; `toString()` oculta la contraseña |
| `CP-CU23-02` | `ValidadorAcceso.validar` | Sin estado previo | `("a", " ")` | `AVL-V1`, `AVL-V3`, `CEV-3` | Lista vacía |
| `CP-CU23-03` | `ValidadorAcceso.validar` | Sin estado previo | `("a"*20, "x"*128)` | `AVL-V2`, `AVL-V4` | Lista vacía |
| `CP-CU23-04` | `ProtocoloAcceso` | Sin estado previo | `DatosAcceso("u;1", "p\\;1")`, `Sesion` por cada `Rol` | `CEV-4`, `CEV-5` | Ida y vuelta exacta de petición, sobre y sesión |
| `CP-CU23-05` | `HasheadorContrasenas` | `iteraciones = 1` y `1000` | `nuevaSal()`, `hash("Radio2026!", sal)`, Base64 | `CEV-6`, `AVL-V5`, `CEV-7` | Sal 16 B, hash determinista 32 B, `coincide == true` |
| `CP-CU23-06` | `SesionService` | Sin sesiones previas | `crear` → `verificar` → `cerrar` (×2 + `null`) | `CEV-8`, `RN-06` | Tokens únicos, sesión verificada, cierre idempotente |
| `CP-CU23-07` | `AutenticacionService.iniciarSesion` | Cuenta activa, 0 fallos | `("medico1", "Radio2026!")` | `CEV-9`, `CEV-10`, `CEV-12`, `CEV-13`, `CEV-14` | Devuelve `Sesion`; 0 llamadas a `reiniciarIntentos` |
| `CP-CU23-08` | `AutenticacionService.iniciarSesion` | Cuenta activa, 3 fallos | `("medico1", "Radio2026!")` | `CEV-15`, `RN-05` | Devuelve `Sesion` y reinicia intentos |
| `CP-CU23-09` | `AutenticacionService.iniciarSesion` | `bloqueadoHasta == ahora` | `("medico1", "Radio2026!")` | `CEV-11`, `AVL-V6`, `CEV-15`, `RN-03`, `RN-05` | Permite entrar y reinicia intentos |
| `CP-CU23-10` | `CredencialDAO` (H2) | Esquema `01_esquema.sql` + usuarios | `buscar`, `registrarFallo`, `reiniciarIntentos` | `CEV-9` | Persiste y recupera intentos y bloqueo |
| `CP-CU23-11` | `OperacionesAcceso` + `ManejadorPeticiones` | `exigirSesion` activo | `PING`, `INICIAR_SESION`, `SESION;tok;OP_DEMO`, `CERRAR_SESION` | `CEV-16`, `CEV-17`, `RN-06` | Todas las respuestas `OK`; tras cierre responde `SESION_NO_VALIDA` |
| `CP-CU23-12` | `GestorAccesoCliente` + `SesionCliente` | Sin sesión previa | `iniciarSesion("  admin1  ", " Radio2026! ")` → `cerrarSesion()` | `CEV-18`, `CEV-19`, `RN-01` | Recorta ID, conserva contraseña, envuelve peticiones y limpia al cerrar |
| `CP-CU23-13` | `GestorAccesoCliente.cerrarSesion` | Sin sesión abierta | `cerrarSesion()` | `CEV-20` | `correcto(SESION_CERRADA)` sin llamar al servicio |
| `CP-CU23-14` | `FabricaServicioAcceso` | Propiedades válidas | `memoria`; `socket` puertos `1` y `65535` | `CEV-21`, `AVL-V7` | Instancia correcta con host y puerto esperados |
| `CP-CU23-15` | `ServicioAccesoSocket` | `ServerSocket(0)` respondiendo `OK` | `iniciarSesion` y `cerrarSesion` | `CEV-22` | Devuelve `Sesion` correcta y cierra sin error |
| `CP-CU23-16` | `ServicioAccesoEnMemoria` | `conDatosDeEjemplo()` | `admin1`, `recepcion1`, `medico1` | `CEV-18`, `RN-01` | Sesiones con roles `ADMINISTRADOR`, `ADMINISTRATIVO`, `MEDICO` |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / Límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU23-17` | `ValidadorAcceso.validar` | Sin estado previo | `null` | `CEI-1` | 2 errores `CAMPO_OBLIGATORIO` (`identificador`, `contrasena`) |
| `CP-CU23-18` | `ValidadorAcceso.validar` | Sin estado previo | `null`, `""`, `"   "` en `identificador` | `CEI-2`, `CEI-3` | 1 error `CAMPO_OBLIGATORIO` en `identificador` |
| `CP-CU23-19` | `ValidadorAcceso.validar` | Sin estado previo | `("a"*21, "Radio2026!")` | `AVL-I1` | 1 error `CAMPO_NO_VALIDO` en `identificador` |
| `CP-CU23-20` | `ValidadorAcceso.validar` | Sin estado previo | `null`, `""` en `contrasena` | `CEI-4`, `CEI-5` | 1 error `CAMPO_OBLIGATORIO` en `contrasena` |
| `CP-CU23-21` | `ValidadorAcceso.validar` | Sin estado previo | `("admin1", "x"*129)` | `AVL-I2` | 1 error `CAMPO_NO_VALIDO` en `contrasena` |
| `CP-CU23-22` | `ProtocoloAcceso.sesionDesdeCampos` | Sin estado previo | 2 campos, 4 campos, rol `"SUPERADMIN"` | `CEI-6`, `AVL-I3`, `AVL-I4` | `IllegalArgumentException` |
| `CP-CU23-23` | `HasheadorContrasenas` | Sin estado previo | `iteraciones = 0, -5`; otra contraseña / sal | `CEI-7`, `AVL-I5`, `CEI-8` | `IllegalArgumentException`; `coincide == false` |
| `CP-CU23-24` | `SesionService.verificar` | Sesión cerrada o inexistente | `null`, `""`, inexistente, cerrado | `CEI-9`, `RN-06` | `AutenticacionException(SESION_NO_VALIDA)` |
| `CP-CU23-25` | `AutenticacionService.iniciarSesion` | Cuenta inexistente | `("desconocido", "Radio2026!")` | `CEI-10`, `RN-02` | `AutenticacionException(CREDENCIALES_INCORRECTAS)` |
| `CP-CU23-26` | `AutenticacionService.iniciarSesion` | Activa, 3 fallos | `("medico1", "Mala123!")` | `CEI-12`, `AVL-I7`, `RN-02` | Registra fallo 4 (`bloqueadoHasta = null`), lanza `CREDENCIALES_INCORRECTAS` |
| `CP-CU23-27` | `AutenticacionService.iniciarSesion` | Activa, 4 fallos | `("medico1", "Mala123!")` | `AVL-I8`, `RN-03` | Registra fallo 5 (`bloqueadoHasta = ahora + 15m`), lanza `CREDENCIALES_INCORRECTAS` |
| `CP-CU23-28` | `AutenticacionService.iniciarSesion` | Bloqueada (`+1s` y `+14m10s`) | `("medico1", "Radio2026!")` | `CEI-11`, `AVL-I6`, `RN-03` | `CUENTA_BLOQUEADA` con detalle `"1"` y `"15"` |
| `CP-CU23-29` | `AutenticacionService.iniciarSesion` | Bloqueo expirado (`-1s`, 5 fallos) | `("medico1", "Mala123!")` | `CEV-11`, `RN-03` | Reinicia contador en 1 intento (`bloqueadoHasta = null`) |
| `CP-CU23-30` | `AutenticacionService.iniciarSesion` | Desactivada (`activo = false`) | Contraseña mala vs buena | `CEI-13`, `RN-04` | `CREDENCIALES_INCORRECTAS` vs `CUENTA_DESACTIVADA` |
| `CP-CU23-31` | `OperacionesAcceso` + `ManejadorPeticiones` | `exigirSesion` activo | Sin sobre, token inválido, sobre truncado, 1 arg | `CEI-14`..`CEI-17` | `ERROR;SESION_NO_VALIDA` o `ERROR;PETICION_NO_VALIDA` |
| `CP-CU23-32` | `GestorAccesoCliente` + `MensajesAcceso` | Fallo local y errores de servicio | Vacío, credenciales, bloqueada (`1`, `15`, `null`), desactivada, sesión, red | `CEI-18`, `CEI-19` | Mensajes acordes a `RN-02` y `sinConexion == true` en fallo de red |
| `CP-CU23-33` | `GestorAccesoCliente.cerrarSesion` | Sesión abierta + fallo de red | `cerrarSesion()` | `CEI-20`, `RN-06` | Limpia `SesionCliente` y devuelve `correcto` |
| `CP-CU23-34` | `FabricaServicioAcceso` | Propiedades inválidas | `ftp`, `abc`, `0`, `65536` | `CEI-21`, `AVL-I9` | `IllegalArgumentException` |
| `CP-CU23-35` | `ServicioAccesoSocket` | Puerto cerrado, `"BASURA"`, `ERROR;CUENTA_BLOQUEADA;5` | `iniciarSesion` | `CEI-22` | `SIN_CONEXION`, `RESPUESTA_NO_VALIDA`, `CUENTA_BLOQUEADA` (`"5"`) |
| `CP-CU23-36` | `ServicioAccesoEnMemoria` | `Clock.fixed` | 5 fallos → 6.º intento; `baja1` | `RN-03`, `RN-04` | `CUENTA_BLOQUEADA` (`"15"`) y `CUENTA_DESACTIVADA` |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU23-01..03`, `17..21` | `comun` | `ValidadorAccesoPruebasCU23Test` | `credencialesNominalesValidas`, `limitesMinimosValidos`, `limitesMaximosValidos`, `datosNuloDevuelveDosErrores`, `identificadorObligatorio`, `identificadorExcedeMaximo`, `contrasenaObligatoria`, `contrasenaExcedeMaximo` | [`ValidadorAccesoPruebasCU23Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorAccesoPruebasCU23Test.java) |
| `CP-CU23-04`, `22` | `comun` | `ProtocoloAccesoPruebasCU23Test` | `idaYVueltaProtocoloAcceso`, `sesionDesdeCamposInvalido` | [`ProtocoloAccesoPruebasCU23Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloAccesoPruebasCU23Test.java) |
| `CP-CU23-05..06`, `23..24` | `servidor` | `HasheadorYSesionPruebasCU23Test` | `hasheadorValido`, `sesionServiceCicloValido`, `hasheadorIteracionesInvalidas`, `hasheadorNoCoincide`, `sesionServiceTokensInvalidos` | [`HasheadorYSesionPruebasCU23Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/autenticacion/HasheadorYSesionPruebasCU23Test.java) |
| `CP-CU23-07..09`, `25..30` | `servidor` | `AutenticacionServicePruebasCU23Test` | `loginValidoSinFallosPrevios`, `loginValidoConFallosPreviosReinicia`, `bloqueoExpiradoEnLimiteExacto`, `usuarioInexistente`, `cuartoFalloNoBloquea`, `quintoFalloBloqueaQuinceMinutos`, `cuentaBloqueadaRedondeoMinutos`, `falloTrasBloqueoExpiradoReiniciaContadorEnUno`, `cuentaDesactivadaSoloConContrasenaCorrecta` | [`AutenticacionServicePruebasCU23Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/autenticacion/AutenticacionServicePruebasCU23Test.java) |
| `CP-CU23-10` | `servidor` | `CredencialDAOPruebasCU23Test` | `cicloCompletoPersistenciaCredencialDAO` | [`CredencialDAOPruebasCU23Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/autenticacion/CredencialDAOPruebasCU23Test.java) |
| `CP-CU23-11`, `31` | `servidor` | `OperacionesAccesoPruebasCU23Test` | `flujoValidoOperacionesAccesoYManejador`, `casosInvalidosOperacionesAccesoYManejador` | [`OperacionesAccesoPruebasCU23Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesAccesoPruebasCU23Test.java) |
| `CP-CU23-12..13`, `32..33` | `cliente` | `GestorAccesoClientePruebasCU23Test` | `loginYCierreCorrectos`, `cerrarSinSesionNoLlamaAlServidor`, `erroresLocalesYDeServicio`, `cerrarSesionLimpiaLocalmenteAunqueFalleRed` | [`GestorAccesoClientePruebasCU23Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorAccesoClientePruebasCU23Test.java) |
| `CP-CU23-16`, `36` | `cliente` | `ServicioAccesoEnMemoriaPruebasCU23Test` | `autenticaCuentasDeEjemplo`, `bloqueoTrasCincoFallosYCuentaDesactivada` | [`ServicioAccesoEnMemoriaPruebasCU23Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioAccesoEnMemoriaPruebasCU23Test.java) |
| `CP-CU23-14..15`, `34..35` | `cliente` | `ServicioAccesoSocketYFabricaPruebasCU23Test` | `fabricaModosYPuertosValidos`, `fabricaPropiedadesInvalidas`, `socketIniciarYCerrarOk`, `socketErroresRedYProtocolo` | [`ServicioAccesoSocketYFabricaPruebasCU23Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioAccesoSocketYFabricaPruebasCU23Test.java) |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** `DaoStub` (`ICredencialDAO`), `IAutenticacionService` lambda stub, `ServicioAccesoStub` (`ServicioAcceso`) y servidor TCP efímero con `ServerSocket(0)` (Java puro, sin Mockito).
- **Fixtures y determinismo:** `Clock.fixed(Instant.parse("2026-12-15T10:00:00Z"), ZoneOffset.UTC)`, `HasheadorContrasenas(10)` y base de datos H2 en memoria (`BaseDatosAcceso.nueva()`).
- **Exclusiones:** Capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (`DEC-060`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire — pruebas cruzadas CU23)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `ValidadorAccesoPruebasCU23Test` | 11 | 11 | 0 | 0 | 0 | 0.045 |
| `comun` | `ProtocoloAccesoPruebasCU23Test` | 4 | 4 | 0 | 0 | 0 | 0.026 |
| `servidor` | `AutenticacionServicePruebasCU23Test` | 9 | 9 | 0 | 0 | 0 | 0.098 |
| `servidor` | `CredencialDAOPruebasCU23Test` | 1 | 1 | 0 | 0 | 0 | 0.024 |
| `servidor` | `HasheadorYSesionPruebasCU23Test` | 9 | 9 | 0 | 0 | 0 | 0.184 |
| `servidor` | `OperacionesAccesoPruebasCU23Test` | 2 | 2 | 0 | 0 | 0 | 0.010 |
| `cliente` | `GestorAccesoClientePruebasCU23Test` | 4 | 4 | 0 | 0 | 0 | 0.039 |
| `cliente` | `ServicioAccesoEnMemoriaPruebasCU23Test` | 2 | 2 | 0 | 0 | 0 | 0.005 |
| `cliente` | `ServicioAccesoSocketYFabricaPruebasCU23Test` | 7 | 7 | 0 | 0 | 0 | 0.035 |
| **Total** | — | **49** | **49** | **0** | **0** | **0** | **0.466** |

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`).

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `comun.dominio.ValidadorAcceso` | `16 / 16` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `comun.protocolo.ProtocoloAcceso` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `comun.dominio.DatosAcceso` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `comun.dominio.Sesion` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`1125 / 1271`** | **`88.5 %`** | **`93.4 %`** | **`93.3 %`** | ✅ |
| `servidor` | `servidor.autenticacion.AutenticacionService` | `21 / 22` | `95.5 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `servidor.autenticacion.AutenticacionException` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `servidor.autenticacion.HasheadorContrasenas` | `2 / 2` | `100.0 %` | `89.5 %` | `90.5 %` | ✅ |
| `servidor` | `servidor.autenticacion.SesionService` | `8 / 8` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `servidor.autenticacion.CredencialDAO` | `9 / 12` | `75.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `servidor.red.OperacionesAcceso` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`1617 / 1874`** | **`86.3 %`** | **`91.9 %`** | **`92.4 %`** | ✅ |
| `cliente` | `cliente.logica.GestorAccesoCliente` | `13 / 14` | `92.9 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.logica.MensajesAcceso` | `31 / 31` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.logica.ResultadoAcceso` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.servicio.SesionCliente` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.servicio.ServicioAccesoEnMemoria` | `16 / 16` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.servicio.ServicioAccesoSocket` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.servicio.FabricaServicioAcceso` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.servicio.ExcepcionServicioAcceso` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente`** | **`2931 / 3064`** | **`95.7 %`** | **`98.8 %`** | **`98.7 %`** | ✅ |

### 4.4 Defectos / No conformidades detectadas
- Ninguno detectado — los 36 casos de prueba aprobados (`49` ejecuciones JUnit 6) pasaron en verde en los tres módulos.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `comun/target/site/surefire.html`, `servidor/target/site/surefire.html`, `cliente/target/site/surefire.html` *(XML en `<modulo>/target/surefire-reports/`)*
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`

</details>

<details><summary><strong>Informe de pruebas — CU20: Integrar sistemas hospitalarios</strong></summary>

# Informe de pruebas — CU20: Integrar sistemas hospitalarios

- **Caso de uso:** CU20 — Integrar sistemas hospitalarios (RF20)
- **Responsable de las pruebas:** Alberto Calvo De Mora Riballo (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Álvaro Braojos Martín.
- **Módulos probados:** `comun`, `servidor`, `cliente` (sin la capa `presentacion`)
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-15
- **Rama / PR:** `feature/pruebas-CU20` · PR #XX · issue #YY

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU20/CU20_Integrar_sistemas_hospitalarios.pdf` (RN-01 a RN-07, FA-01 a FA-08, CA-01 a CA-10)
- Decisiones aplicables: `DEC-153` a `DEC-158`, `DEC-039`, `DEC-057`, `DEC-059`, `DEC-033`, `DEC-052`, `DEC-060`
- Clases bajo prueba: `ValidadorSistemaExterno`, `TipoSistemaExterno`, `ProtocoloIntegracion`, `SistemaExterno`, `PruebaConexion` (comun); `IntegracionService`, `IntegracionDAO` (a través del servicio), `AdaptadorSimulado`, `RegistroAdaptadores`, `OperacionesIntegracion` y `Servidor` (servidor); `GestorIntegracionesCliente`, `FormatosIntegracion`, `MensajesIntegracion`, `ServicioIntegracionSocket`, `ServicioIntegracionEnMemoria` y `FabricaServicioIntegracion` (cliente)
- **Pruebas ya existentes de Álvaro (`CP-CU20-01` a `CP-CU20-78`): no se modifican.** Las pruebas cruzadas van en clases nuevas `*PruebasCU20Test`, con identificadores desde `CP-CU20-79`, y se centran en lo que las existentes no cubren: los límites de longitud contra el esquema real de la BD, las comparaciones del nombre y de la dirección con acentos, mayúsculas y espacios, la matriz de RN-04 con todos los estados de partida, el orden de las validaciones (RN-01), los bordes del dominio `.invalid`, los escapes y el UTF-8 por el socket, las altas simultáneas, el reinicio del servidor y la coherencia entre el servicio en memoria y el del servidor.
- Hora «de hoy» fija en los tests: `Clock.fixed(...)`.

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

#### A. Datos de un sistema (`crear`, `modificar`; `ValidadorSistemaExterno`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| `nombre` | `CEV-1`: texto de 1 a 100 caracteres con acentos y símbolos; `CEV-2`: con `;` o `\` | `AVL-V1`: 1 carácter; `AVL-V2`: 100 caracteres; `AVL-V3`: 100 caracteres con espacios y tabuladores en los extremos | `CEI-1`: nulo, vacío o solo espacios, tabuladores y saltos de línea | `AVL-I1`: 101 caracteres |
| `tipo` | `CEV-3`: `HCE`; `CEV-4`: `ADMISION`; `CEV-5`: `RIS_PACS` | — | `CEI-2`: nulo o vacío; `CEI-3`: nombre desconocido (en el protocolo: `hce`, `FTP`, `RIS/PACS`) | — |
| `direccion` | `CEV-6`: `esquema://servidor[:puerto][/ruta][?consulta]` con un esquema que admite el tipo; `CEV-7`: servidor IPv4, IPv6 o `localhost`; `CEV-8`: esquema en mayúsculas | `AVL-V4`: 255 caracteres; `AVL-V5`: 255 caracteres con espacios en los extremos | `CEI-4`: vacía o solo espacios; `CEI-5`: sin esquema, `//host` o `https:/host`; `CEI-6`: espacios o tabuladores en medio; `CEI-7`: puerto no numérico o `_` en el servidor; `CEI-8`: esquema que no admite el tipo (7 combinaciones) | `AVL-I2`: 256 caracteres *(ya cubierto por `CP-CU20-08`)* |

#### B. Reglas del servicio con la BD (`crearSistema`, `modificarSistema`, `cambiarEstado`, `probarConexion`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Nombre frente a los existentes (RN-02) | `CEV-19`: se parece a otro pero no es igual (sin tilde) | — | `CEI-15`: igual con otras mayúsculas, tildes en mayúscula o espacios en los extremos; `CEI-16`: igual al de un sistema desactivado; `CEI-17`: alta simultánea con el mismo nombre (la restricción `UNIQUE` es la última defensa) | — |
| Sistema sobre el que se actúa | `CEV-21`: sin cambios; `CEV-22`: cambian tipo o dirección (RN-04); `CEV-23`: desactivado (se puede modificar); `CEV-24`: desactivar y reactivar (RN-03) | — | `CEI-18`: no existe | `AVL-I7`: id `-1` |
| Probar la conexión (RN-05, RN-06) | `CEV-25`: sistema activo; `CEV-26`: adaptador que responde (con o sin detalle); `CEV-27`: datos de `02_datos.sql` | `AVL-V10`: reloj en `23:59:59.999` y en `00:00:00` | `CEI-19`: sistema desactivado; `CEI-20`: el adaptador lanza una excepción; `CEI-21`: dirección guardada que no cumple las reglas (datos antiguos) | — |

#### C. Sistema externo simulado (RN-07, DEC-155)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Servidor de la dirección | `CEV-17`: dominio normal, IPv4, IPv6, `localhost`; `CEV-18`: `.invalid` solo en la ruta o en las credenciales | `AVL-V9`: «invalid» dentro de otro nombre (`x-invalid.example`, `invalid.example`, `a.invalid.example`) | `CEI-14`: servidor en el dominio `.invalid` (varios niveles, con puerto, con ruta, mayúsculas) | `AVL-I5`: el propio dominio `invalid` y el nombre con punto final `x.invalid.` |

#### D. Protocolo de sockets (`ProtocoloIntegracion`, `OperacionesIntegracion`, `ServicioIntegracionSocket`)

| Variable / Precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) | Valores límite inválidos (`AVL-I`) |
| :--- | :--- | :--- | :--- | :--- |
| Sistema (7 campos) | `CEV-9`: HCE activo sin probar y sin fecha; `CEV-10`: ADMISION inactivo CORRECTA con fecha; `CEV-11`: RIS_PACS FALLIDA; `CEV-12`: fecha vacía; `CEV-13`: campos con `;`, `\` o saltos de línea | `AVL-V6`: fecha `…T00:00`; `AVL-V7`: fecha `…T23:59` | `CEI-9`: número de campos que no cuadra (faltan, sobran, `n` negativo o no numérico); `CEI-10`: fecha mal formada (con segundos, inexistente, de pantalla); `CEI-11`: estado de conexión desconocido; `CEI-12`: booleano no válido; `CEI-13`: id vacío o no numérico | `AVL-I3`: `n = Integer.MAX_VALUE`; `AVL-I4`: hora `24:00` |
| Listas y mensajes | `CEV-14`: lista de 0 a n sistemas; `CEV-15`: mensaje con símbolos, vacío o nulo; `CEV-16`: códigos de error nuevos | `AVL-V8`: lista vacía | — | — |
| Argumentos de las operaciones | `CEV-28`: booleano o tipo con espacios alrededor | — | `CEI-22`: id no numérico; `CEI-23`: id vacío; `CEI-24`: booleano distinto de `true`/`false`; `CEI-25`: booleano vacío; `CEI-26`: número de argumentos incorrecto | `AVL-I6`: id fuera de `int` (`2147483648`) |
| Servicio por sockets | `CEV-29`: reinicio del servidor sobre la misma BD; `CEV-30`: propiedades en blanco | `AVL-V11`: puertos `1` y `65535` | `CEI-32`: `ERROR` con y sin detalle; `CEI-33`: respuesta mal formada; `CEI-34`: servidor que no responde | `AVL-I8`: puertos `0`, `65536`, `-1`; `CEI-35`: puerto no numérico |
| Cliente (clase de control y mensajes) | — | — | `CEI-27`: `CAMPO_NO_VALIDO` sin campo; `CEI-28`: `RESPUESTA_NO_VALIDA`; `CEI-29`: `SIN_CONEXION` (FA-08); `CEI-30`: campo nombrado, nulo o desconocido; `CEI-31`: cualquier código de error | — |

### 1.3 Reglas de negocio y flujos alternativos cubiertos
- **RN-01** (mismas reglas en cliente y servidor, en el orden nombre, tipo y dirección, antes de la BD): casos de validación de A y orden de los campos frente a la BD; el orden en las operaciones de sockets queda como observación (4.4).
- **RN-02** (nombre único sin distinguir mayúsculas): `CEI-15`, `CEI-16`, `CEI-17`.
- **RN-03** (no se borran; desactivados no se usan ni se prueban): `CEV-24`, `CEI-19`.
- **RN-04** (cambia tipo o dirección → SIN_PROBAR): `CEV-21`, `CEV-22`, `CEV-23`.
- **RN-05** (solo activos; resultado y fecha al minuto): `CEV-25`, `AVL-V10`.
- **RN-06** (que el sistema externo falle no es un error): `CEI-14`, `CEI-20`, `CEI-21`, `CEV-26`.
- **RN-07** (adaptador por tipo; simulado, responde salvo `.invalid`): grupo C.
- **FA-01 a FA-03**: datos obligatorios, no válidos y nombre repetido. **FA-05**: `CEI-18`. **FA-06**: `CEI-19`. **FA-07**: `CEI-14`, `CEI-20`. **FA-08**: `CEI-29`. *(FA-04, sin sistema elegido, ya está en `CP-CU20-75` a `77`.)*

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y **aislamiento individual** de cada clase/límite inválido y regla de negocio, combinándolos con valores válidos nominales en el resto de parámetros. Cuando varias variantes de **una misma clase** se comprueban en un solo caso (por ejemplo, tres escrituras de un booleano no válido), se prueban como aserciones de un mismo método, una por variante, y el caso se indica con «variantes».

### 2.1 Validación de los datos (nombre, tipo y dirección)
*Módulo `comun` · clase de test `ValidadorSistemaExternoPruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-79` | validarDatos | — | HCE · «Historia clínica» · `https://hce.hospital.example:8443/fhir?v=4#r` | CEV-1, CEV-3, CEV-6 | sin error |
| `CP-CU20-80` | validarDatos | — | ADMISION · «A» (1 carácter) · `mllp://10.0.0.5:2575` (IPv4) | AVL-V1, CEV-4, CEV-7 | sin error |
| `CP-CU20-81` | validarDatos | — | RIS_PACS · nombre de 100 caracteres · `dicom://[::1]:104` (IPv6) | AVL-V2, CEV-5, CEV-7 | sin error |
| `CP-CU20-82` | validarDatos | — | HCE · 100 caracteres con espacios y tabuladores en los extremos · dirección de 255 caracteres con espacios en los extremos | AVL-V3, AVL-V4, AVL-V5 | sin error (los extremos no cuentan) |
| `CP-CU20-83` | validarDatos | — | ADMISION · `PACS; norte \ Ñandú` · `HTTPS://Admision.Example` (esquema en mayúsculas) | CEV-2, CEV-8 | sin error |
| `CP-CU20-84` | validarDatos | — | RIS_PACS · «x» · `http://localhost` (sin puerto ni ruta) | CEV-5, CEV-7 | sin error |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-85` | validarNombre | — | nombre = `\t \n` (solo tabulador, espacio y salto de línea); resto nominal | CEI-1 | `CAMPO_OBLIGATORIO` · `nombre` |
| `CP-CU20-86` | validarNombre | — | nombre = 101 veces «ñ»; resto nominal | AVL-I1 | `CAMPO_NO_VALIDO` · `nombre` |
| `CP-CU20-87` | validarDireccion | tipo HCE | `https://hce.example:abc/` (puerto no numérico) | CEI-7 | `CAMPO_NO_VALIDO` · `direccion` |
| `CP-CU20-88` | validarDireccion | tipo HCE | `https://hce_1.example/x` (guion bajo en el servidor) | CEI-7 | `CAMPO_NO_VALIDO` · `direccion` |
| `CP-CU20-89` | validarDireccion | tipo HCE | `https:/hce.example` (una sola barra) | CEI-5 | `CAMPO_NO_VALIDO` · `direccion` |
| `CP-CU20-90` | validarDireccion | tipo HCE | `//hce.example` (sin esquema) | CEI-5 | `CAMPO_NO_VALIDO` · `direccion` |
| `CP-CU20-91` | validarDireccion | tipo HCE | `https://hce.example/a<TAB>b` (tabulador interior) | CEI-6 | `CAMPO_NO_VALIDO` · `direccion` |
| `CP-CU20-92` a `95` | validarDireccion | tipo/esquema no admitido | HCE con `mllp`, `dicom` y `ftp`; ADMISION con `dicom` y `ftp`; RIS_PACS con `mllp` y `ftp` (una aserción cada combinación) | CEI-8 | `CAMPO_NO_VALIDO` · `direccion` (7 combinaciones) |

### 2.2 Protocolo de sockets: mensajes y su lectura
*Módulo `comun` · clase de test `ProtocoloIntegracionPruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-96` | camposSistema ↔ sistemaDesdeCampos | — | HCE · activo · SIN_PROBAR · sin fecha | CEV-9, CEV-12 | ida y vuelta idéntica; la fecha va vacía |
| `CP-CU20-97` | camposSistema ↔ sistemaDesdeCampos | — | ADMISION · inactivo · CORRECTA · `2026-01-05T00:00` | CEV-10, AVL-V6 | texto `2026-01-05T00:00` (con ceros) e ida y vuelta idéntica |
| `CP-CU20-98` | camposSistema ↔ sistemaDesdeCampos | — | RIS_PACS · FALLIDA · `2026-12-31T23:59` · nombre `Ñandú; \ x` con salto de línea | CEV-11, AVL-V7, CEV-13 | los `;`, `\` y saltos de línea se escapan y se recuperan |
| `CP-CU20-99` | respuestaSistemas / sistemasDesdeCampos | — | lista vacía y lista de 3 sistemas | CEV-14, AVL-V8 | `OK;0` → lista vacía; 3 sistemas en el mismo orden |
| `CP-CU20-100` | respuestaPrueba / pruebaDesdeCampos | — | mensaje `Responde; "ok" \ fin`, mensaje vacío y mensaje nulo | CEV-15 | ida y vuelta; nulo → cadena vacía |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-101` | sistemasDesdeCampos | — | `n = 2` con un solo sistema (faltan campos) | CEI-9 | `IllegalArgumentException` |
| `CP-CU20-102` | sistemasDesdeCampos | — | `n = -1` y `n = x` | CEI-9 | `IllegalArgumentException` (2 variantes) |
| `CP-CU20-103` | sistemasDesdeCampos | — | `n = Integer.MAX_VALUE` con 7 campos | AVL-I3 | `IllegalArgumentException`, sin desbordar la aritmética |
| `CP-CU20-104` | sistemasDesdeCampos | — | `n = 1` con 8 campos (sobra uno) | CEI-9 | `IllegalArgumentException` |
| `CP-CU20-105` | sistemaDesdeCampos | — | fecha con segundos `2026-12-14T10:15:30` | CEI-10 | `IllegalArgumentException` |
| `CP-CU20-106` | sistemaDesdeCampos | — | fecha inexistente `2026-02-30T10:00` | CEI-10 | `IllegalArgumentException` (lectura estricta) |
| `CP-CU20-107` | sistemaDesdeCampos | — | hora `2026-12-14T24:00` | AVL-I4 | `IllegalArgumentException` |
| `CP-CU20-108` | sistemaDesdeCampos | — | fecha con formato de pantalla `14/12/2026 10:00` | CEI-10 | `IllegalArgumentException` |
| `CP-CU20-109` | sistemaDesdeCampos | — | tipo `hce` (minúsculas) y tipo `FTP` | CEI-3 | `IllegalArgumentException` (2 variantes) |
| `CP-CU20-110` | sistemaDesdeCampos | — | estado de conexión `OK` | CEI-11 | `IllegalArgumentException` |
| `CP-CU20-111` | sistemaDesdeCampos | — | activo = `TRUE`, `1` y vacío | CEI-12 | `IllegalArgumentException` (3 variantes) |
| `CP-CU20-112` | sistemaDesdeCampos | — | id vacío y id `x` | CEI-13 | `IllegalArgumentException` (2 variantes) |
| `CP-CU20-113` | sistemaDesdeCampos / pruebaDesdeCampos | — | sistema con 6 y con 8 campos; prueba con 7 campos (falta el mensaje) | CEI-9 | `IllegalArgumentException` (3 variantes) |
| `CP-CU20-114` | Respuesta.leer | — | `ERROR;SISTEMA_EXTERNO_NO_ENCONTRADO`, `…_DUPLICADO` y `…_INACTIVO` | CEV-16 | los tres códigos nuevos se reconocen (3 variantes) |

### 2.3 Sistema externo simulado y adaptadores (RN-06, RN-07)
*Módulo `servidor` · clase de test `AdaptadorSimuladoPruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-115` | comprobarConexion | adaptador HCE | `https://10.0.0.5/x` (IPv4), `https://[::1]:8443/x` (IPv6) y `http://localhost` | CEV-17 | `correcta = true`; el mensaje cita el estándar y el servidor |
| `CP-CU20-116` | comprobarConexion | adaptador RIS_PACS | `https://x-invalid.example`, `https://invalid.example` y `https://a.invalid.example` («invalid» dentro del nombre, no como final) | AVL-V9 | `correcta = true` (3 variantes) |
| `CP-CU20-117` | comprobarConexion | adaptador HCE | `https://ok.example/pacs.invalid` (solo en la ruta) | CEV-18 | `correcta = true` |
| `CP-CU20-118` | comprobarConexion | adaptador HCE | `https://pacs.invalid@ok.example/` (en las credenciales; el servidor es `ok.example`) | CEV-18 | `correcta = true` |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-119` | comprobarConexion | adaptador RIS_PACS | `https://a.b.c.invalid`, `dicom://pacs.invalid:104` (con puerto) y `https://pacs.invalid/fhir?x=1` (con ruta y consulta) | CEI-14 | `correcta = false` |
| `CP-CU20-120` | comprobarConexion | adaptador HCE | `https://ok.example@pacs.invalid/` (el servidor real es `pacs.invalid`) | CEI-14 | `correcta = false` |

### 2.4 Servicio: altas, modificaciones, estado y prueba de conexión (con H2)
*Módulo `servidor` · clase de test `IntegracionServicePruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-123` | crearSistema | BD de ejemplo | nombre de 100 caracteres, HCE, dirección de 255 caracteres | AVL-V2, AVL-V4 | se guarda y se lee igual (caben en `VARCHAR(100)` y `VARCHAR(255)`) |
| `CP-CU20-124` | crearSistema | BD de ejemplo | «Z» (1 carácter), ADMISION, `mllp://z.example` | AVL-V1, CEV-4 | activo, SIN_PROBAR, sin fecha |
| `CP-CU20-125` | crearSistema | BD de ejemplo | `Ñandú; \ x`, RIS_PACS, `dicom://p.example` | CEV-2 | se guarda y se lee igual |
| `CP-CU20-126` | crearSistema | BD de ejemplo | «Admision» (sin tilde; existe «Admisión») | CEV-19 | no es duplicado: se crea |
| `CP-CU20-132` | modificarSistema | sistema 2 (CORRECTA, 01/12 10:00) | mismos datos, sin ningún cambio | CEV-21 | conserva CORRECTA y la fecha (también en la BD) |
| `CP-CU20-133` | modificarSistema | sistema 2 (CORRECTA) | misma dirección con espacios en los extremos | AVL-V5 | no cuenta como cambio: conserva CORRECTA y la fecha |
| `CP-CU20-134` | modificarSistema | sistema probado (HCE) | solo cambia el tipo (HCE→ADMISION, misma dirección `https`) | CEV-22 (RN-04) | SIN_PROBAR y sin fecha |
| `CP-CU20-135` | modificarSistema | sistema probado (HCE) | solo cambia la dirección | CEV-22 (RN-04) | SIN_PROBAR y sin fecha |
| `CP-CU20-136` | modificarSistema | sistema 3 (FALLIDA y desactivado) | cambia la dirección | CEV-22, CEV-23 | SIN_PROBAR, sin fecha, sigue desactivado |
| `CP-CU20-137` | modificarSistema | sistema 3 (FALLIDA y desactivado) | solo cambia el nombre | CEV-23 | se puede; conserva FALLIDA, la fecha y sigue desactivado |
| `CP-CU20-140` | cambiarEstado | sistema 2 (CORRECTA) | desactivar, comprobar, reactivar y comprobar | CEV-24 | conserva el resultado y la fecha de la última prueba en los dos cambios |
| `CP-CU20-141` | cambiarEstado + probarConexion | sistema 1 activo | desactivar → probar → activar → probar | CEV-24, CEI-19 | `SISTEMA_EXTERNO_INACTIVO` y después CORRECTA |
| `CP-CU20-142` | probarConexion | reloj `23:59:59.999` | sistema 1 | AVL-V10 | fecha `23:59` (trunca, no redondea al minuto siguiente) |
| `CP-CU20-143` | probarConexion | reloj `00:00:00` | sistema 1 | AVL-V10 | fecha `00:00` exacta |
| `CP-CU20-144` | probarConexion ×2 | adaptador que primero falla y luego responde | dos pruebas seguidas a distinta hora | CEV-25 | la última sustituye resultado y fecha (FALLIDA → CORRECTA) |
| `CP-CU20-145` | probarConexion | sistema 1 | probar | CEV-25 | no cambia nombre, tipo, dirección ni activo (en la BD) |
| `CP-CU20-146` | probarConexion | adaptador que devuelve detalle nulo | sistema 1 | CEV-26 (RN-06) | CORRECTA guardada, sin excepción |
| `CP-CU20-149` | datos de 02_datos.sql | esquema + datos reales | listar y probar los 4 sistemas de ejemplo | CEV-27 | 4 sistemas válidos según `ValidadorSistemaExterno`, nombres únicos; los 3 activos responden; «PACS antiguo» (desactivado) da INACTIVO y, al activarlo, FALLIDA |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-127` | crearSistema | existe «Admisión» | «ADMISIÓN» | CEI-15 | `SISTEMA_EXTERNO_DUPLICADO` |
| `CP-CU20-128` | crearSistema | existe «Admisión» | «  Admisión  » (espacios en los extremos) | CEI-15 | `SISTEMA_EXTERNO_DUPLICADO` |
| `CP-CU20-129` | crearSistema | existe «PACS antiguo» (desactivado) | «pacs antiguo» | CEI-16 | `SISTEMA_EXTERNO_DUPLICADO` (los desactivados también cuentan) |
| `CP-CU20-130` | crearSistema | otra alta del mismo nombre justo antes (DAO que dice «libre») | nombre ya guardado | CEI-17 | `SISTEMA_EXTERNO_DUPLICADO` (lo da la restricción UNIQUE) |
| `CP-CU20-131` | crearSistema | existe «Admisión» | nombre repetido **y** dirección no válida | RN-01 | `CAMPO_NO_VALIDO` · `direccion` (los campos van antes que la BD) |
| `CP-CU20-138` | modificarSistema | id 99 no existe | datos no válidos (dirección `ftp://x`) | RN-01 | `CAMPO_NO_VALIDO` (los campos van antes que la existencia) |
| `CP-CU20-139` | modificarSistema | id 99 no existe | nombre de otro sistema, datos válidos | CEI-18 | `SISTEMA_EXTERNO_NO_ENCONTRADO` (la existencia va antes que el duplicado) |
| `CP-CU20-147` | probarConexion | adaptador que lanza `RuntimeException` sin mensaje | sistema 1 | CEI-20 (RN-06) | FALLIDA guardada; mensaje no nulo |
| `CP-CU20-148` | probarConexion | dirección guardada sin esquema (`hce.example`, escrita directamente en la BD) | sistema con ese dato | CEI-21 (RN-06) | FALLIDA, sin excepción hacia el cliente |

### 2.5 Operaciones de sockets con el servicio real (H2)
*Módulo `servidor` · clase de test `OperacionesIntegracionPruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-150` | CREAR_SISTEMA_EXTERNO + LISTAR | BD de ejemplo | nombre `PACS; norte \\ x` (con `;` y `\` escapados) | CEV-2, CEV-13 | `OK;…`; al listar vuelve idéntico |
| `CP-CU20-151` | CREAR_SISTEMA_EXTERNO | BD de ejemplo | tipo ` HCE ` (con espacios) | CEV-3 | `OK;…;HCE;…` |
| `CP-CU20-152` | CAMBIAR_ESTADO_SISTEMA_EXTERNO | sistema 1 | activo ` false ` (con espacios) | CEV-28 | `OK` con `activo = false` |
| `CP-CU20-163` | PROBAR_CONEXION_SISTEMA_EXTERNO | sistema desactivado y luego activado con dirección `.invalid` | id | CEI-14 (FA-07) | `OK;…;FALLIDA;…`, nunca `ERROR` |
| `CP-CU20-164` | PROBAR_CONEXION_SISTEMA_EXTERNO | adaptador sin detalle | id | CEV-26 | `OK`; el último campo va vacío y se lee con `pruebaDesdeCampos` (mensaje «») |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-153` | CREAR_SISTEMA_EXTERNO | — | tipo `hce` (minúsculas) y tipo `RIS/PACS` | CEI-3 | `ERROR;CAMPO_NO_VALIDO;tipo` (2 variantes) |
| `CP-CU20-154` | MODIFICAR / CAMBIAR_ESTADO / PROBAR | — | id `abc` en cada operación | CEI-22 | `ERROR;CAMPO_NO_VALIDO;idSistema` (3 variantes) |
| `CP-CU20-155` | CAMBIAR_ESTADO_SISTEMA_EXTERNO | — | id `2147483648` (fuera de `int`) | AVL-I6 | `ERROR;CAMPO_NO_VALIDO;idSistema` |
| `CP-CU20-156` | PROBAR_CONEXION_SISTEMA_EXTERNO | — | id `-1` | AVL-I7 | `ERROR;SISTEMA_EXTERNO_NO_ENCONTRADO` |
| `CP-CU20-157` | MODIFICAR / CAMBIAR_ESTADO / PROBAR | — | id vacío en cada operación | CEI-23 | `ERROR;CAMPO_OBLIGATORIO;idSistema` (3 variantes) |
| `CP-CU20-158` | CAMBIAR_ESTADO_SISTEMA_EXTERNO | sistema 1 | activo `TRUE` y activo `1` | CEI-24 | `ERROR;CAMPO_NO_VALIDO;activo` (2 variantes) |
| `CP-CU20-159` | CAMBIAR_ESTADO_SISTEMA_EXTERNO | sistema 1 | activo vacío | CEI-25 | `ERROR;CAMPO_OBLIGATORIO;activo` |
| `CP-CU20-160` | las 5 operaciones | — | `LISTAR` con 1 argumento, `CREAR` con 2, `MODIFICAR` con 3, `CAMBIAR_ESTADO` con 1, `PROBAR` con 0 | CEI-26 | `ERROR;PETICION_NO_VALIDA` (5 variantes) |

### 2.6 Servidor completo por sockets (H2)
*Módulo `servidor` · clase de test `ServidorIntegracionPruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-165` | alta + prueba + reinicio | dos arranques de `Servidor.crear` sobre la misma BD | alta, prueba de conexión, parar y arrancar | CEV-29 | el sistema, su CORRECTA y su fecha siguen ahí |
| `CP-CU20-166` | CREAR + LISTAR por socket real | — | nombre `Admisión Ñandú; \ ü` | CEV-2, CEV-13 | UTF-8 y escapes vuelven idénticos por el socket |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-167` | CREAR a la vez | dos clientes, mismo nombre, a la vez (2 hilos) | `PACS simultáneo` | CEI-17 | una respuesta `OK` y otra `SISTEMA_EXTERNO_DUPLICADO`; queda un solo sistema |

### 2.7 Clase de control del cliente
*Módulo `cliente` · clase de test `GestorIntegracionesClientePruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-168` | crear | servicio simulado | nombre y dirección con espacios en los extremos | AVL-V3, AVL-V5 | el servicio recibe los datos sin espacios; mensaje «Sistema externo dado de alta…» |
| `CP-CU20-169` | modificar | sistema FALLIDA | cambia solo el tipo | CEV-22 | mensaje con el aviso de volver a probar la conexión |
| `CP-CU20-170` | modificar | sistema CORRECTA | cambia solo el nombre | CEV-21 | «Sistema externo modificado.» sin aviso |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-171` | crear | — | tipo no elegido (`null`) | CEI-2 | no llama al servicio; campo `tipo`; «Falta el campo obligatorio «Tipo».» |
| `CP-CU20-172` | crear | — | dirección `ftp://x.example` con tipo HCE | CEI-8 | no llama al servicio; campo `direccion`; mensaje con lo esperado |
| `CP-CU20-173` | crear | — | nombre de 101 caracteres | AVL-I1 | no llama al servicio; campo `nombre` |
| `CP-CU20-174` | crear | el servidor responde `CAMPO_NO_VALIDO` sin campo | datos válidos | CEI-27 | sin campo marcado; mensaje genérico |
| `CP-CU20-175` | crear | el servidor responde `RESPUESTA_NO_VALIDA` | datos válidos | CEI-28 | mensaje de error general, sin campo y con `sinConexion = false` |
| `CP-CU20-176` | sistemas | el servicio lanza `SIN_CONEXION` | — | CEI-29 (FA-08) | `sinConexion = true`, sin campo |

### 2.8 Formatos y mensajes del cliente
*Módulo `cliente` · clase de test `FormatosYMensajesIntegracionPruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-177` | FormatosIntegracion.ultimaPrueba | — | `2026-01-01T00:00`, `2026-12-31T23:59` y `2026-03-05T09:05` | AVL-V6, AVL-V7 | `01/01/2026 00:00`, `31/12/2026 23:59`, `05/03/2026 09:05` |
| `CP-CU20-178` | FormatosIntegracion.ejemploDireccion | — | los tres tipos y `null` | CEV-6 | cada ejemplo supera `ValidadorSistemaExterno` para su tipo |
| `CP-CU20-179` | MensajesIntegracion.resultadoPrueba | — | detalle nulo, en blanco y con texto (correcta y fallida) | CEV-26 | «Conexión correcta.» / «La conexión ha fallado.» con el detalle solo si lo hay |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-180` | MensajesIntegracion.mensaje | — | `CAMPO_OBLIGATORIO` y `CAMPO_NO_VALIDO` con cada uno de los 5 campos, con `null` y con un campo desconocido | CEI-30 | nombra la etiqueta del campo; sin campo, mensaje genérico (12 casos agrupados) |
| `CP-CU20-181` | MensajesIntegracion.mensaje | — | todos los valores de `CodigoError` | CEI-31 | ningún mensaje es nulo ni vacío |

### 2.9 Servicio en memoria (modo sin servidor): mismas reglas que el servidor
*Módulo `cliente` · clase de test `ServicioIntegracionEnMemoriaPruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-182` | crear | existe «Admisión del hospital» | «Admision del hospital» (sin tilde) | CEV-19 | se crea |
| `CP-CU20-183` | modificar | sistema probado | misma dirección con espacios en los extremos / solo cambia el tipo | AVL-V5, CEV-22 | conserva la prueba / queda SIN_PROBAR (2 variantes) |
| `CP-CU20-184` | modificar | sistema desactivado | solo el nombre | CEV-23 | se puede; sigue desactivado |
| `CP-CU20-185` | cambiarEstado + probarConexion | sistema probado | desactivar y reactivar; probar el desactivado | CEV-24, CEI-19 | conserva resultado y fecha; `SISTEMA_EXTERNO_INACTIVO` |
| `CP-CU20-186` | probarConexion | reloj `23:59:59.999` y `00:00:00` | sistema activo | AVL-V10 | fechas `23:59` y `00:00` (2 variantes) |
| `CP-CU20-187` | probarConexion | — | `.invalid` solo en la ruta o en las credenciales | CEV-18 | CORRECTA (2 variantes) |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-188` | crear | — | nombre vacío; 101 caracteres; tipo nulo; dirección vacía; `ftp://`; espacio interior (uno por caso) | CEI-1, AVL-I1, CEI-2, CEI-4, CEI-8, CEI-6 | mismo código y campo que el servidor (6 variantes) |
| `CP-CU20-189` | crear | — | «ADMISIÓN DEL HOSPITAL» y «  PACS antiguo  » (uno desactivado) | CEI-15, CEI-16 | `SISTEMA_EXTERNO_DUPLICADO` (2 variantes) |
| `CP-CU20-190` | modificar / cambiarEstado / probarConexion | id 99 | — | CEI-18 | `SISTEMA_EXTERNO_NO_ENCONTRADO` (3 variantes) |
| `CP-CU20-191` | probarConexion | — | `.invalid` con puerto y con ruta | CEI-14 | FALLIDA (2 variantes) |

### 2.10 Servicio por sockets y fábrica
*Módulo `cliente` · clase de test `ServicioIntegracionSocketPruebasCU20Test · FabricaServicioIntegracionPruebasCU20Test`*

**Casos válidos (Each Use)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-193` | crear | servidor simulado | nombre `PACS; norte \ ñ` | CEV-2, CEV-13 | la línea enviada va escapada y en UTF-8 |
| `CP-CU20-194` | sistemas | servidor simulado | `OK;0` y lista de 2 | CEV-14 | lista vacía; 2 sistemas |
| `CP-CU20-195` | FabricaServicioIntegracion.crear | — | puertos `1` y `65535`; modo ` memoria ` y host/puerto en blanco | AVL-V11, CEV-30 | servicio por sockets con ese puerto; memoria; valores por defecto (4 variantes) |

**Casos inválidos y de excepción (aislados)**

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / Límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-196` | crear | — | respuesta `ERROR;SISTEMA_EXTERNO_INACTIVO` sin detalle y `ERROR;CAMPO_NO_VALIDO;direccion` | CEI-32 | excepción con código y detalle nulo / `direccion` (2 variantes) |
| `CP-CU20-197` | crear | — | línea vacía; `OK` sin datos; `ERROR;NO_EXISTE` | CEI-33 | `RESPUESTA_NO_VALIDA` (3 variantes) |
| `CP-CU20-198` | sistemas | el servidor acepta y no responde (tiempo de espera 200 ms) | — | CEI-34 | `SIN_CONEXION`, sin quedarse colgado |
| `CP-CU20-199` | FabricaServicioIntegracion.crear | — | puertos `0`, `65536`, `-1`, `abc` y `8080.5` | AVL-I8, CEI-35 | `IllegalArgumentException` (5 variantes) |

### 2.11 Resumen

Total: **116 casos escritos**, de `CP-CU20-79` a `CP-CU20-199`, en 11 clases de test nuevas (2 en `comun`, 4 en `servidor` y 5 en `cliente`) y 113 métodos JUnit (los casos con varias variantes de una misma clase, como `CP-CU20-92` a `95`, son un solo método).

**Cinco identificadores se reservan y no se escriben** (`CP-CU20-121`, `CP-CU20-122`, `CP-CU20-161`, `CP-CU20-162`, `CP-CU20-192`): son los casos «posible defecto» del diseño (orden de validación en las operaciones de sockets y dominio `.invalid` exacto). Se decidió con el responsable dejarlos como observación y no como tests que fallan, porque corregirlo es código del autor (`DEC-052`). Están descritos en el apartado 4.4.

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 | Archivo en repositorio |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU20-79` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp79HceConDireccionCompleta()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-80` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp80NombreDeUnCaracterYMllpConIpv4()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-81` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp81NombreDeCienCaracteresYDicomConIpv6()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-82` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp82LongitudesMaximasSinContarLosExtremos()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-83` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp83NombreConSeparadoresYEsquemaEnMayusculas()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-84` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp84DireccionSinPuertoNiRuta()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-85` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp85NombreSoloConBlancos()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-86` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp86NombreDeCientoUnCaracteres()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-87` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp87PuertoNoNumerico()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-88` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp88GuionBajoEnElServidor()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-89` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp89UnaSolaBarra()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-90` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp90SinEsquema()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-91` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp91TabuladorInterior()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-92` a `95` | `comun` | `ValidadorSistemaExternoPruebasCU20Test` | `cp92a95EsquemaNoAdmitidoPorElTipo()` | [`ValidadorSistemaExternoPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/dominio/ValidadorSistemaExternoPruebasCU20Test.java) |
| `CP-CU20-96` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp96HceSinProbarSinFecha()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-97` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp97FechaEnLaMedianoche()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-98` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp98NombreConSeparadoresYFechaAlFinalDelDia()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-99` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp99ListaVaciaYDeTres()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-100` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp100MensajeDeLaPrueba()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-101` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp101FaltanCampos()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-102` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp102NumeroDeSistemasNoValido()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-103` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp103NumeroDeSistemasEnElMaximoDeInt()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-104` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp104SobranCampos()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-105` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp105FechaConSegundos()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-106` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp106FechaInexistente()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-107` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp107HoraVeinticuatro()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-108` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp108FechaConFormatoDePantalla()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-109` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp109TipoNoValido()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-110` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp110EstadoNoValido()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-111` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp111ActivoNoValido()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-112` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp112IdNoValido()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-113` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp113NumeroDeCamposIncorrecto()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-114` | `comun` | `ProtocoloIntegracionPruebasCU20Test` | `cp114CodigosDeError()` | [`ProtocoloIntegracionPruebasCU20Test.java`](comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloIntegracionPruebasCU20Test.java) |
| `CP-CU20-115` | `servidor` | `AdaptadorSimuladoPruebasCU20Test` | `cp115ServidoresQueResponden()` | [`AdaptadorSimuladoPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/AdaptadorSimuladoPruebasCU20Test.java) |
| `CP-CU20-116` | `servidor` | `AdaptadorSimuladoPruebasCU20Test` | `cp116InvalidDentroDelNombre()` | [`AdaptadorSimuladoPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/AdaptadorSimuladoPruebasCU20Test.java) |
| `CP-CU20-117` | `servidor` | `AdaptadorSimuladoPruebasCU20Test` | `cp117InvalidSoloEnLaRuta()` | [`AdaptadorSimuladoPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/AdaptadorSimuladoPruebasCU20Test.java) |
| `CP-CU20-118` | `servidor` | `AdaptadorSimuladoPruebasCU20Test` | `cp118InvalidEnLasCredenciales()` | [`AdaptadorSimuladoPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/AdaptadorSimuladoPruebasCU20Test.java) |
| `CP-CU20-119` | `servidor` | `AdaptadorSimuladoPruebasCU20Test` | `cp119InvalidConPuertoYRuta()` | [`AdaptadorSimuladoPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/AdaptadorSimuladoPruebasCU20Test.java) |
| `CP-CU20-120` | `servidor` | `AdaptadorSimuladoPruebasCU20Test` | `cp120InvalidComoServidorTrasLasCredenciales()` | [`AdaptadorSimuladoPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/AdaptadorSimuladoPruebasCU20Test.java) |
| `CP-CU20-123` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp123LongitudesMaximasEnLaBaseDeDatos()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-124` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp124NombreDeUnCaracter()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-125` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp125NombreConSeparadores()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-126` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp126NombreSinTilde()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-127` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp127DuplicadoEnMayusculas()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-128` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp128DuplicadoConEspacios()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-129` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp129DuplicadoConUnSistemaDesactivado()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-130` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp130DuplicadoPorLaRestriccionUnique()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-131` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp131LosCamposVanAntesQueElDuplicado()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-132` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp132ModificarSinCambios()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-133` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp133DireccionConEspacios()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-134` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp134SoloCambiaElTipo()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-135` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp135SoloCambiaLaDireccion()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-136` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp136CambiaLaDireccionDeUnSistemaDesactivado()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-137` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp137SoloCambiaElNombreDeUnSistemaDesactivado()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-138` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp138LosCamposVanAntesQueLaExistencia()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-139` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp139LaExistenciaVaAntesQueElDuplicado()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-140` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp140CambiarElEstadoConservaLaPrueba()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-141` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp141ProbarSoloCuandoEstaActivo()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-142` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp142FechaTruncadaAlFinalDelMinuto()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-143` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp143FechaEnLaMedianoche()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-144` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp144LaUltimaPruebaSustituyeALaAnterior()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-145` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp145ProbarSoloCambiaLaPrueba()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-146` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp146DetalleNulo()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-147` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp147ExcepcionSinMensaje()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-148` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp148DireccionGuardadaSinEsquema()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-149` | `servidor` | `IntegracionServicePruebasCU20Test` | `cp149DatosDeEjemploDelScript()` | [`IntegracionServicePruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/integracion/IntegracionServicePruebasCU20Test.java) |
| `CP-CU20-150` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp150NombreConSeparadoresPorElProtocolo()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-151` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp151TipoConEspacios()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-152` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp152ActivoConEspacios()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-153` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp153TipoNoValido()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-154` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp154IdNoNumerico()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-155` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp155IdFueraDeInt()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-156` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp156IdNegativo()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-157` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp157IdVacio()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-158` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp158ActivoNoValido()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-159` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp159ActivoVacio()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-160` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp160NumeroDeArgumentosIncorrecto()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-163` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp163UnaPruebaFallidaNoEsUnError()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-164` | `servidor` | `OperacionesIntegracionPruebasCU20Test` | `cp164PruebaSinDetalle()` | [`OperacionesIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesIntegracionPruebasCU20Test.java) |
| `CP-CU20-165` | `servidor` | `ServidorIntegracionPruebasCU20Test` | `cp165ElSistemaYSuPruebaSobrevivenAlReinicio()` | [`ServidorIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorIntegracionPruebasCU20Test.java) |
| `CP-CU20-166` | `servidor` | `ServidorIntegracionPruebasCU20Test` | `cp166Utf8YEscapesPorElSocket()` | [`ServidorIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorIntegracionPruebasCU20Test.java) |
| `CP-CU20-167` | `servidor` | `ServidorIntegracionPruebasCU20Test` | `cp167DosAltasSimultaneasDelMismoNombre()` | [`ServidorIntegracionPruebasCU20Test.java`](servidor/src/test/java/es/uclm/esi/iso2/servidor/ServidorIntegracionPruebasCU20Test.java) |
| `CP-CU20-168` | `cliente` | `GestorIntegracionesClientePruebasCU20Test` | `cp168CrearSinLosEspaciosDeLosExtremos()` | [`GestorIntegracionesClientePruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorIntegracionesClientePruebasCU20Test.java) |
| `CP-CU20-169` | `cliente` | `GestorIntegracionesClientePruebasCU20Test` | `cp169ModificarElTipoAvisaDeVolverAProbar()` | [`GestorIntegracionesClientePruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorIntegracionesClientePruebasCU20Test.java) |
| `CP-CU20-170` | `cliente` | `GestorIntegracionesClientePruebasCU20Test` | `cp170ModificarElNombreNoAvisa()` | [`GestorIntegracionesClientePruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorIntegracionesClientePruebasCU20Test.java) |
| `CP-CU20-171` | `cliente` | `GestorIntegracionesClientePruebasCU20Test` | `cp171CrearSinTipo()` | [`GestorIntegracionesClientePruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorIntegracionesClientePruebasCU20Test.java) |
| `CP-CU20-172` | `cliente` | `GestorIntegracionesClientePruebasCU20Test` | `cp172CrearConEsquemaQueElTipoNoAdmite()` | [`GestorIntegracionesClientePruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorIntegracionesClientePruebasCU20Test.java) |
| `CP-CU20-173` | `cliente` | `GestorIntegracionesClientePruebasCU20Test` | `cp173CrearConNombreDemasiadoLargo()` | [`GestorIntegracionesClientePruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorIntegracionesClientePruebasCU20Test.java) |
| `CP-CU20-174` | `cliente` | `GestorIntegracionesClientePruebasCU20Test` | `cp174CampoNoValidoSinCampo()` | [`GestorIntegracionesClientePruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorIntegracionesClientePruebasCU20Test.java) |
| `CP-CU20-175` | `cliente` | `GestorIntegracionesClientePruebasCU20Test` | `cp175RespuestaNoValida()` | [`GestorIntegracionesClientePruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorIntegracionesClientePruebasCU20Test.java) |
| `CP-CU20-176` | `cliente` | `GestorIntegracionesClientePruebasCU20Test` | `cp176ListarSinConexion()` | [`GestorIntegracionesClientePruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorIntegracionesClientePruebasCU20Test.java) |
| `CP-CU20-177` | `cliente` | `FormatosYMensajesIntegracionPruebasCU20Test` | `cp177FechasEnLosExtremos()` | [`FormatosYMensajesIntegracionPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesIntegracionPruebasCU20Test.java) |
| `CP-CU20-178` | `cliente` | `FormatosYMensajesIntegracionPruebasCU20Test` | `cp178LosEjemplosCumplenLasReglas()` | [`FormatosYMensajesIntegracionPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesIntegracionPruebasCU20Test.java) |
| `CP-CU20-179` | `cliente` | `FormatosYMensajesIntegracionPruebasCU20Test` | `cp179ResultadoDeLaPrueba()` | [`FormatosYMensajesIntegracionPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesIntegracionPruebasCU20Test.java) |
| `CP-CU20-180` | `cliente` | `FormatosYMensajesIntegracionPruebasCU20Test` | `cp180MensajesPorCampo()` | [`FormatosYMensajesIntegracionPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesIntegracionPruebasCU20Test.java) |
| `CP-CU20-181` | `cliente` | `FormatosYMensajesIntegracionPruebasCU20Test` | `cp181TodosLosCodigosTienenMensaje()` | [`FormatosYMensajesIntegracionPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/FormatosYMensajesIntegracionPruebasCU20Test.java) |
| `CP-CU20-182` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp182NombreSinTilde()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-183` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp183SinCambioYCambioDeTipo()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-184` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp184ModificarUnSistemaDesactivado()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-185` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp185CambiarElEstadoConservaLaPrueba()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-186` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp186FechaTruncadaALosMinutos()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-187` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp187InvalidFueraDelServidor()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-188` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp188CrearConDatosNoValidos()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-189` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp189NombresRepetidos()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-190` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp190IdQueNoExiste()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-191` | `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | `cp191InvalidConPuertoYConRuta()` | [`ServicioIntegracionEnMemoriaPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionEnMemoriaPruebasCU20Test.java) |
| `CP-CU20-193` | `cliente` | `ServicioIntegracionSocketPruebasCU20Test` | `cp193NombreEscapadoYEnUtf8()` | [`ServicioIntegracionSocketPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionSocketPruebasCU20Test.java) |
| `CP-CU20-194` | `cliente` | `ServicioIntegracionSocketPruebasCU20Test` | `cp194ListaVaciaYListaDeDos()` | [`ServicioIntegracionSocketPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionSocketPruebasCU20Test.java) |
| `CP-CU20-195` | `cliente` | `FabricaServicioIntegracionPruebasCU20Test` | `cp195ValoresValidosYLimites()` | [`FabricaServicioIntegracionPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioIntegracionPruebasCU20Test.java) |
| `CP-CU20-196` | `cliente` | `ServicioIntegracionSocketPruebasCU20Test` | `cp196ErrorConYSinDetalle()` | [`ServicioIntegracionSocketPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionSocketPruebasCU20Test.java) |
| `CP-CU20-197` | `cliente` | `ServicioIntegracionSocketPruebasCU20Test` | `cp197RespuestasMalFormadas()` | [`ServicioIntegracionSocketPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionSocketPruebasCU20Test.java) |
| `CP-CU20-198` | `cliente` | `ServicioIntegracionSocketPruebasCU20Test` | `cp198ServidorQueNoResponde()` | [`ServicioIntegracionSocketPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioIntegracionSocketPruebasCU20Test.java) |
| `CP-CU20-199` | `cliente` | `FabricaServicioIntegracionPruebasCU20Test` | `cp199PuertosNoValidos()` | [`FabricaServicioIntegracionPruebasCU20Test.java`](cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioIntegracionPruebasCU20Test.java) |

**113 métodos** para 116 casos. No se escriben `CP-CU20-121`, `122`, `161`, `162` ni `192` (apartado 4.4).

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles propios, en Java puro y sin dependencias nuevas (sin Mockito):** un servicio de integración que anota lo que recibe y falla con el código que se le indique (`ServicioAnotador`, en `GestorIntegracionesClientePruebasCU20Test`); un adaptador sin detalle (`AdaptadorSinDetalle`) y adaptadores anónimos que fallan, devuelven `null` o responden según la llamada; un `IntegracionDAO` anónimo cuyo `existeNombre` siempre dice «libre», para forzar la restricción `UNIQUE` (`CP-CU20-130`); y un servidor falso con `ServerSocket` que responde una línea fija, o no responde, para el servicio por sockets.
- **Base de datos:** H2 en memoria con el esquema de MySQL, reutilizando `BaseDatosIntegracion.nueva()` de Álvaro sin cambiarla. `CP-CU20-149` carga `01_esquema.sql` y `02_datos.sql` en una base propia.
- **Servidor completo:** `Servidor.crear(0, conexiones, imagenes)` con `@TempDir`, dos arranques sobre la misma base para la persistencia y dos hilos para las altas simultáneas.
- **Fixtures y determinismo:** `Clock.fixed(...)` en todos los tests con hora (incluidos `23:59:59.999` y `00:00:00`); nombres y direcciones nominales válidos en cada caso para aislar el valor que se prueba. Los límites de 100 y 255 caracteres se construyen con `repeat`.
- **Casos con varias variantes:** se escriben como varias aserciones dentro de un método, cada una con un mensaje que indica la variante, para que un fallo diga cuál es.
- **Exclusiones:** capa `es.uclm.esi.iso2.cliente.presentacion` fuera de la cobertura (`DEC-060`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn clean verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire)

Salida de `mvn clean verify` (ficheros `TEST-*PruebasCU20Test.xml` de Surefire).

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `ValidadorSistemaExternoPruebasCU20Test` | 14 | 14 | 0 | 0 | 0 | 0.138 |
| `comun` | `ProtocoloIntegracionPruebasCU20Test` | 19 | 19 | 0 | 0 | 0 | 0.113 |
| `servidor` | `AdaptadorSimuladoPruebasCU20Test` | 6 | 6 | 0 | 0 | 0 | 0.002 |
| `servidor` | `IntegracionServicePruebasCU20Test` | 27 | 27 | 0 | 0 | 0 | 0.193 |
| `servidor` | `OperacionesIntegracionPruebasCU20Test` | 13 | 13 | 0 | 0 | 0 | 0.241 |
| `servidor` | `ServidorIntegracionPruebasCU20Test` | 3 | 3 | 0 | 0 | 0 | 0.083 |
| `cliente` | `FormatosYMensajesIntegracionPruebasCU20Test` | 5 | 5 | 0 | 0 | 0 | 0.078 |
| `cliente` | `GestorIntegracionesClientePruebasCU20Test` | 9 | 9 | 0 | 0 | 0 | 0.056 |
| `cliente` | `FabricaServicioIntegracionPruebasCU20Test` | 2 | 2 | 0 | 0 | 0 | 0.013 |
| `cliente` | `ServicioIntegracionEnMemoriaPruebasCU20Test` | 10 | 10 | 0 | 0 | 0 | 0.056 |
| `cliente` | `ServicioIntegracionSocketPruebasCU20Test` | 5 | 5 | 0 | 0 | 0 | 0.262 |
| **Total** | — | **113** | **113** | **0** | **0** | **0** | **1.235** |

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`).

Totales de cada módulo según `<modulo>/target/site/jacoco/jacoco.csv` tras `mvn clean verify` (todo el módulo, no solo las clases nuevas; la capa `presentacion` queda fuera, `DEC-060`).

| Módulo | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `1125 / 1271` | `88.5 %` | `93.1 %` | `93.1 %` | ✅ |
| `servidor` | `1616 / 1874` | `86.2 %` | `91.9 %` | `92.4 %` | ✅ |
| `cliente` | `2933 / 3064` | `95.7 %` | `98.8 %` | `98.8 %` | ✅ |

### 4.4 Defectos / No conformidades y observaciones

**Los 113 métodos (116 casos) pasan: ningún test se ha escrito para fallar.** Lo que sigue son observaciones sobre el código de Álvaro, sin corregir (`DEC-052`). Las dos primeras son los cinco casos reservados; las comprobé ejecutando el código y no tienen test porque dejarían `mvn verify` en rojo.

1. **Orden de las validaciones en las operaciones de sockets (RN-01), leve.** `CREAR_SISTEMA_EXTERNO; ;XYZ;https://x.example` responde `ERROR;CAMPO_NO_VALIDO;tipo` y `MODIFICAR_SISTEMA_EXTERNO;1; ;XYZ;https://x.example` también, cuando RN-01 pide validar en el orden nombre, tipo, dirección y por tanto `ERROR;CAMPO_OBLIGATORIO;nombre`. Causa: `OperacionesIntegracion` interpreta el tipo (`tipo(a.get(1))`) antes de llamar al servicio. Casos reservados: `CP-CU20-161` y `CP-CU20-162`. Solo ocurre con dos errores a la vez y el cliente real siempre envía un tipo válido.
2. **Dominio `.invalid` exacto (RN-07 y DEC-155), leve.** `AdaptadorSimulado` y `ServicioIntegracionEnMemoria` responden «correcta» para `https://invalid/x` y para `https://pacs.invalid./x`, que según RFC 6761 también son `.invalid`, porque comprueban `endsWith(".invalid")`. Casos reservados: `CP-CU20-121`, `CP-CU20-122` y `CP-CU20-192`.
3. **H2 y MySQL pueden no coincidir al comparar nombres con tilde.** `CP-CU20-126` y `CP-CU20-182` esperan que «Admision» (sin tilde) no sea duplicado de «Admisión», como ocurre en H2 y en el servicio en memoria. El esquema no fija ninguna colación, así que en MySQL 8 con la colación por defecto (`utf8mb4_0900_ai_ci`, que ignora tildes) se consideraría repetido. La especificación solo habla de mayúsculas (RN-02). Conviene decidir si las tildes cuentan y, si no, fijar la colación en `01_esquema.sql`.

**Cosas que no se prueban, por qué, y que quedan como observación:**
- **Orden de la lista con mayúsculas o tildes.** La especificación solo dice «ordenados por nombre»; el `ORDER BY` de H2 distingue mayúsculas y el de MySQL no, así que un test en H2 no demostraría nada sobre MySQL.
- **Puertos fuera de rango** (`https://x.example:99999`, `:0`): el validador los acepta y la especificación no los limita.
- **Texto del fallo con una dirección guardada que no cumple las reglas** (por ejemplo `hce.example`, sin esquema): el estado queda FALLIDA y no hay excepción (`CP-CU20-148`), pero el mensaje que ve el administrador incluye el texto interno de una excepción de Java.
- **Capa `presentacion`** (`DEC-060`) y el ejemplo de dirección que se propone al elegir el tipo (solo lo pinta la pantalla; sí se prueba que el ejemplo cumple las reglas, `CP-CU20-178`).

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `<modulo>/target/site/surefire.html` *(o `surefire-report.html`)*
- **JaCoCo:** `<modulo>/target/site/jacoco/index.html`

</details>


<details>
<summary><strong>Informe de pruebas — CU18: Gestionar roles y permisos</strong></summary>

# Informe de pruebas — CU18: Gestionar roles y permisos

- **Caso de uso:** CU18 — Gestionar roles y permisos (`RF18`)
- **Responsable de las pruebas:** Carla Dacuña (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Óscar Carrasco.
- **Módulos probados:** `comun`, `servidor`, `cliente` *(capa `cliente.presentacion` excluida por `DEC-060`)*
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con cada clase inválida aislada)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-15
- **Rama / PR / issue:** `feature/pruebas-CU18` · PR #287 · issue #281

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU18/CU18_Gestionar_roles_y_permisos.pdf` (RN-01 a RN-11, FA-01 a FA-10, CA-01 a CA-13)
- Implementación probada: PR #276 (servidor) y PR #277 (cliente); issue padre #239
- Decisiones aplicables: `DEC-033`, `DEC-052`, `DEC-060`, `DEC-093`, `DEC-096`
- Clases bajo prueba:
  - `comun`: `ValidadorRolesPermisos` (validación de alta y modificación), `ProtocoloRolesPermisos`
  - `servidor`: `RolesPermisosService`, `RolesPermisosDAO` (con H2), `MapaPermisosOperaciones`, `OperacionesRolesPermisos`, control de acceso del `Servidor`
  - `cliente`: `GestorRolesPermisosCliente`, `MensajesRolesPermisos`, `ServicioRolesPermisosEnMemoria`, `ServicioRolesPermisosSocket`, `FabricaServicioRolesPermisos`
- Las pruebas de Óscar no se modifican. Las cruzadas van en clases nuevas `*PruebasCU18Test`.
- Los comportamientos que la especificación pide y el código no cumple se han dejado escritos como pruebas que **fallan**, para registrarlos como defectos (no se han adaptado al código).

### 1.2 Variables, clases de equivalencia y valores límite

| Operación | Variable | Clases válidas (`CEV`) | Valores límite (`AVL`) | Clases inválidas (`CEI`) |
| :--- | :--- | :--- | :--- | :--- |
| Alta / modificación (`ValidadorRolesPermisos`) | `idUsuario` | `CEV-1`: texto de 3 a 30 caracteres con letras, números, `.`, `-` o `_` (se recorta) | `AVL-V1`: 3 · `AVL-V2`: 20 · `AVL-V3`: 30 · `AVL-I1`: 2 · `AVL-I2`: 31 | `CEI-1`: nulo, vacío o en blanco · `CEI-2`: espacio interior o carácter no permitido |
| Alta / modificación | `rol` | `CEV-3`: uno de los 4 roles | — | `CEI-3`: nulo |
| Gestión de usuarios (`RolesPermisosService`) | Usuario y estado | `CEV-4`: alta nueva · cambio de rol · baja lógica · reactivar | — | `CEI-4`: duplicado (también con otras mayúsculas) · `CEI-5`: inexistente · `CEI-6`: último administrador activo (RN-06) |
| Matriz de permisos | Lista de códigos | `CEV-5`: subconjunto del catálogo, vacía (no ADMINISTRADOR), duplicados normalizados | — | `CEI-7`: código fuera del catálogo · `CEI-8`: ADMINISTRADOR sin `GESTIONAR_ROLES_PERMISOS` (RN-08) · `CEI-9`: rol nulo |
| Control de acceso | Sesión y operación | `CEV-6`: usuario activo con el permiso · operación pública | — | `CEI-10`: sesión nula · usuario inactivo · rol sin permiso · catálogo vacío (RN-10) |
| Protocolo y sockets | Mensaje | `CEV-7`: peticiones y respuestas bien formadas | — | `CEI-11`: respuesta mal formada · servidor caído |
| Fábrica del cliente | Modo y puerto | `CEV-8`: `memoria` / `sockets`, host y puerto configurables | — | `CEI-12`: modo desconocido · puerto no válido |

### 1.3 Reglas de negocio y flujos cubiertos
- **RN-03:** identificador de 3 a 30 caracteres; el usuario guarda nombre completo y fecha de alta.
- **RN-04:** el identificador es único sin distinguir mayúsculas.
- **RN-06:** nunca se queda el sistema sin administrador activo.
- **RN-07:** actualizar la matriz es atómico.
- **RN-08:** `GESTIONAR_ROLES_PERMISOS` no se puede revocar al ADMINISTRADOR.
- **RN-09 / RN-10:** al desactivar a alguien o cambiar permisos, el efecto es inmediato; toda operación exige un permiso salvo excepciones.
- **RN-11:** un usuario nuevo no tiene credenciales.
- **CA-07 / CA-08 / CA-10 / CA-11:** matriz inicial, efecto inmediato, comprobación de permiso y scripts SQL repetibles.

---

## 2. Combinarlos

Se aplica **Each Use** sobre los valores válidos y **aislamiento** de cada clase inválida con valores nominales en el resto.

### 2.1 Casos válidos (`CP-CU18-01` a `CP-CU18-32`)

| ID | Qué se prueba | Resultado esperado |
| :--- | :--- | :--- |
| `CP-CU18-01` | Identificador y rol nominales | Sin error |
| `CP-CU18-02` | Identificador de 3 caracteres | Sin error |
| `CP-CU18-03` | Identificador de 20 caracteres | Sin error |
| `CP-CU18-04` | Espacios alrededor y `.`, `-`, `_` | Sin error |
| `CP-CU18-05` | Identificador de 30 caracteres | Sin error según la especificación |
| `CP-CU18-06` | Alta con identificador nuevo y rol MEDICO | Usuario ACTIVO con ese rol |
| `CP-CU18-07` | Cambio de rol con dos administradores | Rol cambiado, estado igual |
| `CP-CU18-08` | El único administrador conserva su rol | OK, sin cambios |
| `CP-CU18-09` | Desactivar a un usuario que no es administrador | INACTIVO, sin borrarlo (baja lógica) |
| `CP-CU18-10` | Reactivar un usuario inactivo | ACTIVO |
| `CP-CU18-11` | Desactivar a un administrador con otro activo | INACTIVO |
| `CP-CU18-12` | Permisos de MEDICO con un subconjunto del catálogo | Persistido y ordenado |
| `CP-CU18-13` | Lista vacía para un rol que no es ADMINISTRADOR | OK, sin permisos |
| `CP-CU18-14` | Permisos duplicados y con espacios | Se guardan normalizados |
| `CP-CU18-15` | ADMINISTRADOR con el permiso protegido y otros | OK |
| `CP-CU18-16` | Catálogo y matriz inicial (H2) | 23 permisos; PACIENTE 5, MEDICO 7, ADMINISTRATIVO 6, ADMINISTRADOR 6 |
| `CP-CU18-17` | Usuario activo cuyo rol tiene el permiso | Sin excepción |
| `CP-CU18-18` | Operación con permiso mapeado y rol que lo tiene | Sin excepción |
| `CP-CU18-19` | Operación sin permiso asignado (catálogo público) | Sin excepción |
| `CP-CU18-20` | Buscar sin filtros | Todos, ordenados por identificador |
| `CP-CU18-21` | Filtros por texto, rol y estado, solos y combinados | Solo los que cumplen |
| `CP-CU18-22` | Crear y buscar con otras mayúsculas; cambiar rol y estado | Sin distinguir mayúsculas |
| `CP-CU18-23` | Reemplazar los permisos de un rol | Queda exactamente la lista nueva |
| `CP-CU18-24` | Volver a ejecutar los scripts SQL | Sin duplicar catálogo ni matriz (CA-11) |
| `CP-CU18-25` | Las 8 operaciones del protocolo con argumentos correctos | `OK` con el formato del protocolo |
| `CP-CU18-26` | Una operación de cada caso de uso | Devuelve su permiso |
| `CP-CU18-27` | Registrar con el identificador con espacios | Se envía recortado y confirma el alta |
| `CP-CU18-28` | Operaciones nominales del gestor del cliente | Éxito con su mensaje |
| `CP-CU18-29` | Usuarios de ejemplo en modo memoria | Los de `02_datos.sql` |
| `CP-CU18-30` | `BUSCAR_USUARIOS` por sockets | Envía los tres filtros y lee la lista |
| `CP-CU18-31` | Fábrica: sin propiedades, memoria, host y puerto | Modo correcto |
| `CP-CU18-32` | Servidor real: cada rol usa sus operaciones | Permitidas |

### 2.2 Casos inválidos y de excepción (`CP-CU18-33` a `CP-CU18-63`)

| ID | Qué se prueba | Resultado esperado |
| :--- | :--- | :--- |
| `CP-CU18-33` | Identificador nulo, vacío o en blanco; alta inválida | `CAMPO_OBLIGATORIO` en `idUsuario`; no se guarda nada (FA-01) |
| `CP-CU18-34` | Identificador de 2 caracteres | `CAMPO_NO_VALIDO` |
| `CP-CU18-35` | Identificador de 31 caracteres | `CAMPO_NO_VALIDO` |
| `CP-CU18-36` | Espacio interior o carácter no permitido | `CAMPO_NO_VALIDO` |
| `CP-CU18-37` | Rol nulo (alta y modificación) | `CAMPO_OBLIGATORIO` en `rol` |
| `CP-CU18-38` | Alta duplicada, también con otras mayúsculas | `USUARIO_DUPLICADO` |
| `CP-CU18-39` | Modificar o cambiar estado de un inexistente | `USUARIO_NO_ENCONTRADO` (FA-03) |
| `CP-CU18-40` | Cambiar de rol al único administrador activo | `ULTIMO_ADMINISTRADOR`; rol sin cambios |
| `CP-CU18-41` | Desactivar al único administrador activo | `ULTIMO_ADMINISTRADOR`; sigue activo |
| `CP-CU18-42` | Permiso fuera del catálogo | `PERMISO_NO_ENCONTRADO`; matriz sin cambios |
| `CP-CU18-43` | ADMINISTRADOR sin `GESTIONAR_ROLES_PERMISOS` | `PERMISO_PROTEGIDO`; matriz intacta |
| `CP-CU18-44` | Rol nulo al consultar o actualizar permisos | `CAMPO_OBLIGATORIO` en `rol` |
| `CP-CU18-45` | Usuario inexistente, inactivo o sin el permiso | `ACCESO_DENEGADO` |
| `CP-CU18-46` | Permiso nulo o en blanco | `CAMPO_OBLIGATORIO` en `codigoPermiso` |
| `CP-CU18-47` | Sesión nula | `ACCESO_DENEGADO` |
| `CP-CU18-48` | Paciente usa operaciones de CU10 sin permiso asignado | Denegado (RN-10) |
| `CP-CU18-49` | Catálogo de permisos vacío y operación protegida | Se rechaza (RN-10) |
| `CP-CU18-50` | Rol sin `GESTIONAR_ROLES_PERMISOS` usa operaciones de CU18 | Denegado |
| `CP-CU18-51` | Desactivar con sesión abierta | La siguiente petición se deniega (RN-09) |
| `CP-CU18-52` | Revocar un permiso con sesiones abiertas | Efecto inmediato (CA-08) |
| `CP-CU18-53` | Revocar `GESTIONAR_ROLES_PERMISOS` al ADMINISTRADOR | No se puede; sigue gestionando (RN-08) |
| `CP-CU18-54` | Rol desconocido o estado que no es `true`/`false` | `ROL_NO_ENCONTRADO` / `CAMPO_NO_VALIDO` |
| `CP-CU18-55` | Reemplazar con un código inexistente | Falla y la matriz anterior queda intacta (RN-07) |
| `CP-CU18-56` | Identificador inválido o rol nulo en el cliente | Error del campo; no se llama al servicio |
| `CP-CU18-57` | Guardar ADMINISTRADOR sin el permiso protegido | `PERMISO_PROTEGIDO` sin llamar al servidor (RN-08) |
| `CP-CU18-58` | Errores del servicio en el cliente | Su mensaje; se señala `idUsuario` solo en duplicado y no encontrado |
| `CP-CU18-59` | Buscar sin resultados | Mensaje «No se han encontrado usuarios…» (FA-07) |
| `CP-CU18-60` | Códigos de error de CU18 | Cada uno tiene mensaje propio no vacío |
| `CP-CU18-61` | Modo memoria: RN-06, RN-08, inexistentes, duplicado | Igual que el servidor |
| `CP-CU18-62` | Errores del servidor, línea corrupta, servidor caído | Excepción con el código de CU18 |
| `CP-CU18-63` | El usuario guarda nombre completo y fecha de alta | Según RN-03, CA-01 y CA-03 |

### 2.3 Casos añadidos por la IA (`CP-CU18-64` a `CP-CU18-97`)

Amplían la cobertura de ramas y errores: validación (`64`, `65`), protocolo (`66`–`70`), servicio (`71`–`74`), DAO (`75`, `76`), operaciones (`77`–`79`), mapa de permisos (`80`–`82`), servidor real (`83`–`87`), modo memoria (`88`, `92`–`95`), mensajes (`89`–`91`), sockets (`96`) y fábrica (`97`). Revisados por la responsable de las pruebas.

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| Módulo | Clase de test | Casos | Tests |
| :--- | :--- | :--- | ---: |
| `comun` | `ValidadorRolesPermisosPruebasCU18Test` | `01`–`05`, `33`–`37`, `63`–`65` | 13 |
| `comun` | `ProtocoloRolesPermisosPruebasCU18Test` | `66`–`70` | 5 |
| `servidor` | `RolesPermisosServicePruebasCU18Test` | `06`–`15`, `17`–`20`, `33`, `38`–`47`, `49`, `52`, `71`–`74` | 31 |
| `servidor` | `RolesPermisosDAOPruebasCU18Test` (H2) | `16`, `20`–`24`, `55`, `75`, `76` | 9 |
| `servidor` | `MapaPermisosOperacionesPruebasCU18Test` | `19`, `26`, `80`–`82` | 5 |
| `servidor` | `OperacionesRolesPermisosPruebasCU18Test` | `25`, `54`, `77`–`79` | 5 |
| `servidor` | `ControlAccesoPruebasCU18Test` (servidor real + H2) | `32`, `48`, `50`–`53`, `83`–`87` | 11 |
| `cliente` | `GestorRolesPermisosClientePruebasCU18Test` | `27`, `28`, `56`–`59` | 6 |
| `cliente` | `MensajesRolesPermisosPruebasCU18Test` | `60`, `89`–`91` | 4 |
| `cliente` | `ServicioRolesPermisosEnMemoriaPruebasCU18Test` | `29`, `61`, `88`, `92`–`95` | 7 |
| `cliente` | `ServicioRolesPermisosSocketPruebasCU18Test` | `30`, `62`, `96` | 3 |
| `cliente` | `FabricaServicioRolesPermisosPruebasCU18Test` | `31`, `97` | 2 |
| **Total** | | `CP-CU18-01` a `97` | **101** |

### 3.2 Dobles de prueba y notas
- **Dobles propios (sin Mockito):** `DaoRolesPermisosFalso`, servicios falsos y servidor TCP de prueba.
- **Base de datos:** H2 en memoria con `MODE=MySQL` (`DEC-093`) y los scripts reales `01_esquema.sql` y `02_datos.sql`.
- **Servidor real:** `ControlAccesoPruebasCU18Test` arranca el servidor completo con sockets.
- **Defectos:** los 8 tests que detectan defectos llevan `@Disabled("DEF-CU18-0n: …")` en `develop` para no romper el CI. Cuando Óscar corrija cada defecto, se quita su `@Disabled`.
- **Exclusiones:** `es.uclm.esi.iso2.cliente.presentacion` fuera de la cobertura (`DEC-060`).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn clean verify "-Dmaven.test.failure.ignore=true"
mvn clean verify
mvn surefire-report:report-only
```

### 4.2 Resultados de ejecución (Maven Surefire — pruebas cruzadas CU18)

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `ValidadorRolesPermisosPruebasCU18Test` | 13 | 11 | 0 | 0 | 2 | 0.010 |
| `comun` | `ProtocoloRolesPermisosPruebasCU18Test` | 5 | 5 | 0 | 0 | 0 | 0.013 |
| `servidor` | `RolesPermisosServicePruebasCU18Test` | 31 | 30 | 0 | 0 | 1 | 0.015 |
| `servidor` | `RolesPermisosDAOPruebasCU18Test` | 9 | 9 | 0 | 0 | 0 | 0.072 |
| `servidor` | `MapaPermisosOperacionesPruebasCU18Test` | 5 | 4 | 0 | 0 | 1 | 0.007 |
| `servidor` | `OperacionesRolesPermisosPruebasCU18Test` | 5 | 5 | 0 | 0 | 0 | 0.006 |
| `servidor` | `ControlAccesoPruebasCU18Test` | 11 | 10 | 0 | 0 | 1 | 2.130 |
| `cliente` | `GestorRolesPermisosClientePruebasCU18Test` | 6 | 6 | 0 | 0 | 0 | 0.015 |
| `cliente` | `MensajesRolesPermisosPruebasCU18Test` | 4 | 4 | 0 | 0 | 0 | 0.002 |
| `cliente` | `ServicioRolesPermisosEnMemoriaPruebasCU18Test` | 7 | 4 | 0 | 0 | 3 | 0.013 |
| `cliente` | `ServicioRolesPermisosSocketPruebasCU18Test` | 3 | 3 | 0 | 0 | 0 | 0.030 |
| `cliente` | `FabricaServicioRolesPermisosPruebasCU18Test` | 2 | 2 | 0 | 0 | 0 | 0.005 |
| **Total** | — | **101** | **93** | **0** | **0** | **8** | **2.318** |

- Los **8 omitidos** son los tests que detectan defectos, marcados con `@Disabled` para no romper el CI hasta que se corrijan (ver 4.4).
- En la primera ejecución, con los 8 tests activos (`-Dmaven.test.failure.ignore=true`), **fallaron los 8** y los otros 93 pasaron: `comun` 2, `servidor` 3 y `cliente` 3 fallos.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`). Se muestran las clases de CU18 y el total de cada módulo.

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `comun.dominio.ValidadorRolesPermisos` | `22 / 22` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `comun.protocolo.ProtocoloRolesPermisos` | `38 / 44` | `86.4 %` | `95.6 %` | `93.7 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`1187 / 1271`** | **`93.4 %`** | **`97.9 %`** | **`97.6 %`** | ✅ |
| `servidor` | `servidor.roles.MapaPermisosOperaciones` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `servidor.roles.RolesPermisosDAO` | `32 / 34` | `94.1 %` | `82.6 %` | `87.1 %` | ✅ |
| `servidor` | `servidor.roles.RolesPermisosException` | `2 / 4` | `50.0 %` | `100.0 %` | `88.9 %` | ⚠️ |
| `servidor` | `servidor.roles.RolesPermisosService` | `58 / 64` | `90.6 %` | `97.4 %` | `96.5 %` | ✅ |
| `servidor` | `servidor.red.OperacionesRolesPermisos` | `20 / 20` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`1711 / 1874`** | **`91.3 %`** | **`95.3 %`** | **`96.0 %`** | ✅ |
| `cliente` | `cliente.logica.ResultadoRolesPermisos` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.logica.MensajesRolesPermisos` | `26 / 26` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.logica.GestorRolesPermisosCliente` | `20 / 20` | `100.0 %` | `96.9 %` | `98.5 %` | ✅ |
| `cliente` | `cliente.servicio.FabricaServicioRolesPermisos` | `11 / 12` | `91.7 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.servicio.ExcepcionServicioRolesPermisos` | `3 / 4` | `75.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.servicio.ServicioRolesPermisosSocket` | `6 / 6` | `100.0 %` | `82.2 %` | `74.6 %` | ✅ |
| `cliente` | `cliente.servicio.ServicioRolesPermisosEnMemoria` | `50 / 62` | `80.6 %` | `91.5 %` | `94.3 %` | ✅ |
| **Resumen módulo** | **`cliente`** | **`3049 / 3194`** | **`95.5 %`** | **`98.6 %`** | **`98.5 %`** | ✅ |

- El umbral del 75 % se aplica **por módulo** y los tres lo cumplen. `RolesPermisosException` queda al 50 % de ramas por sí sola (2 de 4), pero es una clase pequeña y el módulo supera el umbral de sobra.
- Cobertura de ramas **solo de las clases de CU18**, con los 8 tests de defectos desactivados: `comun` 90.9 % (60/66), `servidor` 91.9 % (114/124) y `cliente` 89.2 % (116/130).

### 4.4 Defectos / No conformidades detectadas

| ID | Issue | Caso | Descripción | Severidad |
| :--- | :--- | :--- | :--- | :--- |
| `DEF-CU18-01` | #282 | `CP-CU18-63` | El usuario no guarda nombre completo ni fecha de alta (RN-03, CA-01, CA-03). Confirmado a mano en la pantalla (`PM-CU18-02`). | Media |
| `DEF-CU18-02` | #283 | `CP-CU18-05` | El identificador admite 20 caracteres y la especificación dice 30 (RN-03). | Baja |
| `DEF-CU18-03` | #284 | `CP-CU18-82`, `CP-CU18-48` | `ANADIR_INCIDENCIA`, `CANCELAR_PRUEBA` y `LISTAR_SOLICITUDES_PENDIENTES` (CU10) no tienen permiso asignado: cualquier usuario con sesión, incluido PACIENTE, puede usarlas (RN-10). | **Alta** |
| `DEF-CU18-04` | #285 | `CP-CU18-49` | Con el catálogo de permisos vacío se permite todo; la especificación pide rechazar (RN-10). Óscar lo documentó como decisión; por confirmar con él. | Media |
| `DEF-CU18-05` | #286 | `CP-CU18-88`, `92`, `93` | El modo memoria del cliente difiere del servidor (catálogo, matriz inicial y duplicado sin distinguir mayúsculas). | Baja |

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `comun/target/site/surefire.html`, `servidor/target/site/surefire.html`, `cliente/target/site/surefire.html` *(XML en `<modulo>/target/surefire-reports/`)*
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`

### 4.6 Casos de prueba manuales (`PM-CU18-01` a `PM-CU18-06`)

Ejecutados con el servidor real, MySQL y la pantalla «Roles y permisos (CU18)».

| ID | Resultado | Defecto |
| :--- | :---: | :--- |
| `PM-CU18-01` | ✅ OK | — |
| `PM-CU18-02` | ❌ Falla | `DEF-CU18-01` (#282): no se ve nombre completo ni fecha de alta. El alta y el cambio de rol sí funcionan. |
| `PM-CU18-03` | ✅ OK | — |
| `PM-CU18-04` | ✅ OK | — |
| `PM-CU18-05` | ✅ OK | — |
| `PM-CU18-06` | ✅ OK | — |

### Reejecución tras las correcciones (15/12/2026)

Los defectos DEF-CU18-01 a 05 se corrigen en la rama `bugfix/CU18-defectos` (un commit por defecto, PR a `develop` pendiente de fusionar). Se quitan los `@Disabled` de los 8 tests que los documentaban (CP-CU18-05, 48, 49, 63, 82, 88, 92 y 93) y se añaden 7 casos nuevos (CP-CU18-98 a 104): validación del nombre completo, fecha de alta asignada por el servidor, fecha conservada al modificar, búsqueda por nombre y formato de la fecha.

Resultados de `mvn clean verify` (comun, servidor y cliente: BUILD SUCCESS):

| Clase | Tests | Fallos | Errores | Saltados | Tiempo (s) |
|---|---|---|---|---|---|
| ValidadorRolesPermisosPruebasCU18Test | 15 | 0 | 0 | 0 | 0,011 |
| ProtocoloRolesPermisosPruebasCU18Test | 5 | 0 | 0 | 0 | 0,010 |
| ControlAccesoPruebasCU18Test | 11 | 0 | 0 | 0 | 2,209 |
| OperacionesRolesPermisosPruebasCU18Test | 5 | 0 | 0 | 0 | 0,009 |
| MapaPermisosOperacionesPruebasCU18Test | 5 | 0 | 0 | 0 | 0,007 |
| RolesPermisosDAOPruebasCU18Test | 9 | 0 | 0 | 0 | 0,055 |
| RolesPermisosServicePruebasCU18Test | 34 | 0 | 0 | 0 | 0,014 |
| GestorRolesPermisosClientePruebasCU18Test | 6 | 0 | 0 | 0 | 0,011 |
| MensajesRolesPermisosPruebasCU18Test | 5 | 0 | 0 | 0 | 0,003 |
| FabricaServicioRolesPermisosPruebasCU18Test | 2 | 0 | 0 | 0 | 0,006 |
| ServicioRolesPermisosEnMemoriaPruebasCU18Test | 8 | 0 | 0 | 0 | 0,011 |
| ServicioRolesPermisosSocketPruebasCU18Test | 3 | 0 | 0 | 0 | 0,029 |
| **Total** | **108** | **0** | **0** | **0** | **2,375** |

Por módulo: comun 20 tests, servidor 64 y cliente 24.

Cobertura de ramas por módulo (JaCoCo, mínimo 75 %):

| Módulo | Ramas cubiertas | % |
|---|---|---|
| comun | 1202/1287 | 93,4 % |
| servidor | 1711/1874 | 91,3 % |
| cliente | 3056/3202 | 95,4 % |

Cambios respecto a la ejecución anterior:
- **CP-CU18-05 (DEF-02):** cambia de sentido. Ahora comprueba que un identificador de 21 caracteres da CAMPO_NO_VALIDO, porque el defecto se resuelve corrigiendo la especificación (CU18 v0.2: identificador de 3 a 20 caracteres, como `usuario.id` y el login de CU23), no el código.
- **Pruebas manuales** con servidor real y MySQL migrada: la pantalla de roles muestra nombre y fecha de alta, busca por nombre, rechaza el alta sin nombre y conserva la fecha al modificar.

Estado de los defectos:

| Defecto | Issue | Estado |
|---|---|---|
| DEF-CU18-01 (nombre completo y fecha de alta) | #282 | Corregido y verificado (PR #290) |
| DEF-CU18-02 (longitud del identificador) | #283 | Corregido y verificado (PR #290) |
| DEF-CU18-03 (operaciones de CU10 sin permiso) | #284 | Corregido y verificado (PR #290) |
| DEF-CU18-04 (catálogo vacío) | #285 | Corregido y verificado (PR #290) |
| DEF-CU18-05 (modo memoria distinto al servidor) | #286 | Corregido y verificado (PR #290) |
</details>

<details>
<summary><strong>Prueba de restauración — CU24: Crear copia de seguridad</strong></summary>

- **Caso de uso:** CU24 — Crear copia de seguridad (RF24, issue #267)
- **Qué se prueba:** la restauración completa del Plan de calidad (CA-10), con el procedimiento del apartado 5 de [`CU24_Diseno.md`](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/blob/develop/docs/diseno/CU24/CU24_Diseno.md) (DEC-164)
- **Responsable:** Héctor Espinosa Navarro. Ejecutada con un asistente de IA (Claude).
- **Fecha:** 2026-12-15
- **Versión:** `develop` en `815acbf` (módulos 0.18.0)
- **Entorno:** MySQL 8.4.13 y `mysqldump` 8.4.13 en Linux, en una instancia aislada (`127.0.0.1:3399`) creada solo para la prueba

## 1. Preparación

Base de datos nueva con `00_usuario.sql`, `01_esquema.sql` y `02_datos.sql` (27 tablas). Con el servidor arrancado se crearon por sockets dos solicitudes de CU06 y se hizo un inicio de sesión fallido, para que hubiera datos creados por la aplicación: 2 filas en `solicitud` y 3 en `auditoria`.

La copia se pidió por sockets con `CREAR_COPIA_SEGURIDAD`, dentro de la sesión de `admin1`. Es el mismo mensaje que envía la pestaña «Copias de seguridad (CU24)», pero **no se usó la pantalla**.

## 2. Resultado

| Dato | Valor |
| :--- | :--- |
| Copia | `copia_radiodiagnostico_20261215_142156.sql` |
| Tamaño | 39 114 bytes |
| Tablas tras borrar la base de datos | 0 |
| Tiempo desde que se para el servidor hasta que vuelve a escuchar | 2,0 s (límite: 30 min) |
| `diff` de los recuentos de filas (27 tablas) | Sin diferencias |
| `diff` de `CHECKSUM TABLE` (27 tablas) | Sin diferencias |

**Se cumple CA-10:** los datos restaurados son idénticos y se tarda menos de 30 minutos. El tiempo es el de una base de datos de ejemplo, muy pequeña, y con los pasos lanzados por un script: no sirve para estimar el de una base de datos real.

## 3. Observaciones

- El evento de auditoría de la propia copia se registra después del volcado, así que no está dentro de ella. Los recuentos y las sumas se toman antes de pedir la copia, como indica el procedimiento.
- Hay que iniciar sesión **antes** de tomar las sumas: el inicio de sesión pone a cero los intentos fallidos y cambia la suma de `credencial`. En un primer intento en el que se hizo al revés, esa fue la única diferencia.

## 4. Defecto detectado

| ID | Gravedad | Descripción |
| :--- | :---: | :--- |
| `DEF-CU24-01` | Alta, solo con esa configuración | Si `radiodiagnostico.bd.url` usa `localhost` con un puerto distinto del 3306, en Linux se copia otra base de datos y la aplicación responde que la copia es correcta. |

- **Cómo se reproduce:** con un MySQL en el 3306 y otro en el 3399, y el servidor configurado con `jdbc:mysql://localhost:3399/radiodiagnostico`, `CREAR_COPIA_SEGURIDAD` responde `OK`, pero el fichero contiene la base de datos del 3306.
- **Causa:** con `host=localhost`, las herramientas de MySQL se conectan por el socket local e ignoran `port`. El fichero de credenciales que escribe `VolcadorMysqldump.escribirCredenciales` no indica el protocolo.
- **Corrección:** se añade `protocol=TCP` a ese fichero.
- **Alcance:** la configuración por defecto (`localhost:3306`) no se ve afectada si solo hay un MySQL. Esta prueba se hizo con `127.0.0.1`, que sí respeta el puerto.
- **Estado:** corregido y fusionado en `develop` (PR #296). Con `protocol=TCP` y un puerto en el que no escucha nadie, `mysqldump` da un error de conexión en vez de conectarse a otro MySQL. No se ha repetido la restauración completa.

</details>

<details>
<summary><strong>Informe de pruebas — CU19: Auditar actividades</strong></summary>

# Informe de pruebas — CU19: Auditar actividades

- **Caso de uso:** CU19 — Auditar actividades (`RF19`)
- **Responsable de las pruebas:** Héctor Espinosa Navarro (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Pablo Pardo Sánchez.
- **Módulos probados:** `comun`, `servidor`, `cliente` *(capa `cliente.presentacion` excluida por `DEC-060`)*
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación **Each Use** (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`)
- **Fecha:** 2026-12-15
- **Rama / PR / issue:** `feature/pruebas-CU19` · PR #294 · issue #292

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- Especificación: `docs/casos-de-uso/CU19/CU19_Auditar_actividades.pdf`. Diseño: `docs/diseno/CU19/CU19_Diseno.md`
- Implementación probada: PR #289 (servidor) y PR #293 (cliente), en `develop` (`014c8b5`); issue padre #245
- Decisiones aplicables: `DEC-169` a `DEC-173`, `DEC-033`, `DEC-052`, `DEC-060`, `DEC-093`, `DEC-096`
- Clases bajo prueba:
  - `comun`: `ValidadorAuditoria`, `PaginaEventos`, `CatalogoAuditoria`, `ProtocoloAuditoria`
  - `servidor`: `AuditoriaDAO`, `AuditoriaService`, `ManejadorPeticiones` y `OperacionesAuditoria` (con el servidor completo)
  - `cliente`: `GestorAuditoriaCliente`, `MensajesAuditoria`, `FormatosAuditoria`, `ServicioAuditoriaSocket`, `ServicioAuditoriaEnMemoria`
- Los casos empiezan en `CP-CU19-61` porque el diseño usa del 01 al 60 para las pruebas de Pablo, que no se modifican en esta rama.

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

| Variable | Clases válidas | Clases inválidas | Valores límite |
|---|---|---|---|
| desde, hasta | CEV-1: fechas reales con hasta ≥ desde | CEI-1: falta desde · CEI-2: falta hasta · CEI-3: hasta < desde · CEI-4: formato o día inexistente | hasta = desde (válido) · hasta = desde − 1 día (inválido) · evento a las 00:00:00 de desde y a las 23:59:59 de hasta (dentro) · 00:00:00 del día siguiente (fuera) |
| usuario | CEV-2: vacío · CEV-3: existente | CEI-5: más de 20 caracteres · CEI-6: no existe | 20 (válido) · 21 (inválido) |
| operación o módulo | CEV-4: vacío · CEV-5: operación · CEV-6: módulo CUxx | CEI-7: no existe | – |
| paciente | CEV-7: vacío · CEV-8: existente | CEI-8: no existe | – |
| resultado | CEV-9: vacío · CEV-10: EXITO, FALLO o DENEGADO | CEI-9: otro texto | – |
| página | CEV-11: ≥ 1 | CEI-10: < 1 | 0 · 1 · 2147483647 |
| tamaño | CEV-12: de 1 a 50 | CEI-11: < 1 · CEI-12: > 50 | 0 · 1 · 50 · 51 |
| idEvento | CEV-13: existente | CEI-13: vacío · CEI-14: no numérico · CEI-15: no existe | 0 |
| rol de quien consulta | CEV-14: administrador | CEI-16: otro rol · CEI-17: sin sesión | – |
| operación auditada | CEV-15: correcta · CEV-16: fallida · CEV-17: denegada por permisos · CEV-18: no auditada | – | – |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **RN-01 / FA-05:** solo el administrador consulta, y el intento de otro rol queda registrado.
- **RN-02 / RN-04:** el registro es automático y guarda quién, qué, cuándo, sobre qué y el resultado.
- **RN-05:** se auditan las escrituras y los accesos clínicos, también los fallidos o denegados.
- **RN-06:** no se guardan datos clínicos ni contraseñas.
- **RN-07:** si la auditoría falla, la operación se hace igualmente.
- **RN-08 / FA-01 / FA-02:** fechas obligatorias, días completos y periodo no invertido.
- **RN-11:** del más reciente al más antiguo, 50 por página.
- **FA-03 / FA-06:** filtros que no existen y servidor que no responde.

---

## 2. Combinarlos

Se aplica **Each Use** sobre las clases y límites válidos, y **aislamiento** de cada clase inválida con valores nominales en el resto.

### 2.1 Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Entrada o estado | Resultado esperado |
| :--- | :--- | :--- | :--- |
| `CP-CU19-61` | `ValidadorAuditoria` | hasta = desde, usuario de 20 caracteres | Sin error |
| `CP-CU19-64` | `ValidadorAuditoria` | `porDefecto(01/03/2028)`, año bisiesto | desde = 31/01/2028 |
| `CP-CU19-65` | `PaginaEventos` | total 0, 50, 51 y 100, con 50 por página | El número de páginas correcto en cada caso |
| `CP-CU19-66` | `ProtocoloAuditoria` | Evento con «;», «\» y salto de línea en el detalle | Ida y vuelta sin cambios |
| `CP-CU19-67` | `ProtocoloAuditoria` | Consulta con `CU06` y con `CREAR_SOLICITUD` | La primera filtra por módulo; la segunda, por operación |
| `CP-CU19-69` | `CatalogoAuditoria` | Todas las escrituras de CU12 y CU13 | Están auditadas con su módulo |
| `CP-CU19-70` | `CatalogoAuditoria` | Las cuatro escrituras de CU18 | Están auditadas |
| `CP-CU19-71` | `AuditoriaDAO` | Eventos a las 00:00:00 de desde y a las 23:59:59 de hasta | Los dos salen |
| `CP-CU19-73` | `AuditoriaDAO` | Filtros vacíos (Each Use 1) | Salen todos |
| `CP-CU19-74` | `AuditoriaDAO` | Usuario, operación, paciente y EXITO (Each Use 2) | Solo el evento que cumple los cuatro |
| `CP-CU19-75` | `AuditoriaDAO` | Módulo y DENEGADO (Each Use 3) | Solo los que cumplen los dos |
| `CP-CU19-76` | `AuditoriaDAO` | Accesos clínicos | Solo los marcados como acceso clínico |
| `CP-CU19-77` | `AuditoriaService` | 51 eventos, páginas 1 y 2 de 50 | 50 y 1 eventos, total 51, del más reciente al más antiguo |
| `CP-CU19-78` | `AuditoriaService` | Página posterior a la última | Sin eventos y con el total correcto |
| `CP-CU19-86` | `AuditoriaService` | El administrador consulta y ve un detalle | El número de eventos no cambia (CA-12) |
| `CP-CU19-88` | Servidor por sockets | El médico crea una solicitud | Evento EXITO con usuario, rol, CU06, paciente y fecha, sin la indicación clínica |
| `CP-CU19-89` | Servidor por sockets | El médico abre la solicitud 1 | Acceso clínico con el DNI del paciente resuelto |
| `CP-CU19-92` | Servidor por sockets | El administrador desactiva un usuario (CU18) | Evento registrado |
| `CP-CU19-104` | Servidor por sockets | Detalle de un evento existente | Los 14 campos |
| `CP-CU19-107` | `GestorAuditoriaCliente` | hasta = desde, usuario de 20 caracteres | Se llama al servicio |
| `CP-CU19-109` | `GestorAuditoriaCliente` | Un solo evento | «1 evento.» |
| `CP-CU19-112` | `FormatosAuditoria` | 29/02/2028 y 30/02/2026 | La primera es válida; la segunda, no |
| `CP-CU19-115` | `ServicioAuditoriaEnMemoria` | Eventos en el primer y el último día del periodo | Salen los dos, del más reciente al más antiguo |
| `CP-CU19-116` | `ServicioAuditoriaEnMemoria` | 51 eventos, página 2 de 50 | 1 evento y total 51 |

### 2.2 Casos de prueba inválidos y de excepción (aislados)

| ID | Operación / Clase | Entrada o estado | Resultado esperado |
| :--- | :--- | :--- | :--- |
| `CP-CU19-62` | `ValidadorAuditoria` | hasta = desde − 1 día | `CAMPO_NO_VALIDO` en hasta |
| `CP-CU19-63` | `ValidadorAuditoria` | usuario de 21 caracteres | `CAMPO_NO_VALIDO` en usuario |
| `CP-CU19-68` | `ProtocoloAuditoria` | 7 y 9 argumentos (son 8) | `IllegalArgumentException` |
| `CP-CU19-72` | `AuditoriaDAO` | Eventos un segundo antes de desde y a las 00:00:00 del día siguiente a hasta | No sale ninguno |
| `CP-CU19-79` | `AuditoriaService` | Página 0 | `CAMPO_NO_VALIDO` en pagina |
| `CP-CU19-80` | `AuditoriaService` | Tamaño 0 | `CAMPO_NO_VALIDO` en tamano |
| `CP-CU19-81` | `AuditoriaService` | Tamaño 51 | Nunca más de 50 eventos |
| `CP-CU19-82` | `AuditoriaService` | Página 2147483647 | No da `ERROR_INTERNO` |
| `CP-CU19-83` | `AuditoriaService` | Paciente que no existe | `PACIENTE_NO_ENCONTRADO` |
| `CP-CU19-84` | `AuditoriaService` | Usuario que no existe | Error en usuario, sin consultar |
| `CP-CU19-85` | `AuditoriaService` | Operación que no existe | Error en operacion, sin consultar |
| `CP-CU19-87` | `AuditoriaService` | Base de datos caída al registrar | `ERROR_INTERNO` |
| `CP-CU19-90` | Servidor por sockets | El médico abre una solicitud que no existe | Evento FALLO con `SOLICITUD_NO_ENCONTRADA` |
| `CP-CU19-91` | Servidor por sockets | Recepción intenta crear una solicitud | Evento DENEGADO con `ACCESO_DENEGADO` |
| `CP-CU19-93` | Servidor por sockets | El médico pide `CONSULTAR_ACTIVIDADES` | `ACCESO_DENEGADO` y evento DENEGADO |
| `CP-CU19-94` | Servidor por sockets | El médico pide `CONSULTAR_ACCESOS_CLINICOS` | `ACCESO_DENEGADO` y evento DENEGADO |
| `CP-CU19-95` | Servidor por sockets | El médico pide `OBTENER_EVENTO` | `ACCESO_DENEGADO` y evento DENEGADO |
| `CP-CU19-96` | Servidor por sockets | Consulta sin sesión | `SESION_NO_VALIDA` |
| `CP-CU19-97` | Servidor por sockets | Falta desde | `CAMPO_OBLIGATORIO;desde` |
| `CP-CU19-98` | Servidor por sockets | Falta hasta | `CAMPO_OBLIGATORIO;hasta` |
| `CP-CU19-99` | Servidor por sockets | desde = 30/02/2026 | Error que indica desde |
| `CP-CU19-100` | Servidor por sockets | resultado = REGULAR | Error que indica resultado |
| `CP-CU19-101` | Servidor por sockets | idEvento vacío | `CAMPO_OBLIGATORIO;idEvento` |
| `CP-CU19-102` | Servidor por sockets | idEvento «abc» | `CAMPO_NO_VALIDO;idEvento` |
| `CP-CU19-103` | Servidor por sockets | idEvento 0 | `EVENTO_NO_ENCONTRADO` |
| `CP-CU19-105` | Servidor por sockets | Inicio de sesión fallido | Evento FALLO con rol DESCONOCIDO y sin la contraseña |
| `CP-CU19-106` | Servidor por sockets | Se borra la tabla `auditoria` y se da de baja un paciente | La baja responde OK y se guarda (RN-07) |
| `CP-CU19-108` | `GestorAuditoriaCliente` | hasta = desde − 1 día | Error en «Hasta», sin llamar al servicio |
| `CP-CU19-110` | `MensajesAuditoria` | `ACCESO_DENEGADO`, `EVENTO_NO_ENCONTRADO`, `PACIENTE_NO_ENCONTRADO` y `SESION_NO_VALIDA` | Un mensaje propio para cada uno |
| `CP-CU19-111` | `GestorAuditoriaCliente` | El paciente no existe | Señala el filtro «Paciente» (FA-03) |
| `CP-CU19-113` | `ServicioAuditoriaSocket` | Evento con 13 campos | `RESPUESTA_NO_VALIDA` |
| `CP-CU19-114` | `ServicioAuditoriaSocket` | El servidor cierra sin responder | `SIN_CONEXION` |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test | Método JUnit 6 |
| :--- | :--- | :--- | :--- |
| `CP-CU19-61` | `comun` | `ValidadorAuditoriaPruebasCU19Test` | `limitesValidos()` |
| `CP-CU19-62` | `comun` | `ValidadorAuditoriaPruebasCU19Test` | `hastaUnDiaAntes()` |
| `CP-CU19-63` | `comun` | `ValidadorAuditoriaPruebasCU19Test` | `usuarioDe21Caracteres()` |
| `CP-CU19-64` | `comun` | `ValidadorAuditoriaPruebasCU19Test` | `periodoPorDefectoEnBisiesto()` |
| `CP-CU19-65` | `comun` | `PaginaEventosPruebasCU19Test` | `numeroDePaginas()` |
| `CP-CU19-66` | `comun` | `ProtocoloAuditoriaPruebasCU19Test` | `detalleConCaracteresEspeciales()` |
| `CP-CU19-67` | `comun` | `ProtocoloAuditoriaPruebasCU19Test` | `moduloYOperacion()` |
| `CP-CU19-68` | `comun` | `ProtocoloAuditoriaPruebasCU19Test` | `numeroDeArgumentos()` |
| `CP-CU19-69` | `comun` | `CatalogoAuditoriaPruebasCU19Test` | `escriturasDePacientesYCitas()` |
| `CP-CU19-70` | `comun` | `CatalogoAuditoriaPruebasCU19Test` | `escriturasDeUsuariosYPermisos()` |
| `CP-CU19-71` | `servidor` | `AuditoriaDAOPruebasCU19Test` | `limitesDentroDelPeriodo()` |
| `CP-CU19-72` | `servidor` | `AuditoriaDAOPruebasCU19Test` | `limitesFueraDelPeriodo()` |
| `CP-CU19-73` | `servidor` | `AuditoriaDAOPruebasCU19Test` | `sinFiltrosOpcionales()` |
| `CP-CU19-74` | `servidor` | `AuditoriaDAOPruebasCU19Test` | `usuarioOperacionPacienteYResultado()` |
| `CP-CU19-75` | `servidor` | `AuditoriaDAOPruebasCU19Test` | `moduloYDenegado()` |
| `CP-CU19-76` | `servidor` | `AuditoriaDAOPruebasCU19Test` | `soloAccesosClinicos()` |
| `CP-CU19-77` | `servidor` | `AuditoriaServicePruebasCU19Test` | `dosPaginas()` |
| `CP-CU19-78` | `servidor` | `AuditoriaServicePruebasCU19Test` | `paginaPosteriorALaUltima()` |
| `CP-CU19-79` | `servidor` | `AuditoriaServicePruebasCU19Test` | `paginaCero()` |
| `CP-CU19-80` | `servidor` | `AuditoriaServicePruebasCU19Test` | `tamanoCero()` |
| `CP-CU19-81` | `servidor` | `AuditoriaServicePruebasCU19Test` | `tamanoMayorQueElMaximo()` |
| `CP-CU19-82` | `servidor` | `AuditoriaServicePruebasCU19Test` | `paginaMaxima()` |
| `CP-CU19-83` | `servidor` | `AuditoriaServicePruebasCU19Test` | `pacienteInexistente()` |
| `CP-CU19-84` | `servidor` | `AuditoriaServicePruebasCU19Test` | `usuarioInexistente()` |
| `CP-CU19-85` | `servidor` | `AuditoriaServicePruebasCU19Test` | `operacionInexistente()` |
| `CP-CU19-86` | `servidor` | `AuditoriaServicePruebasCU19Test` | `consultarNoEscribe()` |
| `CP-CU19-87` | `servidor` | `AuditoriaServicePruebasCU19Test` | `registrarConLaBaseDeDatosCaida()` |
| `CP-CU19-88` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `escrituraCorrecta()` |
| `CP-CU19-89` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `lecturaClinica()` |
| `CP-CU19-90` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `operacionFallida()` |
| `CP-CU19-91` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `operacionDenegada()` |
| `CP-CU19-92` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `desactivarUsuario()` |
| `CP-CU19-93` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `medicoConsultaActividades()` |
| `CP-CU19-94` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `medicoConsultaAccesosClinicos()` |
| `CP-CU19-95` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `medicoPideUnEvento()` |
| `CP-CU19-96` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `sinSesion()` |
| `CP-CU19-97` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `faltaDesde()` |
| `CP-CU19-98` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `faltaHasta()` |
| `CP-CU19-99` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `fechaInexistente()` |
| `CP-CU19-100` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `resultadoDesconocido()` |
| `CP-CU19-101` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `eventoSinIdentificador()` |
| `CP-CU19-102` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `eventoConLetras()` |
| `CP-CU19-103` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `eventoCero()` |
| `CP-CU19-104` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `detalleCompleto()` |
| `CP-CU19-105` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `inicioDeSesionFallido()` |
| `CP-CU19-106` | `servidor` | `ServidorAuditoriaPruebasCU19Test` | `laAuditoriaNoImpideLaOperacion()` |
| `CP-CU19-107` | `cliente` | `GestorAuditoriaClientePruebasCU19Test` | `limitesValidos()` |
| `CP-CU19-108` | `cliente` | `GestorAuditoriaClientePruebasCU19Test` | `hastaUnDiaAntes()` |
| `CP-CU19-109` | `cliente` | `GestorAuditoriaClientePruebasCU19Test` | `unSoloEvento()` |
| `CP-CU19-110` | `cliente` | `GestorAuditoriaClientePruebasCU19Test` | `mensajesDeError()` |
| `CP-CU19-111` | `cliente` | `GestorAuditoriaClientePruebasCU19Test` | `pacienteInexistente()` |
| `CP-CU19-112` | `cliente` | `GestorAuditoriaClientePruebasCU19Test` | `fechasDeFebrero()` |
| `CP-CU19-113` | `cliente` | `ServicioAuditoriaSocketPruebasCU19Test` | `eventoIncompleto()` |
| `CP-CU19-114` | `cliente` | `ServicioAuditoriaSocketPruebasCU19Test` | `servidorQueNoResponde()` |
| `CP-CU19-115` | `cliente` | `ServicioAuditoriaEnMemoriaPruebasCU19Test` | `limitesDelPeriodo()` |
| `CP-CU19-116` | `cliente` | `ServicioAuditoriaEnMemoriaPruebasCU19Test` | `segundaPagina()` |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles propios (sin Mockito):** un servicio falso en el gestor del cliente y un servidor TCP de prueba para el socket.
- **Base de datos:** H2 en memoria con `MODE=MySQL` (`DEC-093`) y los scripts reales `01_esquema.sql` y `02_datos.sql`.
- **Servidor real:** `ServidorAuditoriaPruebasCU19Test` arranca el servidor completo, con sesión y permisos.
- **Determinismo:** `Clock.fixed` en las pruebas del servicio.
- **Defectos:** los 10 tests que detectan defectos llevan `@Disabled("DEF-CU19-0n: …")` para no romper el CI.
- **Exclusiones:** `es.uclm.esi.iso2.cliente.presentacion` fuera de la cobertura (`DEC-060`).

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
| `comun` | `ValidadorAuditoriaPruebasCU19Test` | 4 | 4 | 0 | 0 | 0 | 0.029 |
| `comun` | `PaginaEventosPruebasCU19Test` | 1 | 1 | 0 | 0 | 0 | 0.011 |
| `comun` | `ProtocoloAuditoriaPruebasCU19Test` | 3 | 3 | 0 | 0 | 0 | 0.034 |
| `comun` | `CatalogoAuditoriaPruebasCU19Test` | 2 | 1 | 0 | 0 | 1 | 0.055 |
| `servidor` | `AuditoriaDAOPruebasCU19Test` | 6 | 6 | 0 | 0 | 0 | 0.185 |
| `servidor` | `AuditoriaServicePruebasCU19Test` | 11 | 7 | 0 | 0 | 4 | 0.239 |
| `servidor` | `ServidorAuditoriaPruebasCU19Test` | 19 | 15 | 0 | 0 | 4 | 5.325 |
| `cliente` | `GestorAuditoriaClientePruebasCU19Test` | 6 | 5 | 0 | 0 | 1 | 0.048 |
| `cliente` | `ServicioAuditoriaSocketPruebasCU19Test` | 2 | 2 | 0 | 0 | 0 | 0.016 |
| `cliente` | `ServicioAuditoriaEnMemoriaPruebasCU19Test` | 2 | 2 | 0 | 0 | 0 | 0.008 |
| **Total** | — | **56** | **46** | **0** | **0** | **10** | **5.950** |

- Proyecto completo: 4039 tests (`comun` 704, `servidor` 1939 y `cliente` 1396), 0 fallos y 10 omitidos. BUILD SUCCESS.
- Antes se ejecutaron los 56 casos con los 10 activos: **fallaron esos 10** (9 fallos y 1 error) y pasaron los otros 46.

### 4.3 Cobertura de código (JaCoCo)

Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (`DEC-033`, `DEC-060`). Incluye también los tests de Pablo.

| Módulo | Paquete / Clase | Ramas cubiertas | % Ramas | % Líneas | % Instrucciones | Estado (≥ 75 %) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `comun` | `comun.dominio.ValidadorAuditoria` | `11 / 12` | `91.7 %` | `100.0 %` | `96.9 %` | ✅ |
| `comun` | `comun.dominio.CatalogoAuditoria` | `0 / 0` | `N/A (0 ramas)` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `comun.dominio.PaginaEventos` | `3 / 4` | `75.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `comun` | `comun.protocolo.ProtocoloAuditoria` | `45 / 56` | `80.4 %` | `99.1 %` | `97.9 %` | ✅ |
| **Resumen módulo** | **`comun`** | **`1262 / 1361`** | **`92.7 %`** | **`98.1 %`** | **`97.5 %`** | ✅ |
| `servidor` | `servidor.auditoria.AuditoriaDAO` | `23 / 28` | `82.1 %` | `92.9 %` | `93.3 %` | ✅ |
| `servidor` | `servidor.auditoria.AuditoriaService` | `30 / 32` | `93.8 %` | `91.8 %` | `94.9 %` | ✅ |
| `servidor` | `servidor.auditoria.AuditoriaEventos` | `7 / 10` | `70.0 %` | `100.0 %` | `100.0 %` | ⚠️ |
| `servidor` | `servidor.auditoria.AutorizacionAuditoria` | `2 / 2` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `servidor.auditoria.ResolutorPacienteAuditoria` | `8 / 10` | `80.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `servidor.red.OperacionesAuditoria` | `4 / 4` | `100.0 %` | `100.0 %` | `100.0 %` | ✅ |
| `servidor` | `servidor.red.ManejadorPeticiones` | `63 / 72` | `87.5 %` | `95.1 %` | `94.8 %` | ✅ |
| **Resumen módulo** | **`servidor`** | **`1836 / 2020`** | **`90.9 %`** | **`95.2 %`** | **`96.0 %`** | ✅ |
| `cliente` | `cliente.logica.GestorAuditoriaCliente` | `17 / 20` | `85.0 %` | `89.7 %` | `91.6 %` | ✅ |
| `cliente` | `cliente.logica.MensajesAuditoria` | `29 / 35` | `82.9 %` | `85.3 %` | `89.0 %` | ✅ |
| `cliente` | `cliente.logica.FormatosAuditoria` | `27 / 48` | `56.2 %` | `53.3 %` | `68.4 %` | ⚠️ |
| `cliente` | `cliente.servicio.ServicioAuditoriaSocket` | `7 / 8` | `87.5 %` | `100.0 %` | `100.0 %` | ✅ |
| `cliente` | `cliente.servicio.ServicioAuditoriaEnMemoria` | `41 / 48` | `85.4 %` | `93.3 %` | `94.0 %` | ✅ |
| `cliente` | `cliente.servicio.FabricaServicioAuditoria` | `11 / 12` | `91.7 %` | `100.0 %` | `100.0 %` | ✅ |
| **Resumen módulo** | **`cliente`** | **`3190 / 3376`** | **`94.5 %`** | **`98.1 %`** | **`98.3 %`** | ✅ |

- El umbral se aplica **por módulo** y los tres lo cumplen. Quedan por debajo, por sí solas, `FormatosAuditoria` (el nombre de cada módulo es una rama y no se prueban los 24) y `AuditoriaEventos` (3 ramas para sesiones nulas).

### 4.4 Defectos / No conformidades detectadas

| ID | Caso | Descripción | Gravedad |
| :--- | :--- | :--- | :--- |
| `DEF-CU19-01` | `CP-CU19-70`, `92` | Las altas y los cambios de usuarios y permisos (CU18) no se auditan (CA-01, RN-05) | **Alta** |
| `DEF-CU19-02` | `CP-CU19-91` | Lo denegado por permisos se guarda como `FALLO`, y el filtro «Denegado» no lo encuentra (RN-05) | Media |
| `DEF-CU19-03` | `CP-CU19-99`, `100` | Una fecha o un resultado mal escritos dan `PETICION_NO_VALIDA` sin decir el campo (FA-01, CA-08) | Baja |
| `DEF-CU19-04` | `CP-CU19-84`, `85` | Un usuario o una operación que no existen dan una lista vacía en vez de un error (FA-03) | Media |
| `DEF-CU19-05` | `CP-CU19-81` | El servidor acepta páginas de más de 50 eventos (RN-11) | Baja |
| `DEF-CU19-06` | `CP-CU19-82` | Con un número de página enorme responde `ERROR_INTERNO` | Baja |
| `DEF-CU19-07` | `CP-CU19-111` | Si el paciente no existe, el cliente no marca el filtro «Paciente» (FA-03) | Baja |
| `DEF-CU19-08` | Lectura del código | Si un campo se marca en rojo dos veces seguidas, sigue en rojo después de corregirlo | Baja |

**Por decidir con Pablo:** `BUSCAR_PACIENTE` y `BUSCAR_CITAS` muestran datos del paciente y no se auditan. El diseño los deja fuera y la RN-05 no es clara.

### 4.5 Rutas a los informes HTML generados
- **Surefire:** `comun/target/reports/surefire.html`, `servidor/target/reports/surefire.html`, `cliente/target/reports/surefire.html`
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`

### Reejecución tras las correcciones (15/12/2026)

Los 8 defectos se corrigen en la rama `bugfix/CU19-defectos`, fusionada en `develop` (PR #295). Se quitan los 10 `@Disabled` y se añaden 4 casos:

| ID | Entrada o estado | Resultado esperado |
| :--- | :--- | :--- |
| `CP-CU19-117` | Operación auditada, operación de CU19 y módulos `CU01` y `CU24` | Sin error |
| `CP-CU19-118` | Operación que no existe y módulos `CU00` y `CU25` | `CAMPO_NO_VALIDO` en operacion |
| `CP-CU19-119` | Filtrar por un usuario que solo tiene inicios de sesión fallidos | Sale su evento |
| `CP-CU19-120` | Cambiar el estado de un usuario y los permisos de un rol | Los eventos guardan qué usuario y qué rol |

Resultados de `mvn clean verify` (BUILD SUCCESS, 4043 tests sin fallos ni omitidos):

| Módulo | Clase de test | Ejecutados | Pasados | Fallidos | Errores | Omitidos | Tiempo (s) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `comun` | `ValidadorAuditoriaPruebasCU19Test` | 6 | 6 | 0 | 0 | 0 | 0.058 |
| `comun` | `PaginaEventosPruebasCU19Test` | 1 | 1 | 0 | 0 | 0 | 0.013 |
| `comun` | `ProtocoloAuditoriaPruebasCU19Test` | 3 | 3 | 0 | 0 | 0 | 0.038 |
| `comun` | `CatalogoAuditoriaPruebasCU19Test` | 2 | 2 | 0 | 0 | 0 | 0.035 |
| `servidor` | `AuditoriaDAOPruebasCU19Test` | 6 | 6 | 0 | 0 | 0 | 0.161 |
| `servidor` | `AuditoriaServicePruebasCU19Test` | 11 | 11 | 0 | 0 | 0 | 0.516 |
| `servidor` | `ServidorAuditoriaPruebasCU19Test` | 21 | 21 | 0 | 0 | 0 | 8.026 |
| `cliente` | `GestorAuditoriaClientePruebasCU19Test` | 6 | 6 | 0 | 0 | 0 | 0.046 |
| `cliente` | `ServicioAuditoriaSocketPruebasCU19Test` | 2 | 2 | 0 | 0 | 0 | 0.014 |
| `cliente` | `ServicioAuditoriaEnMemoriaPruebasCU19Test` | 2 | 2 | 0 | 0 | 0 | 0.006 |
| **Total** | — | **60** | **60** | **0** | **0** | **0** | **8.913** |

Cobertura de ramas por módulo: `comun` 1276/1375 (92,8 %), `servidor` 1846/2030 (90,9 %) y `cliente` 3188/3373 (94,5 %).

- Cambian dos comprobaciones de los tests de Pablo, que daban por bueno el comportamiento con defecto: una en `ManejadorPeticionesAuditoriaTest` (`DEF-CU19-02`) y otra en `OperacionesAuditoriaTest` (`DEF-CU19-03`).
- `DEF-CU19-08` es de la pantalla: está corregido en el código, pero **no se ha comprobado a mano**.

</details>

<details>
<summary><strong>Informe de pruebas — CU24: Crear copia de seguridad</strong></summary>

# Informe de pruebas — CU24: Crear copia de seguridad

- **Caso de uso:** CU24 — Crear copia de seguridad
- **Módulos probados:** `comun` / `servidor` / `cliente`
- **Criterio de diseño:** Clases de Equivalencia + Valores Límite (AVL) + Combinación *Each Use* (con aislamiento de clases inválidas)
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, DEC-033 / DEC-060)
- **Fecha:** 2026-12-15

---

## 1. Valores de prueba

### 1.1 Alcance y fuentes consultadas
- **Especificación:** `docs/casos-de-uso/CU24/CU24_Crear_copia_de_seguridad.docx` / `.pdf`
- **Diseño:** `docs/diseno/CU24/CU24_Diseno.md` (apartados 2, 3 y 7)
- **Decisiones aplicables:** DEC-164 a DEC-168, DEC-033, DEC-060, DEC-162
- **Clases bajo prueba:** `AlmacenCopias`, `CopiaSeguridadService`, `CopiaSeguridadException`, `VolcadorMysqldump`, `DatosConexionMysql`, `EjecutorProcesos`, `OperacionesCopiasSeguridad`, `ProtocoloCopiasSeguridad`, `CopiaSeguridad`, `ServicioCopiasSeguridadSocket`, `ServicioCopiasSeguridadEnMemoria`, `FabricaServicioCopiasSeguridad`, `GestorCopiasSeguridadCliente`, `FormatosCopiasSeguridad`, `MensajesCopiasSeguridad`, y el servidor completo (sockets + sesión + H2).

### 1.2 Variables, precondiciones, clases de equivalencia y valores límite

**Operación: `AlmacenCopias` (carpeta de copias)**

| Variable / Precondición | Clases válidas (CEV) |
|---|---|
| `carpeta` | CEV-1: existe / no existe |
| `nombreLibre` (fecha y hora) | CEV-2: fecha válida |
| `publicar` | CEV-3: destino libre |
| `descartar` | CEV-4: temporal existe / no existe |

**Operación: `CopiaSeguridadService`**

| Variable / Precondición | Clases válidas (CEV) |
|---|---|
| `copia en curso` | no hay |
| `volcador` | volcado correcto |
| `carpeta` | preparable |

**Operación: `VolcadorMysqldump` / `EjecutorProcesos` / `DatosConexionMysql`**

| Variable / Precondición | Clases válidas (CEV) |
|---|---|
| `proceso` | código 0 |
| `fichero volcado` | correcto (última línea `-- Dump completed`) |
| `contraseña` | normal |
| `URL JDBC` | `jdbc:mysql://host[:puerto]/BD[?par]` |

**Operación: protocolo (`ProtocoloCopiasSeguridad`, `OperacionesCopiasSeguridad`) y cliente**

| Variable / Precondición | Clases válidas (CEV) |
|---|---|
| `petición` | `CREAR` / `LISTAR` sin argumentos |
| `respuesta` | copia; listas 0, 1, 2 |
| `servicio` | lanza `COPIA_EN_CURSO` |
| `sesión` | sobre `SESION;token;…` válido |
| `servidor socket` | responde |
| `configuración` | modo memoria / socket |
| `tamaño` | — |

### 1.3 Reglas de negocio y flujos alternativos / excepción cubiertos
- **Reglas de negocio:** RN-03 (nombres sin sustituir), RN-04 (una copia a la vez), RN-05 (solo se publica el volcado correcto), RN-07 (lista), RN-08 (sin rutas ni contraseñas), RN-10 (10 minutos).
- **Flujos alternativos y excepción:** FA-03 / FA-04 (destino no escribible), FA-08 (sin conexión), sesión de CU23.
- **Criterios de aceptación:** CA-10 (restauración: verificación manual, ver observaciones), CA-13 (cobertura JaCoCo).

---

## 2. Combinarlos

Se aplica *Each Use* sobre clases y límites válidos y aislamiento individual de cada clase inválida, tal y como fija el diseño (§7).

### 2.1 Casos de la especificación y del diseño (CP-CU24-01 a 64)

| ID | Clase | ID | Clase |
|---|---|---|---|
| CP-CU24-01 | `AlmacenCopias` | CP-CU24-33 | `OperacionesCopiasSeguridad` |
| CP-CU24-02 | `AlmacenCopias` | CP-CU24-34 | `OperacionesCopiasSeguridad` |
| CP-CU24-03 | `AlmacenCopias` | CP-CU24-35 | `OperacionesCopiasSeguridad` |
| CP-CU24-04 | `AlmacenCopias` | CP-CU24-36 | `ProtocoloCopiasSeguridad` |
| CP-CU24-05 | `AlmacenCopias` | CP-CU24-37 | `ProtocoloCopiasSeguridad` |
| CP-CU24-06 | `AlmacenCopias` | CP-CU24-38 | `ProtocoloCopiasSeguridad` |
| CP-CU24-07 | `AlmacenCopias` | CP-CU24-39 | `ServicioCopiasSeguridadSocket` |
| CP-CU24-08 | `AlmacenCopias` | CP-CU24-40 | `ServicioCopiasSeguridadSocket` |
| CP-CU24-09 | `AlmacenCopias` | CP-CU24-41 | `ServicioCopiasSeguridadSocket` |
| CP-CU24-10 | `AlmacenCopias` | CP-CU24-42 | `ServicioCopiasSeguridadEnMemoria` |
| CP-CU24-11 | `DatosConexionMysql` | CP-CU24-43 | `GestorCopiasSeguridadCliente` |
| CP-CU24-12 | `DatosConexionMysql` | CP-CU24-44 | `GestorCopiasSeguridadCliente` |
| CP-CU24-13 | `DatosConexionMysql` | CP-CU24-45 | `GestorCopiasSeguridadCliente` |
| CP-CU24-14 | `EjecutorProcesos` | CP-CU24-46 | `GestorCopiasSeguridadCliente` |
| CP-CU24-15 | `EjecutorProcesos` | CP-CU24-47 | `FormatosCopiasSeguridad` |
| CP-CU24-16 | `VolcadorMysqldump` | CP-CU24-48 | `FormatosCopiasSeguridad` |
| CP-CU24-17 | `VolcadorMysqldump` | CP-CU24-49 | `CopiaSeguridad` |
| CP-CU24-18 | `VolcadorMysqldump` | CP-CU24-50 | `ProtocoloCopiasSeguridad` |
| CP-CU24-19 | `VolcadorMysqldump` | CP-CU24-51 | `EjecutorProcesos` |
| CP-CU24-20 | `VolcadorMysqldump` | CP-CU24-52 | `EjecutorProcesos` |
| CP-CU24-21 | `VolcadorMysqldump` | CP-CU24-53 | `Servidor` |
| CP-CU24-22 | `VolcadorMysqldump` | CP-CU24-54 | `Servidor` |
| CP-CU24-23 | `VolcadorMysqldump` | CP-CU24-55 | `DatosConexionMysql` |
| CP-CU24-24 | `VolcadorMysqldump` | CP-CU24-56 | `VolcadorMysqldump` |
| CP-CU24-25 | `IVolcadorBaseDatos` | CP-CU24-57 | `CopiaSeguridadService` |
| CP-CU24-26 | `CopiaSeguridadService` | CP-CU24-58 | `AlmacenCopias` |
| CP-CU24-27 | `CopiaSeguridadService` | CP-CU24-59 | `ServicioCopiasSeguridadSocket` |
| CP-CU24-28 | `CopiaSeguridadService` | CP-CU24-60 | `ServicioCopiasSeguridadSocket` |
| CP-CU24-29 | `CopiaSeguridadService` | CP-CU24-61 | `ServicioCopiasSeguridadEnMemoria` |
| CP-CU24-30 | `CopiaSeguridadService` | CP-CU24-62 | `FabricaServicioCopiasSeguridad` |
| CP-CU24-31 | `CopiaSeguridadService` | CP-CU24-63 | `GestorCopiasSeguridadCliente` |
| CP-CU24-32 | `OperacionesCopiasSeguridad` | CP-CU24-64 | `FormatosCopiasSeguridad` |

### 2.2 Casos inválidos y de excepción
Cada clase inválida se aísla en su propio caso dentro de la tabla anterior (`09`, `13`, `14`, `21–25`, `27–29`, `33`, `37`, `40–41`, `44–45`, `49–52`, `54`, `56–57`, `59–60`, `62–63`). No se duplican aquí.

### 2.3 Casos adicionales de caja blanca (cobertura de ramas) — auditoría de huecos

| ID | Operación / Clase | Precondición / Estado |
|---|---|---|
| CP-CU24-65 | `AlmacenCopias.prepararCarpeta` | Carpeta existente sin permiso de escritura (solo POSIX y sin `root`) |
| CP-CU24-66 | `Servidor` (sesión) | Petición `LISTAR_COPIAS_SEGURIDAD` sin sobre |
| CP-CU24-67 | `AlmacenCopias.publicar` | `.parcial` creado y carpeta sin permiso de escritura (POSIX, no `root`) |
| CP-CU24-68 | `FabricaServicioCopiasSeguridad.crear` | Puerto `0` en modo socket (`IllegalArgumentException`) |
| CP-CU24-69 | `FabricaServicioCopiasSeguridad.crear` | Propiedades vacías o en blanco (valores por defecto de host y puerto) |

---

## 3. Escribir el test

### 3.1 Trazabilidad entre casos de prueba y tests JUnit 6

| ID Caso | Módulo | Clase de test |
|---|---|---|
| CP-CU24-01…10, 58, 65, 67 | `servidor` | `AlmacenCopiasTest` |
| CP-CU24-26…31, 57 | `servidor` | `CopiaSeguridadServiceTest` |
| CP-CU24-11…13, 55 | `servidor` | `DatosConexionMysqlTest` |
| CP-CU24-14, 15, 51, 52 | `servidor` | `EjecutorProcesosTest` |
| CP-CU24-16…25, 56 | `servidor` | `VolcadorMysqldumpTest` |
| CP-CU24-32…35 | `servidor` | `OperacionesCopiasSeguridadTest` |
| CP-CU24-53, 54, 66 | `servidor` | `ServidorCopiasSeguridadTest` |
| CP-CU24-36…38, 50 | `comun` | `ProtocoloCopiasSeguridadTest` |
| CP-CU24-49 | `comun` | `CopiaSeguridadTest` |
| CP-CU24-39…41, 59, 60 | `cliente` | `ServicioCopiasSeguridadSocketTest` |
| CP-CU24-42, 61 | `cliente` | `ServicioCopiasSeguridadEnMemoriaTest` |
| CP-CU24-43…46, 63 | `cliente` | `GestorCopiasSeguridadClienteTest` |
| CP-CU24-47, 48, 64 | `cliente` | `FormatosCopiasSeguridadTest` |
| CP-CU24-62, 68, 69 | `cliente` | `FabricaServicioCopiasSeguridadTest` |

### 3.2 Dobles de prueba, fixtures y notas de implementación
- **Dobles / Stubs propios:** `VolcadoFalso` (volcador falso de CU24), volcadores y ejecutores falsos con lambdas o clases anónimas sobre `IVolcadorBaseDatos` / `IEjecutorProcesos`, y servidores de socket simulados en el cliente. Sin Mockito (no hay dependencia de mocks en ningún `pom.xml`).
- **Fixtures y determinismo:** `Clock.fixed` (`23:58:00` del `14/12/2026`, `Europe/Madrid`), `@TempDir` para las carpetas de copias, H2 en memoria con `MODE=MySQL` y `ScriptSql` en el test de integración del servidor, y sesión real de `admin1` (CU23).
- **Exclusiones:** Capa `es.uclm.esi.iso2.cliente.presentacion` excluida del cálculo de cobertura (DEC-060).

---

## 4. Informes

### 4.1 Comandos ejecutados
```bash
mvn clean verify        # en comun, servidor y cliente

### 4.2 Resultados de ejecución (Maven Surefire)

| Módulo | Clase de test | Estado |
|---|---|---|
| `comun` | `CopiaSeguridadTest` | OK (0 fallos, 0 omitidos) |
| `comun` | `ProtocoloCopiasSeguridadTest` | OK (0 fallos, 0 omitidos) |
| `servidor` | `AlmacenCopiasTest` | OK (13 tests: 0 fallos, 0 omitidos en Linux CI; 2 omitidos en Windows) |
| `servidor` | `CopiaSeguridadServiceTest` | OK (0 fallos, 0 omitidos) |
| `servidor` | `DatosConexionMysqlTest` | OK (0 fallos, 0 omitidos) |
| `servidor` | `EjecutorProcesosTest` | OK (4 tests: 0 fallos, 0 omitidos) |
| `servidor` | `VolcadorMysqldumpTest` | OK (0 fallos, 0 omitidos) |
| `servidor` | `OperacionesCopiasSeguridadTest` | OK (0 fallos, 0 omitidos) |
| `servidor` | `ServidorCopiasSeguridadTest` | OK (0 fallos, 0 omitidos) |
| `cliente` | `FormatosCopiasSeguridadTest` | OK (0 fallos, 0 omitidos) |
| `cliente` | `GestorCopiasSeguridadClienteTest` | OK (0 fallos, 0 omitidos) |
| `cliente` | `FabricaServicioCopiasSeguridadTest` | OK (0 fallos, 0 omitidos) |
| `cliente` | `ServicioCopiasSeguridadEnMemoriaTest` | OK (0 fallos, 0 omitidos) |
| `cliente` | `ServicioCopiasSeguridadSocketTest` | OK (0 fallos, 0 omitidos) |
| **Total CU24** | **69 casos (`CP-CU24-01` a `CP-CU24-69`)** | **BUILD SUCCESS (0 fallos; ejecutados en Linux CI: OK)** |

### 4.3 Cobertura de código (JaCoCo)
Umbral mínimo exigido: **≥ 75 % de cobertura de ramas (`BRANCH`)** por módulo (DEC-033, DEC-060). El check de JaCoCo pasa en los tres módulos:

| Módulo | Paquetes / Clases de CU24 cubiertas | Cobertura de ramas del módulo |
|---|---|---|
| `comun` | `dominio.CopiaSeguridad`, `dominio.MotivoFalloCopia`, `protocolo.ProtocoloCopiasSeguridad` | **92.80 %** (1276 ramas cubiertas) |
| `servidor` | `copiasseguridad.AlmacenCopias`, `AlmacenCopias.Entrada`, `CopiaSeguridadException`, `CopiaSeguridadService`, `DatosConexionMysql`, `EjecutorProcesos`, `IVolcadorBaseDatos`, `ResultadoProceso`, `VolcadorMysqldump`, `red.OperacionesCopiasSeguridad` | **90.94 %** (1846 ramas cubiertas) |
| `cliente` | `logica.GestorCopiasSeguridadCliente`, `ResultadoCopiasSeguridad`, `FormatosCopiasSeguridad`, `MensajesCopiasSeguridad`, `servicio.ServicioCopiasSeguridadSocket`, `FabricaServicioCopiasSeguridad`, `ServicioCopiasSeguridadEnMemoria`, `ExcepcionServicioCopiasSeguridad` | **94.57 %** (3190 ramas cubiertas) |

### 4.4 Defectos / No conformidades detectadas
- **Ninguno detectado:** los 69 casos ejecutados pasaron en verde (ejecutados en Linux CI: `OK`, `Skipped: 0`).

**Observaciones (no son defectos de código):**
- **RN-09** (solo el administrador) se cumple de forma provisional: no hay mecanismo de denegación por rol en CU24 (pendiente de CU18).
- **Restauración:** verificación manual según `CU24_Diseno.md` §5 (fuera del alcance de la aplicación, DEC-164), con acta en la wiki; requisito de menos de 30 minutos.
- **«Sin espacio»:** no cubierto (no es testeable de forma fiable en unitarias).
- **«Ruta inválida» y nombre nulo/vacío/caracteres especiales:** sin comportamiento documentado más allá de `CP-CU24-05/07/36/37/49`.
- **FA-09** se cita en el test `CP-CU24-53`, pero no aparece en `CU24_Diseno.md`; la exigencia de sesión está en el código (`exigirSesion`) y en el diseño §3 (DEC-162).

### 4.5 Rutas a los informes generados
- **Surefire:** `comun/target/surefire-reports/`, `servidor/target/surefire-reports/`, `cliente/target/surefire-reports/` (XML).
- **JaCoCo:** `comun/target/site/jacoco/index.html`, `servidor/target/site/jacoco/index.html`, `cliente/target/site/jacoco/index.html`.

</details>
