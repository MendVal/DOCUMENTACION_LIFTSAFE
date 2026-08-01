# 🏗️ LiftSafe

##  Sistema de Gestión de Inspecciones de Ascensores para INCOL SAS

**📄 Documentacion Actualizada**

Historias de usuario, estimación, priorización, planeación de sprints, registro diario (Daily) y propuesta técnica

---

### 👥 Autores
- Valentina Mendivil Correa
- Esteban Mejía
- Dayan Lorena Mape
- Juan Felipe Mesa
- Luz Janeth Guío Figueroa

**📚 Ficha:** 3228973A  
**🏛️ Servicio Nacional de Aprendizaje (SENA)**  


---

## Resumen

INCOL SAS es una empresa colombiana acreditada por el ONAC bajo la norma **ISO/IEC 17020:2012**, dedicada a la inspección técnica de sistemas de transporte vertical (ascensores, montacargas y plataformas elevadoras). Sus procesos de inspección se realizaban mediante planillas físicas y archivos independientes, lo que generaba pérdida de información y dificultades de trazabilidad frente a la norma **NTC 5926-1:2012**.

Para resolver esta problemática, el equipo de desarrollo diseñó **LiftSafe**, un sistema web que digitaliza el proceso de inspección de extremo a extremo.

El presente informe documenta los entregables correspondientes al cierre del cuarto trimestre:

-  Definición y priorización de historias de usuario bajo el esquema CRUD
- Estimación mediante puntos de historia
- Organización del backlog y de los sprints en la herramienta ClickUp
- Registro diario de seguimiento del equipo (Daily) durante cinco días
-  Propuesta técnica formal entregada al cliente

**🔑 Palabras clave:** LiftSafe, historias de usuario, Scrum, estimación ágil, ClickUp, NTC 5926-1:2012, INCOL SAS.

---

## 📖 Introducción

LiftSafe es un sistema de información web desarrollado para **Ingeniería de Inspección Colombiana S.A.S. (INCOL SAS)**, empresa especializada en la inspección técnica de equipos de transporte vertical. El proyecto responde a una necesidad real de la organización: sus procesos de inspección se ejecutaban de forma manual, mediante planillas físicas, archivos de Excel independientes y fotografías no integradas, lo que generaba pérdida de información, retrasos en la entrega de informes y dificultades para garantizar la trazabilidad exigida por la normativa NTC 5926-1:2012.

El desarrollo del proyecto se ha llevado a cabo bajo la metodología ágil **Scrum**, mediante sprints de tres semanas con seguimiento diario del equipo. Este informe consolida los entregables solicitados para el cierre del trimestre: la lista de historias de usuario priorizadas y desagregadas en operaciones CRUD, su estimación de esfuerzo, la priorización mediante Product Backlog, la planeación de los sprints en ClickUp, los formatos de Daily de cinco días con su respectiva evidencia fotográfica, y la propuesta técnica formal del sistema LiftSafe.

---

## 1️⃣ Historias de Usuario Priorizadas y Divididas en CRUD

Las historias de usuario del sistema LiftSafe fueron redactadas siguiendo la estructura estándar **"Como [rol], quiero [acción], para [beneficio]"**, y posteriormente desagregadas en operaciones **CRUD** (Crear, Consultar/Read, Actualizar/Update y Eliminar/Delete) cuando el requerimiento funcional lo permitía. Cada historia incluye sus criterios de aceptación, la prioridad asignada (alta, media o baja) y una descripción del valor de negocio que aporta al sistema.

### 📊 Distribución de historias por módulo funcional

|  Módulo funcional | Requisitos asociados | Historias derivadas |
|---------------------|-------------------------|------------------------|
| Autenticación y gestión de usuarios | RF-001 a RF-003 | 6 |
|  Inspecciones y ascensores | RF-004, RF-006, RF-019 | 8 |
|  Clientes y checklist normativo NTC 5926-1 | RF-020, RF-021 | 6 |
| Modo offline y fotografías | RF-005, RF-007 | 6 |
|  Observaciones y validaciones | RF-008, RF-009 | 4 |
|  Cierre de inspección y firma digital | RF-010 a RF-012 | 6 |
| Informes y asignación | RF-013, RF-014, RF-022 | 7 |
| Aprobación, notificaciones e historial | RF-015, RF-016, RF-023 | 5 |
| Filtros, dashboard y encuestas | RF-017, RF-018, RF-024 | 4 |
| **📌 Total** | **24 RF** | **52** |

---

## 2️⃣ Estimación de Historias de Usuario

La estimación de las historias de usuario del sistema LiftSafe se realizó utilizando la técnica de **puntos de historia**, bajo la escala de Fibonacci (1, 2, 3, 5, 8, 13). Para cada historia se definió: el puntaje de esfuerzo, el número de integrantes disponibles, los días dedicados, las horas de trabajo por día y, a partir de estos datos, la capacidad total en horas y la velocidad del equipo por sprint.

** Capacidad total (horas) = Integrantes × Días dedicados × Horas por día**

### Estimación por sprint (resumen)

| 🏃 Sprint | 📋 Historias | 📊 Puntaje total | ⏱️ Capacidad (horas) | 🚀 Velocidad |
|-----------|--------------|------------------|----------------------|--------------|
| Sprint 1 | H01-H06 | 36 | 60 | 7.5 |
| Sprint 2 | H07-H12 | 42 | 80 | 6.5 |
| Sprint 3 | H13-H18 | 45 | 112.5 | 7.5 |
| Sprint 4 | H19-H24 | 39 | 112.5 | 6.5 |
| Sprint 5 | H25-H30 | 36 | 80 | 6.0 |
| Sprint 6 | H31-H36 | 39 | 80 | 6.5 |
| Sprint 7 | H37-H42 | 42 | 80 | 7.0 |
| Sprint 8 | H43-H48 | 34 | 80 | 5.5 |
| Sprint 9 | H49-H52 | 21 | 40 | 5.0 |

---

## 3️⃣ Priorización de Historias de Usuario — Product Backlog

La priorización de las historias de usuario del sistema LiftSafe se realizó aplicando la técnica ágil **MoSCoW**, adaptada a tres niveles de prioridad (HIGH, MEDIUM, LOW).

###  Criterios de priorización aplicados

- **⚖️ Valor normativo (Must / HIGH):** historias relacionadas directamente con el cumplimiento de la norma NTC 5926-1:2012 y la trazabilidad exigida por la ISO/IEC 17020:2012.
- **📱 Continuidad operativa en campo (Must / HIGH):** funcionalidades sin las cuales el inspector no podría completar su trabajo en campo, como el guardado offline y la sincronización de datos.
- **🛠️ Valor de soporte (Should / MEDIUM):** operaciones de consulta, modificación y seguimiento que complementan al flujo principal.
- **💡 Mejora o alcance reducido (Could / LOW):** funcionalidades de bajo impacto inmediato.

### 📊 Resultado de la priorización

| 🏷️ Prioridad | 🏛️ Equivalente MoSCoW | 📋 Historias | 📊 % del backlog |
|---------------|----------------------|--------------|------------------|
| 🔴 HIGH | Must (obligatorio) | 27 | 52% |
| 🟡 MEDIUM | Should (importante) | 23 | 44% |
| 🟢 LOW | Could (opcional) | 2 | 4% |
| **📌 Total** | — | **52** | **100%** |

---

## 4️⃣ Planeación de Sprints Realizados en ClickUp

El proyecto LiftSafe se desarrolla bajo la metodología **Scrum**, organizado en **9 sprints** gestionados en la plataforma **ClickUp** mediante un tablero Kanban. Los primeros 8 sprints tienen una duración de **3 semanas** cada uno, mientras que el Sprint 9 (cierre del trimestre) tiene una duración de **2 semanas**.

|  Sprint | ⏱ Duración |  Funcionalidades desarrolladas |
|-----------|-------------|----------------------------------|
| Sprint 1 | 3 semanas |  Autenticación y gestión de usuarios (H01-H06) |
| Sprint 2 | 3 semanas |  Gestión de inspecciones y ascensores (H07-H12) |
| Sprint 3 | 3 semanas |  Gestión de clientes y checklist NTC 5926-1 (H13-H18) |
| Sprint 4 | 3 semanas | Modo offline y fotografías (H19-H24) |
| Sprint 5 | 3 semanas | Fotografías, observaciones y validaciones (H25-H30) |
| Sprint 6 | 3 semanas |  Edición, cierre y firma digital (H31-H36) |
| Sprint 7 | 3 semanas |  Generación de informes y asignación (H37-H42) |
| Sprint 8 | 3 semanas | Aprobación de informes y notificaciones (H43-H48) |
| Sprint 9 | 2 semanas |  Filtros, dashboard y encuestas de satisfacción (H49-H52) |

---

## 5️⃣ Formatos de Daily — Seguimiento Diario del Equipo

Durante cinco días consecutivos, el equipo de desarrollo realizó reuniones diarias de seguimiento (**Daily Scrum**), con una duración aproximada de 15 minutos cada una. En cada sesión, los cinco integrantes del equipo respondieron tres preguntas estándar:

1.  ¿Qué se hizo el día anterior?
2.  ¿Qué se realizará en el día en curso?
3.  ¿Existe algún bloqueo que impida avanzar?

El rol de **Scrum Master** se rotó entre los integrantes del equipo a lo largo de los cinco días.

- **📅 Día 1 — Scrum Master:** Nelson Mejía
- **📅 Día 2 — Scrum Master:** Valentina Mendivil Correa
- **📅 Día 3 — Scrum Master:** Luz Janeth Guío Figueroa
- **📅 Día 4 — Scrum Master:** Felipe Mesa
- **📅 Día 5 — Scrum Master:** Dayan Lorena Mape

---

## 6️⃣ Propuesta Técnica del Sistema LiftSafe

### 6.1 📝 Descripción general de la solución

INCOL SAS es una empresa colombiana especializada en la inspección técnica de equipos de elevación. Actualmente, el proceso de inspección se lleva a cabo de forma manual mediante formularios físicos y registros en papel, lo que genera pérdida de información, demoras en la entrega de informes y dificultades para hacer seguimiento al estado de cada inspección.

**LiftSafe** es un sistema web diseñado para digitalizar y automatizar el proceso completo de inspección de ascensores bajo los estándares **NTC 5926-1:2012** e **ISO/IEC 17020:2012**. La plataforma permite registrar inspecciones en campo con soporte offline, capturar evidencia fotográfica, completar el checklist normativo y generar informes en PDF de forma automática, eliminando el trabajo manual y garantizando la trazabilidad de cada proceso.

### 6.2 🎯 Objetivos del proyecto

**Objetivo general:**  
Desarrollar el sistema LiftSafe para gestionar digitalmente el proceso completo de inspección de equipos de elevación, cumpliendo con los estándares normativos NTC 5926-1:2012 e ISO/IEC 17020:2012, y entregando una solución que reemplace el registro manual por una plataforma web segura, eficiente y trazable.

**Objetivos específicos:**
-  Diseñar e implementar la base de datos relacional con las 14 entidades del sistema.
-  Desarrollar el módulo de autenticación con control de acceso por roles.
-  Construir el módulo de inspecciones con soporte offline, captura de evidencia fotográfica y checklist normativo.
-  Implementar la generación automática de informes técnicos en formato PDF con datos, fotografías y firmas digitales.
-  Ejecutar pruebas funcionales con Postman antes del despliegue final del sistema.

### 6.3 📋 Alcance detallado del sistema

**✅ SÍ incluye (19 funcionalidades):**
1.  Inicio de sesión seguro con correo y contraseña
2.  Registro de usuarios con asignación de roles
3. Recuperación de contraseña por correo electrónico
4.  Gestión completa de clientes (registro, consulta, modificación)
5.  Gestión completa de ascensores con datos técnicos
6. Módulo de solicitudes de inspección con asignación a inspector
7. Registro de inspecciones con checklist normativo NTC 5926-1:2012
8.  Soporte offline: guardar inspecciones localmente y sincronizar
9. Captura y gestión de fotografías de evidencia
10.  Registro de observaciones técnicas
11.  Validación automática de campos obligatorios
12.  Firma digital del inspector y el cliente
13.  Generación automática de informes técnicos en PDF
14.  Envío del informe al cliente y coordinador
15.  Dashboard del coordinador con resumen de inspecciones
16.  Historial completo de inspecciones
17.  Filtros avanzados de inspecciones
18. Aprobación o rechazo de informes
19. Encuesta de satisfacción automática

**❌ NO incluye (8 exclusiones):**
1.  Aplicación móvil nativa para Android o iOS
2.  Integración con sistemas de facturación electrónica DIAN
3.  Pasarela de pagos o cobro en línea
4.  Integración con plataformas externas de otras entidades
5. Módulo contable, de nómina o de recursos humanos
6. Firma digital con validez jurídica certificada por entidad externa
7. Notificaciones por SMS o WhatsApp
8.  Inteligencia artificial para análisis predictivo de fallas

### 6.4 🖥️ Fichas técnicas de arquitectura

| 🧩 Componente | ⚙️ Característica | 🔧 Valor técnico (versión) | Propósito / función en el sistema |
|---------------|-------------------|----------------------------|--------------------------------------|
| **Frontend** | Framework / lenguaje | React 18.3.x / JavaScript ES2022 | Construir las interfaces de usuario web del sistema |
| **Backend** | Framework / lenguaje | FastAPI 0.110.x / Python 3.11 | Proveer los servicios de lógica de negocio y las APIs REST |
| **Base de datos** | Motor / tipo | MySQL 8.0.x (Relacional) | Almacenar toda la información del sistema |
| **Servidor** | Infraestructura / hosting | DigitalOcean Droplet / Docker | Alojar el sistema en la nube y contenedorizar la aplicación |

---

## 🏁 Conclusiones

La consolidación de los entregables del cuarto trimestre evidencia el avance integral del proyecto LiftSafe en sus dimensiones de planeación, estimación y ejecución. La definición de **52 historias de usuario**, priorizadas mediante la técnica MoSCoW y divididas en operaciones CRUD, permitió descomponer los 24 requisitos funcionales del sistema en unidades de trabajo manejables y verificables por el equipo de desarrollo.

La estimación basada en puntos de historia, junto con el cálculo de capacidad y velocidad del equipo, permitió planificar de forma realista la carga de trabajo de los 9 sprints del proyecto, evitando comprometer entregas que excedieran la capacidad real de los 5 integrantes del equipo.

De igual forma, el seguimiento diario mediante el formato de **Daily** favoreció la identificación temprana de bloqueos y la coordinación entre los módulos de backend y frontend del sistema.

Finalmente, la propuesta técnica formaliza el compromiso del equipo con INCOL SAS respecto al alcance y arquitectura tecnológica acordados, estableciendo una línea base clara para las siguientes etapas de implementación y cierre del proyecto.

---

## 📚 Referencias

Instituto Colombiano de Normas Técnicas y Certificación. (2012). *Inspección periódica de ascensores. Requisitos (NTC 5926-1:2012)*. ICONTEC.

Organismo Nacional de Acreditación de Colombia. (s.f.). *Norma ISO/IEC 17020:2012 — Evaluación de la conformidad. Requisitos para el funcionamiento de diferentes tipos de organismos que realizan inspección*. ONAC.

Schwaber, K., & Sutherland, J. (2020). *La Guía de Scrum: La guía definitiva de Scrum: las reglas del juego*. Scrum.org.

Servicio Nacional de Aprendizaje [SENA]. (2026). *Estimación de historias de usuario* [Guía de aprendizaje]. Tecnología en Análisis y Desarrollo de Software, Ficha 2825513.

Servicio Nacional de Aprendizaje [SENA]. (2026). *Priorización de historias de usuario* [Guía de aprendizaje]. Tecnología en Análisis y Desarrollo de Software, Ficha 2825513.