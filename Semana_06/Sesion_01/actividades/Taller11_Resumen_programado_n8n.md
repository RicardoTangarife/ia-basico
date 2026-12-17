# Taller 11 · El resumen que se escribe solo

Seguimos con la tienda en línea ficticia **TiendaNova**. Hasta ahora todos los flujos esperaban a que alguien escribiera en un chat o enviara un formulario. Hoy construimos uno que **se activa solo, a una hora fijada**: cada mañana revisa los pedidos que esperan aprobación, escribe un resumen para la persona encargada y lo guarda en una tabla.

La idea de fondo es la misma de las sesiones anteriores: **el código cuenta y suma, el modelo redacta, y una persona decide.**

## Paso 0 · Prepara tu flujo

1. Crea una copia de tu flujo de la sesión 8 y llámala **Sesion10**. Puedes usar **⋯ → Duplicate**, o crear un flujo nuevo y usar **⋯ → Import → From file** con el archivo que exportaste.
2. Deja los nodos que ya tienes: el formulario de pedidos nos sirve para crear datos de prueba. El resumen se construye en una **rama nueva**, debajo, sin conectarla a lo anterior.

## Paso 1 · Crea pedidos pendientes

Un resumen de pedidos pendientes necesita que haya pedidos pendientes. Abre el formulario de pedidos (**Execute workflow**) y envía estos cuatro, uno por uno. Espera a que termine cada ejecución antes de enviar el siguiente.

| Nombre | Mensaje |
|---|---|
| Laura Gómez | `Hola, quiero 2 cargadores y un teclado. Gracias.` |
| Andrés Ruiz | `Necesito una funda de celular, por favor.` |
| Marcela Torres | `Quiero 2 audífonos inalámbricos y un parlante portátil.` |
| Camilo Vélez | `Me gustaría un cepillo eléctrico y una funda de celular.` |

> Si usas Codespaces, el formulario solo envía con el puerto 5678 en **Public**. Cuando termines, vuelve a ponerlo en **Private**.

Abre la tabla `pedidos`: debes ver cuatro filas nuevas con estado **Pendiente de aprobación**.

![Los cuatro pedidos pendientes](img/01_pedidos_pendientes.png)

Los números de pedido de tu tabla serán distintos a los de la captura: el flujo los genera al azar.

## Paso 2 · Crea la tabla `resumenes`

1. En el menú **+** (arriba a la izquierda) elige **New data table** y llámala `resumenes`.
2. Con **Add Column** agrega dos columnas:

| Nombre | Tipo |
|---|---|
| `fecha` | datetime |
| `resumen` | string |

![La tabla resumenes, vacía](img/02_tabla_resumenes.png)

Esta tabla hace de **bandeja de la persona encargada**: ahí aparece cada resumen con su fecha. En un negocio real el resumen llegaría por correo o por un mensaje; aquí usamos una tabla para no pedir cuentas nuevas. Además, deja **evidencia** de que el flujo corrió.

## Paso 3 · El despertador (Schedule Trigger)

1. En el lienzo, haz clic en **+** y elige **On a schedule** (nodo **Schedule Trigger**).
2. Configúralo para la prueba:

| Campo | Valor |
|---|---|
| Trigger Interval | Minutes |
| Minutes Between Triggers | 1 |

![Schedule Trigger cada minuto](img/03_schedule_minutos.png)

El aviso amarillo lo dice: el flujo **correrá solo cuando lo publiques**. Mientras tanto, lo probamos a mano con **Execute workflow**.

## Paso 4 · Lee solo los pedidos pendientes

1. Desde el **+** del Schedule Trigger agrega un nodo **Data table** con la acción **Get row(s)** y ponle el nombre **Leer pendientes**.
2. Configúralo así:

| Campo | Valor |
|---|---|
| Data table | `pedidos` |
| Column | `estado` |
| Condition | Equals |
| Value | `Pendiente de aprobación` (con tilde, tal cual) |
| Return All | activado |

![Configuración de Leer pendientes](img/04_leer_pendientes_config.png)

3. Pulsa **Execute step**. Deben salir solo los pedidos pendientes, no toda la tabla.

![Solo los pedidos pendientes](img/04_leer_pendientes_salida.png)

## Paso 5 · El código cuenta y suma

Agrega un nodo **Code** (Code in JavaScript) con el nombre **Contar pendientes**. Modo **Run Once for All Items**. Pega:

```javascript
// Tomamos las filas que llegaron de la tabla (ignoramos filas vacías)
const filas = $input.all().map(i => i.json).filter(f => f.pedido !== undefined);

// El código cuenta y suma: esto no se lo dejamos al modelo
let total = 0;
const lineas = [];
for (const f of filas) {
  total = total + (Number(f.total) || 0);
  lineas.push(`Pedido ${f.pedido} - ${f.cliente}: ${f.producto} (total ${f.total})`);
}

return [{
  json: {
    cantidad: filas.length,
    total: total,
    lista: lineas.join("; "),
  },
}];
```

Pulsa **Execute step**.

![Cantidad, total y lista](img/05_contar_pendientes.png)

Con los cuatro pedidos de prueba: `cantidad` **4** y `total` **755000** (176000 + 37000 + 420000 + 122000). Estas cifras las calculó el código, no el modelo.

## Paso 6 · El modelo redacta

1. Agrega un nodo **Basic LLM Chain** con el nombre **Redactar resumen**.
2. En **Source for Prompt (User Message)** elige **Define below** y en **Prompt (User Message)** escribe (modo Expression, con las llaves dobles):

```
Pedidos pendientes de aprobación: {{ $json.cantidad }}
Valor total pendiente (COP): {{ $json.total }}

Detalle:
{{ $json.lista }}
```

3. En **Chat Messages**, pulsa **Add prompt**, elige tipo **System** y pega:

```
Eres el asistente de TiendaNova. Escribe un resumen para la persona encargada de aprobar pedidos, en un solo párrafo de máximo 4 frases.
No copies la lista de pedidos ni la repitas pedido por pedido.
Incluye: cuántos pedidos hay pendientes, el valor total, y cuál es el pedido de mayor valor (con el nombre del cliente y su valor).
Usa solo los datos que se te dan. No hagas cálculos ni inventes datos: copia la cantidad y el total tal como vienen.
Termina con una frase que invite a revisar los pedidos pendientes.
```

![Prompt y mensaje System](img/06_redactar_config.png)

4. En el punto **Model** conecta un **Groq Chat Model** (ponle el nombre **Groq Model Resumenes**) con tu credencial de Groq:

| Campo | Valor |
|---|---|
| Model | `openai/gpt-oss-20b` |
| Sampling Temperature | 0.2 |

![Modelo de Groq](img/06_modelo_groq.png)

5. Pulsa **Execute step** en **Redactar resumen**.

![El resumen redactado](img/07_resumen_salida.png)

Debes ver un párrafo que menciona 4 pedidos, 755000 COP en total y el pedido mayor (Marcela Torres, 420000). Las palabras pueden variar de una ejecución a otra; **las cifras no**, porque las pone el código.

Así va tu rama hasta aquí. Falta un nodo: guardar el resumen.

![La rama hasta Redactar resumen](img/09_flujo_completo.png)

> **Para pensar:** en una primera versión, el modelo copiaba la lista completa en lugar de resumir. Lo arreglamos **cambiando la instrucción**, no el código. Si tu resumen se ve raro, el primer lugar donde mirar es el mensaje System.

## Paso 7 · Guarda el resumen

1. Agrega un nodo **Data table** con la acción **Insert row** y llámalo **Guardar resumen**.
2. Configúralo así (modo **Map Each Column Manually**):

| Campo | Valor |
|---|---|
| Data table | `resumenes` |
| `fecha` | `{{ $now }}` |
| `resumen` | `{{ $json.text }}` |

![Configuración de Guardar resumen](img/08_guardar_config.png)

3. Pulsa **Execute step** y mira la salida: una fila nueva con fecha y resumen.

![La fila guardada](img/08_guardar_salida.png)

## Paso 8 · Déjalo correr solo

Hasta aquí todo lo ejecutaste a mano. Ahora lo probamos como en la vida real.

1. Pulsa **Publish** (arriba a la derecha) y confirma. Desde ese momento el Schedule Trigger se activa.
2. **No toques nada** durante 2 o 3 minutos.
3. Abre la pestaña **Executions** del flujo. Verás ejecuciones nuevas cada minuto, sin que hayas pulsado nada.

![Ejecuciones automáticas](img/10_ejecuciones.png)

4. Abre la tabla `resumenes`: hay filas nuevas con un minuto de diferencia.

![Resúmenes guardados solos](img/12_tabla_resumenes_filas.png)

Mira que **los datos son los mismos pero la redacción cambia un poco** de una fila a otra. Las cifras no cambian.

5. **Despublica el flujo** con la flecha junto a **Published → Unpublish**. Si no lo haces, seguirá corriendo cada minuto, gastando tokens de Groq y llenando la tabla.

![Despublicar](img/10_despublicar.png)

6. Ahora ajusta el Schedule Trigger para el uso real: **Days**, cada **1** día, a las **8am**. No lo publiques.

![Un resumen cada día a las 8am](img/11_schedule_diario.png)

## Paso 9 · Verifica tu trabajo

Revisa estas tres cosas. Son las **pruebas** de tu flujo.

| Prueba | Qué debes ver |
|---|---|
| ¿La cantidad y el total del resumen coinciden con los pedidos de la tabla? | Sí. Si no, algo falló en el código o en el filtro |
| ¿El resumen nombra al cliente con el pedido de mayor valor? | Marcela Torres, 420000 |
| Aprueba o rechaza los cuatro pedidos con el formulario de aprobación y ejecuta el flujo a mano | Observa qué pasa cuando **ya no hay pedidos pendientes**: ¿llega algo al modelo? ¿qué se guarda en `resumenes`? |

## Qué te llevas

- Un flujo se puede activar **solo**: un Schedule Trigger y **Publish** bastan.
- **Probar** (a mano) es distinto de **publicar** (corre solo). Recuerda despublicar lo que no necesitas.
- El código se encarga de lo **exacto** (contar, sumar) y el modelo de lo que requiere **lenguaje** (redactar). La persona decide qué hacer con el resumen.
- Una tabla puede ser el lugar donde un flujo deja **evidencia** de lo que hizo.
- Cuando algo no sale bien, se mira primero el **prompt**.

## Ahora es tu turno

Terminaste el taller, pero tu flujo es tuyo. Usa el tiempo que queda para **mejorarlo o explorar** lo que te llame la atención. No hay una respuesta correcta ni un taller guiado: tú decides qué probar.

Antes de empezar, **duplica el flujo** (**⋯ → Duplicate**) para no dañar el que ya funciona.

Algunas ideas, solo como punto de partida:

- Agrega una **política nueva** a la tienda (por ejemplo, un límite de pedidos por cliente) y haz que el resumen la tenga en cuenta.
- Haz que el resumen **avise cuando un pedido pasa de cierto valor**, usando el código y un nodo **If** o **Switch**.
- Cambia el caso: otra tienda, otro negocio, otra tabla, con la misma estructura de flujo.
- Explora los nodos de las categorías **AI**, **Flow**, **Core** y **Human review** del menú **+**, y prueba uno que no hayamos usado.
- Agrega una pausa o una aprobación antes de guardar el resumen.
- Saca el **chat de la sesión 9 de cara al cliente**: mira el apartado «Extra» de abajo.

Al terminar, responde estas cinco preguntas, en pocas líneas:

1. ¿Qué quise lograr?
2. ¿Qué nodo o herramienta nueva usé?
3. ¿Con qué tres casos lo probé?
4. ¿Qué falló, o qué riesgo vi?
5. ¿Qué haría después?

## Extra · Tu chat de cara al cliente (opcional)

Hasta ahora el chat de la sesión 9 solo vivía **dentro de n8n**. Un cliente real no entra al editor: abre una dirección web o una página de la tienda. Aquí lo sacas de dos formas. Haz la **opción A**; la **B** es para quien quiera ir más lejos.

Usa una **copia** de tu flujo de la sesión 9 (**⋯ → Duplicate**). Si tu flujo aprueba pedidos **dentro del chat**, cambia esa aprobación por correo, porque si no el cliente se aprobaría a sí mismo.

### Opción A · Chat con dirección propia (Hosted Chat)

1. Abre el nodo **When chat message received**.
2. Activa **Make Chat Publicly Available**.
3. En **Mode** deja **Hosted Chat** y en **Authentication** deja **None**.
4. En **Initial Message(s)** escribe un saludo, por ejemplo: `Hola, soy el asistente de TiendaNova!`.
5. Si en la ventana de prueba sale el error `"Response Mode" in the chat trigger node must be set to "Using Response Nodes"`, es porque tu flujo tiene un nodo **Chat (Send message)**. En **Options** pulsa **Add Field → Response Mode** y elige **Using Response Nodes**.
6. Pulsa **Publish**. Sin publicar, la dirección no responde.
7. Copia la **Chat URL**, ábrela en una **ventana de incógnito** o en tu celular y conversa como si fueras un cliente.
8. En **Executions** verás cada conversación como una ejecución. Al terminar, **Unpublish**: un chat público sigue gastando tokens mientras esté publicado.

![El nodo When chat message received con Hosted Chat y Response Mode](img/extra_A1_nodo_hosted.png)

![El chat alojado, abierto en el navegador](img/extra_A2_chat_alojado.png)

> Quien tenga la dirección puede usar tu chat y gastar tu cuota de Groq. Para una demostración está bien; para algo real se pone **Basic Auth** o un canal controlado.
>
> **Si usas Codespaces:** el puerto 5678 debe estar en **Public** (pestaña **Ports**) y la dirección dura mientras el Codespace esté encendido.

### Opción B · Chat dentro de una página web (widget)

1. En el nodo **When chat message received** cambia **Mode** a **Embedded Chat**. Deja **Make Chat Publicly Available** activado y **Authentication** en **None**.
2. Pulsa **Publish** y copia la **Chat URL** (la que termina en `/chat`).
3. Descarga [chat_tiendanova.html](chat_tiendanova.html) y ábrelo con un editor de texto.
4. Reemplaza `PEGA_AQUI_LA_URL_DEL_CHAT` por tu Chat URL. Conserva las comillas.
5. Haz doble clic en el archivo para abrirlo en el navegador (necesitas internet). Abajo a la derecha aparece el botón del chat. Ábrelo y escribe.
6. Cambia el saludo, el título y los textos en el mismo archivo y vuelve a cargar la página.

![El nodo en modo Embedded Chat](img/extra_B1_nodo_embedded.png)

![La página de TiendaNova con el chat incrustado](img/extra_B2_widget.png)

> En el modo **Embedded Chat** el saludo lo define la página (`initialMessages`), no el nodo.
>
> Cualquier página puede llevar este chat: se pega el mismo bloque `<script>`. Si algún día lo alojas en un sitio web, pon el dominio en **Allowed Origins (CORS)** del nodo en vez de `*`.

## Si algo falla

| Síntoma | Qué revisar |
|---|---|
| **Leer pendientes** devuelve todas las filas | La condición: `estado` Equals `Pendiente de aprobación`, con tilde |
| **Leer pendientes** devuelve 0 filas | Que haya pedidos pendientes en la tabla (Paso 1) |
| El resumen sale vacío | Vuelve a ejecutar; si persiste, revisa que el modelo sea `openai/gpt-oss-20b` |
| El resumen copia la lista de pedidos | Revisa el mensaje System (Paso 6) |
| Error de límite de Groq (rate limit) | Espera un minuto y vuelve a ejecutar |
| El flujo no corre solo | Debe estar **Published**; el Schedule Trigger solo se activa al publicar |
| Extra: el chat dice `"Response Mode"... "Using Response Nodes"` | En el Chat Trigger: **Options → Add Field → Response Mode → Using Response Nodes** |
| Extra: el widget no aparece o no responde | Que hayas pegado la Chat URL con comillas, que el flujo esté **Published** y que tengas internet |
