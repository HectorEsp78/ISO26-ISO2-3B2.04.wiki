# Gestión de la calidad

## Plan de gestión de la calidad

| Documento | Descripción | PDF |
| :--- | :--- | :---: |
| Gestión de la calidad | Plan de gestión de la calidad | [<img src="https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/blob/develop/docs/planificacion/img/pdf.svg?raw=true" alt="PDF Gestión de la calidad" width="40">](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/blob/develop/docs/planificacion/Plan_de_Gestion_de_la_Calidad.pdf) |

## Requisitos de calidad

Los requisitos de calidad que nos corresponden son RF22, RF23 y RF24, que se corresponden con los casos de uso CU22, CU23 y CU24.

| Requisito | Característica | Cómo lo medimos | CU e iteración |
| :--- | :--- | :--- | :--- |
| RF22. Guardar estados en progreso antes de confirmar una operación compleja | Fiabilidad: tolerancia a fallos y recuperación | Al interrumpir una operación en las pruebas, el 100 % se recupera o se revierte sin datos inconsistentes | CU22, It12 |
| RF23. Autenticación segura antes de acceder a cualquier funcionalidad | Seguridad: autenticidad y confidencialidad | 0 accesos sin autenticar en las pruebas, contraseñas con hash y sal, bloqueo tras 5 intentos fallidos | CU23, It23 |
| RF24. Copia de seguridad de la base de datos en cualquier momento | Fiabilidad: capacidad de recuperación | Restauración completa verificada en menos de 30 minutos en el entorno de pruebas | CU24, It24 |

## Cómo verificamos cada requisito de calidad
Resumen del apartado 3.4 del plan (versión 2.0). Las pruebas son JUnit 6, se ejecutan con `mvn verify` y las lanza la integración continua (check **build**) en cada pull request.

| Requisito | Cómo lo verificamos | Se cumple si |
| :--- | :--- | :--- |
| RF22 · Fiabilidad (CU22) | Pruebas de integración que interrumpen una operación compleja a mitad (excepción simulada, cierre de la conexión, parada del servidor) y comprueban en la base de datos que se deshace entera o se puede recuperar | 100 % de interrupciones sin datos a medias |
| RF23 · Seguridad (CU23) | Cada operación del protocolo sin sesión debe rechazarse; se lee la base de datos para ver que la contraseña va con hash y sal; 5 intentos fallidos bloquean la cuenta. Hasta It23, usuarios simulados | 0 accesos sin autenticar, bloqueo al 5.º intento |
| RF24 · Fiabilidad (CU24) | Copia, borrado y restauración de la base de datos de pruebas, comparando filas por tabla y cronometrando | Datos idénticos en menos de 30 min |
| Auditoría (RF19) | Prueba que accede a datos clínicos y comprueba el registro de usuario, fecha y recurso | Cada acceso tiene registro |
| Integraciones (RF20) | Interfaz + simulador por sistema externo; pruebas también con el sistema externo caído | Pasan sin conexión real |
| Modularidad | Build desde cero en la integración continua y revisión del pull request (el cliente no usa el servidor, sin dependencias nuevas sin DEC) | Build en verde |
| Cobertura | JaCoCo (`jacoco:check`) en cada `mvn verify` | ≥ 75 % de ramas por módulo (DEC-060) |
| Adecuación funcional | Pruebas cruzadas por otro integrante (DEC-052) contra los criterios de aceptación | Informe en «Informes de pruebas» |

Detalle completo, con quién lo hace, cuándo y qué evidencia queda: apartado 3.4 del [Plan de gestión de la calidad](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/blob/develop/docs/planificacion/Plan_de_Gestion_de_la_Calidad.pdf).

[← Volver al inicio](Home)