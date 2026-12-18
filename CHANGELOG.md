# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Crea diagnóstico crítico de las entregas AC1–AC8 en `docs/00-idea/diagnostico.md` con tabla por actividad, coherencia entre documentos, 3 problemas principales y puntos fuertes
- Crea `docs/00-idea/propuesta-valor.md` con perfil de usuario (admin y empleado), mapa de valor, propuestas de valor frente a métodos manuales y frente a Factorial/Grupo Castilla, frase resumen del proyecto y lista de pendientes
- Crea `docs/01-introduccion.md` con definición del problema, tabla de antecedentes (6 soluciones) y objetivos específicos verificables (OBJ-01 a OBJ-06)
- Crea `docs/02-analisis-requisitos.md` con RF-01 a RF-11 priorizados con MoSCoW, RNF-01 a RNF-06 con criterio de verificación, y fichas de 6 casos de uso (CU-01 a CU-06)
- Crea `docs/03-especificacion-diseno.md` con arquitectura en 3 capas, diagramas de flujo, mapa de navegación, modelo ER completo y modelo relacional SQL en 3FN
- Crea `docs/04-planificacion.md` con restricciones, fases, Gantt en Mermaid (diciembre 2026 – mayo 2027), desglose de tareas de la iteración 1 y estrategia de control de versiones
- Crea `docs/adr/0001-stack-tecnologico.md` con decisión de stack: HTML+CSS+JS (web), Kotlin (Android), Java+Spring Boot (backend), MySQL (BD)

### Changed
- Actualiza `docs/00-idea/diagnostico.md` con el estado de los problemas P1 y P2 tras sesión de trabajo: P1 parcialmente resuelto (roles admin/empleado definidos, RFs 07-09 y RNF-06 acordados), P2 asumido como riesgo (hipótesis no contrastada)
- Añade sección "Núcleo mínimo acordado" al diagnóstico con las 6 funciones Must, los datos del empleado validados y los nuevos RF/RNF a incorporar en la memoria
- Cierra P3: Grupo Castilla cubre el segmento de medianas/grandes; ese es el hueco real; pendiente añadir Factorial y Sesame HR en la memoria
- Actualiza modelo ER y relacional en `docs/03-especificacion-diseno.md`: renombra VACACION→AUSENCIA con campo tipo (vacacion/baja_medica/baja_personal/otro) y estado confirmada/denegada; `confirmado_por` apunta a EMPLEADO en lugar de USUARIO; añade INCIDENCIA_FICHAJE vinculada a FICHAJE; añade campo tipo a TURNO; elimina fecha de HORARIO; resuelve relación HORARIO-TURNO como N:M con tabla intermedia HORARIO_TURNO; invierte participaciones EMPLEADO-HORARIO a (1,1)-(0,N); elimina tipos de dato del ER
- Actualiza `docs/04-planificacion.md` con hitos reales del centro (H0–H5 y defensa), fechas exactas, Gantt ajustado a 27 semanas (nov 2026–mayo 2027) y fases alineadas con las versiones v0.25/v0.5/v0.75
- Añade wireframes en `docs/diagramas/img/` (10 pantallas exportadas desde Figma) y actualiza sección 3.3 de `docs/03-especificacion-diseno.md` con imágenes y descripciones de cada pantalla
