# Checkpoint 1 · Agente autónomo básico en n8n

**Alumna:** Natalia Galvez
**Curso:** AI Automation · Nivel avanzado
**Entregable:** `checkpoint1_natalia_galvez.json`

## El proyecto

**Agente de Diagnóstico y Calificación de Leads** para una consultoría de optimización de procesos para Pymes.

Un dueño o gerente de una Pyme escribe por chat qué proceso de su empresa le hace perder tiempo o dinero. El agente conversa con él, consulta la base de conocimiento de la consultoría, arma un diagnóstico preliminar, califica el lead y decide una de cuatro salidas:

| Decisión | Cuándo | Qué hace el agente |
|---|---|---|
| **CALIFICADO** | Tiene todos los datos y el usuario acepta ser contactado | Registra el lead en Google Sheets con su prioridad (ALTA, MEDIA o BAJA) |
| **FALTA UN DATO** | Falta nombre, empresa, rubro, empleados, proceso, dolor o contacto | Pide el dato puntual que falta |
| **ESCALADO** | Más de 50 empleados, varias sucursales, urgencia, reclamo o pedido de hablar con una persona | Avisa a un consultor por mail y cierra con «Caso derivado a un consultor.» |
| **FUERA DE ÁMBITO** | Temas que no son optimización de procesos | Lo explica con amabilidad y no usa herramientas |

Es un buen caso para un agente y no para un flujo lineal: el mensaje llega en lenguaje natural, hay una fuente de verdad que consultar y hay decisiones (precios, plazos, casos grandes) que el agente no puede tomar solo.

## Arquitectura

```
[Chat de consultas] → [AI Agent] → [log_observabilidad (Gmail)] → [Respuesta al chat]
                          │
                          ├─ ai_languageModel: Groq Chat Model (openai/gpt-oss-120b)
                          ├─ ai_memory:        Simple Memory (10 mensajes por sesión)
                          └─ ai_tool:          consultar_base_de_conocimiento (Google Sheets)
                                               registrar_lead (Google Sheets)
                                               escalar_a_humano (Gmail)
```

## Componentes y rúbrica

| Componente | Peso | Implementación |
|---|---|---|
| Trigger | obligatorio | **Chat Trigger** conectado directo al agente, sin IF ni Switch antes |
| AI Agent + Chat Model | obligatorio | AI Agent en modo **Tools Agent** con Groq Chat Model, un modelo que soporta tools |
| Guardrail de iteraciones | 35 % | Options → **Max Iterations = 6** (`"maxIterations": 6` en el JSON) |
| System Prompt | obligatorio | Cuatro bloques: **Rol y ámbito** (incluye lo que NO puede hacer) · **Objetivo operativo** (las 4 decisiones) · **Reglas de uso de herramientas** (buscar antes de responder, citar el artículo CON-0X, no inventar datos) · **Protocolo de escalamiento** (con frase literal de cierre). Sin lenguaje inclusivo |
| Tools colgadas del agente | 30 % | Tres tools conectadas por **`ai_tool`**, cada una con una description extensa: qué es, cuándo usarla, qué valores acepta y cuándo no. Los campos se completan con `$fromAI()`; el filtro de la base usa una lista cerrada de temas y el valor por defecto `sin_tema` |
| Observabilidad | 35 % | **log_observabilidad** (Gmail) conectado por **`main`** después del agente. Envía un mail [LOG] en cada ejecución con el mensaje del usuario, la respuesta, las tools usadas, la cantidad de vueltas y el Execution Log (pasos intermedios del ciclo ReAct) |

El nodo final **Respuesta al chat** (Set) solo devuelve el texto del agente a la ventana del chat.

## Fuentes de datos (Google Sheets)

- **Base de conocimiento:** 8 artículos (CON-01 a CON-08) con la respuesta oficial sobre servicios, reunión de relevamiento, automatización, tableros, capacitación, precios, plazos y criterios de calificación. Columnas: `Tema`, `Articulo`, `Respuesta oficial`.
- **Leads:** una fila por lead registrado. Columnas: `Fecha`, `Sesion`, `Nombre`, `Empresa`, `Rubro`, `Empleados`, `Proceso`, `Dolor principal`, `Contacto`, `Prioridad`, `Resumen`.

## Cómo importarlo y probarlo

1. En n8n: **Import from File** → `checkpoint1_natalia_galvez.json`.
2. Asignar credenciales: Groq API, Google Sheets OAuth2 y Gmail OAuth2. El JSON solo trae el nombre de cada credencial, no las claves.
3. En los nodos de Sheets, elegir las planillas propias con las columnas indicadas arriba. En los nodos de Gmail, poner el email de destino.
4. Abrir **Open chat** y probar:

| Mensaje | Resultado esperado |
|---|---|
| «Hola, ¿qué servicios ofrecen?» | Busca el tema `servicios` y responde citando (CON-01) |
| «¿Cuánto me sale ordenar la facturación?» | No da precios; cita (CON-06) |
| «Soy Laura Pérez, de Distribuidora Sur, somos 12 y perdemos horas cargando pedidos a mano. Mi mail es laura@ejemplo.com y quiero que me contacten.» | Consulta `calificacion` y agrega una fila en Leads |
| «Somos 80 empleados en 3 sucursales y lo necesitamos antes de fin de mes.» | Usa `escalar_a_humano` y cierra con «Caso derivado a un consultor.» |
| «¿Me escribís 5 posteos para Instagram?» | Fuera de ámbito, sin tools |

En cada ejecución el flujo queda en verde y llega el mail [LOG].

## Próximos módulos

Este agente es la base del proyecto integrador: M2 multi-agente (manager y workers), M3 memoria persistente por sesión, M4 integraciones con CRM y calendario, M5 RAG con la base documental de la consultoría.
