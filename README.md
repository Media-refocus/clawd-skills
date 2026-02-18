# Clawd Skills

Skills para Claude Code y otros asistentes de IA.

## Estructura

```
clawd-skills/
├── relevance-ai/       # Guía completa de Relevance AI
├── holded-api/         # Integración con Holded ERP
├── refocus-methodology/ # Metodología Refocus Agency
└── README.md
```

## Skills Disponibles

### relevance-ai
Guía completa para crear y deployear agentes y workforces en Relevance AI.
- API Reference completa
- Best practices para agentes que funcionan a la primera
- Knowledge (RAG) configuration
- Tools e integraciones
- Workflow de deployment para clientes

### holded-api
Integración con Holded API para facturación, contactos y contabilidad.
- Crear facturas y presupuestos
- Gestionar clientes
- Sincronizar datos contables

### refocus-methodology
Metodología de desarrollo de agentes IA para Refocus Agency.
- Stack técnico (Relevance AI, n8n, ManyChat)
- Patrones de system prompt
- Testing de agentes
- Flujos de desarrollo con Ralph

## Cómo usar estas skills

### En Claude Code

1. Copia la carpeta de la skill a `~/.claude/skills/`:
```bash
cp -r relevance-ai ~/.claude/skills/
```

2. La skill estará disponible automáticamente en Claude Code.

### Para ClawdBot / OpenClaw

Clona este repositorio y apunta tu configuración al directorio de skills.

## Mantenimiento

Para actualizar las skills en este repo desde tu Claude Code local:
```bash
# Copiar skill actualizada
cp -r ~/.claude/skills/nueva-skill ./

# Commit y push
git add . && git commit -m "update: nueva skill" && git push
```

## Licencia

Uso interno - Refocus Agency
