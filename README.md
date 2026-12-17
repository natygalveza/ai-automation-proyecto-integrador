# Checkpoint 1 · Agente autónomo básico (n8n)

**Proyecto integrador:** Agente de Diagnóstico y Calificación de Leads para una consultoría de optimización de procesos para Pymes.

## Flujo

```
[Chat Trigger] → [AI Agent · Tools Agent · máx. 7 iteraciones] → [Gmail: log de observabilidad] → [Respuesta al chat]
                        ├─ Chat Model: Groq (llama-3.3-70b-versatile)
                        └─ Tool: Google Sheets (registra el lead calificado)
```

| Criterio de la rúbrica | Dónde se cumple |
|---|---|
| System Prompt claro y modular | AI Agent → Options → System Message (Rol → Ámbito → Objetivo → Reglas → Escalamiento) |
| Usa la herramienta solo cuando corresponde | Google Sheets Tool conectada lateralmente, con descripción extensa de cuándo usarla y cuándo no |
| Límite de iteraciones | AI Agent → Options → Max Iterations = 7 |
| Deja registro de lo que hizo | Nodo Gmail con la respuesta y los pasos intermedios (Execution Log) |

## Archivo

- `checkpoint1_natalia_galvez.json`: workflow exportado de n8n.

## Evolución prevista

M2 multi-agente · M3 memoria por Session_ID · M4 CRM y calendario · M5 RAG con la base documental de la consultoría.
