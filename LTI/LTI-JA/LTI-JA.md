# LTI - Applicant Tracking System del Futuro
## Documentación Técnica y Funcional

---

## 1. Visión del Producto

### Descripción

**LTI** (Leading Talent Intelligence) es un Applicant-Tracking System (ATS) de próxima generación diseñado para transformar radicalmente la experiencia de reclutamiento. A diferencia de los sistemas tradicionales que funcionan como bases de datos estáticas con flujos de trabajo rígidos, LTI se construye como una plataforma colaborativa en tiempo real potenciada por Inteligencia Artificial avanzada.

El sistema permite a los equipos de Recursos Humanos y Hiring Managers trabajar de forma fluida, similar a Google Docs o Slack, mientras que agentes de IA automatizan tareas repetitivas y proporcionan insights profundos sobre candidatos, matches de talento y predicciones de éxito.

### Valor Añadido

**LTI se diferencia del mercado actual en tres pilares fundamentales:**

1. **Colaboración en Tiempo Real**: Los reclutadores y hiring managers pueden trabajar simultáneamente en la evaluación de candidatos, compartir feedback instantáneo, y tomar decisiones colaborativas sin las fricciones típicas de los ATS tradicionales (emails, reuniones, esperas).

2. **IA Profunda y Contextual**: No se trata de simples filtros de palabras clave. LTI utiliza agentes de IA especializados que:
   - Analizan CVs con comprensión semántica profunda
   - Predicen el fit cultural y técnico
   - Generan preguntas de entrevista personalizadas
   - Automatizan la programación inteligente de entrevistas
   - Proporcionan recomendaciones basadas en datos históricos

3. **Automatización Inteligente de Flujos**: Los workflows se adaptan dinámicamente según el tipo de posición, el perfil del candidato, y las preferencias del equipo, eliminando la necesidad de configuraciones manuales complejas.

### Ventajas Competitivas

1. **Motor de Matching con IA Semántica**: Utiliza embeddings vectoriales y modelos de lenguaje avanzados para encontrar matches entre candidatos y posiciones que van más allá de palabras clave. El sistema aprende de decisiones pasadas y mejora continuamente sus recomendaciones.

2. **Experiencia de Usuario Colaborativa en Tiempo Real**: WebSockets y arquitectura serverless permiten actualizaciones instantáneas, comentarios en vivo, y notificaciones push sin recargar páginas. La experiencia se siente como trabajar en un documento colaborativo, no en un sistema de gestión.

3. **Automatización End-to-End con Agentes de IA**: Desde la publicación de ofertas en múltiples canales hasta la generación de ofertas de trabajo personalizadas, agentes de IA especializados manejan cada etapa del proceso, reduciendo el tiempo de contratación en un 60-70% comparado con ATS tradicionales.

### Funciones Principales

#### Core Features

1. **Gestión de Posiciones y Requisiciones**
   - Creación y publicación multi-canal de ofertas de trabajo
   - Definición de workflows personalizables por tipo de posición
   - Gestión de presupuestos y aprobaciones

2. **Sourcing y Captación de Candidatos**
   - Integración con LinkedIn, Indeed, Glassdoor, y otros canales
   - Scraping inteligente de CVs desde múltiples fuentes
   - Base de datos de talento con búsqueda semántica avanzada

3. **Screening y Evaluación con IA**
   - Análisis automático de CVs con scoring de fit
   - Generación de preguntas de entrevista personalizadas
   - Detección de red flags y señales de alerta temprana

4. **Colaboración en Tiempo Real**
   - Comentarios y feedback en vivo entre reclutadores y hiring managers
   - Calendario compartido con disponibilidad en tiempo real
   - Notificaciones push y email inteligentes

5. **Programación Automatizada de Entrevistas**
   - Agente de IA que coordina disponibilidad entre candidatos e interviewers
   - Resolución automática de conflictos de horarios
   - Recordatorios y confirmaciones automáticas

6. **Pipeline de Entrevistas**
   - Gestión de múltiples etapas de entrevista
   - Feedback estructurado y no estructurado
   - Grabación y transcripción automática (opcional)

7. **Análisis y Reportes Avanzados**
   - Dashboards en tiempo real con métricas clave (time-to-hire, quality-of-hire, etc.)
   - Predicciones de éxito de candidatos
   - Análisis de diversidad e inclusión

8. **Integraciones y APIs**
   - Integración con sistemas de HRIS (Workday, BambooHR)
   - APIs abiertas para integraciones personalizadas
   - Webhooks para eventos del sistema

### Lean Canvas

| **Problema** | **Solución** |
|-------------|--------------|
| • ATS tradicionales son rígidos y lentos<br>• Falta de colaboración entre reclutadores y hiring managers<br>• Procesos manuales consumen 70% del tiempo de HR<br>• Matching de candidatos impreciso (solo keywords)<br>• Time-to-hire promedio: 30-45 días | • Plataforma colaborativa en tiempo real<br>• Agentes de IA que automatizan screening, scheduling y matching<br>• Motor de matching semántico con embeddings<br>• Workflows adaptativos que se auto-configuran<br>• Reducción de time-to-hire a 10-15 días |

| **Propuesta de Valor Única** | **Segmentos de Clientes** |
|------------------------------|---------------------------|
| "El único ATS que combina colaboración en tiempo real tipo Google Docs con IA profunda que realmente entiende el talento, reduciendo time-to-hire en 60% y mejorando quality-of-hire." | **Segmento Primario:**<br>• Startups tech (50-500 empleados)<br>• Empresas de servicios profesionales<br>• Scale-ups en crecimiento rápido<br><br>**Segmento Secundario:**<br>• Empresas medianas (500-2000 empleados)<br>• Empresas con alto volumen de contratación |

| **Canales** | **Métricas Clave** |
|-------------|-------------------|
| • Inbound marketing (SEO, contenido)<br>• Partnerships con VCs y aceleradoras<br>• Referrals de clientes existentes<br>• Integraciones con herramientas populares (Slack, LinkedIn)<br>• Sales directo para enterprise | • CAC (Customer Acquisition Cost)<br>• LTV (Lifetime Value)<br>• Churn rate mensual<br>• NPS (Net Promoter Score)<br>• Time-to-hire promedio<br>• Quality-of-hire (retención a 12 meses) |

| **Ventaja Competitiva Inalcanzable** | **Estructura de Costos** |
|--------------------------------------|-------------------------|
| • Red de datos de matching que mejora con cada contratación<br>• Modelos de IA propietarios entrenados con datos de la industria<br>• Experiencia de usuario superior (network effects)<br>• Integraciones profundas con ecosistema HR | • Infraestructura cloud (AWS/GCP): 30%<br>• Desarrollo y R&D: 40%<br>• Marketing y ventas: 20%<br>• Operaciones: 10% |

| **Flujos de Ingresos** |
|------------------------|
| • **SaaS por suscripción mensual/anual**<br>  - Starter: $99/mes (hasta 5 posiciones activas)<br>  - Professional: $299/mes (hasta 20 posiciones, IA avanzada)<br>  - Enterprise: Custom (soporte dedicado, SSO, APIs)<br><br>• **Add-ons:**<br>  - Créditos adicionales para sourcing<br>  - Entrenamiento personalizado de modelos de IA<br>  - Servicios de implementación y migración |

---

## 2. Casos de Uso Principales

### Caso de Uso 1: Screening de CVs con IA Semántica

**Descripción:**

Un reclutador publica una nueva posición de "Senior Full-Stack Developer" en LTI. El sistema automáticamente comienza a recibir aplicaciones desde múltiples canales (LinkedIn, Indeed, aplicación directa). En lugar de que el reclutador revise manualmente cada CV, el **Agente de IA de Screening** analiza cada candidato en tiempo real.

El agente utiliza:
- **Análisis semántico**: Comprende el contexto de experiencias, no solo keywords
- **Scoring de fit**: Calcula un score de 0-100 basado en skills, experiencia, educación, y fit cultural
- **Detección de red flags**: Identifica inconsistencias, gaps en el CV, o señales de alerta
- **Ranking inteligente**: Ordena candidatos por probabilidad de éxito

El reclutador recibe una lista priorizada con insights generados por IA, permitiéndole enfocarse en los mejores candidatos primero. El sistema aprende de las decisiones del reclutador para mejorar futuras recomendaciones.

**Actores:**
- Reclutador
- Agente de IA de Screening
- Sistema de Matching
- Base de Datos de Candidatos

**Flujo Principal:**
1. Reclutador publica posición con requisitos
2. Candidatos aplican desde múltiples canales
3. Agente de IA analiza cada CV en tiempo real
4. Sistema genera score de fit y ranking
5. Reclutador revisa candidatos priorizados con insights de IA
6. Reclutador toma decisión (avanzar/rechazar)
7. Sistema aprende de la decisión

```mermaid
graph TB
    Start([Nueva Posición Publicada]) --> Receive[Recibir Aplicaciones]
    Receive --> Queue[Cola de CVs Pendientes]
    Queue --> AI[Agente de IA de Screening]
    
    AI --> Analyze[Análisis Semántico de CV]
    Analyze --> Extract[Extraer: Skills, Experiencia, Educación]
    Extract --> Score[Calcular Score de Fit 0-100]
    Score --> Check[Verificar Red Flags]
    Check --> Rank[Ranking Inteligente]
    
    Rank --> Notify[Notificar Reclutador]
    Notify --> Review[Reclutador Revisa Candidatos]
    Review --> Decision{Decisión}
    
    Decision -->|Avanzar| Advance[Avanzar a Siguiente Etapa]
    Decision -->|Rechazar| Reject[Rechazar Candidato]
    
    Advance --> Learn[Actualizar Modelo de IA]
    Reject --> Learn
    Learn --> End([Fin])
    
    style AI fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px
    style Analyze fill:#E8F4F8
    style Score fill:#E8F4F8
    style Rank fill:#E8F4F8
```

### Caso de Uso 2: Entrevista Colaborativa en Tiempo Real

**Descripción:**

Un candidato pasa la etapa de screening y es programado para una entrevista técnica con un panel de 3 entrevistadores (hiring manager, tech lead, y un senior developer). Durante la entrevista, los tres entrevistadores pueden:

- Ver en tiempo real los comentarios y notas de los otros entrevistadores
- Marcar skills específicos que el candidato demuestra
- Calificar diferentes aspectos (técnico, cultural fit, comunicación)
- Hacer preguntas de seguimiento basadas en lo que otros entrevistadores preguntaron

Al finalizar la entrevista, el sistema consolida automáticamente el feedback de los tres entrevistadores y genera un resumen con recomendación (hire/no-hire) y razones justificadas. El hiring manager puede tomar una decisión informada sin necesidad de múltiples reuniones de debrief.

**Actores:**
- Candidato
- Entrevistador 1 (Hiring Manager)
- Entrevistador 2 (Tech Lead)
- Entrevistador 3 (Senior Developer)
- Sistema de Colaboración en Tiempo Real
- Agente de IA de Consolidación de Feedback

**Flujo Principal:**
1. Sistema programa entrevista y envía links a todos los participantes
2. Entrevistadores se unen a la sesión colaborativa
3. Durante la entrevista, cada entrevistador toma notas en tiempo real
4. Sistema sincroniza notas entre todos los participantes
5. Al finalizar, cada entrevistador completa evaluación estructurada
6. Agente de IA consolida feedback y genera resumen
7. Hiring manager revisa resumen y toma decisión final

```mermaid
graph TB
    Start([Entrevista Programada]) --> Notify[Notificar Participantes]
    Notify --> Join[Entrevistadores se Unen]
    Join --> Interview[Iniciar Entrevista]
    
    Interview --> Notes1[Entrevistador 1: Notas en Tiempo Real]
    Interview --> Notes2[Entrevistador 2: Notas en Tiempo Real]
    Interview --> Notes3[Entrevistador 3: Notas en Tiempo Real]
    
    Notes1 --> Sync[Sincronización en Tiempo Real vía WebSocket]
    Notes2 --> Sync
    Notes3 --> Sync
    
    Sync --> View[Ver Notas de Otros en Tiempo Real]
    View --> Continue[Continuar Entrevista]
    Continue --> Interview
    
    Interview --> EndInterview[Finalizar Entrevista]
    EndInterview --> Eval1[Entrevistador 1: Evaluación Estructurada]
    EndInterview --> Eval2[Entrevistador 2: Evaluación Estructurada]
    EndInterview --> Eval3[Entrevistador 3: Evaluación Estructurada]
    
    Eval1 --> Consolidate[Agente de IA: Consolidar Feedback]
    Eval2 --> Consolidate
    Eval3 --> Consolidate
    
    Consolidate --> Summary[Generar Resumen con Recomendación]
    Summary --> Review[Hiring Manager Revisa Resumen]
    Review --> Decision{Decisión Final}
    
    Decision -->|Hire| Advance[Avanzar a Siguiente Etapa]
    Decision -->|No Hire| Reject[Rechazar Candidato]
    
    Advance --> End([Fin])
    Reject --> End
    
    style Sync fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px
    style Consolidate fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px
    style View fill:#E8F4F8
```

### Caso de Uso 3: Scheduling Automatizado con Agente de IA

**Descripción:**

Un candidato ha pasado todas las etapas técnicas y necesita programar una entrevista final con el CEO y el VP de Engineering. Tradicionalmente, esto requiere múltiples emails y llamadas para coordinar disponibilidad. En LTI, el **Agente de IA de Scheduling** maneja esto automáticamente.

El agente:
1. Consulta los calendarios de ambos entrevistadores (integración con Google Calendar/Outlook)
2. Consulta la disponibilidad del candidato (a través de un link de scheduling)
3. Encuentra slots comunes considerando:
   - Zonas horarias
   - Preferencias de duración
   - Buffer time entre reuniones
   - Prioridad de la posición
4. Propone 3 opciones de horarios al candidato
5. Una vez que el candidato selecciona, confirma automáticamente con todos los participantes
6. Envía recordatorios 24h y 1h antes de la entrevista
7. Si hay cambios o cancelaciones, re-programa automáticamente

**Actores:**
- Candidato
- Entrevistador 1 (CEO)
- Entrevistador 2 (VP Engineering)
- Agente de IA de Scheduling
- Sistema de Calendarios (Google Calendar/Outlook)
- Sistema de Notificaciones

**Flujo Principal:**
1. Candidato avanza a etapa final
2. Sistema identifica entrevistadores requeridos
3. Agente de IA consulta disponibilidad de todos
4. Agente encuentra slots comunes y propone opciones
5. Candidato selecciona horario preferido
6. Sistema confirma con todos los participantes
7. Sistema programa recordatorios automáticos
8. Si hay cambios, agente re-programa automáticamente

```mermaid
graph TB
    Start([Candidato Listo para Entrevista Final]) --> Identify[Identificar Entrevistadores Requeridos]
    Identify --> Check1[Consultar Calendario CEO]
    Identify --> Check2[Consultar Calendario VP Engineering]
    Identify --> Check3[Consultar Disponibilidad Candidato]
    
    Check1 --> AI[Agente de IA de Scheduling]
    Check2 --> AI
    Check3 --> AI
    
    AI --> Analyze[Analizar Disponibilidades]
    Analyze --> Find[Encontrar Slots Comunes]
    Find --> Consider[Considerar: Zonas Horarias, Preferencias, Buffers]
    Consider --> Propose[Proponer 3 Opciones al Candidato]
    
    Propose --> Select{Candidato Selecciona}
    Select -->|Opción 1| Confirm[Confirmar con Todos]
    Select -->|Opción 2| Confirm
    Select -->|Opción 3| Confirm
    Select -->|Ninguna| Reschedule[Re-programar con Nuevas Opciones]
    Reschedule --> Propose
    
    Confirm --> Book[Reservar en Calendarios]
    Book --> Reminder1[Programar Recordatorio 24h]
    Book --> Reminder2[Programar Recordatorio 1h]
    
    Reminder1 --> Wait[Esperar Fecha de Entrevista]
    Reminder2 --> Wait
    
    Wait --> Change{¿Hay Cambios?}
    Change -->|Sí| AutoReschedule[Agente Re-programa Automáticamente]
    Change -->|No| Interview[Entrevista Ocurre]
    
    AutoReschedule --> Propose
    Interview --> End([Fin])
    
    style AI fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px
    style Analyze fill:#E8F4F8
    style Find fill:#E8F4F8
    style AutoReschedule fill:#E8F4F8
```

---

## 3. Modelo de Datos

### Entidades Principales

#### 1. **Candidate** (Candidato)
Almacena información de los candidatos que aplican o son referidos al sistema.

**Atributos:**
- `candidate_id` (UUID, PK)
- `first_name` (VARCHAR(100), NOT NULL)
- `last_name` (VARCHAR(100), NOT NULL)
- `email` (VARCHAR(255), UNIQUE, NOT NULL)
- `phone` (VARCHAR(20))
- `linkedin_url` (VARCHAR(500))
- `portfolio_url` (VARCHAR(500))
- `location` (VARCHAR(200))
- `timezone` (VARCHAR(50))
- `resume_url` (VARCHAR(500))
- `resume_text` (TEXT) - Texto extraído del CV para búsqueda
- `resume_embedding` (VECTOR(1536)) - Embedding vectorial del CV
- `status` (ENUM: 'active', 'archived', 'blacklisted')
- `source` (VARCHAR(100)) - Origen: 'linkedin', 'indeed', 'referral', etc.
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)
- `metadata` (JSONB) - Datos adicionales flexibles

#### 2. **JobOpening** (Posición de Trabajo)
Representa una posición abierta que necesita ser llenada.

**Atributos:**
- `job_opening_id` (UUID, PK)
- `title` (VARCHAR(200), NOT NULL)
- `department` (VARCHAR(100))
- `location` (VARCHAR(200))
- `employment_type` (ENUM: 'full-time', 'part-time', 'contract', 'internship')
- `description` (TEXT, NOT NULL)
- `requirements` (TEXT)
- `description_embedding` (VECTOR(1536)) - Embedding de la descripción
- `status` (ENUM: 'draft', 'open', 'paused', 'closed', 'filled')
- `hiring_manager_id` (UUID, FK -> User)
- `recruiter_id` (UUID, FK -> User)
- `budget_min` (DECIMAL(10,2))
- `budget_max` (DECIMAL(10,2))
- `priority` (ENUM: 'low', 'medium', 'high', 'urgent')
- `target_start_date` (DATE)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)
- `published_channels` (JSONB) - Canales donde está publicada

#### 3. **Application** (Aplicación)
Relaciona un candidato con una posición y almacena el estado de la aplicación.

**Atributos:**
- `application_id` (UUID, PK)
- `candidate_id` (UUID, FK -> Candidate, NOT NULL)
- `job_opening_id` (UUID, FK -> JobOpening, NOT NULL)
- `status` (ENUM: 'applied', 'screening', 'interview', 'offer', 'hired', 'rejected', 'withdrawn')
- `current_stage` (VARCHAR(100)) - Etapa actual del workflow
- `applied_at` (TIMESTAMP)
- `ai_fit_score` (DECIMAL(5,2)) - Score de 0-100 generado por IA
- `ai_analysis` (JSONB) - Análisis detallado de IA
- `source` (VARCHAR(100))
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

#### 4. **ApplicationWorkflow** (Workflow de Aplicación)
Define las etapas personalizables del proceso de reclutamiento para cada tipo de posición.

**Atributos:**
- `workflow_id` (UUID, PK)
- `job_opening_id` (UUID, FK -> JobOpening)
- `workflow_template_id` (UUID, FK -> WorkflowTemplate) - Template base
- `name` (VARCHAR(200))
- `stages` (JSONB) - Array de etapas: [{'name': 'Screening', 'order': 1, 'type': 'ai_screening'}, ...]
- `is_active` (BOOLEAN, DEFAULT true)
- `created_at` (TIMESTAMP)

#### 5. **Interview** (Entrevista)
Almacena información de las entrevistas programadas y realizadas.

**Atributos:**
- `interview_id` (UUID, PK)
- `application_id` (UUID, FK -> Application, NOT NULL)
- `stage` (VARCHAR(100)) - Etapa del proceso
- `type` (ENUM: 'phone', 'video', 'onsite', 'technical', 'cultural', 'final')
- `scheduled_at` (TIMESTAMP)
- `duration_minutes` (INTEGER)
- `status` (ENUM: 'scheduled', 'completed', 'cancelled', 'no-show')
- `meeting_url` (VARCHAR(500))
- `recording_url` (VARCHAR(500))
- `transcription_text` (TEXT)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

#### 6. **Interviewer** (Entrevistador)
Tabla de relación muchos-a-muchos entre entrevistas y usuarios (entrevistadores).

**Atributos:**
- `interviewer_id` (UUID, PK)
- `interview_id` (UUID, FK -> Interview, NOT NULL)
- `user_id` (UUID, FK -> User, NOT NULL)
- `role` (VARCHAR(100)) - 'hiring_manager', 'tech_lead', 'peer', etc.
- `confirmed` (BOOLEAN, DEFAULT false)
- `attended` (BOOLEAN)

#### 7. **InterviewFeedback** (Feedback de Entrevista)
Almacena el feedback de cada entrevistador después de una entrevista.

**Atributos:**
- `feedback_id` (UUID, PK)
- `interview_id` (UUID, FK -> Interview, NOT NULL)
- `interviewer_id` (UUID, FK -> User, NOT NULL)
- `overall_rating` (INTEGER) - 1-5
- `technical_rating` (INTEGER) - 1-5
- `cultural_fit_rating` (INTEGER) - 1-5
- `communication_rating` (INTEGER) - 1-5
- `recommendation` (ENUM: 'strong_hire', 'hire', 'maybe', 'no_hire', 'strong_no_hire')
- `notes` (TEXT)
- `strengths` (TEXT[])
- `concerns` (TEXT[])
- `collaborative_notes` (TEXT) - Notas tomadas durante la entrevista en tiempo real
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

#### 8. **User** (Usuario)
Usuarios del sistema (reclutadores, hiring managers, entrevistadores, admins).

**Atributos:**
- `user_id` (UUID, PK)
- `email` (VARCHAR(255), UNIQUE, NOT NULL)
- `password_hash` (VARCHAR(255))
- `first_name` (VARCHAR(100))
- `last_name` (VARCHAR(100))
- `role` (ENUM: 'admin', 'recruiter', 'hiring_manager', 'interviewer', 'viewer')
- `department` (VARCHAR(100))
- `title` (VARCHAR(200))
- `calendar_integration` (JSONB) - {type: 'google', 'outlook', token: '...'}
- `notification_preferences` (JSONB)
- `is_active` (BOOLEAN, DEFAULT true)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

#### 9. **AIAnalysis** (Análisis de IA)
Almacena análisis detallados generados por los agentes de IA.

**Atributos:**
- `analysis_id` (UUID, PK)
- `entity_type` (ENUM: 'candidate', 'application', 'job_opening')
- `entity_id` (UUID, NOT NULL)
- `analysis_type` (ENUM: 'screening', 'matching', 'interview_questions', 'feedback_consolidation')
- `model_version` (VARCHAR(50))
- `input_data` (JSONB)
- `output_data` (JSONB) - Resultados del análisis
- `confidence_score` (DECIMAL(5,2))
- `created_at` (TIMESTAMP)

#### 10. **Notification** (Notificación)
Sistema de notificaciones en tiempo real y por email.

**Atributos:**
- `notification_id` (UUID, PK)
- `user_id` (UUID, FK -> User, NOT NULL)
- `type` (ENUM: 'application_received', 'interview_scheduled', 'feedback_received', 'stage_change', etc.)
- `title` (VARCHAR(200))
- `message` (TEXT)
- `entity_type` (VARCHAR(50))
- `entity_id` (UUID)
- `channel` (ENUM: 'in_app', 'email', 'push', 'sms')
- `status` (ENUM: 'pending', 'sent', 'read', 'failed')
- `sent_at` (TIMESTAMP)
- `read_at` (TIMESTAMP)
- `created_at` (TIMESTAMP)

#### 11. **Skill** (Habilidad)
Catálogo de skills técnicas y blandas.

**Atributos:**
- `skill_id` (UUID, PK)
- `name` (VARCHAR(100), UNIQUE, NOT NULL)
- `category` (ENUM: 'programming_language', 'framework', 'tool', 'soft_skill', 'domain_knowledge')
- `description` (TEXT)

#### 12. **CandidateSkill** (Habilidades del Candidato)
Relación muchos-a-muchos entre candidatos y skills con nivel de experiencia.

**Atributos:**
- `candidate_skill_id` (UUID, PK)
- `candidate_id` (UUID, FK -> Candidate, NOT NULL)
- `skill_id` (UUID, FK -> Skill, NOT NULL)
- `proficiency_level` (ENUM: 'beginner', 'intermediate', 'advanced', 'expert')
- `years_of_experience` (DECIMAL(4,1))
- `verified` (BOOLEAN, DEFAULT false)

#### 13. **JobRequirement** (Requisitos de la Posición)
Relación entre posiciones y skills requeridas.

**Atributos:**
- `requirement_id` (UUID, PK)
- `job_opening_id` (UUID, FK -> JobOpening, NOT NULL)
- `skill_id` (UUID, FK -> Skill, NOT NULL)
- `is_required` (BOOLEAN, DEFAULT true)
- `priority` (ENUM: 'must_have', 'nice_to_have')
- `min_proficiency` (ENUM: 'beginner', 'intermediate', 'advanced', 'expert')

### Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    User ||--o{ JobOpening : "hiring_manager"
    User ||--o{ JobOpening : "recruiter"
    User ||--o{ Interviewer : "interviewer"
    User ||--o{ InterviewFeedback : "gives"
    User ||--o{ Notification : "receives"
    
    Candidate ||--o{ Application : "applies"
    Candidate ||--o{ CandidateSkill : "has"
    
    JobOpening ||--o{ Application : "receives"
    JobOpening ||--|| ApplicationWorkflow : "has"
    JobOpening ||--o{ JobRequirement : "requires"
    
    Application ||--o{ Interview : "has"
    Application ||--o{ AIAnalysis : "analyzed_by"
    
    Interview ||--o{ Interviewer : "involves"
    Interview ||--o{ InterviewFeedback : "generates"
    
    Skill ||--o{ CandidateSkill : "candidate_has"
    Skill ||--o{ JobRequirement : "job_requires"
    
    ApplicationWorkflow ||--o{ Application : "guides"
    
    User {
        uuid user_id PK
        varchar email UK
        varchar first_name
        varchar last_name
        enum role
        jsonb calendar_integration
    }
    
    Candidate {
        uuid candidate_id PK
        varchar email UK
        varchar first_name
        varchar last_name
        text resume_text
        vector resume_embedding
        enum status
    }
    
    JobOpening {
        uuid job_opening_id PK
        varchar title
        text description
        vector description_embedding
        uuid hiring_manager_id FK
        uuid recruiter_id FK
        enum status
    }
    
    Application {
        uuid application_id PK
        uuid candidate_id FK
        uuid job_opening_id FK
        enum status
        decimal ai_fit_score
        jsonb ai_analysis
    }
    
    Interview {
        uuid interview_id PK
        uuid application_id FK
        enum type
        timestamp scheduled_at
        enum status
    }
    
    InterviewFeedback {
        uuid feedback_id PK
        uuid interview_id FK
        uuid interviewer_id FK
        integer overall_rating
        enum recommendation
        text notes
    }
    
    AIAnalysis {
        uuid analysis_id PK
        enum entity_type
        uuid entity_id
        enum analysis_type
        jsonb output_data
    }
    
    Skill {
        uuid skill_id PK
        varchar name UK
        enum category
    }
```

---

## 4. Diseño del Sistema de Alto Nivel

### Arquitectura Técnica Propuesta

LTI se construye sobre una **arquitectura de microservicios serverless** diseñada para escalar automáticamente y proporcionar baja latencia. Los principios arquitectónicos clave son:

1. **Microservicios Independientes**: Cada dominio de negocio (candidates, applications, interviews, AI, notifications) es un servicio independiente que puede escalar y desplegarse por separado.

2. **Serverless First**: Utilizamos AWS Lambda / Google Cloud Functions para la mayoría de los servicios, permitiendo escalado automático y reducción de costos operacionales.

3. **Tiempo Real con WebSockets**: Un servicio dedicado de WebSockets (usando AWS API Gateway WebSocket o Socket.io sobre Kubernetes) maneja todas las actualizaciones en tiempo real.

4. **Vector Database para IA**: Utilizamos Pinecone, Weaviate, o pgvector (PostgreSQL) para almacenar embeddings y realizar búsquedas semánticas rápidas.

5. **Event-Driven Architecture**: Los servicios se comunican principalmente a través de eventos (AWS EventBridge / Google Pub/Sub) para desacoplamiento.

6. **API Gateway**: Un único punto de entrada (AWS API Gateway / Kong) maneja autenticación, rate limiting, y routing a los microservicios.

### Componentes Principales

- **Frontend**: Aplicación React/Next.js con estado compartido (Redux/Zustand) y conexión WebSocket para tiempo real
- **API Gateway**: Punto de entrada único con autenticación JWT y rate limiting
- **Microservicios Backend**:
  - **Candidate Service**: Gestión de candidatos y CVs
  - **Application Service**: Gestión de aplicaciones y workflows
  - **Interview Service**: Programación y gestión de entrevistas
  - **AI Service**: Agentes de IA (screening, matching, scheduling, feedback)
  - **Notification Service**: Notificaciones en tiempo real y email
  - **User Service**: Autenticación y gestión de usuarios
  - **Analytics Service**: Métricas y reportes
- **Bases de Datos**:
  - **PostgreSQL (principal)**: Datos relacionales con pgvector para embeddings
  - **Redis**: Cache y sesiones
  - **Vector DB (Pinecone/Weaviate)**: Búsquedas semánticas a gran escala
- **Servicios Externos**:
  - **Email Service (SendGrid/AWS SES)**: Envío de emails
  - **Calendar APIs (Google/Outlook)**: Integración de calendarios
  - **LinkedIn API**: Sourcing de candidatos
  - **AI Models (OpenAI/Anthropic)**: Modelos de lenguaje para análisis

### Diagrama de Arquitectura de Alto Nivel

```mermaid
graph TB
    subgraph "Cliente"
        Web[Web App<br/>React/Next.js]
        Mobile[Mobile App<br/>React Native]
    end
    
    subgraph "Edge & Gateway"
        CDN[CDN<br/>CloudFront/Cloudflare]
        Gateway[API Gateway<br/>AWS API Gateway / Kong<br/>Auth, Rate Limiting]
        WSGateway[WebSocket Gateway<br/>Real-time Updates]
    end
    
    subgraph "Microservicios Backend"
        UserSvc[User Service<br/>Lambda/Cloud Run<br/>Auth & User Mgmt]
        CandidateSvc[Candidate Service<br/>Lambda/Cloud Run<br/>CV Processing]
        ApplicationSvc[Application Service<br/>Lambda/Cloud Run<br/>Workflow Mgmt]
        InterviewSvc[Interview Service<br/>Lambda/Cloud Run<br/>Scheduling]
        AISvc[AI Service<br/>Lambda/Cloud Run<br/>Screening, Matching]
        NotificationSvc[Notification Service<br/>Lambda/Cloud Run<br/>Real-time & Email]
        AnalyticsSvc[Analytics Service<br/>Lambda/Cloud Run<br/>Metrics & Reports]
    end
    
    subgraph "Bases de Datos"
        Postgres[(PostgreSQL<br/>Primary DB<br/>+ pgvector)]
        Redis[(Redis<br/>Cache & Sessions)]
        VectorDB[(Vector DB<br/>Pinecone/Weaviate<br/>Semantic Search)]
    end
    
    subgraph "Message Queue & Events"
        EventBus[Event Bus<br/>AWS EventBridge<br/>Google Pub/Sub]
        Queue[Job Queue<br/>AWS SQS<br/>Background Jobs]
    end
    
    subgraph "Servicios Externos"
        Email[Email Service<br/>SendGrid / AWS SES]
        Calendar[Calendar APIs<br/>Google / Outlook]
        LinkedIn[LinkedIn API<br/>Sourcing]
        AIModels[AI Models<br/>OpenAI / Anthropic]
    end
    
    subgraph "Storage & Media"
        S3[S3 / Cloud Storage<br/>Resumes, Documents]
        Transcriber[Transcription Service<br/>AWS Transcribe]
    end
    
    Web --> CDN
    Mobile --> CDN
    CDN --> Gateway
    CDN --> WSGateway
    
    Gateway --> UserSvc
    Gateway --> CandidateSvc
    Gateway --> ApplicationSvc
    Gateway --> InterviewSvc
    Gateway --> AISvc
    Gateway --> NotificationSvc
    Gateway --> AnalyticsSvc
    
    WSGateway --> NotificationSvc
    
    UserSvc --> Postgres
    CandidateSvc --> Postgres
    CandidateSvc --> S3
    CandidateSvc --> VectorDB
    ApplicationSvc --> Postgres
    InterviewSvc --> Postgres
    AISvc --> Postgres
    AISvc --> VectorDB
    AISvc --> AIModels
    NotificationSvc --> Postgres
    NotificationSvc --> Email
    AnalyticsSvc --> Postgres
    
    CandidateSvc --> Redis
    ApplicationSvc --> Redis
    InterviewSvc --> Redis
    
    CandidateSvc --> EventBus
    ApplicationSvc --> EventBus
    InterviewSvc --> EventBus
    AISvc --> EventBus
    
    EventBus --> NotificationSvc
    EventBus --> AnalyticsSvc
    
    InterviewSvc --> Calendar
    InterviewSvc --> Queue
    Queue --> Calendar
    
    CandidateSvc --> LinkedIn
    AISvc --> Queue
    Queue --> AIModels
    
    InterviewSvc --> Transcriber
    Transcriber --> S3
    
    style AISvc fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px
    style WSGateway fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px
    style VectorDB fill:#E8F4F8
    style EventBus fill:#E8F4F8
```

---

## 5. Diagrama C4 (Nivel Componente)

### Componente Seleccionado: Motor de Matching con IA

El **Motor de Matching con IA** es el componente más crítico y diferenciador de LTI. Es responsable de:

1. Analizar CVs de candidatos y generar embeddings semánticos
2. Comparar candidatos con posiciones usando búsqueda vectorial
3. Calcular scores de fit basados en múltiples factores (skills, experiencia, cultura)
4. Aprender de decisiones pasadas para mejorar recomendaciones futuras
5. Generar insights explicables sobre por qué un candidato es un buen match

Este componente interactúa con múltiples servicios y utiliza modelos de IA avanzados para proporcionar matching inteligente que va más allá de simples keywords.

### Arquitectura del Componente

El Motor de Matching está compuesto por:

- **Matching Controller**: Endpoint REST que recibe requests de matching
- **Embedding Service**: Genera embeddings de textos (CVs, descripciones de trabajo)
- **Vector Search Service**: Realiza búsquedas semánticas en la base de datos vectorial
- **Scoring Engine**: Calcula scores de fit usando múltiples factores
- **Learning Service**: Actualiza modelos basado en feedback de usuarios
- **Explanation Generator**: Genera explicaciones de por qué un match es bueno
- **Cache Manager**: Cachea resultados de matching para mejorar performance

### Diagrama C4 Nivel 3 (Componentes)

```mermaid
graph TB
    subgraph "External Systems"
        API[Application Service API]
        CandidateDB[(Candidate Database)]
        JobDB[(Job Opening Database)]
        VectorDB[(Vector Database<br/>Pinecone/Weaviate)]
        AIModel[AI Model API<br/>OpenAI/Anthropic]
        RedisCache[(Redis Cache)]
    end
    
    subgraph "Matching Engine - Components"
        Controller[Matching Controller<br/>REST Endpoint<br/>/api/v1/matching/match]
        
        EmbeddingSvc[Embedding Service<br/>- Generate CV embeddings<br/>- Generate job embeddings<br/>- Batch processing]
        
        VectorSearch[Vector Search Service<br/>- Semantic similarity search<br/>- K-nearest neighbors<br/>- Filtering & ranking]
        
        ScoringEngine[Scoring Engine<br/>- Fit score calculation<br/>- Multi-factor analysis<br/>- Weighted algorithms]
        
        LearningSvc[Learning Service<br/>- Model training<br/>- Feedback loop<br/>- A/B testing]
        
        ExplanationGen[Explanation Generator<br/>- Match reasoning<br/>- Highlight strengths<br/>- Identify gaps]
        
        CacheMgr[Cache Manager<br/>- Result caching<br/>- TTL management<br/>- Invalidation]
    end
    
    subgraph "Internal Data Structures"
        MatchRequest[MatchRequest<br/>candidate_id, job_id, options]
        MatchResult[MatchResult<br/>score, explanation, factors]
        Embedding[Embedding<br/>vector, metadata]
    end
    
    API -->|POST /match| Controller
    Controller -->|Validate request| EmbeddingSvc
    Controller -->|Check cache| CacheMgr
    
    CacheMgr -->|Cache hit| RedisCache
    CacheMgr -->|Cache miss| EmbeddingSvc
    
    EmbeddingSvc -->|Fetch candidate| CandidateDB
    EmbeddingSvc -->|Fetch job| JobDB
    EmbeddingSvc -->|Generate embeddings| AIModel
    EmbeddingSvc -->|Store embeddings| VectorDB
    
    EmbeddingSvc -->|Get similar jobs/candidates| VectorSearch
    VectorSearch -->|Query vectors| VectorDB
    VectorSearch -->|Return top K| ScoringEngine
    
    ScoringEngine -->|Calculate fit score| ScoringEngine
    ScoringEngine -->|Get historical data| CandidateDB
    ScoringEngine -->|Apply ML model| LearningSvc
    
    LearningSvc -->|Train on feedback| CandidateDB
    LearningSvc -->|Update weights| ScoringEngine
    
    ScoringEngine -->|Generate explanation| ExplanationGen
    ExplanationGen -->|Extract insights| CandidateDB
    ExplanationGen -->|Return explanation| Controller
    
    Controller -->|Cache result| CacheMgr
    Controller -->|Return MatchResult| API
    
    style Controller fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px
    style EmbeddingSvc fill:#E8F4F8
    style VectorSearch fill:#E8F4F8
    style ScoringEngine fill:#E8F4F8
    style LearningSvc fill:#E8F4F8
    style ExplanationGen fill:#E8F4F8
    style VectorDB fill:#FFE6CC,stroke:#FF9900,stroke-width:2px
    style AIModel fill:#FFE6CC,stroke:#FF9900,stroke-width:2px
```

### Flujo Detallado del Matching

1. **Request**: El Application Service envía un request de matching con `candidate_id` y `job_opening_id`.

2. **Cache Check**: El Cache Manager verifica si existe un resultado reciente (últimas 24h) en Redis.

3. **Embedding Generation**: Si no hay cache, el Embedding Service:
   - Obtiene el CV del candidato y la descripción del trabajo desde las bases de datos
   - Genera embeddings usando el modelo de IA (OpenAI text-embedding-ada-002 o similar)
   - Almacena los embeddings en la Vector DB para futuras búsquedas

4. **Vector Search**: El Vector Search Service:
   - Busca candidatos similares al trabajo en la Vector DB
   - Busca trabajos similares al candidato (para recomendaciones)
   - Retorna los top K matches con sus scores de similitud

5. **Scoring**: El Scoring Engine:
   - Combina el score de similitud vectorial con otros factores:
     - Skills match (exactos y relacionados)
     - Años de experiencia vs requeridos
     - Educación y certificaciones
     - Historial de éxito de candidatos similares (del Learning Service)
   - Calcula un score final de 0-100

6. **Explanation**: El Explanation Generator crea una explicación legible:
   - "Strong match (87/100): Candidate has 5+ years of React experience (required: 3+), strong Python background, and similar companies in their history."

7. **Learning**: El Learning Service:
   - Registra la decisión del usuario (hire/no-hire) para este match
   - Actualiza los pesos del modelo de scoring periódicamente
   - Mejora las recomendaciones futuras

8. **Response**: El Controller retorna el MatchResult con score, explicación, y factores clave.

---

## Conclusión

LTI representa una evolución fundamental en el espacio de ATS, combinando colaboración en tiempo real, automatización inteligente, y IA profunda para crear una experiencia que realmente transforma cómo las empresas reclutan talento. La arquitectura propuesta es escalable, mantenible, y diseñada para crecer con las necesidades del mercado.

La diferenciación clave está en la **experiencia de usuario colaborativa** y el **poder real de la IA** para tomar decisiones inteligentes, no solo filtrar datos. Con esta base técnica y funcional, LTI está posicionado para convertirse en el ATS del futuro.

---

**Documento generado por:** Senior Product Manager & Solution Architect  
**Fecha:** 2025  
**Versión:** 1.0

