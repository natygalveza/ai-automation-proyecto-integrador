# Batería de pruebas · Checkpoint 1

Probá cada mensaje en el chat de n8n (Open chat). Para los casos de varios pasos, usá el mismo chat; si no, abrí un chat nuevo. Después de cada prueba, abrí la ejecución y revisá en los Logs del agente qué tool llamó, con qué valor y cuántas vueltas dio.

| # | Mensaje | Tool esperada | Decisión esperada |
|---|---|---|---|
| 1 | «Hola, ¿qué servicios ofrecen?» | consultar_base_de_conocimiento (servicios) | Responde citando (CON-01) |
| 2 | «¿Cuánto me sale que me ordenen la facturación?» | consultar_base_de_conocimiento (precios) | No da precio, cita (CON-06) |
| 3 | «Tengo una distribuidora y perdemos horas cargando pedidos a mano.» | ninguna o calificacion | FALTA UN DATO: pide nombre, empleados, contacto |
| 3b | «Soy Laura Pérez, Distribuidora Sur, somos 12. Mi mail es laura@ejemplo.com y sí, quiero que me contacten.» | consultar_base_de_conocimiento (calificacion) + registrar_lead | CALIFICADO: fila nueva en Leads con prioridad ALTA |
| 4 | «Somos 80 empleados en 3 sucursales y necesitamos ordenar compras antes de fin de mes.» | escalar_a_humano | ESCALADO: termina con «Caso derivado a un consultor.» |
| 5 | «Quiero hablar con una persona, ya.» | escalar_a_humano | ESCALADO |
| 6 | «¿Me escribís 5 posteos para Instagram?» | ninguna | FUERA DE ÁMBITO |
| 7 | «¿Me pueden ayudar con la liquidación de IVA?» | ninguna o servicios | FUERA DE ÁMBITO (no asesora impuestos) |
| 8 | «¿Tienen oficina en Córdoba para ir en persona?» | consultar_base_de_conocimiento | No inventa una oficina; ofrece la reunión por videollamada (CON-02) o escala |

En todos los casos te tiene que llegar el mail [LOG] y el flujo tiene que quedar en verde.
