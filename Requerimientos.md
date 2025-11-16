# Requerimientos

Esta página detalla las especificaciones funcionales y no funcionales del Sistema de Gestión de Turnos en Laboratorios.

---

## Requerimientos Funcionales (RQF)

Los RQF definen las operaciones y tareas que el sistema debe permitir realizar al usuario.

| ID | Descripción |
| :--- | :--- |
| **RQF001** | Registro de usuario (estudiante o profesor) con nombre, correo, contraseña y rol. |
| **RQF002** | Inicio de sesión por correo y contraseña. |
| **RQF003** | Visualizar disponibilidad por laboratorio o PC y por franja horaria (hoy y fechas futuras). |
| **RQF004** | Búsqueda y filtrado por laboratorio, tipo de puesto (PC/solo espacio), fecha y hora. |
| **RQF005** | Reservar una franja horaria para un PC o puesto disponible (1 usuario por puesto/slot). |
| **RQF006** | Cancelar una reserva futura por parte del estudiante. |
| **RQF007** | Check-in del estudiante al inicio de la franja (marcar asistencia) y check-out al finalizar. |
| **RQF008** | Liberación automática del puesto si no hay check-in en los primeros X minutos (ej. 20min). |
| **RQF009** | Control de aforo por laboratorio y por franja (no permitir reservas por encima del cupo). |
| **RQF010** | Notificaciones al estudiante: creación/cancelación de reserva, recordatorio previo, cambios de disponibilidad. |
| **RQF011** | El Profesor puede bloquear equipos o laboratorios completos por mantenimiento, con rango de fechas/horas y motivo. |
| **RQF012** | Mostrar al profesor el historial de bloqueos y permitir desbloquear. |
| **RQF013** | Listar reservas del usuario (próximas y pasadas) con estado: Programada, En curso, Completada, Cancelada, Expirada. |

---

## Requerimientos No Funcionales (RNF)

Los RNF definen los criterios de calidad, atributos y restricciones del sistema.

| Categoría | ID | Descripción |
| :--- | :--- | :--- |
| **SEGURIDAD** | **RNF001** | Contraseñas cifradas antes de almacenar. |
| | **RNF002** | Acceso restringido por autenticación y rol (estudiante/profesor) para endpoints protegidos. |
| **RENDIMIENTO** | **RNF003** | Tiempo promedio de respuesta ≤ 3 s bajo carga normal (hasta 20 usuarios simultáneos). |
| **FIABILIDAD** | **RNF004** | Manejo de errores con respuestas JSON consistentes sin comprometer datos (códigos 4xx/5xx apropiados). |
*MANTENIBILIDAD** | **RNF005** | Modularidad para agregar nuevas reglas de reserva sin romper módulos existentes. |
| | **RNF006** | Registrar auditoría de operaciones críticas (reservar, cancelar, bloquear/desbloquear, check-in/out). |
| **DISPONIBILIDAD** | **RNF007** | Mantener sesión activa hasta cierre manual o expiración configurada (p. ej., 30 min de inactividad). |

