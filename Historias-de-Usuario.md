# Historias de Usuario

A continuación, se detallan las historias de usuario para el Sistema de Gestión de Turnos en Laboratorios.

---

## HU001 — Registro de usuario

| Identificador | HU001 |
| :------------ | :---- |
| **Nombre** | Registro de usuario |
| **Descripción** | Como usuario (estudiante o profesor), quiero registrarme con mis datos y rol, para usar el sistema. |
| **Criterios de Aceptación** | * Formulario: nombre, correo, contraseña, rol. <br> * Campos obligatorios; correo con formato válido; contraseña ≥ 8 caracteres. <br> * El correo no debe existir; si existe → 400 con mensaje “Correo ya registrado”. <br> * La contraseña se almacena cifrada (RNF001). <br> * Respuesta JSON de registro exitoso. |
| ** Wireframes ** | <img width="1130" height="498" alt="image" src="https://github.com/user-attachments/assets/2b84a31c-b8d4-4347-bfda-a4dfd62ac0a6" /> |


---

## HU002 — Inicio de sesión

| Identificador | HU002 |
| :------------ | :---- |
| **Nombre** | Inicio de sesión |
| **Descripción** | Como usuario, quiero iniciar sesión con mi correo y contraseña, para acceder a las funciones según mi rol. |
| **Criterios de Aceptación** | * Valida credenciales contra BD. <br> * Incorrectas → 401; correctas → sesión iniciada (RNF007). <br> * Devuelve JSON con rol y token/sesión. |
| ** Wireframes ** | <img width="1103" height="536" alt="image" src="https://github.com/user-attachments/assets/eaae61f0-4e52-4307-a1a7-754f405ce5eb" /> |

---

## HU003 — Ver disponibilidad por franja

| Identificador | HU003 |
| :------------ | :---- |
| **Nombre** | Ver disponibilidad por franja |
| **Descripción** | Como estudiante, quiero ver la disponibilidad por laboratorio/PC y fecha, para elegir un horario. |
| **Criterios de Aceptación** | * Filtros: laboratorio, fecha, rango horario, tipo de puesto. <br> * Solo muestra slots disponibles (considera bloqueos y reservas confirmadas). <br> * Si no hay disponibilidad, mensaje informativo. <br> * Respuesta JSON con slots y estado. |
| ** Wireframes ** | <img width="1103" height="536" alt="image" src="https://github.com/user-attachments/assets/4d4b332d-a7e5-4773-8cff-243c4747bfe0" /> |


---

## HU004 — Reservar franja

| Identificador | HU004 |
| :------------ | :---- |
| **Nombre** | Reservar franja |
| **Descripción** | Como estudiante, quiero reservar un PC o puesto para una franja, para asegurar mi lugar. |
| **Criterios de Aceptación** | * Requiere autenticación (RNF002). <br> * Valida que el slot esté libre y que no exceda el aforo del laboratorio (RQF009). <br> * Crea reserva con id, estado “Programada”, hora inicio/fin, recurso asignado. <br> * Envía notificación de confirmación (RQF010). <br> * Conflictos → 409; éxito → 201 con JSON. |
| ** Wireframes ** |<img width="1139" height="614" alt="image" src="https://github.com/user-attachments/assets/70b9f60d-f6cf-4c32-838b-96125afab5cd" />|


---

## HU005 — Cancelar reserva

| Identificador | HU005 |
| :------------ | :---- |
| **Nombre** | Cancelar reserva |
| **Descripción** | Como estudiante, quiero cancelar mi reserva antes de que inicie, para liberar el recurso. |
| **Criterios de Aceptación** | * Requiere autenticación y ser dueño de la reserva. <br> * Si ya inició, no permite cancelar; sugiere check-out. <br> * Cambia estado a “Cancelada”; notifica (RQF010). <br> * Respuesta 200 con JSON. |
| ** Wireframes ** | <img width="1058" height="435" alt="image" src="https://github.com/user-attachments/assets/363b46f5-c553-4ab0-a6f0-fa3a5c67a554" /> |


---

## HU006 — Check-in / Check-out

| Identificador | HU006 |
| :------------ | :---- |
| **Nombre** | Check-in / Check-out |
| **Descripción** | Como estudiante, quiero marcar mi llegada y salida, para usar formalmente el puesto. |
| **Criterios de Aceptación** | * Check-in permitido desde T-10 min hasta T+10 min del inicio. <br> * Sin check-in en ventana → estado “Expirada” y liberación automática (RQF008). <br> * Check-out disponible desde Tfin-10 min hasta Tfin+10 min; al hacer check-out → “Completada”. <br> * Respuestas JSON claras; auditoría (RNF006). |
| ** Wireframes ** | <img width="937" height="746" alt="image" src="https://github.com/user-attachments/assets/ee304a1e-88c5-4878-85fe-d8410295a64a" /> |


---

## HU007 — Notificaciones al estudiante

| Identificador | HU007 |
| :------------ | :---- |
| **Nombre** | Notificaciones al estudiante |
| **Descripción** | Como estudiante, quiero recibir avisos de mis reservas y cambios, para estar informado. |
| **Criterios de Aceptación** | * Se envían en: creación, cancelación, recordatorio (p. ej., 1h antes), liberación por no check-in, cambio por bloqueo. <br> * Medio: correo o push HTTP/SMTP configurado; fallas se registran (RNF004). <br> * Mensajes legibles con datos clave. |
| ** Wireframes ** | <img width="885" height="359" alt="image" src="https://github.com/user-attachments/assets/c90da14e-afaf-46fc-9a87-af628cf5e738" /> |


---

## HU008 — Bloquear equipos/labs (Profesor)

| Identificador | HU008 |
| :------------ | :---- |
| **Nombre** | Bloquear equipos/labs (Profesor) |
| **Descripción** | Como profesor, quiero bloquear equipos o laboratorios por mantenimiento, para evitar reservas en ese periodo. |
| **Criterios de Aceptación** | * Requiere autenticación con rol profesor (RNF002). <br> * Selecciona: alcance (equipo/s o laboratorio), inicio, fin, motivo. <br> * Afecta disponibilidad de los slots solapados (RQF003). <br> * Si existen reservas afectadas futuras, se marcan “Cancelada por mantenimiento” y se notifica a los estudiantes (RQF010). <br> * 201 en éxito; 400 si fechas inválidas; 404 si equipo inexistente. |
| ** Wireframes ** | <img width="1119" height="438" alt="image" src="https://github.com/user-attachments/assets/8ab3edf2-9603-4653-9f8b-0e40b97fa937" /> |


---

## HU009 — Desbloquear / gestionar bloqueos

| Identificador | HU009 |
| :------------ | :---- |
| **Nombre** | Desbloquear / gestionar bloqueos |
| **Descripción** | Como profesor, quiero listar y gestionar mis bloqueos, para revertirlos cuando corresponda. |
| **Criterios de Aceptación** | * Listado con filtros (vigentes, pasados). <br> * Desbloquear vuelve disponibles los slots futuros. <br> * Auditoría de quién/cuándo (RNF006). <br> * JSON de confirmación. |
| ** Wireframes ** | |<img width="921" height="310" alt="image" src="https://github.com/user-attachments/assets/779b4f46-c76b-42ed-9d22-d40a36e6494f" /> |


---

## HU010 — Ver mis reservas

| Identificador | HU010 |
| :------------ | :---- |
| **Nombre** | Ver mis reservas |
| **Descripción** | Como estudiante, quiero ver mis reservas y estados, para controlar mis tiempos. |
| **Criterios de Aceptación** | * Lista próximas/pasadas ordenadas por fecha. <br> * Incluye acciones disponibles (cancelar, hacer check-in si aplica). <br> * 200 con JSON; 204 si vacío. |
| ** Wireframes ** | <img width="921" height="372" alt="image" src="https://github.com/user-attachments/assets/dc7a9e10-61af-41ae-a8ae-288b3b5ab918" /> |
