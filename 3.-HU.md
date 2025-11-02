# Historias de Usuario

## 4.1 Autenticación

### 4.1.1 Registro de Usuario
|Identificador|HU001|
|------|------|
|Nombre|Registro de Usuario|
|Descripción|Como usuario nuevo, quiero registrarme en el sistema seleccionando mi rol (administrador o empleado), para poder acceder a la plataforma según mis responsabilidades.|
|Wireframe|<img width="896" height="803" alt="image" src="https://github.com/user-attachments/assets/1eade1aa-58ec-4145-ae63-ec36ad570e95" />|
|Criterios de Aceptación|1. El campo de Correo Electrónico no puede estar vacío|
||2. El campo de Contraseña no puede estar vacío|
||3. El correo electrónico debe tener un formato válido|
||4. La contraseña debe tener un mínimo de 6 caracteres|
||5. Debo seleccionar obligatoriamente mi rol: Administrador o Empleado|
||6. El sistema debe verificar que el correo no esté registrado previamente|
||7. Tras un registro exitoso, el usuario debe ver un mensaje de confirmación|
||8. El sistema debe redirigir automáticamente al login después del registro exitoso|

---

### 4.1.2 Inicio de Sesión - Administrador
|Identificador|HU002|
|------|------|
|Nombre|Iniciar Sesión como Administrador|
|Descripción|Como administrador, quiero iniciar sesión con mi correo y contraseña, para acceder al panel de administración y gestión de tareas.|
|Wireframe|<img width="896" height="717" alt="image" src="https://github.com/user-attachments/assets/abb0f869-3db3-424d-9eab-7a4f7188963a" />|
|Criterios de Aceptación|1. El campo de Correo Electrónico no puede estar vacío|
||2. El campo de Contraseña no puede estar vacío|
||3. El sistema debe validar que las credenciales sean correctas|
||4. El sistema debe verificar que mi rol sea "Administrador"|
||5. Si las credenciales son incorrectas, debe mostrar un mensaje de error claro|
||6. Debo ser redirigido al dashboard de administración con opciones de gestión de tareas|
||7. La sesión debe mantenerse activa por 30 minutos de inactividad|
||8. Debo poder cerrar sesión manualmente|

---

### 4.1.3 Inicio de Sesión - Empleado
|Identificador|HU003|
|------|------|
|Nombre|Iniciar Sesión como Empleado|
|Descripción|Como empleado, quiero iniciar sesión con mi correo y contraseña, para acceder a mis tareas asignadas.|
|Wireframe|<img width="891" height="718" alt="image" src="https://github.com/user-attachments/assets/9496ecf8-d4e5-497c-9cad-7f75dd189865" />|
|Criterios de Aceptación|1. El campo de Correo Electrónico no puede estar vacío|
||2. El campo de Contraseña no puede estar vacío|
||3. El sistema debe validar que las credenciales sean correctas|
||4. El sistema debe verificar que mi rol sea "Empleado"|
||5. Si las credenciales son incorrectas, debe mostrar un mensaje de error claro|
||6. Debo ser redirigido al dashboard de empleado con mis tareas asignadas|
||7. No debo tener acceso a funciones de administración|
||8. La sesión debe mantenerse activa por 30 minutos de inactividad|
||9. Debo poder cerrar sesión manualmente|

---

## 4.2 Gestión de Tareas - Administrador

### 4.2.1 Crear Nueva Tarea
|Identificador|HU004|
|------|------|
|Nombre|Crear Tarea|
|Descripción|Como administrador, quiero crear nuevas tareas especificando título, descripción, prioridad y fecha de entrega, para posteriormente asignarlas a los empleados.|
|Wireframe|<img width="901" height="804" alt="image" src="https://github.com/user-attachments/assets/d6b848c5-52a3-49a5-bfad-0a00e9161c74" />|
|Criterios de Aceptación|1. Solo usuarios con rol Administrador pueden acceder a esta función|
||2. El campo Título no puede estar vacío|
||3. El campo Fecha de Entrega no puede estar vacío|
||4. La fecha de entrega no puede ser anterior a la fecha actual|
||5. La prioridad debe ser seleccionable entre: Alta, Media, Baja|
||6. El campo Descripción es opcional|
||7. Tras crear la tarea, debe mostrar un mensaje de confirmación|
||8. La tarea creada debe aparecer en la lista de "Tareas Sin Asignar"|
||9. Debe redirigir automáticamente a la opción de asignar la tarea|

---

### 4.2.2 Asignar Tarea a Empleados
|Identificador|HU005|
|------|------|
|Nombre|Asignar Tarea|
|Descripción|Como administrador, quiero asignar tareas a empleados específicos, para distribuir el trabajo y responsabilidades del equipo.|
|Wireframe|<img width="893" height="776" alt="image" src="https://github.com/user-attachments/assets/33f7bc1a-badf-4b0f-9982-ac2c9a1e952e" />|
|Criterios de Aceptación|1. Solo usuarios con rol Administrador pueden asignar tareas|
||2. Debo poder ver la lista completa de empleados registrados|
||3. Debo poder seleccionar uno o varios empleados para asignar la misma tarea|
||4. Cada empleado debe mostrar su carga de trabajo actual (número de tareas activas)|
||5. El sistema debe confirmar la acción antes de realizar la asignación|
||6. El sistema debe notificar automáticamente a todos los empleados asignados|
||7. Debe registrarse la asignación con fecha, hora y administrador responsable|
||8. La tarea debe aparecer inmediatamente en el dashboard de los empleados asignados|
||9. La tarea debe cambiar de estado "Sin Asignar" a "Asignada"|

---

### 4.2.3 Reasignar Tarea
|Identificador|HU006|
|------|------|
|Nombre|Reasignar Tarea|
|Descripción|Como administrador, quiero reasignar una tarea de un empleado a otro, para redistribuir la carga laboral cuando sea necesario.|
|Wireframe|<img width="898" height="855" alt="image" src="https://github.com/user-attachments/assets/765b0f5f-99a6-443b-b640-397bac4ae50e" />|
|Criterios de Aceptación|1. Solo usuarios con rol Administrador pueden reasignar tareas|
||2. Debo poder ver el empleado actualmente asignado|
||3. Debo poder seleccionar un nuevo empleado de la lista disponible|
||4. El sistema debe mostrar la carga de trabajo de cada empleado|
||5. Puedo agregar un motivo opcional de la reasignación|
||6. El sistema debe solicitar confirmación antes de reasignar|
||7. El sistema debe notificar tanto al empleado anterior como al nuevo|
||8. Debe registrarse el historial completo de reasignaciones|
||9. La tarea debe desaparecer del dashboard del empleado anterior|
||10. La tarea debe aparecer inmediatamente en el dashboard del nuevo empleado|

---

### 4.2.4 Modificar Fecha de Entrega
|Identificador|HU007|
|------|------|
|Nombre|Modificar Fecha de Entrega|
|Descripción|Como administrador, quiero modificar la fecha de entrega de una tarea, para ajustar los plazos según las necesidades del proyecto.|
|Wireframe|<img width="898" height="777" alt="image" src="https://github.com/user-attachments/assets/a72e1e6d-6ffe-4952-93c0-87ad8949cbc2" />|
|Criterios de Aceptación|1. Solo usuarios con rol Administrador pueden modificar fechas|
||2. La nueva fecha no puede estar vacía|
||3. La nueva fecha no puede ser anterior a la fecha actual|
||4. El sistema debe mostrar claramente la fecha actual antes de modificarla|
||5. Puedo agregar un motivo opcional del cambio|
||6. Debe solicitar confirmación antes de guardar el cambio|
||7. El sistema debe registrar el cambio con usuario, fecha y hora|
||8. Debe notificar a todos los empleados asignados sobre el cambio de fecha|
||9. Debe mostrar un mensaje de confirmación después del cambio exitoso|
||10. El historial de cambios de fecha debe ser visible|

---

## 4.3 Gestión de Tareas - Empleado

### 4.3.1 Visualizar Dashboard de Tareas Asignadas
|Identificador|HU008|
|------|------|
|Nombre|Dashboard de Empleado|
|Descripción|Como empleado, quiero ver todas mis tareas asignadas organizadas por estado y prioridad, para conocer mi carga de trabajo y priorizar mis actividades.|
|Wireframe|<img width="908" height="916" alt="image" src="https://github.com/user-attachments/assets/5a786589-2a7f-4271-997f-f132aca1b641" />|
|Criterios de Aceptación|1. Solo debo ver las tareas que fueron asignadas a mí por el administrador|
||2. Las tareas deben estar agrupadas por estado: Pendiente, En Progreso, Completada, Bloqueada|
||3. Debo poder ver un contador de tareas por cada estado|
||4. Las tareas próximas a vencer (menos de 48 horas) deben resaltarse visualmente|
||5. Debo poder ordenar las tareas por: prioridad, fecha de entrega o fecha de asignación|
||6. Cada tarea debe mostrar: título, prioridad, fecha de entrega, estado|
||7. El dashboard debe actualizarse automáticamente cuando se me asignen nuevas tareas|
||8. Debo poder hacer clic en una tarea para ver sus detalles completos|
||9. No debo poder ver tareas asignadas a otros empleados|
||10. Debe mostrar quién me asignó cada tarea (nombre del administrador)|

---

### 4.3.2 Actualizar Estado de Tarea
|Identificador|HU009|
|------|------|
|Nombre|Actualizar Estado de Tarea|
|Descripción|Como empleado, quiero actualizar el estado de mis tareas asignadas, para reflejar el avance real de mi trabajo e informar al administrador.|
|Wireframe|<img width="909" height="699" alt="image" src="https://github.com/user-attachments/assets/a598cc07-a9d8-4b45-8eb0-0f0656f81ac0" />|
|Criterios de Aceptación|1. Solo puedo actualizar el estado de tareas asignadas a mí|
||2. Los estados disponibles son: Pendiente, En Progreso, Completada, Bloqueada|
||3. El cambio de estado debe registrarse con fecha, hora y usuario|
||4. Si marco una tarea como "Bloqueada", debo agregar un comentario obligatorio explicando el motivo|
||5. El campo de comentario para bloqueo no puede estar vacío|
||6. El cambio de estado debe ser visible inmediatamente en mi dashboard|
||7. El sistema debe notificar al administrador sobre cada cambio de estado|
||8. No debe requerir recarga de página para ver el cambio reflejado|
||9. El historial de cambios de estado debe ser visible|
||10. No puedo eliminar, reasignar o modificar fechas de tareas (solo el administrador)|

---

## 4.4 Comunicación

### 4.4.1 Agregar Comentarios - Administrador
|Identificador|HU010|
|------|------|
|Nombre|Comentar en Tareas como Administrador|
|Descripción|Como administrador, quiero agregar comentarios en cualquier tarea del sistema, para dar indicaciones, feedback o solicitar información a los empleados.|
|Wireframe|<img width="907" height="819" alt="image" src="https://github.com/user-attachments/assets/afa95e14-32f2-4803-bb14-76f3684ddbf2" />|
|Criterios de Aceptación|1. Puedo comentar en cualquier tarea del sistema (asignadas o sin asignar)|
||2. El campo de comentario no puede estar vacío|
||3. Los comentarios deben mostrar mi nombre, rol "Administrador", fecha y hora|
||4. Los comentarios deben aparecer en orden cronológico|
||5. Todos los empleados asignados a la tarea deben recibir notificación|
||6. El comentario debe aparecer inmediatamente sin recargar la página|
||7. Debo poder ver todos los comentarios históricos de cualquier tarea|
||8. Mi comentario debe distinguirse visualmente del de los empleados|

---

### 4.4.2 Agregar Comentarios - Empleado
|Identificador|HU011|
|------|------|
|Nombre|Comentar en Tareas como Empleado|
|Descripción|Como empleado, quiero agregar comentarios en mis tareas asignadas, para reportar avances, hacer consultas o informar sobre problemas.|
|Wireframe|<img width="914" height="817" alt="image" src="https://github.com/user-attachments/assets/9bda30fa-629a-4504-9c7e-8d1b95e289df" />|
|Criterios de Aceptación|1. Solo puedo comentar en tareas asignadas a mí|
||2. El campo de comentario no puede estar vacío|
||3. Los comentarios deben mostrar mi nombre, rol "Empleado", fecha y hora|
||4. Los comentarios deben aparecer en orden cronológico|
||5. El administrador que asignó la tarea debe recibir notificación|
||6. Otros empleados asignados a la misma tarea deben recibir notificación|
||7. El comentario debe aparecer inmediatamente sin recargar la página|
||8. Debo poder ver todos los comentarios históricos de mis tareas|
||9. No puedo comentar en tareas de otros empleados|

---

## 4.5 Notificaciones

### 4.5.1 Notificaciones para Administrador
|Identificador|HU012|
|------|------|
|Nombre|Recibir Notificaciones como Administrador|
|Descripción|Como administrador, quiero recibir notificaciones sobre cambios en las tareas, para monitorear el progreso del equipo y reaccionar a problemas.|
|Wireframe|<img width="906" height="836" alt="image" src="https://github.com/user-attachments/assets/46f8e646-6bda-48a9-a1d6-349a5c735046" />|
|Criterios de Aceptación|1. Recibo notificación cuando un empleado cambie el estado de una tarea|
||2. Recibo notificación cuando una tarea sea marcada como "Bloqueada"|
||3. Recibo notificación cuando un empleado complete una tarea|
||4. Recibo notificación cuando un empleado comente en una tarea|
||5. Las notificaciones deben mostrarse en tiempo real sin recargar la página|
||6. Debe existir un contador visible de notificaciones no leídas|
||7. Puedo marcar notificaciones individuales como leídas|
||8. Puedo marcar todas las notificaciones como leídas de una vez|
||9. Las notificaciones deben incluir un enlace directo a la tarea relacionada|
||10. Las notificaciones deben mostrar: tipo de evento, empleado involucrado, tarea y timestamp|

---

### 4.5.2 Notificaciones para Empleado
|Identificador|HU013|
|------|------|
|Nombre|Recibir Notificaciones como Empleado|
|Descripción|Como empleado, quiero recibir notificaciones sobre mis tareas asignadas, para estar informado de cambios y fechas importantes.|
|Wireframe|<img width="904" height="847" alt="image" src="https://github.com/user-attachments/assets/c62a2d06-cf82-4ec9-a2fa-2d38cddf24cb" />|
|Criterios de Aceptación|1. Recibo notificación cuando me asignen una nueva tarea|
||2. Recibo notificación cuando me reasignen una tarea|
||3. Recibo notificación 24 horas antes de que venza una tarea asignada a mí|
||4. Recibo notificación cuando el administrador modifique la fecha de mi tarea|
||5. Recibo notificación cuando el administrador comente en mis tareas|
||6. Recibo notificación cuando otro empleado comente en una tarea compartida|
||7. Las notificaciones deben mostrarse en tiempo real sin recargar la página|
||8. Debe existir un contador visible de notificaciones no leídas|
||9. Puedo marcar notificaciones como leídas|
||10. Las notificaciones deben incluir un enlace directo a la tarea relacionada|
||11. No debo recibir notificaciones de tareas que no me están asignadas|

---

## 4.6 Reportes

### 4.6.1 Generar Reportes de Productividad
|Identificador|HU014|
|------|------|
|Nombre|Generación de Reportes|
|Descripción|Como administrador, quiero generar reportes de productividad individual y del equipo completo, para evaluar el desempeño y tomar decisiones informadas.|
|Wireframe|<img width="805" height="868" alt="image" src="https://github.com/user-attachments/assets/83cec779-057c-4b4d-bd8e-f069ba2dfe5b" />|
|Criterios de Aceptación|1. Solo usuarios con rol Administrador pueden generar reportes|
||2. Puedo seleccionar el tipo: Individual (por empleado) o General (todo el equipo)|
||3. Si selecciono Individual, debo elegir el empleado específico|
||4. Puedo seleccionar el período: Semanal, Mensual, Trimestral o Personalizado|
||5. Si selecciono Personalizado, debo elegir fecha de inicio y fin|
||6. El reporte debe mostrar: tareas completadas, en progreso, pendientes y bloqueadas|
||7. Debe mostrar porcentaje de cumplimiento de fechas de entrega|
||8. Debe incluir gráficos visuales de la información (barras, pastel)|
||9. Debe incluir ranking de empleados por productividad (en reporte general)|
||10. La generación no debe tardar más de 8 segundos|
||11. Puedo exportar el reporte en formato PDF|
||12. Puedo exportar el reporte en formato Excel|