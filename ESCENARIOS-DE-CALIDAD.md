# Escenarios de Calidad

## EC01 - Tiempo de Respuesta en Operaciones Normales
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC01|
|**Atributo de Calidad**|Rendimiento (RN01)|
|**Escenario**|Un empleado accede al sistema para actualizar el estado de una tarea durante horario laboral normal|
|**Estímulo**|El usuario hace clic en el botón "Actualizar Estado" de una tarea|
|**Fuente del Estímulo**|Usuario autenticado en el sistema desde navegador web|
|**Entorno**|Sistema con carga normal (30 usuarios concurrentes), red estable|
|**Artefacto**|Módulo de gestión de tareas|
|**Respuesta**|El sistema procesa la solicitud y actualiza el estado de la tarea en la base de datos|
|**Medida de Respuesta**|• El cambio de estado se refleja en la interfaz en **menos de 3 segundos**<br>• La notificación se envía al usuario correspondiente<br>• No se presenta ningún error en la operación|

---

## EC02 - Tiempo de Generación de Reportes
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC02|
|**Atributo de Calidad**|Rendimiento (RN01)|
|**Escenario**|Un empleado solicita generar un reporte de productividad mensual con 250 tareas registradas|
|**Estímulo**|El usuario selecciona el período "Mensual" y hace clic en "Generar Reporte"|
|**Fuente del Estímulo**|Usuario autenticado desde el módulo de reportes|
|**Entorno**|Sistema con carga media (40 usuarios concurrentes), horario laboral|
|**Artefacto**|Módulo de reportes y análisis|
|**Respuesta**|El sistema consulta la base de datos, procesa los datos y genera el reporte visual|
|**Medida de Respuesta**|• El reporte se genera y muestra en pantalla en **menos de 8 segundos**<br>• Los datos mostrados son precisos y actualizados<br>• Los gráficos se renderizan correctamente|

---

## EC03 - Disponibilidad del Sistema
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC03|
|**Atributo de Calidad**|Disponibilidad (RN02)|
|**Escenario**|El sistema está en funcionamiento durante un mes calendario completo|
|**Estímulo**|Usuarios intentan acceder al sistema en diferentes momentos del día durante 30 días|
|**Fuente del Estímulo**|Múltiples usuarios en horario de 8:00 AM a 10:00 PM|
|**Entorno**|Operación normal del sistema, mantenimiento programado los domingos de 2:00 AM a 4:00 AM|
|**Artefacto**|Infraestructura completa del sistema (servidor, base de datos, aplicación web)|
|**Respuesta**|El sistema responde a las solicitudes de acceso y operaciones de los usuarios|
|**Medida de Respuesta**|• El sistema está disponible **al menos el 95%** del tiempo durante el mes<br>• Las ventanas de mantenimiento no exceden las 4 horas mensuales<br>• Los usuarios reciben notificación con 24 horas de anticipación sobre mantenimientos programados|

---

## EC04 - Seguridad de Contraseñas
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC04|
|**Atributo de Calidad**|Seguridad (RN03)|
|**Escenario**|Un nuevo usuario intenta registrarse en el sistema con diferentes contraseñas|
|**Estímulo**|El usuario ingresa una contraseña en el formulario de registro|
|**Fuente del Estímulo**|Usuario no autenticado en la página de registro|
|**Entorno**|Conexión HTTPS, navegador web actualizado|
|**Artefacto**|Módulo de autenticación y seguridad|
|**Respuesta**|El sistema valida la fortaleza de la contraseña y la almacena de forma segura|
|**Medida de Respuesta**|• El sistema **rechaza** contraseñas con menos de 6 caracteres mostrando mensaje claro<br>• Las contraseñas se almacenan **encriptadas** usando algoritmo bcrypt<br>• El sistema previene el registro con correos duplicados<br>• No se almacena la contraseña en texto plano en ningún momento|

---

## EC05 - Capacidad de Usuarios Concurrentes
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC05|
|**Atributo de Calidad**|Rendimiento (RN04)|
|**Escenario**|50 usuarios acceden simultáneamente al sistema durante una jornada laboral|
|**Estímulo**|50 empleados inician sesión y realizan operaciones normales (crear tareas, actualizar estados, ver dashboard)|
|**Fuente del Estímulo**|Múltiples usuarios desde diferentes ubicaciones y dispositivos|
|**Entorno**|Horario laboral pico (9:00 AM - 11:00 AM), red estable|
|**Artefacto**|Servidor de aplicaciones y base de datos|
|**Respuesta**|El sistema procesa todas las solicitudes de los usuarios concurrentes|
|**Medida de Respuesta**|• Todas las operaciones se completan en los tiempos esperados (< 3 segundos)<br>• **No hay degradación** notable del rendimiento<br>• No se presentan errores de conexión o timeout<br>• La tasa de error es menor al 1%|

---

## EC06 - Compatibilidad de Navegadores
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC06|
|**Atributo de Calidad**|Compatibilidad (RN05)|
|**Escenario**|Usuarios acceden al sistema desde diferentes navegadores web|
|**Estímulo**|Empleados intentan acceder y usar todas las funcionalidades principales del sistema|
|**Fuente del Estímulo**|Usuarios con Chrome 120, Firefox 121, Edge 120|
|**Entorno**|Diferentes sistemas operativos (Windows, macOS, Linux), navegadores actualizados|
|**Artefacto**|Interfaz web del sistema (frontend)|
|**Respuesta**|La aplicación se renderiza y funciona correctamente en todos los navegadores|
|**Medida de Respuesta**|• Todas las funcionalidades **operan correctamente** en Chrome, Firefox y Edge<br>• La interfaz se visualiza sin distorsiones en los tres navegadores<br>• Los formularios, botones y elementos interactivos funcionan igual en todos<br>• No se presentan errores de JavaScript específicos de navegador|

---

## EC07 - Diseño Responsivo
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC07|
|**Atributo de Calidad**|Usabilidad (RN06)|
|**Escenario**|Usuarios acceden al sistema desde dispositivos móviles y tablets durante el trabajo remoto|
|**Estímulo**|Empleados inician sesión y realizan operaciones desde smartphone (375px) y tablet (768px)|
|**Fuente del Estímulo**|Usuarios en movimiento o trabajo remoto|
|**Entorno**|Conexión móvil 4G/WiFi, dispositivos Android e iOS|
|**Artefacto**|Interfaz web responsiva|
|**Respuesta**|La aplicación se adapta al tamaño de pantalla del dispositivo|
|**Medida de Respuesta**|• La interfaz se adapta correctamente a resoluciones desde **360px de ancho**<br>• Todos los elementos son accesibles y funcionales en móviles<br>• Los textos son legibles sin necesidad de zoom<br>• Los botones y campos de entrada tienen tamaño táctil apropiado (mínimo 44px)<br>• La navegación es intuitiva en dispositivos táctiles|

---

## EC08 - Usabilidad del Sistema
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC08|
|**Atributo de Calidad**|Usabilidad (RN07)|
|**Escenario**|Un nuevo empleado sin capacitación previa usa el sistema por primera vez|
|**Estímulo**|El usuario intenta crear y asignar su primera tarea|
|**Fuente del Estímulo**|Empleado nuevo recién registrado en el sistema|
|**Entorno**|Primer acceso al sistema, sin tutorial previo|
|**Artefacto**|Interfaz de usuario completa (dashboard, formularios, navegación)|
|**Respuesta**|El usuario navega por el sistema e intenta completar la tarea objetivo|
|**Medida de Respuesta**|• El usuario logra crear y asignar una tarea en **menos de 5 minutos**<br>• No requiere consultar documentación o ayuda externa<br>• La interfaz proporciona retroalimentación clara en cada paso<br>• Los mensajes de error son comprensibles y sugieren soluciones<br>• El usuario puede deshacer acciones si comete errores|

---

## EC09 - Respaldo de Datos
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC09|
|**Atributo de Calidad**|Confiabilidad (RN08)|
|**Escenario**|El sistema debe proteger la información ante posibles pérdidas de datos|
|**Estímulo**|Pasan 7 días de operación normal del sistema con creación, modificación y eliminación de tareas|
|**Fuente del Estímulo**|Sistema de respaldo automatizado|
|**Entorno**|Operación normal, servidor funcionando 24/7|
|**Artefacto**|Base de datos y sistema de respaldo|
|**Respuesta**|El sistema realiza copias de seguridad de forma automática|
|**Medida de Respuesta**|• Se genera un respaldo completo de la base de datos **al menos una vez por semana**<br>• Los respaldos se almacenan en ubicación diferente al servidor principal<br>• Se mantienen copias de los **últimos 7 días**<br>• Los respaldos pueden restaurarse exitosamente en menos de 30 minutos<br>• El proceso de respaldo no afecta el rendimiento del sistema|

---

## EC10 - Escalabilidad Básica
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC10|
|**Atributo de Calidad**|Escalabilidad (RN09)|
|**Escenario**|El uso del sistema crece gradualmente durante 6 meses|
|**Estímulo**|La cantidad de usuarios activos aumenta de 50 a 100 y las tareas registradas crecen de 500 a 5,000|
|**Fuente del Estímulo**|Crecimiento natural de la organización y adopción del sistema|
|**Entorno**|Infraestructura actual del sistema sin modificaciones de hardware|
|**Artefacto**|Arquitectura completa del sistema (aplicación, base de datos, servidor)|
|**Respuesta**|El sistema continúa operando con el incremento de datos y usuarios|
|**Medida de Respuesta**|• El sistema soporta hasta **100 usuarios** sin cambios en la infraestructura<br>• Puede gestionar hasta **500 tareas** activas sin degradación<br>• Los tiempos de respuesta se mantienen dentro de lo aceptable (< 5 segundos)<br>• Las consultas a la base de datos se ejecutan eficientemente<br>• No se requieren optimizaciones urgentes durante el período de crecimiento|

---

## EC11 - Notificaciones en Tiempo Real
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC11|
|**Atributo de Calidad**|Rendimiento (RN01)|
|**Escenario**|Un empleado asigna una tarea urgente a otro empleado que está conectado en el sistema|
|**Estímulo**|Usuario A asigna una tarea de prioridad "Alta" a Usuario B|
|**Fuente del Estímulo**|Usuario autenticado creando/asignando tarea|
|**Entorno**|Ambos usuarios conectados simultáneamente, red estable|
|**Artefacto**|Sistema de notificaciones en tiempo real|
|**Respuesta**|El sistema envía notificación al Usuario B inmediatamente|
|**Medida de Respuesta**|• El Usuario B recibe la notificación en **menos de 5 segundos**<br>• La notificación aparece sin necesidad de recargar la página<br>• El contador de notificaciones se actualiza automáticamente<br>• La notificación incluye información relevante (título de tarea, quien asignó, prioridad)|

---

## EC12 - Integridad de Datos
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC12|
|**Atributo de Calidad**|Confiabilidad (RN08)|
|**Escenario**|Múltiples usuarios modifican información del sistema simultáneamente|
|**Estímulo**|Dos usuarios intentan actualizar el estado de la misma tarea al mismo tiempo|
|**Fuente del Estímulo**|Usuarios concurrentes trabajando en equipo|
|**Entorno**|Sistema con múltiples usuarios activos, operaciones simultáneas|
|**Artefacto**|Base de datos y lógica de negocio|
|**Respuesta**|El sistema gestiona el conflicto de actualización concurrente|
|**Medida de Respuesta**|• El sistema procesa ambas actualizaciones **sin pérdida de datos**<br>• Se registra correctamente el historial de cambios con timestamps<br>• No se producen inconsistencias en la base de datos<br>• El último cambio válido prevalece<br>• Los usuarios reciben confirmación de sus acciones|

---