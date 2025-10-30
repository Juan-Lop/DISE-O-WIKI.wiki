# Historias de Usuario

## 4.1 Autenticación y Gestión de Usuarios

### 4.1.1 Registro de Usuario
|Identificador|HU001|
|------|------|
|Nombre|Registro de Usuario|
|Descripción|Como usuario nuevo (administrador o empleado), quiero registrarme en el sistema usando mi correo electrónico y contraseña, para poder acceder a la plataforma de gestión de tareas.|
|Wireframe|<img width="890" height="887" alt="image" src="https://github.com/user-attachments/assets/1961b855-7f27-4eb6-885a-ca9ab9ee9a9c" />|
|Criterios de Aceptación|1. El campo de Correo Electrónico no puede estar vacío|
||2. El campo de Contraseña no puede estar vacío|
||3. El correo electrónico debe tener un formato válido|
||4. La contraseña debe tener un mínimo de 6 caracteres|
||5. Debo seleccionar mi rol: Administrador o Empleado|
||6. El sistema debe verificar que el correo no esté registrado previamente|
||7. Tras un registro exitoso, el usuario debe ver un mensaje de confirmación|
||8. El sistema debe redirigir automáticamente al login después del registro exitoso|

---

### 4.1.2 Inicio de Sesión
|Identificador|HU002|
|------|------|
|Nombre|Iniciar Sesión|
|Descripción|Como usuario registrado, quiero iniciar sesión con mi correo y contraseña, para acceder a mis funcionalidades según mi rol.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. El campo de Correo Electrónico no puede estar vacío|
||2. El campo de Contraseña no puede estar vacío|
||3. El sistema debe validar que las credenciales sean correctas|
||4. Si las credenciales son incorrectas, debe mostrar un mensaje de error claro|
||5. Al iniciar sesión correctamente, debe redirigir al dashboard según el rol (Admin o Empleado)|
||6. La sesión debe mantenerse activa por 30 minutos de inactividad|
||7. El usuario debe poder cerrar sesión manualmente|

---

## 4.2 Gestión de Tareas - Administrador

### 4.2.1 Crear Nueva Tarea
|Identificador|HU003|
|------|------|
|Nombre|Crear Tarea|
|Descripción|Como administrador, quiero crear una nueva tarea especificando título, descripción, prioridad y fecha de entrega, para poder asignarla posteriormente a un empleado.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. Solo los usuarios con rol Administrador pueden acceder a esta función|
||2. El campo Título no puede estar vacío|
||3. El campo Fecha de Entrega no puede estar vacío|
||4. La fecha de entrega no puede ser anterior a la fecha actual|
||5. La prioridad debe ser seleccionable entre: Alta, Media, Baja|
||6. El campo Descripción es opcional pero recomendado|
||7. Tras crear la tarea exitosamente, debe mostrar un mensaje de confirmación|
||8. La tarea creada debe aparecer en la lista de tareas sin asignar|

---

### 4.2.2 Asignar Tarea a Empleado
|Identificador|HU004|
|------|------|
|Nombre|Asignar Tarea|
|Descripción|Como administrador, quiero asignar tareas a empleados específicos, para distribuir el trabajo entre el equipo.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. Solo los usuarios con rol Administrador pueden asignar tareas|
||2. Debo poder ver la lista completa de empleados disponibles|
||3. Debo poder seleccionar uno o varios empleados para asignar la tarea|
||4. El sistema debe confirmar la acción antes de realizar la asignación|
||5. El sistema debe notificar automáticamente a los empleados asignados|
||6. Debe registrarse la asignación con fecha, hora y administrador que la realizó|
||7. La tarea debe aparecer inmediatamente en el dashboard del empleado asignado|
||8. La tarea debe cambiar de estado "Sin asignar" a "Asignada"|

---

### 4.2.3 Reasignar Tarea
|Identificador|HU005|
|------|------|
|Nombre|Reasignar Tarea|
|Descripción|Como administrador, quiero reasignar una tarea de un empleado a otro, para redistribuir la carga laboral cuando sea necesario.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. Solo los usuarios con rol Administrador pueden reasignar tareas|
||2. Debo poder ver el empleado actualmente asignado|
||3. Debo poder seleccionar un nuevo empleado de la lista|
||4. El sistema debe solicitar confirmación antes de reasignar|
||5. El sistema debe notificar tanto al empleado anterior como al nuevo|
||6. Debe registrarse el historial de reasignaciones|
||7. La tarea debe desaparecer del dashboard del empleado anterior|
||8. La tarea debe aparecer inmediatamente en el dashboard del nuevo empleado|

---

### 4.2.4 Modificar Fecha de Entrega
|Identificador|HU006|
|------|------|
|Nombre|Modificar Fecha de Entrega|
|Descripción|Como administrador, quiero modificar la fecha de entrega de una tarea, para ajustar los plazos según las necesidades del proyecto.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. Solo los usuarios con rol Administrador pueden modificar fechas|
||2. La nueva fecha no puede estar vacía|
||3. La nueva fecha no puede ser anterior a la fecha actual|
||4. El sistema debe mostrar la fecha actual antes de modificarla|
||5. Debe solicitar confirmación antes de guardar el cambio|
||6. El sistema debe registrar el cambio con usuario, fecha y hora|
||7. Debe notificar al empleado asignado sobre el cambio de fecha|
||8. Debe mostrar un mensaje de confirmación después del cambio exitoso|

---

## 4.3 Gestión de Tareas - Empleado

### 4.3.1 Visualizar Tareas Asignadas
|Identificador|HU007|
|------|------|
|Nombre|Dashboard de Empleado|
|Descripción|Como empleado, quiero ver todas mis tareas asignadas organizadas por estado y prioridad, para conocer mi carga de trabajo.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. Solo debo ver las tareas que me fueron asignadas a mí|
||2. Las tareas deben estar agrupadas por estado (Pendiente, En Progreso, Completada, Bloqueada)|
||3. Debo poder ordenar las tareas por prioridad o fecha de entrega|
||4. Las tareas próximas a vencer (menos de 48 horas) deben resaltarse|
||5. Debe mostrar un contador de tareas por cada estado|
||6. El dashboard debe actualizarse automáticamente cuando se asignen nuevas tareas|
||7. Debo poder hacer clic en una tarea para ver sus detalles completos|

---

### 4.3.2 Actualizar Estado de Tarea
|Identificador|HU008|
|------|------|
|Nombre|Actualizar Estado|
|Descripción|Como empleado, quiero actualizar el estado de mis tareas asignadas (pendiente, en progreso, completada, bloqueada), para reflejar el avance real de mi trabajo.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. Solo puedo actualizar el estado de tareas asignadas a mí|
||2. Los estados disponibles deben ser: Pendiente, En Progreso, Completada, Bloqueada|
||3. El cambio de estado debe registrarse con fecha, hora y usuario|
||4. Si marco una tarea como "Bloqueada", debo agregar un comentario obligatorio explicando el motivo|
||5. El cambio de estado debe ser visible inmediatamente en mi dashboard|
||6. El sistema debe notificar al administrador sobre el cambio de estado|
||7. No debe requerir recarga de página para ver el cambio reflejado|
||8. No puedo eliminar o reasignar tareas, solo cambiar su estado|

---

## 4.4 Comunicación y Colaboración

### 4.4.1 Agregar Comentarios a Tareas
|Identificador|HU009|
|------|------|
|Nombre|Agregar Comentarios|
|Descripción|Como usuario (administrador o empleado), quiero agregar comentarios en una tarea, para comunicar avances, dudas o información relevante.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. El campo de comentario no puede estar vacío|
||2. Los comentarios deben mostrar nombre del autor, rol, fecha y hora|
||3. Los comentarios deben aparecer en orden cronológico (del más antiguo al más reciente)|
||4. Debe notificar al administrador y al empleado asignado cuando se agregue un comentario|
||5. Debo poder ver todos los comentarios históricos de la tarea|
||6. El comentario debe aparecer inmediatamente sin recargar la página|
||7. Los administradores pueden ver comentarios de todas las tareas|
||8. Los empleados solo pueden ver comentarios de sus tareas asignadas|

---

## 4.5 Notificaciones

### 4.5.1 Sistema de Notificaciones
|Identificador|HU010|
|------|------|
|Nombre|Recibir Notificaciones|
|Descripción|Como usuario, quiero recibir notificaciones sobre eventos importantes relacionados con las tareas, para estar informado en tiempo real.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. Los empleados deben recibir notificación cuando se les asigne una nueva tarea|
||2. Los empleados deben recibir notificación 24 horas antes de que venza una tarea|
||3. Los administradores deben recibir notificación cuando un empleado cambie el estado de una tarea|
||4. Los administradores deben recibir notificación cuando una tarea sea marcada como "Bloqueada"|
||5. Todos deben recibir notificación cuando se agregue un comentario en tareas relevantes|
||6. Las notificaciones deben mostrarse en tiempo real sin recargar la página|
||7. Debe existir un contador visible de notificaciones no leídas|
||8. Debo poder marcar notificaciones como leídas|
||9. Las notificaciones deben incluir un enlace directo a la tarea relacionada|

---

## 4.6 Reportes y Análisis

### 4.6.1 Generar Reportes de Productividad
|Identificador|HU011|
|------|------|
|Nombre|Generación de Reportes|
|Descripción|Como administrador, quiero generar reportes de productividad individual y del equipo, para evaluar el desempeño y tomar decisiones informadas.|
|Wireframe|*[Pendiente]*|
|Criterios de Aceptación|1. Solo los usuarios con rol Administrador pueden generar reportes|
||2. Puedo seleccionar el tipo de reporte: Individual (por empleado) o General (todo el equipo)|
||3. Puedo seleccionar el período: Semanal, Mensual, Trimestral o Personalizado|
||4. Si selecciono Personalizado, debo elegir fecha de inicio y fin|
||5. El reporte debe mostrar tareas completadas, en progreso, pendientes y bloqueadas|
||6. Debe mostrar porcentaje de cumplimiento de fechas de entrega|
||7. Debe incluir gráficos visuales de la información|
||8. La generación no debe tardar más de 8 segundos|
||9. Puedo exportar el reporte en formato PDF|
||10. Puedo exportar el reporte en formato Excel|
||11. El reporte debe incluir ranking de empleados por productividad|