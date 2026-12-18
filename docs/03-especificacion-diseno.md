# 3. Especificación de Diseño

## 3.0 Tecnología elegida

> Decisión documentada en [ADR-0001](adr/0001-stack-tecnologico.md).

| Capa | Tecnología | Justificación resumida |
|---|---|---|
| **Frontend web** | HTML + CSS + JavaScript | Ya conocido; cubre ordenador y móvil web sin aprendizaje extra |
| **App Android nativa** | Kotlin | Se aprende en clase; estándar de DAM; app instalable en Android |
| **Backend** | Java + Spring Boot | Robusto, en capas, API REST; Java ya dominado |
| **Base de datos** | MySQL | Más trabajado en clase; gratuito; encaja con el modelo relacional diseñado |
| **Control de versiones** | Git + GitHub | — |
| **IDE** | IntelliJ IDEA + Android Studio | — |
| **Gestión BD** | DBeaver | — |
| **Prototipado** | Figma | — |

Un único backend (API REST) es compartido por dos clientes: la web responsive (ordenador y móvil web) y la app Android nativa. Esto cubre tres plataformas con un solo punto de lógica de negocio.

---

## 3.1 Arquitectura del sistema

La aplicación sigue una arquitectura **cliente-servidor en tres capas**:

```
┌─────────────────────────────────┐
│         CLIENTE (navegador)      │
│   HTML + CSS + JavaScript        │
│   Responsive (PC y móvil)        │
└──────────────┬──────────────────┘
               │ HTTP / REST
┌──────────────▼──────────────────┐
│         SERVIDOR (Backend)       │
│   Lógica de negocio              │
│   Autenticación y roles          │
│   API REST                       │
└──────────────┬──────────────────┘
               │ SQL
┌──────────────▼──────────────────┐
│       BASE DE DATOS              │
│   Relacional (SQL)               │
│   Empleados, turnos, fichajes    │
└─────────────────────────────────┘
```

**Escenario narrado — flujo típico de un fichaje:**
El empleado abre la app en su móvil y accede con su usuario y contraseña (CU-01). El cliente envía las credenciales al servidor; el servidor las verifica contra la base de datos y devuelve un token de sesión con el rol "empleado". El empleado pulsa "Registrar entrada" (CU-04); el cliente envía la petición al servidor con el token. El servidor valida el token, comprueba que no hay otra entrada registrada hoy para ese empleado, inserta el registro en la tabla `FICHAJE` con la hora actual y devuelve confirmación. El cliente muestra "Entrada registrada a las 09:02".

---

## 3.2 Diagramas de flujo

### Flujo de login

```
[Inicio] → [Pantalla login] → [Introduce usuario y contraseña]
    → ¿Credenciales correctas?
        SÍ → [Panel según rol]
        NO → [Mensaje de error] → [Pantalla login]
```

### Flujo de fichaje

```
[Panel empleado] → [¿Ya ha fichado entrada hoy?]
    SÍ → [Muestra botón "Registrar salida"]
        → [Empleado pulsa] → [Guarda hora salida] → [Confirmación]
    NO → [Muestra botón "Registrar entrada"]
        → [Empleado pulsa] → [Guarda hora entrada] → [Confirmación]
```

---

## 3.3 Wireframes

> Wireframes de baja fidelidad generados con Figma AI. Archivos fuente en Figma; imágenes exportadas en `docs/diagramas/img/`.

### Mapa de navegación

```
[Login]
  ├── [Panel Admin]
  │     ├── [Empleados]
  │     │     ├── [Lista de empleados]
  │     │     ├── [Nuevo empleado]
  │     │     └── [Editar empleado]
  │     ├── [Horarios]
  │     │     └── [Cuadrícula semanal empleado × día]
  │     ├── [Fichajes]
  │     │     └── [Listado con filtros]
  │     └── [Ausencias] *(Should)*
  │           └── [Solicitudes pendientes]
  └── [Panel Empleado]
        ├── [Mi horario]
        ├── [Fichar entrada / salida]
        └── [Mis ausencias] *(Should)*
              └── [Solicitar días]
```

### Pantallas

#### 01 — Inicio de sesión
![Inicio de sesión](diagramas/img/01%20·%20Inicio%20de%20sesión.png)

Campos email y contraseña, botón "Entrar". Tras el login el sistema redirige al panel correspondiente según el rol (admin o empleado).

---

#### 02 — Panel de administración
![Panel de administración](diagramas/img/02%20·%20Panel%20de%20administración.png)

Barra lateral con navegación (Resumen, Empleados, Horarios, Fichajes, Ausencias). Área principal con tres tarjetas resumen: empleados activos, fichajes de hoy, solicitudes pendientes. Accesos directos rápidos a las secciones principales.

---

#### 03 — Empleados
![Empleados](diagramas/img/03%20·%20Empleados.png)

Tabla con nombre, email, rol y estado (Activo / Inactivo). Botón "Nuevo empleado" en la parte superior derecha. Los empleados dados de baja lógica aparecen con estado Inactivo.

---

#### 04 — Nuevo o editar empleado
![Nuevo o editar empleado](diagramas/img/04%20·%20Nuevo%20o%20editar%20empleado.png)

Formulario en dos columnas con los campos: nombre completo, email, teléfono, DNI, fecha de contratación y rol. Botones Cancelar y Guardar.

---

#### 05 — Horarios (administración)
![Horarios · Administración](diagramas/img/05%20·%20Horarios%20·%20Administración.png)

Cuadrícula semanal con empleados en filas y días de la semana en columnas. Cada celda muestra el turno asignado (nombre y horario). Navegación anterior/siguiente semana. Botón "Asignar turno".

---

#### 06 — Fichajes (administración)
![Fichajes · Administración](diagramas/img/06%20·%20Fichajes%20·%20Administración.png)

Filtros por empleado y rango de fechas. Tabla con empleado, fecha, hora de entrada y hora de salida. Las salidas no registradas aparecen con `—`.

---

#### 07 — Panel de empleado (web)
![Panel de empleado · Web](diagramas/img/07%20·%20Panel%20de%20empleado%20·%20Web.png)

Vista de escritorio del panel del empleado. Muestra el turno del día con botón "Registrar entrada" / "Registrar salida" y resumen de días de ausencia disponibles.

---

#### 08 — Panel de empleado (móvil)
![Panel de empleado · Móvil](diagramas/img/08%20·%20Panel%20de%20empleado%20·%20Móvil.png)

Versión móvil del panel del empleado. Mismas secciones que la versión web, adaptadas a pantalla pequeña con navegación inferior (Inicio / Mi horario).

---

#### 09 — Mi horario
![Mi horario](diagramas/img/09%20·%20Mi%20horario.png)

Vista semanal del horario asignado al empleado. Columnas: Día, Turno, Horario. El día actual aparece marcado con etiqueta "Hoy". Los días de descanso aparecen en gris.

---

#### 10 — Mis ausencias
![Mis ausencias](diagramas/img/10%20·%20Mis%20ausencias.png)

Historial de solicitudes de ausencia con columnas: Tipo, Fecha inicio, Fecha fin, Estado (Pendiente / Confirmada / Denegada). Botón "Solicitar ausencia" en la parte superior derecha.

---

## 3.4 Diseño de datos

### 3.4.1 Modelo Entidad-Relación

**Entidades y atributos:**

```
USUARIO
  PK id
  email (único)
  password_hash
  rol  [admin | empleado]
  activo

EMPLEADO
  PK id
  FK usuario_id → USUARIO.id
  nombre_completo
  dni
  fecha_nacimiento
  telefono
  fecha_contratacion
  fecha_incorporacion
  activo

TURNO
  PK id
  nombre
  tipo  [mañana | tarde | noche | otro]
  hora_inicio
  hora_fin

HORARIO
  PK id
  FK empleado_id → EMPLEADO.id
  — (tabla intermedia HORARIO_TURNO gestiona la relación N:M con TURNO)

HORARIO_TURNO  ← tabla intermedia N:M
  PK FK horario_id → HORARIO.id
  PK FK turno_id   → TURNO.id

FICHAJE
  PK id
  FK empleado_id → EMPLEADO.id
  fecha
  hora_entrada
  hora_salida  (nullable — se rellena al fichar salida)

INCIDENCIA_FICHAJE
  PK id
  FK fichaje_id → FICHAJE.id
  tipo  [llegada_tarde | salida_anticipada | ausencia_no_justificada | otro]
  descripcion  (nullable)
  fecha_registro

AUSENCIA
  PK id
  FK empleado_id → EMPLEADO.id
  tipo  [vacacion | baja_medica | baja_personal | otro]
  fecha_inicio
  fecha_fin
  estado  [pendiente | confirmada | denegada]
  FK confirmado_por → EMPLEADO.id  (nullable — empleado con rol admin que resuelve)
```

**Relaciones:**

| Relación | Participaciones | Cardinalidad | Descripción |
|---|---|---|---|
| USUARIO — EMPLEADO | (1,1) — (1,1) | 1:1 | Cada empleado tiene exactamente una cuenta de usuario |
| EMPLEADO — HORARIO | (1,1) — (0,N) | 1:N | Un horario pertenece a un empleado; un empleado puede tener cero o muchos horarios |
| HORARIO — TURNO | (0,N) — (1,N) | N:M | Un horario puede tener varios turnos; un turno puede aparecer en varios horarios |
| EMPLEADO — FICHAJE | (1,1) — (0,N) | 1:N | Un fichaje pertenece a un empleado; un empleado puede tener cero o muchos fichajes |
| FICHAJE — INCIDENCIA_FICHAJE | (1,1) — (0,N) | 1:N | Un fichaje puede tener cero o muchas incidencias asociadas |
| EMPLEADO — AUSENCIA | (1,1) — (0,N) | 1:N | Una ausencia pertenece a un empleado; un empleado puede tener cero o muchas ausencias |
| EMPLEADO — AUSENCIA (confirma) | (0,N) — (0,1) | 1:N | Un empleado con rol admin puede confirmar o denegar cero o muchas ausencias |

---

### 3.4.2 Modelo Relacional

```sql
CREATE TABLE usuario (
    id               PRIMARY KEY,
    email            NOT NULL UNIQUE,
    password_hash    NOT NULL,
    rol              [admin | empleado]  NOT NULL  DEFAULT 'empleado',
    activo           NOT NULL  DEFAULT TRUE
);

CREATE TABLE empleado (
    id                   PRIMARY KEY,
    usuario_id           NOT NULL UNIQUE,         -- FK → usuario.id
    nombre_completo      NOT NULL,
    dni                  UNIQUE,                  -- Finalidad: identificación formal
    fecha_nacimiento,                             -- Finalidad: identificación formal
    telefono,
    fecha_contratacion   NOT NULL,
    fecha_incorporacion,
    activo               NOT NULL  DEFAULT TRUE,
    FOREIGN KEY (usuario_id) REFERENCES usuario(id)
);

CREATE TABLE turno (
    id           PRIMARY KEY,
    nombre       NOT NULL,
    tipo         [mañana | tarde | noche | otro]  NOT NULL,
    hora_inicio  NOT NULL,
    hora_fin     NOT NULL
);

CREATE TABLE horario (
    id           PRIMARY KEY,
    empleado_id  NOT NULL,                        -- FK → empleado.id
    FOREIGN KEY (empleado_id) REFERENCES empleado(id)
);

CREATE TABLE horario_turno (                      -- tabla intermedia N:M
    horario_id  NOT NULL,                         -- FK → horario.id
    turno_id    NOT NULL,                         -- FK → turno.id
    PRIMARY KEY (horario_id, turno_id),
    FOREIGN KEY (horario_id) REFERENCES horario(id),
    FOREIGN KEY (turno_id)   REFERENCES turno(id)
);

CREATE TABLE fichaje (
    id            PRIMARY KEY,
    empleado_id   NOT NULL,                       -- FK → empleado.id
    fecha         NOT NULL,
    hora_entrada  NOT NULL,
    hora_salida,                                  -- NULL hasta que el empleado ficha salida
    UNIQUE (empleado_id, fecha),                  -- Un fichaje por empleado por día
    FOREIGN KEY (empleado_id) REFERENCES empleado(id)
);

CREATE TABLE incidencia_fichaje (
    id              PRIMARY KEY,
    fichaje_id      NOT NULL,                     -- FK → fichaje.id
    tipo            [llegada_tarde | salida_anticipada | ausencia_no_justificada | otro]  NOT NULL,
    descripcion,                                  -- NULL si el tipo es suficientemente descriptivo
    fecha_registro  NOT NULL,
    FOREIGN KEY (fichaje_id) REFERENCES fichaje(id)
);

CREATE TABLE ausencia (
    id               PRIMARY KEY,
    empleado_id      NOT NULL,                    -- FK → empleado.id
    tipo             [vacacion | baja_medica | baja_personal | otro]  NOT NULL,
    fecha_inicio     NOT NULL,
    fecha_fin        NOT NULL,
    estado           [pendiente | confirmada | denegada]  NOT NULL  DEFAULT 'pendiente',
    confirmado_por,                               -- NULL hasta que el admin resuelve; FK → empleado.id
    FOREIGN KEY (empleado_id)    REFERENCES empleado(id),
    FOREIGN KEY (confirmado_por) REFERENCES empleado(id)
);
```

**Normalización:** El modelo está en 3FN. No existe ninguna dependencia transitiva. La relación N:M entre HORARIO y TURNO se resuelve con la tabla intermedia `HORARIO_TURNO`. El campo `activo` en `empleado` y `usuario` evita borrados en cascada y mantiene el historial de fichajes y ausencias intacto cuando un empleado causa baja. Los tipos de dato concretos (INT, VARCHAR, DATE, TIME, ENUM) se definirán durante la implementación.
