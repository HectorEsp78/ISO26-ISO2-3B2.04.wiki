# Gestión de la calidad

## Requisitos de calidad

Los requisitos de calidad que nos corresponden son RF22, RF23 y RF24, que se corresponden con los casos de uso CU22, CU23 y CU24.

| Requisito | Característica | Cómo lo medimos | CU e iteración |
| :--- | :--- | :--- | :--- |
| RF22. Guardar estados en progreso antes de confirmar una operación compleja | Fiabilidad: tolerancia a fallos y recuperación | Al interrumpir una operación en las pruebas, el 100 % se recupera o se revierte sin datos inconsistentes | CU22, It12 |
| RF23. Autenticación segura antes de acceder a cualquier funcionalidad | Seguridad: autenticidad y confidencialidad | 0 accesos sin autenticar en las pruebas, contraseñas con hash y sal, bloqueo tras 5 intentos fallidos | CU23, It23 |
| RF24. Copia de seguridad de la base de datos en cualquier momento | Fiabilidad: capacidad de recuperación | Restauración completa verificada en menos de 30 minutos en el entorno de pruebas | CU24, It24 |

[← Volver al inicio](Home)
