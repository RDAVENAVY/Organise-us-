# 4. Planificación y Gestión del Proyecto

## 4.1 Restricciones de planificación

| Parámetro | Valor |
|---|---|
| Inicio del proyecto | 9 de noviembre de 2026 |
| Entrega arquitectura v0.1 | 20 de diciembre de 2026 |
| Entrega final | 16 de mayo de 2027 |
| Exposición y defensa | Semana del 17 al 21 de mayo de 2027 |
| Equipo | 1 desarrollador |
| Horas semanales estimadas | 8 h/semana (estimación conservadora) |
| Semanas disponibles (9/11/2026 → 16/05/2027) | ~27 semanas |
| Total horas disponibles estimadas | ~216 h |
| Reserva para imprevistos (20 %) | ~43 h |
| **Horas netas de trabajo** | **~173 h** |

---

## 4.2 Hitos del proyecto

| Hito | Fecha | Descripción |
|---|---|---|
| **H0** — Recepción de propuestas | 09/11/2026 | Inicio del proyecto; idea validada |
| **H1** — Arquitectura v0.1 | 20/12/2026 | Entrega: introducción, requisitos, diseño, planificación |
| **H2** — Primera versión funcional v0.25 | 25/01/2027 | Login, CRUD de empleados operativo |
| **H3** — Segunda versión funcional v0.5 | 15/03/2027 | Turnos, horarios y fichaje operativos |
| **H4** — Tercera versión funcional v0.75 | 26/04/2027 | Ausencias, incidencias de fichaje y pruebas |
| **H5** — Entrega del proyecto | 16/05/2027 | Versión final, memoria completa |
| **Exposición y defensa** | 17–21/05/2027 | Presentación ante el tribunal |

---

## 4.3 Fases del proyecto

| Fase | Periodo | Contenido | Hito de cierre |
|---|---|---|---|
| **F1 — Análisis y diseño** | 09/11/2026 → 20/12/2026 | Requisitos, casos de uso, ER, wireframes, planificación | H1 |
| **F2 — Configuración** | 05/01/2027 → 09/01/2027 | Repositorio, estructura del proyecto, esquema de base de datos | — |
| **F3 — Iteración 1: Empleados** | 09/01/2027 → 25/01/2027 | Login y autenticación por roles, CRUD de empleados | H2 |
| **F4 — Iteración 2: Turnos y fichaje** | 26/01/2027 → 15/03/2027 | Gestión de turnos/horarios, fichaje entrada/salida, listado admin | H3 |
| **F5 — Iteración 3: Ausencias e incidencias** | 16/03/2027 → 26/04/2027 | Solicitud y gestión de ausencias, incidencias de fichaje, pruebas | H4 |
| **F6 — Cierre** | 27/04/2027 → 16/05/2027 | Corrección de errores, memoria completa (aptos 5–9), preparación defensa | H5 |

---

## 4.4 Diagrama de Gantt

```mermaid
gantt
    title Organise Us! — Planificación completa
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m/%y

    section F1 · Análisis y diseño
    Introducción y requisitos            :done,   f1a, 2026-11-09, 2026-12-13
    Casos de uso y ER                    :done,   f1b, 2026-12-13, 2026-12-18
    Wireframes y planificación           :active, f1c, 2026-12-18, 2026-12-20
    H1 · Arquitectura v0.1               :milestone, 2026-12-20, 0d

    section F2 · Configuración
    Repositorio y estructura             :f2a, 2027-01-05, 2027-01-07
    Esquema base de datos                :f2b, 2027-01-07, 2027-01-09

    section F3 · Iteración 1 — Empleados
    Login y autenticación por roles      :f3a, 2027-01-09, 2027-01-16
    CRUD empleados (admin)               :f3b, 2027-01-16, 2027-01-23
    Prueba manual iteración 1            :f3c, 2027-01-23, 2027-01-25
    H2 · Primera versión funcional v0.25 :milestone, 2027-01-25, 0d

    section F4 · Iteración 2 — Turnos y fichaje
    Gestión de turnos y horarios         :f4a, 2027-01-26, 2027-02-09
    Fichaje entrada/salida (empleado)    :f4b, 2027-02-09, 2027-02-23
    Listado y filtros de fichajes        :f4c, 2027-02-23, 2027-03-08
    Prueba manual iteración 2            :f4d, 2027-03-08, 2027-03-15
    H3 · Segunda versión funcional v0.5  :milestone, 2027-03-15, 0d

    section F5 · Iteración 3 — Ausencias e incidencias
    Solicitud y gestión de ausencias     :f5a, 2027-03-16, 2027-03-30
    Incidencias de fichaje               :f5b, 2027-03-30, 2027-04-13
    Pruebas integración y sistema        :f5c, 2027-04-13, 2027-04-26
    H4 · Tercera versión funcional v0.75 :milestone, 2027-04-26, 0d

    section F6 · Cierre
    Corrección de errores finales        :f6a, 2027-04-27, 2027-05-04
    Memoria completa (aptos 5–9)         :f6b, 2027-04-27, 2027-05-11
    Preparación defensa                  :f6c, 2027-05-11, 2027-05-16
    H5 · Entrega final                   :milestone, 2027-05-16, 0d
    Exposición y defensa                 :f6d, 2027-05-17, 2027-05-21
```

---

## 4.5 Desglose de tareas — Iteración 1 (referencia)

| Tarea | Estimación | Fase |
|---|---|---|
| Configurar repositorio Git y estructura de carpetas | 2 h | F2 |
| Crear esquema de base de datos (SQL) | 3 h | F2 |
| Implementar pantalla de login | 4 h | F3 |
| Implementar autenticación y sesiones con roles | 5 h | F3 |
| Implementar listado de empleados | 3 h | F3 |
| Implementar formulario nuevo/editar empleado | 4 h | F3 |
| Implementar baja lógica de empleado | 2 h | F3 |
| Prueba manual iteración 1 | 2 h | F3 |
| **Total iteración 1** | **25 h** | |

---

## 4.6 Control de versiones

| Elemento | Decisión |
|---|---|
| **Sistema** | Git |
| **Repositorio remoto** | GitHub — [https://github.com/RDAVENAVY/Organise-us-](https://github.com/RDAVENAVY/Organise-us-) |
| **Rama principal** | `main` — siempre en estado estable |
| **Ramas de trabajo** | `feature/<nombre>` por cada funcionalidad (ej. `feature/login`, `feature/fichaje`) |
| **Convención de commits** | [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:` |
| **Etiquetas** | `v0.1.0` al cerrar iteración 1, `v0.2.0` al cerrar iteración 2, etc. |
| **CHANGELOG** | `CHANGELOG.md` en formato Keep a Changelog, actualizado en cada iteración |

### Estrategia de ramas

```
main
 └── feature/login
 └── feature/empleados
 └── feature/turnos
 └── feature/fichaje
 └── feature/vacaciones
```

Cada rama `feature/` se abre al inicio de la iteración y se fusiona a `main` al final, una vez que las pruebas manuales pasan. No se trabaja directamente sobre `main`.
