---
name: relevance-ai
description: Guía completa para crear y deployear agentes y workforces en Relevance AI. Incluye API, best practices, integraciones, Knowledge (RAG), y workflow de deployment para clientes.
---

# Relevance AI - Guía Maestra

## Resumen Ejecutivo

Relevance AI es una plataforma low/no-code para construir agentes de IA y equipos multi-agente. Esta skill cubre todo lo necesario para crear agentes que funcionen a la primera ("como churros").

**URL Base API**: `https://api-{org_id}.stack.tryrelevance.com/latest`

## Conceptos Fundamentales

### Agentes vs Workforces

| Concepto | Descripción | Cuándo usar |
|----------|-------------|-------------|
| **Agent** | Bot con razonamiento, puede usar tools y knowledge | Tareas específicas, un solo flujo |
| **Workforce** | Canvas visual con múltiples agentes conectados | Procesos complejos, múltiples pasos |
| **Knowledge** | Base de datos vectorial (RAG) | Cuando el agente necesita información específica |
| **Tools** | Acciones que el agente puede ejecutar | Integraciones externas, API calls |

### Modos de Operación del Agente

1. **Autopilot**: El agente opera independientemente
2. **Human in the loop**: Requiere aprobación humana

### Triggers Disponibles

- Pre-built integrations (Slack, Email, WhatsApp...)
- API access
- User interface (chat widget)

---

## 1. Creación de Agentes

### Pasos Básicos

1. Navigate a Agents → Create Agent
2. Configurar:
   - **Name**: Nombre descriptivo
   - **Description**: Qué hace el agente
   - **Profile Image**: Opcional, para identificación
3. Seleccionar template (opcional)
4. Añadir Tools
5. Conectar Knowledge (si aplica)
6. Configurar System Prompt

### Templates Disponibles

Los templates son agentes pre-configurados modelados en expertos del dominio:
- Customer Support Agent
- Sales Assistant
- Research Agent
- Data Analysis Agent
- Y más en Marketplace

### Multi-Agent Systems

Los agentes pueden tener otros agentes como "team members":
1. Ir a Agents → seleccionar agente
2. Añadir otros agentes como team members
3. Configurar cómo se comunican entre ellos

---

## 2. Workforces (Equipos Multi-Agente)

### Qué es una Workforce

Canvas visual para diseñar flujos de trabajo con múltiples agentes conectados mediante drag-and-drop.

### Tipos de Conexiones

| Tipo | Comportamiento | Uso |
|------|----------------|-----|
| **AI Connection** | El agente decide autónomamente si pasar al siguiente paso | Cuando hay ambigüedad |
| **Next Step** | Transición obligatoria | Flujos lineales |

### Lógica Condicional

Reglas "If this, then that" para dirigir el flujo:
- Si condición X → ir a Agente A
- Si condición Y → ir a Agente B

### Workforce Triggers

Las workforces pueden activarse de tres formas:

#### 1. Manual Trigger
- Ejecución manual desde la UI
- Útil para testing y demos

#### 2. Integration Trigger
- Conectar con servicios externos (Slack, Email, WhatsApp)
- Similar a los triggers de agentes individuales

#### 3. Recurring Schedule Trigger (Cron)

Ejecutar workforces automáticamente en intervalos definidos.

**Formato de Cron Expression** (AWS EventBridge):
```
{minute} {hour} {day-of-month} {month} {day-of-week} {year}
```

| Campo | Valores permitidos | Wildcards |
|-------|-------------------|-----------|
| minute | 0-59 | , - * / |
| hour | 0-23 | , - * / |
| day-of-month | 1-31 | , - * ? / L W |
| month | 1-12 o JAN-DEC | , - * / |
| day-of-week | 1-7 o SUN-SAT | , - * ? L # |
| year | 1970-2199 | , - * / |

**Wildcards:**
- `*` - Cualquier valor
- `?` - Cualquier valor (solo para day-of-month o day-of-week)
- `-` - Rango (ej: 1-5)
- `/` - Incrementos (ej: */15 cada 15 unidades)
- `L` - Último (ej: último día del mes)
- `W` - Día laborable más cercano
- `#` - N-ésimo día de la semana (ej: 2#1 = primer lunes)

**Ejemplos Comunes:**

| Cron Expression | Descripción |
|-----------------|-------------|
| `0 10 * * ? *` | Todos los días a las 10:00 AM |
| `0 9 * * MON *` | Todos los lunes a las 9:00 AM |
| `*/15 * * * ? *` | Cada 15 minutos |
| `0 0 1 * ? *` | Primer día de cada mes a medianoche |
| `0 17 ? * MON-FRI *` | Días laborables a las 5:00 PM |
| `0 9 ? * 2#1 *` | Primer lunes de cada mes a las 9:00 AM |
| `0 0 31 12 ? *` | 31 de diciembre a medianoche |
| `0 8 1 1,4,7,10 ? *` | Primer día del trimestre a las 8:00 AM |

**Configuración en UI:**
1. Workforce → Triggers → Add Trigger → Schedule
2. Seleccionar "Custom cron"
3. Ingresar expression
4. Configurar timezone
5. Testear ejecución

### Proceso de Creación (8 Pasos)

1. **Diagramar**: Dibujar el flujo completo en papel primero
2. **Crear Agentes**: Un agente por cada rol/especialización
3. **Configurar Tools**: Añadir herramientas a cada agente
4. **Conectar Knowledge**: Vincular bases de conocimiento
5. **Diseñar Workforce**: Arrastrar agentes al canvas
6. **Conectar**: Definir conexiones entre agentes
7. **Añadir Lógica**: Configurar condiciones
8. **Testear**: Probar con inputs reales

### Best Practices para Workforces

- **Nombres descriptivos**: "Lead Qualifier" mejor que "Agent 1"
- **Agrupar por función**: Agentes relacionados cerca en el canvas
- **Empezar simple**: Un agente, añadir complejidad gradualmente
- **Testear frecuentemente**: Después de cada cambio
- **Monitorear**: Revisar logs de ejecución
- **Optimizar**: Identificar cuellos de botella

---

## 3. Knowledge (RAG)

### Qué es

Solución RAG (Retrieval Augmented Generation) que permite a los agentes acceder a información específica del negocio.

### Beneficios

- **Precisión mejorada**: Respuestas basadas en datos reales
- **Sin alucinaciones**: El agente usa solo la información proporcionada
- **Expertise de dominio**: Conocimiento específico del negocio
- **Información actualizada**: Fácil de mantener

### Métodos de Creación

1. **Manual Input**: Escribir contenido directamente
2. **Upload Files**: CSV, PDF, Excel, JSON, Audio
3. **Website Extraction**: Scrapear URLs automáticamente
4. **Third-party Integrations**: Conectar fuentes externas

### Características Avanzadas

- **Semantic Search**: Búsqueda por significado, no por palabras clave
- **Knowledge Enrichment**: Mejora automática del contenido
- **Advanced Retrieval**: Algoritmos de recuperación optimizados
- **Versioning**: Control de versiones del conocimiento

### Configuración Recomendada para Clientes

```typescript
// Estructura típica de Knowledge para cliente
const knowledgeBase = {
  // 1. FAQs
  type: "manual",
  content: "Preguntas frecuentes del negocio...",
  // 2. Productos/Servicios
  files: ["productos.csv", "servicios.pdf"],
  // 3. Precios
  type: "manual",
  content: "Lista de precios actualizada...",
  // 4. Políticas
  files: ["terminos.pdf", "devoluciones.pdf"],
};
```

---

## 4. Integraciones

### Cuatro Capacidades Principales

1. **Connect Services**: Vincular cuentas externas
2. **Set up Triggers**: Eventos que inician el agente
3. **Pre-built Actions**: Acciones listas para usar
4. **Custom API Calls**: Integraciones personalizadas

### LLM Accounts

Conectar tus propias cuentas:
- OpenAI (GPT-4, GPT-3.5)
- Anthropic (Claude)
- Google (Gemini)

### Triggers Populares

| Categoría | Ejemplos |
|-----------|----------|
| Email | Gmail, Outlook |
| CRM | HubSpot, Salesforce |
| Support | Freshdesk, Zendesk |
| Messaging | Slack, WhatsApp |
| Forms | Typeform, Google Forms |

### Pre-built Actions Disponibles

- **Slack**: Enviar mensajes, crear canales
- **Google Calendar**: Crear eventos, verificar disponibilidad
- **HubSpot**: Crear/actualizar contacts, deals
- **Notion**: Crear páginas, actualizar databases

### Ejemplo de Workflow Cross-Platform

```
[Email llega a Support] → [Agente analiza]
    ↓
[Si es venta] → [Crear lead en HubSpot] → [Notificar Slack]
[Si es soporte] → [Crear ticket Freshdesk] → [Responder email]
```

### Best Practices para Integraciones

- Probar cada integración individualmente antes de combinar
- Usar credenciales de servicio (no personales)
- Documentar qué hace cada integración
- Tener plan de fallback si falla

### Zapier Integration

Conectar agentes con 5000+ apps vía Zapier:

#### Configuración

1. Agent → Triggers → Add Trigger → Zapier
2. Ir a Zapier.com y crear nuevo Zap
3. Buscar "Relevance AI" como app
4. Conectar con tu cuenta de Relevance AI
5. Configurar trigger (cuándo ejecutar) y action (qué agente)

#### Casos de Uso Comunes

| Trigger | Agente | Resultado |
|---------|--------|-----------|
| Nuevo email en Gmail | Clasificador | Etiqueta email + responde |
| Nuevo lead en Facebook Ads | Qualifier | Score + notificación Slack |
| Nuevo row en Google Sheets | Data Processor | Analiza + actualiza |
| Webhook de Stripe | Billing Agent | Procesa pago + confirma |

#### Limitaciones

- Zapier añade latencia (1-15 minutos)
- Límites según plan de Zapier
- No ideal para respuestas en tiempo real

### Tools as Triggers (Beta)

Usar herramientas personalizadas como punto de entrada del agente:

#### Cuándo Usar

- Cuando necesitas validación compleja antes de ejecutar
- Para transformar datos de entrada
- Para enriquecer contexto antes de que el agente responda

#### Configuración

1. Crear tool personalizada
2. Tool → Settings → "Use as Trigger"
3. Configurar inputs esperados
4. Conectar al inicio del flujo del agente

#### Ejemplo: Validación de Pedido

```
[Tool: Validate Order] → [Si válido] → [Agent: Procesar Pedido]
                          ↓
                     [Si inválido] → [Response: Error detallado]
```

La tool puede:
- Validar formato de datos
- Consultar APIs externas
- Verificar permisos
- Enriquecer contexto

---

## 5. API Reference Completa

### URL Base y Regiones

```bash
# Formato de URL según región
https://api-{region}.stack.tryrelevance.com/latest/

# Regiones disponibles:
# - us-east-1 (EEUU)
# - eu-west-1 (Europa)
# - ap-southeast-1 (Asia-Pacífico)

# Para Refocus Agency (org_id: f1db6c):
https://api-f1db6c.stack.tryrelevance.com/latest/
```

### Autenticación

```bash
# Header en todas las peticiones
Authorization: <api_key>
Content-Type: application/json

# NOTA: El header es "Authorization" sin "Bearer", solo el API key directo
```

### Obtener API Keys

1. Navigate a Settings → API Keys
2. Crear nueva key o usar una existente
3. **Custom API Keys**: Puedes conectar tus propias cuentas de LLM (OpenAI, Anthropic, Google)
4. **Org/Project Keys** (Enterprise): Keys centralizadas con permisos granulares

---

### API Triggers - Ejecutar Agentes Programáticamente

El endpoint principal para ejecutar agentes desde código externo:

```bash
POST https://api-{org_id}.stack.tryrelevance.com/latest/agents/trigger
```

#### Request Body

```json
{
  "message": {
    "role": "user",
    "content": "Tu mensaje aquí"
  },
  "agent_id": "YOUR_AGENT_ID",
  "thread_id": "optional_thread_id"  // Para continuidad conversacional
}
```

#### Headers

```bash
Content-Type: application/json
Authorization: YOUR_API_KEY
```

#### Ejemplo cURL

```bash
curl --location 'https://api-f1db6c.stack.tryrelevance.com/latest/agents/trigger' \
--header 'Content-Type: application/json' \
--header 'Authorization: YOUR_API_KEY' \
--data '{
    "message": {
        "role": "user",
        "content": "Hola, quiero información sobre vuestros servicios"
    },
    "agent_id": "YOUR_AGENT_ID"
}'
```

#### Ejemplo JavaScript/Node.js

```javascript
const triggerAgent = async (message, agentId, threadId = null) => {
  const response = await fetch('https://api-f1db6c.stack.tryrelevance.com/latest/agents/trigger', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': process.env.RELEVANCE_AI_API_KEY
    },
    body: JSON.stringify({
      message: {
        role: 'user',
        content: message
      },
      agent_id: agentId,
      ...(threadId && { thread_id: threadId })
    })
  });

  return response.json();
};

// Uso
const result = await triggerAgent(
  '¿Cuáles son vuestros horarios?',
  'agent_abc123',
  'thread_xyz789'  // Opcional: para continuar conversación
);
```

#### Ejemplo Python

```python
import requests
import os

def trigger_agent(message, agent_id, thread_id=None):
    url = "https://api-f1db6c.stack.tryrelevance.com/latest/agents/trigger"

    payload = {
        "message": {
            "role": "user",
            "content": message
        },
        "agent_id": agent_id
    }

    if thread_id:
        payload["thread_id"] = thread_id

    headers = {
        "Content-Type": "application/json",
        "Authorization": os.environ.get("RELEVANCE_AI_API_KEY")
    }

    response = requests.post(url, json=payload, headers=headers)
    return response.json()

# Uso
result = trigger_agent(
    "¿Cuánto cuesta el servicio premium?",
    "agent_abc123",
    thread_id="thread_xyz789"  # Opcional
)
```

#### Response Structure

```json
{
  "thread_id": "thread_xyz789",
  "messages": [
    {
      "role": "assistant",
      "content": "Respuesta del agente..."
    }
  ],
  "actions": [
    // Acciones ejecutadas por tools (si aplica)
  ],
  "metadata": {
    "tokens_used": 1234,
    "model": "gpt-4"
  }
}
```

---

### Custom Webhook Triggers

Configurar webhooks HTTP personalizados para triggers:

#### Configuración en UI

1. Agent → Triggers → Add Trigger → Custom Webhook
2. Configurar URL del webhook destino
3. Formatear payload con variables

#### Sintaxis de Variables

```json
{
  "user_id": "{{user_id}}",
  "message": "{{message}}",
  "full_payload": "{{$}}"  // {{$}} = todo el payload entrante
}
```

#### Variables Disponibles

| Variable | Descripción |
|----------|-------------|
| `{{field_name}}` | Cualquier campo del payload entrante |
| `{{$}}` | Payload completo como JSON |
| `{{thread_id}}` | ID de conversación |
| `{{agent_response}}` | Respuesta del agente |

#### Thread ID Mapping

Para mantener conversaciones continuas:
- Usar un identificador único del usuario (email, teléfono, ID)
- Mapear como `thread_id` en el payload

#### Prevención de Duplicados

Configurar "Unique ID field" para evitar procesar el mismo mensaje dos veces:

```json
{
  "unique_id": "{{message_id}}",  // Campo único del payload
  "message": "{{content}}"
}
```

---

### API Tool Step - Llamadas HTTP desde Tools

Cuando un agente necesita hacer llamadas HTTP a APIs externas:

#### Configuración

1. Tool → Add Step → API
2. Configurar:
   - **URL**: Endpoint de la API externa
   - **Method**: GET, POST, PUT, DELETE, PATCH
   - **Headers**: Autenticación, content-type
   - **Body**: Payload (para POST/PUT)
   - **Params**: Query parameters

#### Ejemplo: Obtener datos de CRM

```yaml
Step: API Call
Method: GET
URL: https://api.hubapi.com/crm/v3/objects/contacts/{contact_id}
Headers:
  Authorization: Bearer {{hubspot_token}}
  Content-Type: application/json
```

#### Ejemplo: Crear registro

```yaml
Step: API Call
Method: POST
URL: https://api.example.com/orders
Headers:
  X-API-Key: {{api_key}}
Body:
  {
    "customer": "{{customer_email}}",
    "items": {{items_json}},
    "total": {{total}}
  }
```

#### Manejo de Respuestas

- **Success path**: Si status 2xx, continuar al siguiente step
- **Error path**: Si error, configurar fallback o mensaje de error
- **Output mapping**: Mapear campos de respuesta a variables del agente

---

### Endpoints Adicionales

```bash
# Listar agentes
GET /agents

# Obtener agente específico
GET /agents/{agent_id}

# Crear agente
POST /agents/create
{
  "name": "Mi Agente",
  "description": "Descripción del agente",
  "model": "gpt-4",
  "system_prompt": "...",
  "tools": ["tool_id_1", "tool_id_2"],
  "knowledge": ["kb_id_1"]
}

# Actualizar agente
PUT /agents/{agent_id}

# Eliminar agente
DELETE /agents/{agent_id}

# Crear Knowledge Base
POST /knowledge/create
{
  "name": "FAQs Cliente",
  "type": "manual" | "file" | "url",
  "content": "..."
}

# Listar Knowledge Bases
GET /knowledge

# Chat con streaming
POST /agents/{agent_id}/chat/stream
{
  "message": "...",
  "history": [{"role": "user", "content": "..."}]
}

# Ejecutar tool específica
POST /agents/{agent_id}/tools/{tool_id}/execute
{
  "params": {...}
}
```

---

### Webhooks de Eventos

```bash
# Configurar webhook para eventos del sistema
POST /webhooks/create
{
  "url": "https://tu-servidor.com/webhook",
  "events": ["agent.completed", "agent.failed", "tool.executed"]
}
```

#### Eventos Disponibles

| Evento | Descripción |
|--------|-------------|
| `agent.completed` | Agente terminó exitosamente |
| `agent.failed` | Agente falló |
| `tool.executed` | Una tool fue ejecutada |
| `knowledge.updated` | KB fue actualizada |

---

### Organization/Project API Keys (Enterprise)

Para equipos grandes con múltiples proyectos:

#### Características
- Keys centralizadas a nivel de organización
- Keys específicas por proyecto
- Permisos granulares (read-only, full access)
- Rotación de keys sin downtime
- Auditoría de uso por key

#### Crear Org-level Key

1. Settings → API Keys → Organization Keys
2. Crear nueva key con permisos específicos
3. Asignar a proyectos

#### Uso

```bash
# Header con org key
Authorization: org_xxxxxxxxxxxx

# Header con project key
Authorization: proj_xxxxxxxxxxxx
```

---

## 6. Best Practices para "Agentes que Funcionan a la Primera"

### System Prompt Efectivo

Estructura recomendada (ver skill `ai-agent-system-prompt`):

```markdown
# ROL Y PROPÓSITO
[1 párrafo claro de qué hace y para qué]

# CONTEXTO
[Background del negocio, público objetivo]

# COMUNICACIÓN
- Tono: [formal/casual/profesional]
- Idioma: [español/inglés]
- PROHIBIDO: [cosas que nunca debe hacer]

# FLUJO DE CONVERSACIÓN
1. [Primer paso] - Ejemplo: "Hola, ¿en qué puedo ayudarte?"
2. [Segundo paso] - Ejemplo: "Déjame verificar..."
3. [Tercer paso]

# MANEJO DE OBJECIONES
| Objeción | Respuesta |
|----------|-----------|
| "Es muy caro" | "Entiendo tu preocupación..." |

# USO DE HERRAMIENTAS
- Trigger: Cuándo usar cada tool
- Input: Qué parámetros necesita
- Output: Qué hacer con el resultado
- Error: Qué hacer si falla

# REGLAS CRÍTICAS (máx 10)
1. [Regla importante]
2. [Regla importante]

# EJEMPLOS
[2-3 conversaciones completas de ejemplo]
```

### Checklist Pre-Deployment

- [ ] System prompt probado con 10+ inputs diversos
- [ ] Knowledge base cargada y verificada
- [ ] Tools configuradas y probadas individualmente
- [ ] Integraciones conectadas y autorizadas
- [ ] Flujo de error configurado (qué hace si falla)
- [ ] Límites configurados (max tokens, timeout)
- [ ] Escalada a humano configurada

### Errores Comunes y Soluciones

| Error | Causa | Solución |
|-------|-------|----------|
| Alucinaciones | Knowledge insuficiente | Añadir más contexto a KB |
| Respuestas genéricas | System prompt vago | Más ejemplos específicos |
| No usa tools | Instrucciones confusas | Aclarar trigger de cada tool |
| Bucle infinito | Lógica mal definida | Añadir condición de salida |
| Timeout | Proceso muy largo | Dividir en pasos más pequeños |

### Testing Systemático

```python
# Script de testing (conceptual)
test_cases = [
    {"input": "¿Cuánto cuesta X?", "expected_contains": "precio"},
    {"input": "Quiero devolver un producto", "expected_contains": "devolución"},
    {"input": "Hablad con un humano", "expected_action": "escalate"},
]

for test in test_cases:
    response = agent.run(test["input"])
    assert validate(response, test)
```

---

## 7. Workflow de Deployment para Clientes

### Fase 1: Discovery (1-2 días)

1. Entrevista con cliente
2. Documentar:
   - Objetivos del agente
   - Canales de comunicación
   - Integraciones necesarias
   - Preguntas frecuentes
   - Flujos de conversación típicos

### Fase 2: Diseño (1 día)

1. Crear diagrama de flujo
2. Definir agentes necesarios
3. Listar Knowledge bases
4. Listar Tools/Integraciones

### Fase 3: Build (2-3 días)

```
Día 1:
- Crear Knowledge bases
- Cargar contenido inicial
- Configurar integraciones

Día 2:
- Crear agentes
- Configurar system prompts
- Conectar tools y knowledge

Día 3:
- Crear workforce (si aplica)
- Configurar conexiones
- Testing inicial
```

### Fase 4: Testing (1 día)

1. Tests unitarios (cada agente solo)
2. Tests de integración (workforce completa)
3. Tests con usuarios reales (si posible)
4. Ajustar según feedback

### Fase 5: Deploy (medio día)

1. Configurar triggers
2. Conectar canales (WhatsApp, web widget, etc.)
3. Monitoreo inicial
4. Handoff al cliente

### Fase 6: Optimización Continua

- Revisar logs semanalmente
- Actualizar Knowledge según FAQs nuevas
- Ajustar system prompt según edge cases
- Añadir nuevas integraciones según necesidad

---

## 8. Marketplace

### Qué Encontrar

- Agentes pre-construidos
- Tools listas para usar
- Workforces completas

### Creadores

- **Rellies**: Empleados de Relevance AI
- **Relevance Builders**: Comunidad de developers

### Consideraciones

- Algunos items son de pago
- Política de reembolso: 7 días
- Acceso desde "My Purchases"

---

## 9. User Roles

| Rol | Permisos |
|-----|----------|
| **Admin** | Todo: crear, editar, eliminar, configurar |
| **Editor** | Crear y editar, no eliminar |
| **Viewer** | Solo ver, no modificar |

---

## 10. Snippets de Código Útiles

### Cliente API Básico (Python)

```python
import requests

class RelevanceAI:
    def __init__(self, api_key, org_id):
        self.base_url = f"https://api-{org_id}.stack.tryrelevance.com/latest"
        self.headers = {"Authorization": f"Bearer {api_key}"}

    def run_agent(self, agent_id, message, session_id=None):
        response = requests.post(
            f"{self.base_url}/agents/{agent_id}/run",
            headers=self.headers,
            json={"message": message, "session_id": session_id}
        )
        return response.json()

    def create_knowledge(self, name, content):
        response = requests.post(
            f"{self.base_url}/knowledge/create",
            headers=self.headers,
            json={"name": name, "type": "manual", "content": content}
        )
        return response.json()
```

### Webhook Handler (Node.js/Next.js)

```typescript
// app/api/relevance/webhook/route.ts
export async function POST(request: Request) {
  const payload = await request.json();

  switch (payload.event) {
    case "agent.completed":
      console.log("Agent completed:", payload.agent_id);
      // Tu lógica aquí
      break;
    case "agent.failed":
      console.error("Agent failed:", payload.error);
      // Notificar a equipo
      break;
  }

  return Response.json({ received: true });
}
```

### Cliente Completo con Retry (TypeScript)

```typescript
// lib/relevance-ai.ts

interface RelevanceAIConfig {
  apiKey: string;
  orgId: string;
  baseUrl?: string;
}

interface TriggerOptions {
  message: string;
  agentId: string;
  threadId?: string;
  metadata?: Record<string, any>;
}

interface TriggerResponse {
  thread_id: string;
  messages: Array<{ role: string; content: string }>;
  actions?: Array<{ type: string; result: any }>;
  metadata?: {
    tokens_used: number;
    model: string;
  };
}

export class RelevanceAIClient {
  private baseUrl: string;
  private headers: HeadersInit;

  constructor(config: RelevanceAIConfig) {
    this.baseUrl = config.baseUrl || `https://api-${config.orgId}.stack.tryrelevance.com/latest`;
    this.headers = {
      'Content-Type': 'application/json',
      'Authorization': config.apiKey
    };
  }

  async triggerAgent(options: TriggerOptions, retries = 3): Promise<TriggerResponse> {
    const payload = {
      message: {
        role: 'user',
        content: options.message
      },
      agent_id: options.agentId,
      ...(options.threadId && { thread_id: options.threadId }),
      ...(options.metadata && { metadata: options.metadata })
    };

    for (let attempt = 1; attempt <= retries; attempt++) {
      try {
        const response = await fetch(`${this.baseUrl}/agents/trigger`, {
          method: 'POST',
          headers: this.headers,
          body: JSON.stringify(payload)
        });

        if (!response.ok) {
          const error = await response.text();
          if (response.status === 429 && attempt < retries) {
            // Rate limit - wait and retry
            await this.delay(Math.pow(2, attempt) * 1000);
            continue;
          }
          throw new Error(`Relevance AI error (${response.status}): ${error}`);
        }

        return response.json();
      } catch (error) {
        if (attempt === retries) throw error;
        await this.delay(1000 * attempt);
      }
    }

    throw new Error('Max retries exceeded');
  }

  async getAgent(agentId: string): Promise<any> {
    const response = await fetch(`${this.baseUrl}/agents/${agentId}`, {
      headers: this.headers
    });
    return response.json();
  }

  async listAgents(): Promise<any[]> {
    const response = await fetch(`${this.baseUrl}/agents`, {
      headers: this.headers
    });
    return response.json();
  }

  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

// Uso
const client = new RelevanceAIClient({
  apiKey: process.env.RELEVANCE_AI_API_KEY!,
  orgId: 'f1db6c'
});

const response = await client.triggerAgent({
  message: 'Hola, necesito ayuda con mi pedido',
  agentId: 'agent_abc123',
  threadId: 'user_456' // Para continuidad
});
```

### Integración con n8n

```typescript
// Ejemplo de HTTP Request node en n8n para llamar a Relevance AI

// Node: HTTP Request
{
  "method": "POST",
  "url": "https://api-f1db6c.stack.tryrelevance.com/latest/agents/trigger",
  "authentication": "genericCredentialType",
  "genericAuthType": "httpHeaderAuth",
  "sendHeaders": true,
  "headerParameters": {
    "parameters": [
      {
        "name": "Content-Type",
        "value": "application/json"
      }
    ]
  },
  "sendBody": true,
  "bodyParameters": {
    "parameters": [
      {
        "name": "message",
        "value": "={ \"role\": \"user\", \"content\": \"{{ $json.message }}\" }"
      },
      {
        "name": "agent_id",
        "value": "{{ $env.RELEVANCE_AGENT_ID }}"
      },
      {
        "name": "thread_id",
        "value": "{{ $json.sender_id }}"
      }
    ]
  }
}

// Header Auth node:
{
  "name": "Authorization",
  "value": "{{ $env.RELEVANCE_AI_API_KEY }}"
}
```

### Flujo WhatsApp → n8n → Relevance AI

```yaml
# Estructura del workflow n8n

1. Webhook Trigger:
   - Path: /whatsapp-incoming
   - Method: POST

2. Extract Data (Set node):
   - phone: {{ $json.From }}
   - message: {{ $json.Body }}
   - sender_id: {{ $json.From }}

3. HTTP Request (Relevance AI):
   - URL: https://api-f1db6c.stack.tryrelevance.com/latest/agents/trigger
   - Body:
     message: { role: "user", content: "{{ $json.message }}" }
     agent_id: "{{ $env.AGENT_ID }}"
     thread_id: "{{ $json.sender_id }}"

4. Format Response (Set node):
   - response: {{ $json.messages[0].content }}

5. WhatsApp Reply (HTTP Request):
   - URL: WhatsApp Business API
   - Body: { to: "{{ $json.phone }}", text: "{{ $json.response }}" }
```

---

## 11. Referencias

- **Documentación**: https://relevanceai.com/docs
- **API Reference**: https://relevanceai.com/docs/api
- **Marketplace**: https://relevanceai.com/marketplace
- **Status**: https://status.relevance.ai
- **Comunidad**: Discord de Relevance AI

---

## 12. Próximos Pasos Recomendados

1. **Practicar**: Crear un agente simple de prueba
2. **Experimentar**: Probar diferentes system prompts
3. **Integrar**: Conectar una tool (Slack, Google Calendar)
4. **Escalar**: Crear una workforce con 2-3 agentes
5. **Deploy**: Lanzar primer agente para cliente real

---

## Notas para Refocus Agency

### Organización Compartida
- **Org ID**: `f1db6c`
- **Base URL**: `https://api-f1db6c.stack.tryrelevance.com/latest`

### Stack con n8n

```
[WhatsApp/Instagram] → [n8n Webhook] → [Relevance AI Agent] → [Acciones]
                                              ↓
                                     [Knowledge Bases]
                                     [Tools (Sheets, Calendar)]
```

### Variables de Entorno

```env
RELEVANCE_AI_API_KEY=xxx
RELEVANCE_AI_ORG_ID=f1db6c
```

---

## 13. Troubleshooting API

### Rate Limits

| Plan | Requests/min | Concurrent | Daily |
|------|--------------|------------|-------|
| Free | 60 | 5 | 1,000 |
| Pro | 300 | 20 | 50,000 |
| Enterprise | Custom | Custom | Unlimited |

### Códigos de Error HTTP

| Código | Significado | Solución |
|--------|-------------|----------|
| 400 | Bad Request | Revisar formato del JSON |
| 401 | Unauthorized | Verificar API key |
| 403 | Forbidden | Sin permisos para este recurso |
| 404 | Not Found | Verificar agent_id o endpoint |
| 422 | Unprocessable Entity | Datos inválidos en el body |
| 429 | Too Many Requests | Implementar backoff exponencial |
| 500 | Internal Server Error | Reintentar, contactar soporte si persiste |
| 503 | Service Unavailable | Relevance AI en mantenimiento |

### Implementar Backoff Exponencial

```typescript
async function callWithBackoff(fn: () => Promise<any>, maxRetries = 5) {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error: any) {
      if (error.status !== 429 || attempt === maxRetries - 1) {
        throw error;
      }
      const delay = Math.min(1000 * Math.pow(2, attempt), 30000);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}
```

### Errores Comunes de Integración

| Error | Causa | Solución |
|-------|-------|----------|
| `agent_id not found` | ID incorrecto o agente eliminado | Verificar ID en UI |
| `Invalid API key` | Key expirada o mal copiada | Regenerar key |
| `Thread not found` | Thread ID inválido | Crear nuevo thread |
| `Timeout` | Proceso muy largo | Aumentar timeout o simplificar flujo |
| `Tool execution failed` | Error en tool externa | Verificar logs de la tool |
| `Knowledge base empty` | KB sin documentos | Cargar contenido a KB |

### Debugging Tips

1. **Usar thread_id consistente**: Mismo ID = misma conversación
2. **Loggear requests completos**: URL, headers, body, response
3. **Testear en UI primero**: Si funciona en UI, el problema es del código
4. **Verificar timezone**: Para cron triggers, confirmar timezone correcto
5. **Isolar variables**: Probar con valores hardcodeados primero

### Validar Payload antes de Enviar

```typescript
function validatePayload(payload: any): string[] {
  const errors: string[] = [];

  if (!payload.message?.content) {
    errors.push('message.content is required');
  }

  if (!payload.agent_id) {
    errors.push('agent_id is required');
  }

  if (payload.message?.content?.length > 100000) {
    errors.push('message too long (max 100k chars)');
  }

  return errors;
}

// Uso
const errors = validatePayload(payload);
if (errors.length > 0) {
  throw new Error(`Invalid payload: ${errors.join(', ')}`);
}
```
