---
name: refocus-methodology
description: Metodología de desarrollo de agentes IA para Refocus Agency. Stack técnico, patrones comunes, y flujos de trabajo con Relevance AI, n8n, y herramientas de automatización.
---

# Refocus Agency - Metodología de Desarrollo

## Stack Tecnológico Principal

| Herramienta | Uso |
|-------------|-----|
| **Relevance AI** | Agentes conversacionales con Knowledge Bases |
| **n8n** | Orquestación de workflows, webhooks, integraciones |
| **ManyChat** | Puente para Instagram/WhatsApp (evita complejidad de Meta API) |
| **Google Workspace** | Calendar, Sheets, Meet para clientes |
| **Python** | Scripts, testing, scrapers, bots Telegram |
| **Docker** | Containerización en VPS Linux (Hetzner CX32) |

## Arquitectura Común de Agentes

```
[Canal] → [Puente] → [n8n Webhook] → [Relevance AI Agent] → [Acciones]
                                              ↓
                                     [Knowledge Bases]
                                     [Tools/MCPs]
```

### Canales soportados:
- WhatsApp Business → n8n directo
- Instagram DMs → ManyChat → n8n
- Telegram → Python bot directo
- Web Widget → Relevance AI nativo

## Patrones de System Prompt

Usar siempre esta estructura (ver skill ai-agent-system-prompt):
1. ROL Y PROPÓSITO (1 párrafo)
2. CONTEXTO (background)
3. COMUNICACIÓN (estilo + prohibido)
4. FLUJO DE CONVERSACIÓN (pasos con ejemplos)
5. MANEJO DE OBJECIONES (tabla)
6. USO DE HERRAMIENTAS (trigger, input, output, error)
7. REGLAS CRÍTICAS (máx 10)
8. EJEMPLOS (2-3 conversaciones completas)

## Relevance AI - Configuración Estándar

### Organización compartida
- **Org ID:** f1db6c
- **Base URL:** https://api-f1db6c.stack.tryrelevance.com/latest

### Tools comunes a configurar:
1. **Google Sheets MCP** - Leer/escribir pipelines de clientes
2. **Google Calendar MCP** - Ver disponibilidad, crear eventos
3. **Escalate to Human** - Notificar cuando el agente no puede resolver
4. **Custom Webhook** - Para acciones específicas del cliente

### Knowledge Bases típicas:
- FAQs del negocio
- Productos/Servicios con precios
- Objeciones y respuestas
- Estilo de comunicación del cliente

## Testing de Agentes

### Flujo de testing:
1. Cargar conversaciones reales (CSV de WhatsApp/Instagram)
2. Scoring por categorías (palabras clave, intención, idioma)
3. Seleccionar mejores conversaciones para test
4. Enviar a Relevance AI en modo multi-turn
5. Comparar respuesta del agente vs respuesta real
6. Clasificar errores (auto-corregible vs escalar)
7. Aplicar correcciones y re-testear

### Categorías de errores:
| Tipo | Auto-corregible | Acción |
|------|-----------------|--------|
| Formato/tono | ✅ Sí | Ajustar system prompt |
| Precio incorrecto | ✅ Sí (si está en KB) | Actualizar KB |
| Info inventada | ❌ No | Escalar a humano |
| Regla de negocio | ❌ No | Escalar a humano |

## Flujo de Desarrollo con Ralph

### PRD.md - Estructura recomendada:
```markdown
# [Nombre del Proyecto] - PRD

## Objetivo
[1 línea clara]

## Tareas
- [ ] Tarea 1 - Criterio de éxito claro
- [ ] Tarea 2 - Criterio de éxito claro
...

## Criterio de completitud
Output <promise>COMPLETE</promise> cuando:
- Todas las tareas marcadas ✅
- Tests pasando (si aplica)
- Sin errores en logs
```

### Tareas ideales para Ralph:
- ✅ Configurar tools en Relevance AI
- ✅ Crear/actualizar Knowledge Bases
- ✅ Escribir/mejorar system prompts
- ✅ Crear workflows en n8n
- ✅ Scripts de testing
- ✅ Documentación

### Tareas NO ideales para Ralph:
- ❌ Decisiones de arquitectura
- ❌ Configuración de cuentas (requiere UI)
- ❌ Debugging de errores ambiguos
- ❌ Trabajo que requiere credenciales en tiempo real

## Variables de Entorno Típicas

```bash
# Relevance AI
RELEVANCE_AI_API_KEY=
RELEVANCE_AI_ORG_ID=f1db6c

# Google (OAuth)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REFRESH_TOKEN=

# n8n
N8N_WEBHOOK_URL=
N8N_WEBHOOK_SECRET=

# ManyChat (si aplica)
MANYCHAT_API_KEY=
```

## Comandos Útiles

```bash
# Ver estado de Claude Code
claude /status

# Ver costos acumulados
claude /cost

# Iniciar loop de Ralph
/ralph-loop "descripción" --max-iterations 15 --completion-promise "COMPLETE"

# Cancelar Ralph
/cancel-ralph
```
