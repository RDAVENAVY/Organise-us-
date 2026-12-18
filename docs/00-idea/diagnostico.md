# Diagnóstico crítico — Organise Us!

> Generado a partir de las entregas AC1–AC8. Los documentos originales no se modifican.
> Estado: 🟢 Sólido · 🟡 Mejorable · 🔴 Débil · ⬜ Falta

---

## Tabla por actividad

| Actividad | Estado | Problema detectado | Pregunta para el alumno |
|---|---|---|---|
| **AC1** Reflexión final | 🟡 Mejorable | Los criterios de descarte son válidos (factibilidad, conocimientos). La pregunta 8 señala "alcance y mercado" como pendientes, pero en AC4/AC5 el análisis del mercado es superficial: no hay datos concretos sobre el tamaño del segmento de pymes sin software de RRHH. | ¿Investigaste finalmente cuántas pymes en España no tienen software de RRHH y cuánto pagarían por uno básico? |
| **AC2** Idea inicial | 🟡 Mejorable | "Dirigida a" mezcla tres perfiles distintos (RRHH, jefes administrativos, ONGs). "Podría aportar" habla de multiplataforma e interfaz fácil, que son características técnicas, no valor para el usuario. | ¿Qué problema concreto tienen esos tres perfiles que no puedan resolver hoy con Excel o papel? |
| **AC3** Sector | 🟢 Sólido | Sector correcto (gestión y administración de RRHH), no confundido con tecnología. Subámbito razonablemente concreto. | — |
| **AC4** Macroentorno | 🟡 Mejorable | 3 factores de ámbitos distintos (económico, demográfico, legal) ✓. El Factor 1 cita un dato del 44% de pymes sin software de gestión pero la fuente (desarrollosoftware.es) no es oficial: hay que verificar que ese dato está realmente en ese artículo. El Factor 3 identifica bien el RD 8/2019, **pero no menciona el RGPD ni la LOPDGDD**, críticos porque la app maneja datos personales de empleados. | ¿Has revisado qué dice el RGPD sobre tratar datos laborales? ¿La app guardará DNI, salario, datos de salud? |
| **AC5** Sector de actividad | 🔴 Débil | Los tres ejemplos (Criteria, eTalentum, Grupo Castilla) son empresas de *selección y consultoría*, no de *software de gestión de plantilla*, que es el subámbito real del proyecto. Las tres necesidades detectadas (DEI, formación, selección) tampoco conectan con la hipótesis. Responde que "no cambiaría nada", pero los ejemplos elegidos son del segmento equivocado. | ¿Criteria y eTalentum son competidores de Organise Us! o son otra cosa? ¿Cuáles serían los competidores reales? |
| **AC6** Alternativas | 🟡 Mejorable | Tres alternativas tecnológicas reales ✓. **Faltan alternativas no tecnológicas** (Excel, papel, WhatsApp), que son lo que realmente usan las pymes pequeñas. La limitación identificada ("falta versión móvil") es débil: Zoho People *sí tiene* app móvil. La "limitación" de SAP sobre protección de datos es incorrecta: SAP es certificado ISO 27001. La tabla comparativa tiene criterios pero ninguno es "precio concreto" ni "curva de aprendizaje medida". | ¿Cómo gestiona hoy una pyme de 10 personas los turnos y las vacaciones si no tiene software? |
| **AC7** Hipótesis | 🟡 Mejorable | El usuario ha mejorado respecto a AC2: ya no son tres perfiles, es "pymes pequeñas en crecimiento" ✓. El problema está formulado desde el usuario ✓. **Sin embargo, nadie ha confirmado esta hipótesis con usuarios reales**: es una suposición. "Probablemente no utilicen ningún método" es una señal de alarma — es una suposición sin evidencia. | ¿Has hablado con alguien que trabaje en una pyme de menos de 50 personas sobre cómo gestionan la plantilla hoy? |
| **AC8** Requisitos | 🟡 Mejorable | 6 RF razonables para el alcance del proyecto ✓. RF-02 ("asignar horarios y turnos") es amplio y esconde complejidad. Solo 2 RNF con detalle suficiente (RNF-01, RNF-02); RNF-05 (backup automático) está marcado como Could pero él mismo admite no saber implementarlo. **Falta un RF de autenticación/roles** (¿quién puede registrar empleados? ¿solo el admin?). **Falta un RNF legal** (cumplimiento RGPD / registro de jornada del RD 8/2019). MoSCoW razonable excepto RF-02 marcado como Must siendo el más complejo. | ¿Cualquier usuario de la app puede borrar empleados o solo el administrador? ¿Hay distintos roles? |

---

## Coherencia entre documentos

| Eslabón | ¿Se mantiene? | Observación |
|---|---|---|
| AC2 → AC7 (mismo usuario) | Parcial | AC2 mezcla tres perfiles; AC7 los acota a pymes. Mejora, pero no hay reconciliación explícita. |
| AC6 → AC7 (cómo se resuelve hoy → hipótesis) | Débil | AC7 dice "probablemente no usen nada o lo hagan en papel", pero AC6 no analiza las alternativas no tecnológicas. La hipótesis no tiene apoyo en el análisis de alternativas. |
| AC7 → AC8 (problema → requisitos) | Parcial | RF-01 a RF-05 tienen sentido. RF-06 (vacaciones) aparece por "necesidad detectada en el sector" pero no está en la hipótesis de AC7. No hay requisito para los roles de usuario, que son implícitos en RNF-01. |
| AC4 (legal) → AC8 (RNF legal) | **Roto** | AC4 identifica la obligación de registro de jornada (RD 8/2019) como oportunidad, pero no hay ningún RNF en AC8 que lo recoja. Tampoco hay RNF sobre RGPD. |

---

## Los 3 problemas más importantes (por gravedad)

### 🔴 Problema 1 — Los requisitos no recogen las obligaciones legales que el propio proyecto identifica
AC4 detecta el RD 8/2019 (registro de jornada obligatorio) como una **oportunidad clave**, pero ni ese requisito legal ni el RGPD aparecen en AC8. Una app que almacena DNI, contratos y jornadas de empleados tiene obligaciones concretas de protección de datos que afectan al diseño de la base de datos y a la arquitectura. Ignorarlos ahora es un riesgo técnico y legal.

### 🔴 Problema 2 — La hipótesis central no está contrastada con ningún usuario real
Toda la cadena de requisitos se apoya en "probablemente no utilicen ningún método". Eso es una suposición, no evidencia. Si la realidad es que las pymes ya usan Holded, Factorial o simplemente Excel y están satisfechas, el hueco que cubre Organise Us! no existe.

### 🟡 Problema 3 — El análisis del sector (AC5) analiza el segmento equivocado
Los ejemplos son de selección y consultoría, no de software de gestión de plantilla. Los competidores reales (Factorial, Holded HR, Kenjo, A3innuva) no aparecen en ninguna entrega. Esto hace que la tabla comparativa de AC6 tenga puntos ciegos importantes.

---

## Puntos fuertes

| Punto fuerte | Evidencia |
|---|---|
| Sector bien identificado y justificado | AC3: no confunde el sector con la tecnología; identifica correctamente el subámbito |
| Factor legal conectado con oportunidad real | AC4: cita el RD 8/2019 con fuente oficial (BOE) y lo relaciona con el proyecto |
| Hipótesis formulada desde el usuario | AC7: "el usuario necesita / pero actualmente se encuentra con..." — estructura correcta |
| MoSCoW con sentido | AC8: RF-06 marcado como Could, RF-01-03 como Must — priorización coherente con el alcance |
| Autocrítica honesta | AC8: reconoce que RNF-05 (backup) no sabe implementarlo — señal de madurez |

---

## Estado de los problemas

| Problema | Estado | Resolución |
|---|---|---|
| P1 — Falta RNF legal (RGPD + registro de jornada) | 🟡 Parcialmente resuelto | Acordado añadir RNF-06 (RGPD) en la memoria. Roles definidos: admin (acceso total) y empleado (solo sus datos, horario, fichaje, vacaciones). DNI y fecha de nacimiento se guardan con finalidad declarada (identificación formal / futura integración con nóminas). |
| P2 — Hipótesis sin contrastar con usuarios reales | 🟡 Asumido como riesgo | El alumno no tiene contactos en el sector. Hipótesis marcada como **no contrastada**. Acción pendiente: leer al menos 10 reseñas reales de Factorial/Holded en Capterra antes de redactar la introducción de la memoria. |
| P3 — AC5 analiza el segmento equivocado (competidores reales ausentes) | 🟡 Parcialmente resuelto | Criteria y eTalentum no tienen fichaje ni control de turnos. Grupo Castilla sí, pero orientado a medianas/grandes empresas — ese es el hueco real de Organise Us!. Pendiente: añadir Factorial y Sesame HR en el análisis de competidores de la memoria, y justificar diferenciación frente a Factorial (plan gratuito). |

---

## Núcleo mínimo acordado (Must)

Definido en sesión de trabajo (13/12/2026). Todo lo demás es Should/Could.

| Función | Rol que la usa |
|---|---|
| Login con usuario y contraseña | Ambos |
| Gestión de empleados (alta, edición, baja lógica) | Admin |
| Gestión de turnos y horarios | Admin |
| Consultar horario propio | Empleado |
| Fichaje (registrar hora de entrada y salida) | Empleado |
| Ver listado de fichajes | Admin |

**Fuera del núcleo (Should/Could):** vacaciones y solicitudes, tareas del día, ver propios datos el empleado.

**Datos del empleado acordados:** nombre completo, email, teléfono, contraseña (hash), rol, DNI (finalidad declarada), fecha de nacimiento (finalidad declarada), fecha de contratación, fecha de incorporación. Género, experiencia laboral y descripción: **descartados** por no tener función concreta en ningún RF.

**RFs nuevos a añadir en la memoria (no en el PDF original):**
- RF-07: El administrador creará las credenciales de acceso (usuario y contraseña) de cada empleado registrado.
- RF-08: El empleado podrá registrar su entrada y salida del trabajo (fichaje).
- RF-09: El administrador podrá consultar el listado de fichajes de los empleados.
- RNF-06: Los datos personales de los empleados se tratarán conforme al RGPD (Reglamento UE 2016/679) y la LOPDGDD.
