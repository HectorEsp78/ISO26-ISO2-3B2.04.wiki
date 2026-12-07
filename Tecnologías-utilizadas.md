# Tecnologías utilizadas

Tecnologías del proyecto según las indicaciones de la profesora y lo acordado en el [Acta 5](Acta-5).

## Arquitectura

El sistema es una aplicación **cliente/servidor** con patrón MVC y programación orientada a interfaces. Lo importante es que se vea bien la **separación entre cliente y servidor**. No hace falta usar tecnología web.

```
Cliente (JavaFX)  ⇄  sockets TCP (DEC-039)  ⇄  Servidor (Java)  ⇄  Base de datos MySQL
```

## Tecnologías por ámbito

| Ámbito | Tecnología | Notas |
|---|---|---|
| Lenguaje | Java 21 | Igual en el `pom.xml` y en la integración continua |
| Cliente | JavaFX | Aplicación de escritorio. Se configura con Maven (dependencias `org.openjfx`) |
| Comunicación cliente-servidor | Sockets TCP | Decidido en la DEC-039: cada mensaje ocupa una línea de texto en UTF-8 |
| Servidor | Java | Es el único que se conecta a la base de datos |
| Base de datos | MySQL | Acceso con JDBC. Scripts SQL en `servidor/src/main/resources/sql/` (DEC-031 y DEC-092) |
| Construcción | Maven multimódulo | Padre `radiodiagnostico` con los módulos `comun`, `servidor` y `cliente` (DEC-058) |
| Pruebas | JUnit 6 (`org.junit.jupiter`) | Cobertura con JaCoCo e informes con Surefire (`mvn site`) |
| Control de versiones | Git y GitHub | Git Flow, issues, pull requests y tablero Projects |
| Integración continua | GitHub Actions | `mvn -B verify` en cada push y pull request a `main` y `develop` |
| Asistente de IA | GitHub Copilot | Los prompts se guardan en el repositorio por caso de uso |
| Entorno de desarrollo | Visual Studio Code | Extension Pack for Java |
| Modelado | Visual Paradigm y PlantUML | Diagramas en `docs/diagramas/<CUxx>/`; los de análisis y diseño, en PlantUML (DEC-094) |
| Comunicación del equipo | Microsoft Teams | Reuniones semanales, martes a las 11:30 |

## Base de datos de prueba

Cualquier miembro del equipo debe poder montar la base de datos rápido con el script SQL del repositorio:

1. Instalar MySQL y crear un usuario local.
2. Ejecutar el script SQL de creación y carga de datos de prueba.
3. Configurar la conexión del servidor con los datos de ese usuario.

## Decisiones tomadas

- Comunicación entre cliente y servidor: sockets TCP (DEC-039).
- Scripts SQL: `00_usuario.sql`, `01_esquema.sql` y `02_datos.sql` en `servidor/src/main/resources/sql/` (DEC-092).
- Conexión a MySQL: valores de desarrollo en `servidor/src/main/resources/servidor.properties`, que se pueden sustituir con propiedades del sistema o variables de entorno para no subir contraseñas reales (DEC-092).

## Indicaciones de la profesora

> No hace falta usar tecnología web. El cliente lo hacéis con JavaFX, y la comunicación con el servidor la podéis hacer como veáis (sockets, una API REST sencilla...). Lo importante es que se vea bien la separación entre cliente y servidor.
>
> Para los datos, sí: usad una base de datos MySQL a la que se conecte el servidor.
>
> Os recomiendo configurar JavaFX con maven. Dejad también en el repositorio un script SQL que cree las tablas y meta unos datos de prueba, para que cualquiera pueda montar la base de datos rápido.
>
> Aparte de eso, seguid con lo que ya usamos en el laboratorio: GitHub para el repositorio, JUnit para las pruebas, etc. Si tenéis alguna duda, me decís.

[← Volver al inicio](Home)
