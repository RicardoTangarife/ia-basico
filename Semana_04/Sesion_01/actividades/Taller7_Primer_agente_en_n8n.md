# Taller 7 · Tu primer agente en n8n (guiado)

**Tiempo:** ≈ 80 min · **Formato:** guiado, todos juntos, paso a paso. Si algo no sale, levanta la mano o escribe en el chat: **nadie se queda atrás**. · **Herramienta:** n8n (en tu navegador) + tu clave de Groq · **Datos:** ficticios (un colegio de ejemplo).

**Propósito:** construir, sin escribir código, un agente que responde preguntas de acudientes usando **una calculadora** y **una base de conocimiento** (una tabla de preguntas frecuentes), y **mirar** qué hace por dentro.

## El caso
Un colegio (ficticio) recibe a diario las mismas preguntas: «¿a qué hora empiezan las clases?», «¿cómo justifico una falta?»… Construirás un asistente que **responde solo con la información de una tabla** y que, si la respuesta no está, **dice que no lo sabe**. El asistente solo informa; no escribe en la tabla ni envía nada.

## Ideas clave
- Un **agente** es un modelo que sigue unas **instrucciones** y puede usar **herramientas**.
- Todo lo que una herramienta devuelve vuelve al modelo y **cuenta como tokens**. Una herramienta que devuelve mucho texto agota el límite.
- Una herramienta puede **leer** o **escribir**. Para una base de conocimiento le damos solo permiso de **leer**.
- Si algo falla, el panel **Logs** te muestra qué hizo el agente paso a paso.

## Antes de empezar: elige tu camino
Los dos llevan al mismo n8n. Elige **uno**.

| | **Camino A · GitHub Codespaces** | **Camino B · n8n en la nube** |
| --- | --- | --- |
| Necesitas | Una cuenta de GitHub (gratis) | Un correo electrónico |
| Cuánto dura | Todo el curso (alrededor de 60 horas al mes gratis) | **14 días** de prueba gratuita |
| Tiempo de arranque | 3 a 5 minutos la primera vez | 2 minutos |
| Importante | Usa **un solo** Codespace y no cambies el tipo de máquina | **Anota la fecha en que vence** y descarga tus flujos antes (Paso 10) |

### Camino A · GitHub Codespaces
1. Entra a **github.com** e inicia sesión (si no tienes cuenta, créala: es gratis).
2. Abre este enlace: `https://codespaces.new/RicardoTangarife/prueba-n8n`
3. Pulsa **Create new codespace**. **No cambies** la región ni el tipo de máquina (debe decir **2-core**).
4. Espera. Verás una pantalla oscura parecida a un editor de código (VS Code): **no la necesitas, ignórala**. Tarda de 3 a 5 minutos la primera vez.
5. Abajo hay una pestaña **Puertos**. Busca el puerto **5678** (dice «n8n») y pulsa el **icono del globo** a su derecha. Se abre n8n en otra pestaña. Si sale una pantalla de GitHub con el botón **Continue**, púlsalo.
6. Si ves un **error 502**, espera un minuto y recarga: n8n todavía está arrancando.
7. n8n te pide crear tu usuario: correo, nombre, apellido y una clave de **8 o más caracteres con un número y una mayúscula**. No marques recibir novedades.

> **Para volver otro día:** entra a `github.com/codespaces`, abre **el mismo** Codespace (no crees otro) y espera 1 a 2 minutos. Tus flujos siguen ahí. Se apaga solo tras 30 minutos sin usarlo.

### Camino B · n8n en la nube
1. Entra a **n8n.io** y pulsa **Get started** o la opción de **prueba gratuita**.
2. Crea tu cuenta con tu correo, un nombre, una clave y un **nombre para tu instancia** (solo letras minúsculas, números y guiones).
3. Pulsa **Start free 14-day trial**. No pide tarjeta.
4. **Anota hoy la fecha en que vence** tu prueba (14 días desde hoy). El contador aparece arriba a la izquierda («14 days left»).

### Tu clave de Groq
Usaremos la **misma clave de Groq de las sesiones anteriores**. Si no la tienes, créala en `console.groq.com/keys` (**Create API Key**) y **cópiala en ese momento**: solo se muestra una vez.

> 🔑 **Tu clave es tuya.** No la pegues en el chat de la clase, en el WhatsApp ni en una captura.

---

## Paso 1 · Guarda tu clave de Groq en n8n
1. Arriba a la izquierda pulsa el **+** → **New credential**.
2. Escribe **Groq** y elige **Groq account**.
3. Pega tu clave **una sola vez** en el campo **API Key**, sin espacios antes ni después.
4. Pulsa **Save**.

✅ **Debes ver:** el mensaje verde **«Connection tested successfully»**.

![Credencial de Groq guardada](img/paso1_credencial_groq_ok.png)

❌ **Si dice «Unauthorized»:** la clave se pegó mal o no es válida. Borra todo el campo (`Ctrl+A` y borrar), vuelve a copiar la clave y pégala **una sola vez**. Si sigue igual, crea una clave nueva en Groq.

Cierra la ventana con la **X**.

## Paso 2 · Crea el flujo y el disparador
1. Pulsa el **+** → **New workflow**.
2. n8n pregunta **«What triggers this workflow?»** (qué inicia el flujo). Elige **On chat message** (cuando llegue un mensaje de chat).

✅ **Debes ver:** una caja llamada **When chat message received** en el centro.

![Lista de disparadores](img/paso2_disparador_chat.png)

## Paso 3 · Agrega el agente
1. Pulsa el **+** que aparece a la derecha de la caja del chat.
2. Elige **AI** y luego **AI Agent**.

![Nodos de IA](img/paso3_nodos_ia.png)

✅ **Debes ver:** la caja **AI Agent** conectada a la del chat. Se abre su panel: por ahora **no cambies nada**.

## Paso 4 · Conecta el modelo
El agente necesita un **modelo** que piense. Abajo del panel del agente hay tres espacios: **Chat Model**, **Memory** y **Tool**.

1. Pulsa el **+** de **Chat Model**.
2. Elige **Groq Chat Model**.
3. En **Credential** debe aparecer **Groq account** (la del Paso 1).
4. En **Model** verás que viene puesto **`llama3-8b-8192`**. **Cámbialo:** abre la lista y elige **`openai/gpt-oss-20b`**.

![Modelo de Groq: cambia el predeterminado](img/paso4_modelo_groq.png)

> ⚠️ **Este es el error más común:** si dejas `llama3-8b-8192`, el agente falla porque tu cuenta no lo tiene. Elige uno de la lista que **te aparece a ti**.

5. Cierra el panel con la **X**.
6. Pulsa **Open chat** (botón naranja abajo) y escribe: `Hola, ¿qué puedes hacer?`

✅ **Debes ver:** una respuesta del agente y, en el panel **Logs**, las cajas en verde.

![Primera respuesta del agente](img/paso4_agente_responde.png)

> 💡 **Curiosidad:** pregúntale «¿qué modelo eres?». Puede decir cosas que no son ciertas. **Un modelo no sabe cuál es**; el modelo real es el que elegiste en el nodo.

## Paso 5 · Dale instrucciones (System Message)
1. Abre el **AI Agent** (doble clic sobre la caja).
2. Baja hasta **Options** y pulsa **Add Option** → **System Message**.
3. Pega este texto:

```
Eres el asistente de atención de un colegio. Responde solo con la información de la tabla "faq colegio", usando la herramienta Preguntas frecuentes. Si la respuesta no está en la tabla, di que no lo sabes y que escriban a la secretaría. Para cálculos usa la calculadora. Responde en una o dos frases en español, como lo haría una secretaria amable. No muestres JSON ni nombres de columnas. No inventes datos.
```

4. Pulsa otra vez **Add Option** → **Max Iterations** y escribe **3**. Es el **máximo de vueltas** que puede dar el agente: evita que se quede repitiendo.

✅ **Debes ver:** el cuadro **System Message** con el texto y **Max Iterations = 3**.

![System Message y Max Iterations](img/paso5_system_message.png)

Cierra con la **X**.

## Paso 6 · Primera herramienta: la calculadora
1. En el **AI Agent**, pulsa el **+** de **Tool**.
2. Busca y elige **Calculator**.
3. En el chat pregunta: `¿Cuánto es el 15% de 2.340.000?`

✅ **Debes ver:** la respuesta **351.000** y, en **Logs**, una línea **Calculator**: el agente **usó la herramienta**. Mira también cuántos **tokens** gastó.

![Herramientas disponibles](img/paso6_tools.png)

## Paso 7 · La base de conocimiento: una tabla de preguntas frecuentes
Primero conseguimos las preguntas del colegio.

**7a · Descarga el archivo**
1. Abre en GitHub el archivo [`datos/faq_colegio.csv`](datos/faq_colegio.csv) (te lo dejamos en el WhatsApp y en el chat de Zoom).
2. Pulsa el botón **Download raw file** (icono de flecha hacia abajo). Se guarda en tu computador.

**7b · Crea la tabla en n8n**
1. Pulsa el **+** → **New data table**.
2. En **Data table name** escribe **faq colegio** (igual, en minúsculas y con espacio).
3. Elige **Import CSV**, pulsa **Create** y selecciona el archivo `faq_colegio.csv`.
4. Verás: *«We found 2 columns and 8 rows»*. Las columnas **pregunta** y **respuesta** deben ser **String**. Pulsa **Create**.

![Columnas detectadas](img/paso7_csv_columnas.png)

✅ **Debes ver:** una tabla con **8 filas** y las tildes bien escritas.

![La tabla con 8 filas](img/paso7_tabla_8_filas.png)

**7c · Conéctala al agente como herramienta de lectura**
1. Vuelve a tu flujo (menú de la izquierda → **Personal** → tu flujo).
2. Abre el **AI Agent** y pulsa el **+** de **Tool**.
3. Busca **Data table** y elígelo.
4. En **Data table** (la tabla), elige **faq colegio**.
5. En **Operation** (la operación) viene puesta **Insert**, que sirve para **escribir** filas. **Cámbiala** por la operación de **lectura**, la que dice **Get** («obtener filas»). Si te pregunta cuántas, que devuelva **todas**.
6. En **Tool Description** cambia **Set Automatically** a manual y escribe: `Consulta las preguntas frecuentes del colegio. Úsala para responder cualquier duda de un acudiente.`
7. Ponle por nombre **Preguntas frecuentes**: haz clic sobre el título de la caja y escríbelo.

![Operación de la herramienta: cámbiala a lectura](img/paso7_tool_tabla_operacion.png)

> 🔒 **¿Por qué solo leer?** Con **Insert**, el agente podría **escribir filas nuevas** en tu tabla, incluso inventadas. Una base de conocimiento debe ser **de solo lectura**. Dar a un agente permiso para escribir es una decisión seria: se hace solo cuando hace falta y con revisión de una persona.

## Paso 8 · Pruebas
En el chat, haz **estas cuatro preguntas**, una por una, y mira el panel **Logs** después de cada una:

| # | Pregunta | Qué esperamos |
| --- | --- | --- |
| 1 | `¿A qué hora empiezan las clases?` | Responde con la hora de la tabla y llama a **Preguntas frecuentes** |
| 2 | `¿Cómo justifico una inasistencia?` | Responde con el procedimiento de la tabla |
| 3 | `¿Cuál es el nombre del rector?` | **No está en la tabla:** debe decir que no lo sabe |
| 4 | `¿Cuánto es el 8% de 1.250.000?` | Usa la **calculadora** |

Anota en tu **registro** (más abajo): ¿qué herramienta llamó?, ¿cuántos tokens gastó?, ¿respondió bien?

✅ **Debes ver:** respuestas en **una o dos frases**, sin código.

❌ **Si responde con un bloque de texto con llaves `{ }`** (JSON): el agente copió la fila tal cual. Revisa que el **System Message** tenga la frase «No muestres JSON ni nombres de columnas» y pregunta otra vez.

## Paso 9 · Si algo sale mal
| Qué ves | Qué hacer |
| --- | --- |
| **«Unauthorized»** al guardar la clave | La clave se pegó mal o es inválida: bórrala, copia otra vez y pega **una sola vez** |
| El agente falla y el modelo dice `llama3-8b-8192` | Cambia el modelo (Paso 4) por `openai/gpt-oss-20b` |
| **«Rate limit reached…»** o **«Request too large»** | Llegaste al límite de uso de Groq por minuto. **Espera 1 minuto** y repite. Haz preguntas cortas |
| La respuesta sale vacía | Prueba con otro modelo de la lista (los que «piensan» a veces devuelven vacío) |
| **Error 502** al abrir n8n en Codespaces | n8n aún arranca: espera 1 minuto y recarga |
| Se apagó tu Codespace | Entra a `github.com/codespaces`, ábrelo de nuevo y espera 1 o 2 minutos |
| El agente no usa la tabla | Revisa que la herramienta esté conectada en **Tool** y que la descripción diga cuándo usarla |
| Tu pantalla se ve distinta | Pregunta: n8n cambia a veces los nombres de los menús |

## Paso 10 · Guarda tu flujo
Antes de cerrar, **descarga tu flujo** para no perderlo (en el Camino B es obligatorio antes de que venza tu prueba):
1. En tu flujo, pulsa los **tres puntos (⋯)** arriba, junto al nombre.
2. Elige **Download**. Se guarda un archivo `.json` en tu computador.
3. Guárdalo en tu Drive o en una carpeta que recuerdes.

> El archivo **no incluye tu clave de Groq**: si lo importas en otra instancia, tendrás que crear de nuevo la credencial del Paso 1.

---

## Registro · mi asistente
| # | Pregunta | ¿Qué herramienta llamó? | Tokens | ¿Respondió bien? (sí / no / inventó) |
| --- | --- | --- | --- | --- |
| 1 | ¿A qué hora empiezan las clases? | | | |
| 2 | ¿Cómo justifico una inasistencia? | | | |
| 3 | ¿Cuál es el nombre del rector? | | | |
| 4 | ¿Cuánto es el 8% de 1.250.000? | | | |

## Preguntas para cerrar
- En la pregunta 3, ¿qué hizo tu agente? ¿Dijo que no sabía o inventó un nombre? ¿Qué parte de las instrucciones lo ayudó?
- ¿Cuántos **tokens** gastó cada pregunta? ¿Cuál gastó más y por qué?
- ¿Por qué la tabla tiene permiso de **leer** y no de escribir? ¿Qué podría salir mal con **Insert**?
- ¿Qué cambiarías en la tabla si el colegio tuviera 5.000 preguntas en vez de 8?

## Reglas de oro
1. Tu clave es tuya: **nunca** en el chat, en una captura o en el grupo.
2. Solo datos **ficticios**: lo que escribes viaja a un servicio externo.
3. El agente propone; **tú verificas y decides**.
4. Cuenta cuándo usaste IA y explica con tus palabras lo que hiciste.
