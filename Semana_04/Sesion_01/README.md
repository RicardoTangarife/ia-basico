# Semana 4 · Sesión 1 (sesión 6 del curso) · Tu primer agente en n8n

**Tema:** pasas de escribir código a **construir con cajas**. En n8n armas un **agente** (un modelo con instrucciones y herramientas), le das una **calculadora** y una **base de conocimiento** (una tabla de preguntas frecuentes) y miras por dentro qué hace: qué herramienta llamó y cuántos *tokens* gastó. El taller es **guiado** y **no necesitas escribir código**.

## Qué lograrás
- Explicar las piezas de un agente: disparador, modelo, instrucciones, memoria y herramientas.
- Conectar un modelo de Groq con tu credencial y escribir las instrucciones del asistente (System Message).
- Dar a un agente una **base de conocimiento de solo lectura** y comprobar que responde solo con ella.
- Leer el panel **Logs**: qué herramienta usó el agente y cuántos tokens gastó.
- Guardar tu flujo como archivo para no perderlo.

## Materiales
| Material | Archivo |
| --- | --- |
| Presentación (un solo archivo: descárgalo y ábrelo en el navegador) | [`presentacion/Sesion06_Capa2_basico_IA.html`](presentacion/Sesion06_Capa2_basico_IA.html) |
| Taller 7 · Tu primer agente en n8n (guiado, paso a paso con imágenes) | [`actividades/Taller7_Primer_agente_en_n8n.md`](actividades/Taller7_Primer_agente_en_n8n.md) |
| Preguntas frecuentes del colegio (tabla de ejemplo, CSV) | [`actividades/datos/faq_colegio.csv`](actividades/datos/faq_colegio.csv) |

## Dos caminos para entrar a n8n (elige uno)
| | **A · GitHub Codespaces** | **B · n8n en la nube** |
| --- | --- | --- |
| Necesitas | Cuenta gratuita de GitHub | Un correo electrónico |
| Dura | Todo el curso | **14 días** de prueba gratuita |
| Importante | Un solo Codespace, de 2 núcleos | **Anota la fecha en que vence** y descarga tus flujos antes |

Los pasos de cada camino están al inicio del [Taller 7](actividades/Taller7_Primer_agente_en_n8n.md).

## Antes de la sesión
- Ten a mano tu **clave de Groq** (la misma de las sesiones 4 y 5). Si la perdiste, créala en `console.groq.com/keys`; no hace falta que lo hagas antes: lo resolvemos juntos.
- Si eliges el camino A, **crear tu cuenta de GitHub antes** ayuda a ganar tiempo (es gratis), pero no es obligatorio.

## Al terminar
Guarda tu flujo (`.json`) y tu registro de las 4 preguntas, y una frase tuya: *«Mi agente usó la tabla para… y no supo responder cuando…»*.
