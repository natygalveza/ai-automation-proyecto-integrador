# Checkpoint 1 · Agente autónomo básico (n8n)

**Proyecto integrador:** Agente de Diagnóstico y Calificación de Leads para una consultoría de optimización de procesos para Pymes.

## Flujo

```
[Chat de consultas] → [AI Agent · Tools Agent · Max Iterations 6] → [log_observabilidad (Gmail)] → [Respuesta al chat]
                          ├─ ai_languageModel: Groq Chat Model (llama-3.3-70b-versatile, temperatura 0)
                          ├─ ai_memory: Simple Memory (10 mensajes)
                          └─ ai_tool: consultar_base_de_conocimiento (Sheets) · registrar_lead (Sheets) · escalar_a_humano (Gmail)
```

El agente decide una de cuatro: **CALIFICADO** (registra el lead), **FALTA UN DATO**, **ESCALADO** (deriva a un consultor) o **FUERA DE ÁMBITO**.

| Criterio de la rúbrica | Dónde se cumple |
|---|---|
| Trigger | Chat Trigger conectado directo al agente, sin IF ni Switch antes |
| Tools Agent + Chat Model | AI Agent en modo Tools Agent con Groq Chat Model |
| Guardrail (35 %) | Options → `maxIterations: 6` |
| System Prompt | 4 bloques: Rol y ámbito · Objetivo operativo · Reglas de uso de herramientas · Protocolo de escalamiento |
| Tool colgada del agente (30 %) | 3 tools por `ai_tool`, cada una con description extensa (qué es, cuándo usarla, qué valores acepta, cuándo no) y `$fromAI` |
| Observabilidad (35 %) | `log_observabilidad` (Gmail) por `main` después del agente, con la respuesta, las tools usadas y el Execution Log |

## Archivos

- `checkpoint1_natalia_galvez.json`: workflow exportado de n8n.
- `bateria_de_pruebas.md`: mensajes de prueba y resultado esperado.
- `plantilla_hoja_Leads.csv`: encabezados de la hoja Leads.

## Evolución prevista

M2 multi-agente · M3 memoria persistente por Session_ID · M4 CRM y calendario · M5 RAG con la base documental de la consultoría.
