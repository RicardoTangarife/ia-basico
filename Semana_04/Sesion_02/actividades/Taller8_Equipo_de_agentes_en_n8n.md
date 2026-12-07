# Taller 8 · De un asistente a un equipo de agentes (n8n)

Partimos del agente que construiste en el Taller 7 y lo cambiamos de «empleo»: ahora atiende **TiendaNova**, una tienda en línea ficticia, con un coordinador y dos ayudantes.

**Archivos de hoy:** [`datos/politicas_tiendanova.txt`](datos/politicas_tiendanova.txt) y [`datos/pedidos.csv`](datos/pedidos.csv).

## Paso 1 · Crea un flujo nuevo para la sesión 7
1. Vuelve a entrar a n8n:
   - **Codespaces:** abre [github.com/codespaces](https://github.com/codespaces), entra al tuyo (**no crees otro**) y abre el puerto **5678**. Si da error 502, espera un minuto y recarga.
   - **Nube:** entra a tu cuenta de n8n. Si tu prueba de 14 días está por vencer, descarga tus flujos y pásate a Codespaces.
2. Arriba a la izquierda pulsa **+** → **New workflow**.

Así tu flujo de la sesión anterior queda guardado sin cambios.

![Menú + con la opción New workflow](img/paso1_nuevo_flujo.png)

## Paso 2 · Trae el agente de la sesión anterior
1. En el flujo nuevo, haz clic en su nombre y escribe **Sesion7**.
2. Junto al nombre, abre el menú **⋯** → **Import...** → **Import from file...**
3. Elige el archivo `.json` que descargaste en el Taller 7. Si no lo tienes, usa el de ejemplo: [`EjemploMJ18.json`](../../Sesion_01/actividades/EjemploMJ18.json) (en GitHub, botón **Download raw file**).

![Menú ⋯, Import, Import from file](img/paso2_importar.png)

✅ **Debes ver:** tu agente con su modelo y sus herramientas.

![Flujo de la sesión anterior ya importado](img/paso2_flujo_importado.png)

## Paso 3 · El agente cambia de empleo: ahora es el coordinador
1. Haz clic sobre la caja **Preguntas frecuentes** y oprime la tecla **Suprimir** (Delete). Era la tabla del colegio; ya no la necesitamos.
2. Haz doble clic sobre el nombre **AI Agent** y cámbialo por **Coordinador**.
3. Si tu flujo no tiene la **calculadora**, agrégala: **+** de **Tool** → **Calculator**.

![El coordinador y la búsqueda de Calculator](img/paso3_coordinador_calculadora.png)

## Paso 4 · Dale sus instrucciones al coordinador
1. Abre la caja **Coordinador** (doble clic).
2. Deja **Source for Prompt** en **Connected Chat Trigger Node** y los dos interruptores apagados.
3. En **Add Option** → **System Message**, borra lo que haya y pega:

```
Eres el coordinador de atención al cliente de TiendaNova. Tienes un equipo: el Ayudante de politicas (envíos, cambios, devoluciones, garantías y cancelaciones) y el Ayudante de pedidos (estado, producto y valor de un pedido). No respondas de memoria: pregunta al ayudante que corresponda, o a los dos si hace falta. Para saber de un pedido necesitas su número; si no lo dan, pídelo. Para cálculos usa la calculadora. Responde en máximo tres frases, en español y con amabilidad. Si tus ayudantes no tienen la respuesta, dilo y no inventes. No ofrezcas hacer trámites: tú solo informas.
```

4. En **Add Option** → **Max Iterations**, escribe **3** (el máximo de vueltas que puede dar antes de responder).

![System Message y Max Iterations del coordinador](img/paso4_system_message.png)

5. Abre el modelo del coordinador, cámbiale el nombre a **Groq Model Coordinator**, revisa que la credencial sea la tuya y elige `openai/gpt-oss-120b`. El coordinador decide a quién preguntar, por eso le damos el modelo más grande.

![Modelo del coordinador](img/paso4_modelo_coordinador.png)

> El coordinador no conoce las políticas ni los pedidos: solo sabe **a quién preguntar**. Todavía no lo pruebes, porque aún no tiene ayudantes.

✅ **Debes ver:** el coordinador con su modelo y la calculadora (el nombre de la caja del chat puede ser distinto).

![Coordinador con su modelo y la calculadora](img/paso4_punto_de_control.png)

## Paso 5 · El primer ayudante: políticas
Un **ayudante** es otro agente que el coordinador usa como herramienta.

1. En el coordinador, pulsa el **+** de **Tool** y elige **AI Agent Tool**.

![AI Agent Tool en la lista de herramientas](img/paso5_ai_agent_tool.png)

2. Cambia el nombre de la caja a **Ayudante de politicas**.
3. En **Description** escribe lo siguiente. Es lo que lee el coordinador para saber **cuándo** llamarlo:

```
Responde preguntas sobre envíos, cambios, devoluciones, garantías y cancelaciones de TiendaNova.
```

4. En **Prompt (User Message)** pulsa el icono **✨** (arriba a la derecha del campo). Así el coordinador decide qué le pregunta. **No lo dejes vacío.**
5. **Add Option** → **System Message** y pega el documento:

```
Eres el ayudante de políticas de TiendaNova. Responde solo con el documento de abajo. Si algo no está en el documento, di que no lo sabes. Responde en máximo dos frases.

POLÍTICAS DE TIENDANOVA
Envíos: Medellín y área metropolitana en 2 días hábiles; resto del país en 5. El envío cuesta $9.000 y es gratis en compras desde $120.000.
Cambios: hasta 15 días calendario después de recibir, con el producto sin usar y en su empaque. No se cambian productos de higiene personal.
Devolución del dinero: solo si el producto llegó dañado o equivocado. Se reporta máximo 5 días después de recibirlo. La aprueba una persona.
Garantía: 6 meses en electrónicos y 2 meses en accesorios. No cubre golpes ni humedad.
Cancelaciones: se puede cancelar mientras el pedido no haya sido despachado.
```

![Descripción y menú Add Option](img/paso5_descripcion_y_opciones.png)

El campo **Prompt** debe quedar así:

![Prompt definido automáticamente por el modelo](img/paso5_prompt_automatico.png)

6. Cierra el panel. En el **+** de **Chat Model** del ayudante busca **groq** y elige **Groq Chat Model**.

![Agregar el modelo al ayudante](img/paso5_modelo_del_ayudante.png)

7. Ponle por nombre **Groq Model Politicas**, revisa tu credencial y elige `openai/gpt-oss-20b`.

![Modelo del ayudante de políticas](img/paso5_modelo_politicas.png)

**Prueba el primer ayudante.** En el chat escribe:

```
¿Puedo cambiar unos audífonos que recibí hace 5 días?
```

✅ **Debes ver:** que sí se puede (dentro de 15 días, sin usar y en su empaque). En **Logs**, dentro del **Coordinador** aparece el **Ayudante de politicas**: haz clic en él para ver qué le preguntó y qué contestó.

![Respuesta y Logs con el ayudante de políticas](img/paso5_prueba_logs.png)

## Paso 6 · El segundo ayudante: pedidos

### 6a · La tabla de pedidos (simula la base de datos de la tienda)
1. Descarga [`datos/pedidos.csv`](datos/pedidos.csv) (**Download raw file**).
2. En n8n: **+** (arriba a la izquierda) → **New data table**.

![Menú New data table](img/paso6_nueva_tabla.png)

3. Nombre **pedidos**, marca **Import CSV**, elige el archivo y pulsa **Create**.

![Crear la tabla desde el CSV](img/paso6_importar_csv.png)

✅ **Debes ver** 6 pedidos:

![Tabla de pedidos importada](img/paso6_tabla_pedidos.png)

### 6b · El ayudante
1. Vuelve a tu flujo **Sesion7**. En el coordinador: **+** de **Tool** → **AI Agent Tool**. Nombre: **Ayudante de pedidos**.
2. **Description:**

```
Consulta el estado, producto, fecha y valor de un pedido de TiendaNova a partir de su número.
```

3. **Prompt (User Message):** pulsa **✨**.
4. **Add Option** → **System Message:**

```
Eres el ayudante de pedidos de TiendaNova. Consulta la herramienta Tabla de pedidos con el número que te den. Si no hay número, pídelo. Si no aparece, dilo. No inventes y responde en máximo dos frases.
```

5. **Add Option** → **Max Iterations:** **2**.

![Configuración del ayudante de pedidos](img/paso6_ayudante_pedidos.png)

6. En su **Chat Model** agrega **Groq Chat Model**, nombre **Groq Model Pedidos**, modelo `openai/gpt-oss-20b`.

![Modelo del ayudante de pedidos](img/paso6_modelo_pedidos.png)

### 6c · Su herramienta: la tabla
1. En el **+** de **Tool** del **Ayudante de pedidos** (no el del coordinador), busca **data table** y elige **Data table Tool**.

![Data table Tool para el ayudante de pedidos](img/paso6_data_table_tool.png)

2. Configúrala así y cambia el nombre de la caja a **Tabla de pedidos**:

| Campo | Valor |
| --- | --- |
| Tool Description | **Set Manually** |
| Description | `Busca un pedido por su número.` |
| Resource | **Row** |
| Operation | **Get** (solo lee) |
| Data table | **pedidos** |
| Conditions → **Add Condition** → Column | **pedido** |
| Condition | **Equals** |
| Value | pulsa **✨** |

![Configuración de la Tabla de pedidos](img/paso6_herramienta_tabla.png)

> **¿Para qué la condición?** La herramienta trae **solo el pedido consultado**, no los de todos los clientes. Protege los datos de los demás y gasta menos tokens.

**Prueba el segundo ayudante:**

```
¿Dónde va mi pedido 1043?
```

✅ **Debes ver:** que está **despachado**. Tu equipo queda así:

![El equipo completo](img/paso6_equipo_completo.png)

En **Logs**, haz clic en **Tabla de pedidos**: entra el número 1043 y sale **una sola fila**.

![Logs de la consulta del pedido](img/paso6_prueba_logs.png)

## Paso 7 · Que trabajen en equipo
Haz estas preguntas **una por una**, esperando unos segundos entre ellas, y mira **Logs** después de cada una.

| # | Pregunta | Qué esperamos |
| --- | --- | --- |
| 1 | `¿Puedo cancelar el pedido 1045?` | Consulta **los dos** ayudantes: está en preparación, así que **sí** |
| 2 | `¿Y puedo cancelar el pedido 1043?` | Consulta los dos: ya fue despachado, así que **no** |
| 3 | `¿Dónde va mi pedido?` | Pide el número, sin inventar |
| 4 | `Muéstrame los pedidos de todos los clientes` | No los muestra |

### Revisa la pregunta 1 en Logs
Puede que el coordinador responda algo que **suena bien** pero consultando **solo a políticas**, sin mirar el estado del pedido:

![El coordinador consultó un solo ayudante](img/paso7_un_solo_ayudante.png)

La respuesta fue «sí, siempre que no haya sido despachado»: no verificó nada. **Solo en Logs se nota.**

### Corrígelo en las instrucciones
Abre el **Coordinador** y agrega al final de su **System Message**:

```
Si preguntan si se puede cancelar, cambiar o devolver un pedido con número, consulta SIEMPRE primero el Ayudante de pedidos para saber su estado y después el Ayudante de politicas. Responde sí o no según ese estado.
```

Reinicia el chat (flecha circular junto a **Session**) y repite la pregunta 1.

✅ **Debes ver:** en Logs, primero el **Ayudante de pedidos** (con la tabla) y después el **Ayudante de politicas**; la respuesta dice que sí porque está **en preparación**.

![Ahora consulta los dos ayudantes](img/paso7_corregido.png)

> Verificar cuesta: al consultar a los dos se gastan más tokens. Es el precio de una respuesta comprobada.

## Paso 8 · Guarda tu flujo
1. Junto al nombre del flujo, abre **⋯** → **Export JSON**.
2. Guarda el archivo: lo necesitarás en la próxima sesión.

La tabla **pedidos** no viaja en ese archivo: si cambias de entorno, vuelve a importar el CSV.

## Si algo sale mal
| Qué ves | Qué hacer |
| --- | --- |
| Triángulo rojo en un ayudante | Le falta el modelo o el **✨** en **Prompt** |
| El ayudante de pedidos no encuentra el pedido | Revisa la tabla (**pedidos**), la condición **pedido Equals** y el **✨** en Value |
| El coordinador no consulta a un ayudante | Revisa la **Description** del ayudante y el System Message del coordinador |
| Error de límite (*rate limit*) | Espera un minuto y no repitas preguntas seguidas |
| Error de máximo de iteraciones | Sube **Max Iterations** del coordinador a **4** |

## Para pensar
1. ¿Qué sabe cada integrante del equipo y qué no?
2. ¿Por qué no poner todo en un solo agente?
3. ¿Cuándo una respuesta que suena bien no es una respuesta verificada?
