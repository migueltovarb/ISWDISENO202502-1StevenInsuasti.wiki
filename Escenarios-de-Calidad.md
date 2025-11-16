# Escenarios de Calidad (EC)

Estos escenarios están diseñados para validar el cumplimiento de los Requerimientos No Funcionales (RNF) de nuestro sistema.

| No | Atributo | RNF Relacionado | Estímulo (Prueba) | Respuesta esperada | Medida de éxito |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **EC01** | Seguridad | RNF001 | Registrar 5 usuarios y consultar documentos en BD | Contraseñas cifradas (no legibles) | "0/5 en texto plano; todas con hash (p. ej., BCrypt)" |
| **EC02** | Seguridad | RNF002 | 5 solicitudes a /api/reservas sin token o con token inválido | Acceso bloqueado | 100% → 401/403; ninguna 2xx |
| **EC03** | Rendimiento | RNF003 | 20 solicitudes concurrentes a GET /api/disponibilidad?fecha=... | Respuestas correctas sin error | Promedio ≤ 3 s; 0 respuestas 5xx |
| **EC04** | Fiabilidad | RNF004 | "Enviar 5 peticiones erróneas (IDs inexistentes, fechas invertidas)" | "JSON de error claro, sin alterar BD" | "5/5 devuelven {status,message,timestamp} ; 0 cambios en datos" |
| **EC05** | Mantenibilidad | RNF005 | Agregar regla “máx. 2 reservas activas por día” y ejecutar endpoints existentes | Sistema sigue estable | 100% de endpoints previos responden 2xx tras el cambio |
| **EC06** | Disponibilidad | RNF007 | "Iniciar sesión, esperar 5 min y llamar endpoint; luego 35 min y repetir" | Activa a los 5 min; expira a los 35 min | 2xx a 5 min; 401 (expirada) a 35 min |
| **EC07** | Auditoría | RNF006 | "Realizar: reservar, cancelar, bloquear, check-in/out" | Eventos quedan registrados | "100% de operaciones críticas con traza {usuario,acción,fecha}" |

