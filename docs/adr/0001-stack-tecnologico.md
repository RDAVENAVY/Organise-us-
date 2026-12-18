# ADR-0001 — Stack tecnológico de Organise Us!

**Fecha:** 18/12/2026  
**Estado:** Aceptado  
**Autor:** David Navarro Reyes

---

## Contexto

Organise Us! es una aplicación de gestión de RRHH para pymes pequeñas que debe funcionar en ordenador, navegador móvil y como app Android nativa. El desarrollador es un único alumno de 2º DAM con conocimientos de Java, SQL, HTML, CSS y JavaScript, aprendiendo Kotlin en clase. La entrega final es en mayo de 2027.

Se necesita elegir una tecnología para cada capa del sistema que sea:
- Conocida o próxima a lo ya aprendido
- Gratuita
- Adecuada para el plazo disponible
- Coherente con los requisitos (web responsive + app Android + API REST)

---

## Opciones consideradas

### Frontend web
| Opción | Ventaja | Inconveniente |
|---|---|---|
| **HTML + CSS + JavaScript** | Ya conocido; sin curva de aprendizaje | Menos estructurado que un framework |
| Angular | Muy estructurado, TypeScript | Curva de aprendizaje alta para el plazo |
| React | Popular, flexible | No estudiado en clase; requiere aprendizaje adicional |

### App móvil
| Opción | Ventaja | Inconveniente |
|---|---|---|
| **Kotlin (Android nativo)** | Se aprende en clase; es el estándar de DAM | Solo Android, no iOS |
| Flutter | iOS + Android con un solo código | Requiere aprender Dart desde cero |
| React Native | iOS + Android, usa JavaScript | Requiere dominar React primero |

### Backend
| Opción | Ventaja | Inconveniente |
|---|---|---|
| **Java + Spring Boot** | Robusto, en capas, API REST; Java ya se domina | Más verboso que alternativas |
| Node.js + Express | Rápido de arrancar, JavaScript | JavaScript en servidor es menos conocido |
| Python + Django | Sencillo | No estudiado en clase |

### Base de datos
| Opción | Ventaja | Inconveniente |
|---|---|---|
| **MySQL** | Estudiado en más detalle en clase; gratuito; amplia comunidad | Ligeramente menos avanzado que PostgreSQL |
| PostgreSQL | Más potente y estándar | Menos trabajado en clase |

---

## Decisión

| Capa | Tecnología elegida |
|---|---|
| Frontend web (ordenador y móvil web) | HTML + CSS + JavaScript |
| App Android nativa | Kotlin |
| Backend | Java + Spring Boot (API REST) |
| Base de datos | MySQL |
| Control de versiones | Git + GitHub |
| IDE | IntelliJ IDEA (backend) + Android Studio (app Android) |
| Gestión de base de datos | DBeaver |
| Prototipado | Figma |

**Arquitectura resultante:** un único backend (API REST en Java/Spring Boot) compartido por dos clientes: la web responsive y la app Android en Kotlin. Esto es coherente con el nombre del ciclo (Desarrollo de Aplicaciones **Multiplataforma**) y permite demostrar dos plataformas cliente sin duplicar la lógica de negocio.

---

## Consecuencias

### Positivas
- El backend en Java aprovecha lo ya aprendido y no requiere aprender un lenguaje nuevo
- La app Android en Kotlin es exactamente lo que se trabaja en clase — no hay riesgo de desconocimiento
- El frontend web con HTML/CSS/JS es el punto de entrada más rápido para tener algo funcional pronto
- MySQL es la base de datos más trabajada en clase — menos fricciones durante la implementación
- Un solo backend para dos clientes evita duplicar código y facilita el mantenimiento

### Negativas / Riesgos
- HTML+CSS+JS sin framework puede volverse difícil de mantener si la app crece mucho — mitigado porque el alcance está acotado
- Solo cubre Android, no iOS — asumido como limitación conocida; la web cubre el resto de dispositivos
- Coordinar dos clientes (web y Android) contra el mismo backend añade complejidad de integración — mitigado empezando por la web y añadiendo Android en la iteración 2

### Pendiente de confirmar con el profesorado
- Si el centro considera que web responsive + Android es suficiente alcance para el proyecto integrado de DAM
