# 1. Introducción

## 1.1 Definición del problema

**Organise Us!** es una aplicación web y móvil de gestión de recursos humanos dirigida a pequeñas empresas en crecimiento que necesitan digitalizar la organización de su plantilla de forma sencilla y sin coste elevado.

> *"Organise Us! permite a los responsables de pequeñas empresas en crecimiento gestionar su plantilla de forma sencilla — turnos, fichajes y vacaciones — desde cualquier dispositivo, sin la complejidad ni el coste de las herramientas pensadas para grandes empresas."*

### El problema

Las pequeñas empresas que empiezan a crecer y aumentan su número de empleados se enfrentan a un punto de inflexión: necesitan organizar turnos, controlar la asistencia y gestionar vacaciones, pero los métodos informales que han usado hasta entonces (papel, Excel, mensajes de WhatsApp) ya no son suficientes.

Los programas de RRHH disponibles en el mercado presentan dos limitaciones para este segmento:

- **Coste y complejidad elevados** (SAP, Grupo Castilla): diseñados para empresas medianas o grandes con departamentos de RRHH consolidados.
- **Exceso de funcionalidades** (Factorial, Zoho People): aunque tienen planes gratuitos o económicos, incluyen módulos de reclutamiento, nóminas, rendimiento y formación que abruman a un usuario sin experiencia técnica que solo necesita lo básico.

El resultado es que muchas pymes pequeñas gestionan su plantilla con métodos informales que no dejan registros formales, no son accesibles fuera de la oficina y no cumplen con la obligación legal de registro de jornada (Real Decreto-ley 8/2019).

---

## 1.2 Antecedentes

### Soluciones existentes

| Solución | Tipo | Público objetivo | Limitación para pymes pequeñas |
|---|---|---|---|
| **Papel y Excel** | Manual | Cualquier empresa | Sin acceso remoto, sin registros formales, fácil pérdida de datos |
| **WhatsApp** | Mensajería | Informal | Las peticiones se pierden, no hay constancia ni historial |
| **Factorial** | Software RRHH | Pymes (plan gratuito disponible) | Interfaz con demasiados módulos para un usuario sin experiencia técnica |
| **Zoho People** | Software RRHH | Departamentos de RRHH | Pensado para empresas con procesos de RRHH ya maduros |
| **SAP SuccessFactors** | ERP empresarial | Grandes empresas | Coste elevado, curva de aprendizaje alta |
| **Grupo Castilla** | Software RRHH | Medianas y grandes empresas | No orientado a empresas pequeñas sin departamento de RRHH |
| **Sesame HR** | Software RRHH | Pymes | Funcionalidades de control de presencia avanzadas para el segmento objetivo |

### Oportunidad identificada

Existe un hueco entre los métodos manuales (accesibles pero informales) y el software profesional (formal pero complejo): una herramienta con las **funciones mínimas necesarias** — empleados, turnos, fichaje y vacaciones — presentada con una interfaz tan sencilla que no requiera formación técnica.

> **Nota:** La hipótesis de que las pymes pequeñas no utilizan software de RRHH no ha podido contrastarse con usuarios reales durante la fase de análisis. Se trata de una hipótesis razonada a partir del análisis del sector y del macroentorno, que deberá validarse antes de la entrega final.

---

## 1.3 Objetivos

### Objetivo general

Desarrollar una aplicación web y móvil que permita a los responsables de pequeñas empresas gestionar su plantilla — empleados, turnos, fichajes y vacaciones — de forma centralizada, accesible desde cualquier dispositivo y sin necesidad de formación técnica previa.

### Objetivos específicos

| ID | Objetivo | Verificación |
|---|---|---|
| OBJ-01 | Implementar un sistema de gestión de empleados que permita registrar, consultar, editar y dar de baja lógica a empleados | Prueba funcional: alta, edición y baja de empleado completadas en menos de 3 minutos por un usuario sin experiencia |
| OBJ-02 | Implementar un sistema de asignación de turnos y horarios consultable por el empleado desde su cuenta | Prueba funcional: el empleado ve su turno de la semana siguiente sin intervención del admin |
| OBJ-03 | Implementar un sistema de fichaje que registre hora de entrada y salida de cada empleado | Prueba funcional: el admin puede ver el listado de fichajes del día con fecha, hora y empleado |
| OBJ-04 | Implementar un sistema de solicitud y gestión de vacaciones que garantice que ninguna petición se pierda | Prueba funcional: el empleado envía una solicitud y el admin la recibe y puede aprobarla o rechazarla |
| OBJ-05 | Garantizar que el acceso a los datos está protegido mediante autenticación y roles diferenciados | Prueba de seguridad: un empleado no puede acceder a datos de otro empleado ni a las funciones de administración |
| OBJ-06 | Que la aplicación funcione correctamente en navegadores web modernos, en PC y en dispositivos móviles | Prueba de compatibilidad en Chrome, Firefox y Safari móvil |
