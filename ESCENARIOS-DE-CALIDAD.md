# 4. Escenarios de Calidad


## EC01 - Tiempo de Respuesta en Operaciones Normales
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC01|
|**Atributo de Calidad**|Rendimiento (RN01)|
|**Escenario**|Un empleado accede al sistema para actualizar el estado de una tarea asignada durante horario laboral normal|
|**Estímulo**|El empleado hace clic en el botón "Actualizar Estado" y selecciona "En Progreso"|
|**Fuente del Estímulo**|Usuario con rol Empleado autenticado en el sistema|
|**Entorno**|Sistema con carga normal (30 usuarios concurrentes), red estable|
|**Artefacto**|Módulo de gestión de tareas y base de datos|
|**Respuesta**|El sistema procesa la solicitud, actualiza el estado en la base de datos y notifica al administrador|
|**Medida de Respuesta**|• El cambio de estado se refleja en la interfaz del empleado en **menos de 3 segundos**<br>• La notificación se envía al administrador inmediatamente<br>• No se presenta ningún error en la operación<br>• El historial de cambios se registra correctamente|

---

## EC02 - Tiempo de Generación de Reportes
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC02|
|**Atributo de Calidad**|Rendimiento (RN01)|
|**Escenario**|Un administrador solicita generar un reporte de productividad general del equipo con datos de 250 tareas del mes actual|
|**Estímulo**|El administrador selecciona "Reporte General", período "Mensual" y hace clic en "Generar Reporte"|
|**Fuente del Estímulo**|Usuario con rol Administrador desde el módulo de reportes|
|**Entorno**|Sistema con carga media (40 usuarios concurrentes), horario laboral|
|**Artefacto**|Módulo de reportes, base de datos y motor de análisis|
|**Respuesta**|El sistema consulta la base de datos, procesa los datos de todos los empleados y genera el reporte visual con gráficos|
|**Medida de Respuesta**|• El reporte se genera y muestra en pantalla en **menos de 8 segundos**<br>• Los datos mostrados son precisos y actualizados<br>• Los gráficos y ranking se renderizan correctamente<br>• Las opciones de exportación (PDF/Excel) están disponibles|

---

## EC03 - Autenticación Diferenciada por Rol
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC03|
|**Atributo de Calidad**|Funcionalidad y Seguridad (RF02)|
|**Escenario**|Un administrador y un empleado inician sesión en el sistema con credenciales válidas|
|**Estímulo**|Ambos usuarios ingresan su correo y contraseña correctamente y hacen clic en "Iniciar Sesión"|
|**Fuente del Estímulo**|Dos usuarios desde la página de login|
|**Entorno**|Sistema en operación normal, navegador Chrome|
|**Artefacto**|Módulo de autenticación y sistema de roles|
|**Respuesta**|El sistema valida las credenciales, identifica el rol y redirige a cada usuario al dashboard correspondiente|
|**Medida de Respuesta**|• El administrador es redirigido al **dashboard de administración** con opciones de gestión de tareas<br>• El empleado es redirigido al **dashboard de empleado** con sus tareas asignadas<br>• Cada usuario solo ve las funcionalidades de su rol<br>• El proceso de autenticación y redirección toma menos de 2 segundos|

---

## EC04 - Disponibilidad del Sistema
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC04|
|**Atributo de Calidad**|Disponibilidad (RN02)|
|**Escenario**|El sistema está en funcionamiento durante un mes calendario completo (30 días)|
|**Estímulo**|Administradores y empleados intentan acceder al sistema en diferentes momentos del día|
|**Fuente del Estímulo**|Múltiples usuarios durante horario de 8:00 AM a 10:00 PM|
|**Entorno**|Operación normal del sistema, mantenimiento programado los domingos de 2:00 AM a 4:00 AM|
|**Artefacto**|Infraestructura completa (servidor, base de datos, aplicación web)|
|**Respuesta**|El sistema responde a las solicitudes de acceso y operaciones de los usuarios|
|**Medida de Respuesta**|• El sistema está disponible **al menos el 95%** del tiempo durante el mes<br>• Las ventanas de mantenimiento no exceden 4 horas mensuales<br>• Los usuarios son notificados con 24 horas de anticipación sobre mantenimientos<br>• No hay interrupciones no planificadas mayores a 1 hora|

---

## EC05 - Seguridad de Contraseñas
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC05|
|**Atributo de Calidad**|Seguridad (RN03)|
|**Escenario**|Nuevos usuarios (administrador y empleado) intentan registrarse con diferentes contraseñas|
|**Estímulo**|Los usuarios ingresan contraseñas en el formulario de registro|
|**Fuente del Estímulo**|Usuarios no autenticados en la página de registro|
|**Entorno**|Conexión HTTPS, navegador web actualizado|
|**Artefacto**|Módulo de autenticación, validación y almacenamiento seguro|
|**Respuesta**|El sistema valida la fortaleza de las contraseñas y las almacena de forma segura|
|**Medida de Respuesta**|• El sistema **rechaza** contraseñas con menos de 6 caracteres mostrando mensaje claro<br>• Las contraseñas se almacenan **encriptadas** usando bcrypt<br>• No se almacena la contraseña en texto plano en ningún momento<br>• La validación ocurre en tiempo real mientras el usuario escribe|

---

## EC06 - Seguridad de Control de Acceso por Roles
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC06|
|**Atributo de Calidad**|Seguridad (RN04)|
|**Escenario**|Un empleado intenta acceder directamente a funcionalidades exclusivas de administrador modificando la URL del navegador|
|**Estímulo**|El empleado cambia manualmente la URL a "/admin/crear-tarea" o "/admin/reportes"|
|**Fuente del Estímulo**|Usuario con rol Empleado autenticado intentando acceso no autorizado|
|**Entorno**|Sistema en operación normal, usuario autenticado como Empleado|
|**Artefacto**|Sistema de autorización y middleware de seguridad|
|**Respuesta**|El sistema valida el rol del usuario en el servidor antes de procesar la petición|
|**Medida de Respuesta**|• El sistema **rechaza** la petición y retorna error 403 (Forbidden)<br>• El empleado es redirigido a su dashboard con mensaje de acceso denegado<br>• El intento de acceso se registra en los logs de auditoría<br>• La validación ocurre en el **servidor**, no solo en el frontend<br>• No se expone información sensible en el mensaje de error|

---

## EC07 - Capacidad de Usuarios Concurrentes
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC07|
|**Atributo de Calidad**|Rendimiento (RN05)|
|**Escenario**|50 usuarios (10 administradores y 40 empleados) acceden simultáneamente al sistema durante una jornada laboral|
|**Estímulo**|Los usuarios inician sesión y realizan operaciones normales: administradores crean y asignan tareas, empleados actualizan estados|
|**Fuente del Estímulo**|Múltiples usuarios desde diferentes ubicaciones y dispositivos|
|**Entorno**|Horario laboral pico (9:00 AM - 11:00 AM), red estable|
|**Artefacto**|Servidor de aplicaciones, base de datos y balanceador de carga|
|**Respuesta**|El sistema procesa todas las solicitudes de los usuarios concurrentes|
|**Medida de Respuesta**|• Todas las operaciones se completan en los tiempos esperados (< 3 segundos)<br>• **No hay degradación** notable del rendimiento<br>• No se presentan errores de conexión o timeout<br>• La tasa de error es menor al 1%<br>• Los usuarios no experimentan retrasos perceptibles|

---

## EC08 - Compatibilidad de Navegadores
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC08|
|**Atributo de Calidad**|Compatibilidad (RN06)|
|**Escenario**|Administradores y empleados acceden al sistema desde diferentes navegadores web|
|**Estímulo**|Los usuarios intentan usar todas las funcionalidades principales en Chrome 120, Firefox 121 y Edge 120|
|**Fuente del Estímulo**|Usuarios en diferentes sistemas operativos (Windows, macOS, Linux)|
|**Entorno**|Navegadores actualizados, conexión estable a internet|
|**Artefacto**|Interfaz web del sistema (frontend)|
|**Respuesta**|La aplicación se renderiza y funciona correctamente en todos los navegadores probados|
|**Medida de Respuesta**|• Todas las funcionalidades operan correctamente en Chrome, Firefox y Edge<br>• Los formularios de creación de tareas funcionan igual en todos<br>• Las notificaciones en tiempo real se muestran correctamente<br>• Los dashboards se visualizan sin distorsiones<br>• No se presentan errores de JavaScript específicos de navegador|

---

## EC09 - Diseño Responsivo
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC09|
|**Atributo de Calidad**|Usabilidad (RN07)|
|**Escenario**|Empleados acceden al sistema desde dispositivos móviles para actualizar el estado de sus tareas durante trabajo remoto|
|**Estímulo**|Empleados inician sesión y actualizan estados de tareas desde smartphone (375px) y tablet (768px)|
|**Fuente del Estímulo**|Empleados en movimiento o trabajo remoto|
|**Entorno**|Conexión móvil 4G/WiFi, dispositivos Android e iOS|
|**Artefacto**|Interfaz web responsiva del sistema|
|**Respuesta**|La aplicación se adapta al tamaño de pantalla del dispositivo|
|**Medida de Respuesta**|• La interfaz se adapta correctamente a resoluciones desde **360px de ancho**<br>• Todos los elementos (botones, campos) son accesibles y funcionales<br>• Los textos son legibles sin necesidad de zoom<br>• Los botones tienen tamaño táctil apropiado (mínimo 44px)<br>• El dashboard de tareas se reorganiza verticalmente en móviles<br>• La navegación es intuitiva en dispositivos táctiles|

---

## EC10 - Usabilidad Diferenciada por Rol
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC10|
|**Atributo de Calidad**|Usabilidad (RN08)|
|**Escenario**|Un nuevo administrador y un nuevo empleado usan el sistema por primera vez sin capacitación previa|
|**Estímulo**|El administrador intenta crear y asignar una tarea; el empleado intenta actualizar el estado de una tarea asignada|
|**Fuente del Estímulo**|Usuarios nuevos en su primer acceso al sistema|
|**Entorno**|Primer uso del sistema, sin tutorial previo ni documentación|
|**Artefacto**|Interfaz de usuario completa (dashboards, formularios, navegación)|
|**Respuesta**|Los usuarios navegan por el sistema e intentan completar las tareas objetivo|
|**Medida de Respuesta**|• El **administrador** logra crear y asignar una tarea en **menos de 3 minutos**<br>• El **empleado** logra actualizar el estado de una tarea en **menos de 1 minuto**<br>• No requieren consultar documentación o ayuda externa<br>• La interfaz proporciona retroalimentación clara en cada paso<br>• Los mensajes de error son comprensibles y sugieren soluciones|

---

## EC11 - Notificaciones en Tiempo Real
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC11|
|**Atributo de Calidad**|Rendimiento (RN09)|
|**Escenario**|Un administrador asigna una tarea urgente a un empleado que está conectado en el sistema; posteriormente, el empleado actualiza el estado a "Bloqueada"|
|**Estímulo**|Administrador asigna tarea; Empleado cambia estado a Bloqueada con comentario|
|**Fuente del Estímulo**|Usuarios autenticados realizando operaciones simultáneas|
|**Entorno**|Ambos usuarios conectados simultáneamente, red estable|
|**Artefacto**|Sistema de notificaciones en tiempo real (WebSockets o polling)|
|**Respuesta**|El sistema envía notificaciones a los usuarios correspondientes inmediatamente|
|**Medida de Respuesta**|• El empleado recibe la notificación de asignación en **menos de 5 segundos**<br>• El administrador recibe la notificación de bloqueo en **menos de 5 segundos**<br>• Las notificaciones aparecen sin necesidad de recargar la página<br>• El contador de notificaciones se actualiza automáticamente<br>• Las notificaciones incluyen información relevante y enlace a la tarea|

---

## EC12 - Respaldo de Datos
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC12|
|**Atributo de Calidad**|Confiabilidad (RN10)|
|**Escenario**|El sistema debe proteger la información de tareas y usuarios ante posibles pérdidas de datos|
|**Estímulo**|Pasan 7 días de operación normal con creación, asignación y actualización de tareas|
|**Fuente del Estímulo**|Sistema de respaldo automatizado|
|**Entorno**|Operación normal, servidor funcionando 24/7|
|**Artefacto**|Base de datos, sistema de respaldo y almacenamiento externo|
|**Respuesta**|El sistema realiza copias de seguridad de forma automática|
|**Medida de Respuesta**|• Se genera un respaldo completo de la base de datos **una vez por semana**<br>• Los respaldos se almacenan en ubicación diferente al servidor principal<br>• Se mantienen copias de los **últimos 7 días**<br>• Los respaldos pueden restaurarse exitosamente<br>• El proceso de respaldo no afecta el rendimiento del sistema|

---

## EC13 - Escalabilidad Básica
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC13|
|**Atributo de Calidad**|Escalabilidad (RN11)|
|**Escenario**|El uso del sistema crece durante 6 meses: de 50 a 100 usuarios (20 admin, 80 empleados) y de 200 a 500 tareas activas|
|**Estímulo**|La cantidad de usuarios y tareas aumenta gradualmente por crecimiento de la organización|
|**Fuente del Estímulo**|Adopción natural del sistema por más departamentos|
|**Entorno**|Infraestructura actual del sistema sin modificaciones de hardware|
|**Artefacto**|Arquitectura completa (aplicación, base de datos, servidor)|
|**Respuesta**|El sistema continúa operando con el incremento de datos y usuarios|
|**Medida de Respuesta**|• El sistema soporta hasta **100 usuarios** (20 admin, 80 empleados) sin cambios<br>• Puede gestionar hasta **500 tareas** activas sin degradación<br>• Los tiempos de respuesta se mantienen aceptables (< 5 segundos)<br>• Las consultas a la base de datos se ejecutan eficientemente<br>• Los reportes generan sin problemas con el volumen incrementado|

---

## EC14 - Auditoría de Acciones por Rol
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC14|
|**Atributo de Calidad**|Seguridad y Trazabilidad (RN12)|
|**Escenario**|Durante una jornada laboral, un administrador crea y asigna 5 tareas, y 3 empleados actualizan el estado de 10 tareas|
|**Estímulo**|Múltiples usuarios realizan operaciones críticas en el sistema|
|**Fuente del Estímulo**|Usuarios con roles Administrador y Empleado|
|**Entorno**|Operación normal del sistema, múltiples usuarios activos|
|**Artefacto**|Sistema de auditoría y logs de base de datos|
|**Respuesta**|El sistema registra todas las acciones críticas en logs de auditoría|
|**Medida de Respuesta**|• Se registra **cada acción crítica** con: usuario, rol, fecha, hora y detalles<br>• Los logs incluyen: creación de tareas, asignaciones, reasignaciones, cambios de estado, modificaciones de fecha<br>• Los registros son inmutables y no pueden ser modificados<br>• Un administrador puede consultar el historial completo de cualquier tarea<br>• Los logs se almacenan de forma segura y estructurada<br>• Se mantiene el historial por al menos 90 días|

---