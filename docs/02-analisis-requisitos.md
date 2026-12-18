# 2. Análisis de Requisitos

## 2.1 Requisitos funcionales

| ID | Requisito | Prioridad MoSCoW | Origen |
|---|---|---|---|
| RF-01 | El administrador podrá consultar los datos de los empleados registrados | Must | AC8 / Decisión inicial |
| RF-02 | El administrador podrá asignar turnos y horarios a los empleados | Must | AC8 / Decisión inicial |
| RF-03 | El administrador podrá registrar nuevos empleados en el sistema | Must | AC8 / Decisión inicial |
| RF-04 | El administrador podrá modificar los datos de los empleados ya registrados | Should | AC8 / Hipótesis usuario |
| RF-05 | El administrador podrá dar de baja lógica a un empleado (sin borrar su historial) | Should | AC8 / Decisión inicial |
| RF-06 | El administrador podrá registrar y aprobar las vacaciones o días libres de los empleados | Should | AC8 / Necesidad del sector |
| RF-07 | El administrador creará las credenciales de acceso (usuario y contraseña) de cada empleado registrado | Must | Sesión de trabajo 13/12/2026 |
| RF-08 | El empleado podrá registrar su hora de entrada y salida del trabajo (fichaje) | Must | Sesión de trabajo 13/12/2026 |
| RF-09 | El administrador podrá consultar el listado de fichajes de los empleados | Must | Sesión de trabajo 13/12/2026 |
| RF-10 | El empleado podrá consultar su horario y turnos asignados | Must | Sesión de trabajo 13/12/2026 |
| RF-11 | El empleado podrá solicitar vacaciones o días libres desde la app | Should | Sesión de trabajo 13/12/2026 |

### Funcionalidades fuera de alcance (Won't for now)

Las siguientes funcionalidades se descartan para esta versión por exceder el tiempo disponible o por no pertenecer al núcleo mínimo identificado. Quedan como **futuras mejoras**:

- Generación automática de nóminas
- Integración con sistemas de la Seguridad Social
- Gestión de tareas del día asignadas a empleados
- Informes de igualdad (DEI)
- Gestión de formación sectorial
- Backup automático programado (RNF-05 original — se mantiene como Could)
- Notificaciones push

---

## 2.2 Requisitos no funcionales

| ID | Categoría | Requisito | Verificación | Prioridad |
|---|---|---|---|---|
| RNF-01 | Seguridad | El acceso requerirá inicio de sesión con usuario y contraseña. Las contraseñas se almacenarán con hash (bcrypt o equivalente), nunca en texto plano | Revisión de código: comprobar que no existe ningún campo de contraseña sin hash en la base de datos | Must |
| RNF-02 | Usabilidad | Un usuario sin experiencia técnica podrá registrar un nuevo empleado en menos de 3 minutos la primera vez que use la app | Prueba con usuario sin experiencia previa cronometrada | Must |
| RNF-03 | Portabilidad | La aplicación funcionará correctamente en los navegadores Chrome, Firefox y Safari, tanto en PC como en dispositivos móviles | Prueba manual en los tres navegadores en escritorio y móvil | Should |
| RNF-04 | Rendimiento | Los listados de empleados, horarios y fichajes cargarán en menos de 2 segundos con hasta 100 registros | Prueba de carga con 100 registros en entorno de desarrollo | Should |
| RNF-05 | Fiabilidad | El sistema realizará una copia de seguridad automática de los datos | Pendiente de investigación técnica — aplazado a versión futura | Could |
| RNF-06 | Legal / Privacidad | Los datos personales de los empleados (nombre, DNI, fecha de nacimiento) se tratarán conforme al Reglamento (UE) 2016/679 (RGPD) y la LOPDGDD. El DNI y la fecha de nacimiento se almacenan con finalidad declarada: identificación formal y futura integración con sistemas de nómina | Revisión del diseño de datos: comprobar que no se almacena información sensible sin finalidad declarada | Must |

---

## 2.3 Casos de uso

### Actores

| Actor | Descripción |
|---|---|
| **Administrador** | Responsable de RRHH o encargado de la pyme. Tiene acceso total al sistema. Crea y gestiona empleados, turnos, horarios y visualiza fichajes. |
| **Empleado** | Trabajador de la pyme. Accede con credenciales creadas por el admin. Puede consultar su horario, fichar y solicitar vacaciones. |

---

### CU-01 — Iniciar sesión

| Campo | Detalle |
|---|---|
| **Actor** | Administrador / Empleado |
| **RF que cubre** | RNF-01 |
| **Precondiciones** | El usuario tiene credenciales creadas por el administrador |
| **Flujo principal** | 1. El usuario accede a la pantalla de login · 2. Introduce usuario y contraseña · 3. El sistema valida las credenciales · 4. El sistema redirige al panel según el rol (admin o empleado) |
| **Flujo alternativo** | 3a. Las credenciales son incorrectas → el sistema muestra un mensaje de error y permite reintentar · 3b. El campo está vacío → el sistema indica que ambos campos son obligatorios |
| **Postcondiciones** | El usuario accede a su panel con los permisos de su rol |

---

### CU-02 — Registrar empleado

| Campo | Detalle |
|---|---|
| **Actor** | Administrador |
| **RF que cubre** | RF-03, RF-07 |
| **Precondiciones** | El administrador ha iniciado sesión |
| **Flujo principal** | 1. El admin accede a "Empleados > Nuevo empleado" · 2. Rellena los datos: nombre completo, email, teléfono, DNI, fecha de contratación, fecha de incorporación, rol · 3. El sistema crea el empleado y genera sus credenciales de acceso (usuario = email; contraseña temporal) · 4. El sistema confirma el alta |
| **Flujo alternativo** | 2a. El email ya existe en el sistema → el sistema avisa y no duplica el registro · 2b. Falta un campo obligatorio → el sistema indica qué campo falta |
| **Postcondiciones** | El empleado aparece en el listado y puede iniciar sesión con sus credenciales |

---

### CU-03 — Asignar turno a empleado

| Campo | Detalle |
|---|---|
| **Actor** | Administrador |
| **RF que cubre** | RF-02 |
| **Precondiciones** | Existe al menos un empleado y un turno definido en el sistema |
| **Flujo principal** | 1. El admin accede al calendario de horarios · 2. Selecciona un empleado y una fecha · 3. Asigna un turno (de los existentes en el sistema) · 4. El sistema guarda la asignación |
| **Flujo alternativo** | 3a. El empleado ya tiene un turno asignado en esa fecha → el sistema avisa y pide confirmación de sustitución |
| **Postcondiciones** | El empleado puede ver su turno asignado en su panel |

---

### CU-04 — Registrar fichaje

| Campo | Detalle |
|---|---|
| **Actor** | Empleado |
| **RF que cubre** | RF-08 |
| **Precondiciones** | El empleado ha iniciado sesión |
| **Flujo principal** | 1. El empleado accede a su panel · 2. Pulsa "Registrar entrada" · 3. El sistema guarda la hora actual como hora de entrada · 4. Al finalizar la jornada, el empleado pulsa "Registrar salida" · 5. El sistema guarda la hora actual como hora de salida |
| **Flujo alternativo** | 2a. El empleado ya ha registrado entrada ese día → el sistema solo muestra "Registrar salida" · 4a. El empleado intenta registrar salida sin haber registrado entrada → el sistema muestra un aviso |
| **Postcondiciones** | El fichaje queda registrado y es visible para el administrador en el listado de fichajes |

---

### CU-05 — Consultar listado de fichajes

| Campo | Detalle |
|---|---|
| **Actor** | Administrador |
| **RF que cubre** | RF-09 |
| **Precondiciones** | El administrador ha iniciado sesión; existen fichajes registrados |
| **Flujo principal** | 1. El admin accede a "Fichajes" · 2. El sistema muestra el listado con empleado, fecha, hora de entrada y hora de salida · 3. El admin puede filtrar por empleado o por rango de fechas |
| **Flujo alternativo** | 2a. No hay fichajes en el rango seleccionado → el sistema muestra mensaje vacío |
| **Postcondiciones** | El admin puede verificar la asistencia de los empleados |

---

### CU-06 — Solicitar vacaciones (Should)

| Campo | Detalle |
|---|---|
| **Actor** | Empleado |
| **RF que cubre** | RF-11 |
| **Precondiciones** | El empleado ha iniciado sesión |
| **Flujo principal** | 1. El empleado accede a "Mis vacaciones > Solicitar" · 2. Selecciona fecha de inicio y fin · 3. El sistema registra la solicitud con estado "Pendiente" · 4. El administrador recibe la solicitud en su panel · 5. El admin aprueba o rechaza · 6. El sistema actualiza el estado y lo notifica al empleado en su próximo acceso |
| **Flujo alternativo** | 2a. Las fechas se solapan con una solicitud ya aprobada → el sistema avisa |
| **Postcondiciones** | La solicitud queda registrada con su estado (Pendiente / Aprobada / Rechazada) |
