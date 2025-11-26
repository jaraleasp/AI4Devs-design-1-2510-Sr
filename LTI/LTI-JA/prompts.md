Actúa como un Senior Product Manager y Arquitecto de Soluciones con amplia experiencia en startups SaaS. Tu objetivo es diseñar la documentación técnica y funcional para "LTI", una startup que está construyendo el Applicant-Tracking System (ATS) del futuro.

**Contexto del Proyecto:**
El mercado actual de ATS es rígido y manual. LTI busca disrumpir el mercado enfocándose en:
1. Eficiencia extrema para HR.
2. Colaboración en tiempo real (tipo Google Docs/Slack) entre reclutadores y hiring managers.
3. Automatización de flujos de trabajo.
4. Asistencia profunda de IA (no solo filtros simples, sino agentes de IA).

**Instrucciones de Entrega:**
Debes generar un único documento en formato Markdown que servirá como la base fundacional del proyecto. El documento debe incluir obligatoriamente las siguientes secciones y diagramas (usando sintaxis Mermaid para que sean renderizables):

### 1. Visión del Producto
* **Descripción:** Resumen del software LTI.
* **Valor Añadido:** ¿Por qué somos diferentes? (Focus en IA y Real-time).
* **Ventajas Competitivas:** Enumera 3 diferenciadores clave frente a competidores tradicionales (ej. Workday, Greenhouse).
* **Funciones Principales:** Listado de las 'Core Features'.
* **Lean Canvas:** Genera una tabla en Markdown que represente el Lean Canvas del modelo de negocio (Problema, Solución, Propuesta de valor única, Segmentos de clientes, etc.).

### 2. Casos de Uso Principales
Describe detalladamente 3 casos de uso innovadores (ej: "Screening de CVs con IA", "Entrevista colaborativa en tiempo real", o "Scheduling automatizado").
* Para cada uno, incluye un **Diagrama de Casos de Uso** usando sintaxis `mermaid`.

### 3. Modelo de Datos
Diseña la base de datos relacional necesaria para soportar este sistema.
* Define las entidades clave (ej: `Candidate`, `JobOpening`, `ApplicationWorkflow`, `InterviewerFeedback`, `AIAnalysis`).
* Lista los atributos principales con sus tipos de datos.
* Genera un **Diagrama Entidad-Relación (ERD)** usando sintaxis `mermaid`.

### 4. Diseño del Sistema de Alto Nivel
Explica la arquitectura técnica propuesta (sugerencia: Microservicios o Serverless para escalar, uso de WebSockets para tiempo real, Vector DB para la IA).
* Genera un **Diagrama de Arquitectura de Alto Nivel** usando sintaxis `mermaid` (flowchart) que muestre el Frontend, API Gateway, Servicios Backend, Bases de datos y servicios externos (Email, LinkedIn Integration).

### 5. Diagrama C4 (Nivel Componente)
Elige UN componente crítico del sistema (por ejemplo, el "Motor de Matching con IA" o el "Servicio de Notificaciones Real-time") y profundiza en él.
* Genera un diagrama C4 nivel 3 (Componentes) usando sintaxis `mermaid` (c4context o flowchart anidado) mostrando sus controladores, servicios, repositorios e interacciones.

**Formato Final:**
* Todo el output debe estar dentro de un bloque de código Markdown o texto plano formateado.
* El tono debe ser profesional, técnico y persuasivo.
* El archivo final se llamará simbólicamente `LTI-JA.md`.

¡Adelante, diseña el futuro del reclutamiento!