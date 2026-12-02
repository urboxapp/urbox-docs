---
id: automatizacion-pedidos-restaurante
title: "Ejemplo completo: automatización de pedidos para un restaurante"
sidebar_position: 4
description: Ejemplo avanzado que usa todos los tipos de paso de una automatización para recibir pedidos y reservas de un restaurante por WhatsApp.
---

# Ejemplo completo: automatización de pedidos para un restaurante

Esta guía construye una automatización para un restaurante que:

- recibe un pedido a domicilio o para recoger;
- registra el pedido en el embudo y lo envía a la cocina o al punto de venta;
- gestiona el pago en efectivo, con tarjeta o por transferencia;
- permite reservar una mesa en el calendario;
- deriva a una persona o devuelve la conversación a la IA cuando hace falta.

Es un ejemplo **avanzado**: usa los **19 tipos de paso** disponibles en el constructor y explica los **9 tipos de disparador**. Puedes copiar la estructura y cambiar los textos, productos, etiquetas y datos por los de tu restaurante.

> **Antes de empezar:** una automatización envía mensajes reales de WhatsApp. Haz las pruebas con tu propio número y activa la automatización solo cuando todo funcione.

## 1. Escenario del restaurante

El restaurante se llama **La Cocina de Urbox** y atiende pedidos por WhatsApp. La conversación típica es:

```text
Cliente: hola, quiero hacer un pedido

Bot:    ¡Hola, Ana! 👋 Bienvenida a La Cocina de Urbox.
        Te comparto la carta actualizada.
        [Archivo: carta-la-cocina.pdf]

Bot:    ¿Qué deseas hacer?
        [Pedir] [Reservar mesa] [Hablar con asesor]

Cliente: (toca «Pedir»)

Bot:    ¿Cómo quieres recibir tu pedido?
        [A domicilio] [Recoger en el local]

Cliente: (toca «A domicilio»)

Bot:    Escribe tu pedido completo: platos, cantidades y notas.
Cliente: 2 pastas carbonara y una limonada

Bot:    ¿Cuál es la dirección de entrega?
Cliente: Calle 10 #20-30, apartamento 301

Bot:    ¿Cómo vas a pagar?
        [Efectivo] [Tarjeta] [Transferencia]

Cliente: (toca «Transferencia»)

Sistema: (espera la aprobación del equipo)

Bot:    ¡Pedido confirmado! 🍝 Te avisamos cuando salga del restaurante.
```

La automatización se organiza como un árbol de decisiones. La rama **Reservar mesa** usa los pasos de calendario; la rama **Pedir** usa los pasos de pedido, pago, embudo y webhook.

## 2. Antes de empezar

Ten a mano:

- [ ] Rol de **administrador, propietario o agente** con permiso para crear automatizaciones.
- [ ] Tu **WhatsApp Business** conectado.
- [ ] Un **embudo** con al menos una etapa, por ejemplo `Ventas → Pedidos nuevos`.
- [ ] Las etiquetas `pedido_confirmado`, `reserva`, `vip` y `carrito_abandonado`.
- [ ] Un **campo personalizado** del contacto llamado `direccion_entrega`.
- [ ] Una **plantilla aprobada** llamada `confirmacion_pedido`, con dos variables: `{{1}}` para el nombre y `{{2}}` para el detalle del pedido.
- [ ] La **carta en PDF** o una URL pública del menú.
- [ ] Un **calendario conectado** si vas a usar la rama de reservas.
- [ ] La URL pública de tu **punto de venta o cocina** para el webhook.
- [ ] Opcionalmente, un **agente de IA** si quieres usar el paso **Devolver a la IA**.

:::tip Etiquetas, campos y plantillas
Crea las etiquetas desde **Configuración → Campos y Etiquetas**, el campo personalizado desde la misma pantalla y la plantilla desde **Plantillas**. Si cambias un nombre, actualiza la automatización para que no falle.
:::

## 3. Mapa del flujo

Así queda el árbol completo:

```text
Disparador: Palabra clave
│
├─ 1. Enviar mensaje de bienvenida
├─ 2. Enviar imagen, video o archivo (carta PDF)
├─ 3. Enviar botones: Pedir / Reservar mesa / Hablar con asesor
├─ 4. Condición: ¿el mensaje contiene «asesor»?
│  ├─ Sí → Devolver a la IA
│  └─ No → 5. Condición: ¿el mensaje contiene «reservar»?
│     ├─ Sí → RAMA RESERVA
│     │  ├─ Capturar fecha
│     │  ├─ Capturar hora de inicio
│     │  ├─ Capturar hora de fin
│     │  ├─ Verificar disponibilidad
│     │  ├─ Crear evento de calendario
│     │  ├─ Agregar etiqueta «reserva»
│     │  ├─ Enviar mensaje de confirmación
│     │  └─ Cerrar conversación
│     └─ No → RAMA PEDIDO
│        ├─ Enviar lista: A domicilio / Recoger en el local
│        ├─ Capturar el pedido completo
│        ├─ Capturar la dirección
│        ├─ Actualizar campo «direccion_entrega»
│        ├─ Condición: ¿es horario de almuerzo?
│        │  └─ Sí → Enviar mensaje con el menú del día
│        ├─ Condición: ¿el contacto tiene la etiqueta «vip»?
│        │  └─ Sí → Enviar mensaje con postre de cortesía
│        ├─ Condición: ¿la empresa del contacto es «Empresa»?
│        │  └─ Sí → Enviar mensaje sobre factura corporativa
│        ├─ Enviar botones: Efectivo / Tarjeta / Transferencia
│        ├─ Condición: ¿el pago es «transferencia»?
│        │  └─ Sí → Esperar aprobación humana
│        ├─ Agregar etiqueta «pedido_confirmado»
│        ├─ Quitar etiqueta «carrito_abandonado»
│        ├─ Crear negocio en el embudo
│        ├─ Enviar webhook a cocina / punto de venta
│        ├─ Esperar 3 minutos
│        ├─ Enviar plantilla «confirmacion_pedido»
│        ├─ Enviar mensaje de estado
│        ├─ Asignar conversación
│        └─ Cerrar conversación
```

:::note Ramas anidadas
Una condición puede contener otra condición dentro de sus columnas **Sí** y **No**. En el constructor, abre la columna correspondiente y pulsa **Agregar paso** dentro de ella. Los pasos que están fuera de la condición se ejecutan después de la rama elegida.
:::

## 4. Crear la automatización paso a paso

### Paso 1. Abre el constructor y configura el disparador

1. Entra a **Automatizaciones** y pulsa **Crear automatización**.
2. Nombre: `Pedidos y reservas del restaurante`.
3. Descripción: `Recibe pedidos, gestiona pagos y reserva mesas`.
4. En la tarjeta **Disparador**, elige **Palabra clave**.
5. En **Palabras clave**, escribe:

```text
pedido, pedidos, pedir, ordenar, carta, menu, reservar
```

6. En **Tipo de coincidencia**, elige **Contiene** para que funcione con frases como «hola, quiero pedir».
7. Deja el interruptor **Activa** apagado hasta terminar las pruebas.

:::tip
Si usas una sola palabra muy corta, prueba **Palabra completa** en lugar de **Contiene**. Así `menu` no se activa dentro de otra palabra.
:::

### Paso 2. Bienvenida y carta

Agrega un paso **Enviar mensaje**:

- **Texto del mensaje:**

```text
¡Hola, {{ contact.name }}! 👋 Bienvenido a La Cocina de Urbox.
Te comparto la carta actualizada.
```

`{{ contact.name }}` se reemplaza por el nombre del contacto. Si el contacto no tiene nombre, el espacio queda vacío.

Después agrega un paso **Enviar imagen, video o archivo**:

- **Tipo de archivo:** Documento.
- **Archivo:** sube la carta en PDF o pega una URL pública.
- **Texto debajo del archivo:** `Carta La Cocina de Urbox`.
- **Nombre del archivo que ve el cliente:** `carta-la-cocina.pdf`.

Formatos admitidos:

- **Imagen:** PNG, JPG o WEBP.
- **Video:** MP4 o 3GP.
- **Documento:** PDF, Word, Excel, PowerPoint o texto plano.

### Paso 3. Menú principal con botones

Agrega un paso **Enviar botones**:

- **Cuerpo:** `¿Qué deseas hacer?`
- **Botones:**

| Texto del botón | ID interno |
|---|---|
| Pedir | `pedir` |
| Reservar mesa | `reservar` |
| Hablar con asesor | `asesor` |

- **Esperar respuesta antes de continuar:** activado.

WhatsApp permite **máximo 3 botones** y cada texto admite hasta **20 caracteres**. Con **Esperar respuesta**, la automatización se detiene hasta que el cliente toca un botón o responde, y los pasos siguientes leen esa respuesta en `{{ message.text }}`. La espera máxima es de **24 horas**.

### Paso 4. Derivar a la IA o a una persona

Agrega una **Condición (Si/Si no)**:

- **Sujeto:** Contenido del mensaje.
- **Valor:** `asesor`.

En la columna **Sí**, agrega el paso **Devolver a la IA**:

- **Nota para la IA (opcional):** `El cliente pidió hablar con un asesor. Retoma la conversación y ayúdalo con su pedido o reserva.`

En la columna **No**, agrega la siguiente condición. Esta condición es la que separa las reservas de los pedidos.

:::note
El paso **Devolver a la IA** solo tiene efecto si tienes un agente de IA atendiendo la conversación. Si prefieres atención humana, cambia ese paso por **Asignar conversación** con el modo **Agente específico**.
:::

### Paso 5. Separar reservas de pedidos

Dentro de la columna **No** del paso anterior, agrega otra **Condición**:

- **Sujeto:** Contenido del mensaje.
- **Valor:** `reservar`.

La columna **Sí** será la rama de reservas y la columna **No** será la rama de pedidos.

### Paso 6. Rama de reservas (calendario)

Dentro de la columna **Sí** de la condición anterior, agrega estos pasos en orden.

#### 6.1 Capturar la fecha

**Capturar respuesta**:

- **Mensaje de la pregunta:** `¿Para qué fecha quieres la reserva? Escribe la fecha como AAAA-MM-DD.`
- **Guardar la respuesta como:** `reserva_fecha`.

#### 6.2 Capturar la hora de inicio

**Capturar respuesta**:

- **Mensaje de la pregunta:** `¿A qué hora empieza la reserva? Escribe la hora como HH:MM.`
- **Guardar la respuesta como:** `reserva_inicio`.

#### 6.3 Capturar la hora de fin

**Capturar respuesta**:

- **Mensaje de la pregunta:** `¿A qué hora termina la reserva? Escribe la hora como HH:MM.`
- **Guardar la respuesta como:** `reserva_fin`.

Cada paso **Capturar respuesta** envía la pregunta y espera la respuesta del cliente hasta **24 horas**. El valor queda disponible como `{{ vars.reserva_fecha }}`, `{{ vars.reserva_inicio }}` y `{{ vars.reserva_fin }}`.

#### 6.4 Verificar disponibilidad

**Verificar disponibilidad**:

- **Fecha a consultar:** `{{ vars.reserva_fecha }}`.
- **Duración (min):** `90`.
- **Guardar slots en variable:** `mesas_disponibles`.

Este paso consulta el calendario conectado y guarda los horarios disponibles como JSON en `{{ vars.mesas_disponibles }}`. Puedes mostrarlos en un mensaje o usar una condición para decidir si hay mesa.

#### 6.5 Crear el evento de calendario

**Crear evento de calendario**:

- **Título del evento:** `Reserva – {{ contact.name }}`.
- **Descripción:** `Reserva creada por WhatsApp. Disponibilidad consultada: {{ vars.mesas_disponibles }}`.
- **Hora de inicio:** `{{ vars.reserva_fecha }}T{{ vars.reserva_inicio }}:00`.
- **Hora de fin:** `{{ vars.reserva_fecha }}T{{ vars.reserva_fin }}:00`.
- **Correo del asistente:** `{{ contact.email }}`.
- **Crear enlace de Google Meet:** desactivado.
- **Enviar actualizaciones al asistente:** desactivado.

#### 6.6 Marcar y confirmar la reserva

1. **Agregar etiqueta:** `reserva`.
2. **Enviar mensaje:**

```text
¡Reserva confirmada! 🥂 Te esperamos el {{ vars.reserva_fecha }}
de {{ vars.reserva_inicio }} a {{ vars.reserva_fin }}.
Si necesitas cambiarla, escríbenos por aquí.
```

3. **Cerrar conversación** para dejar la conversación cerrada al terminar.

### Paso 7. Rama de pedidos

Dentro de la columna **No** de la condición que separa reservas y pedidos, agrega los pasos de esta sección.

#### 7.1 Elegir entrega a domicilio o para recoger

**Enviar lista**:

- **Cuerpo:** `¿Cómo quieres recibir tu pedido?`
- **Título de la sección:** `Tipo de entrega`
- **Filas:**

| Título de la fila | ID interno |
|---|---|
| A domicilio | `domicilio` |
| Recoger en el local | `recoger` |

- **Esperar respuesta antes de continuar:** activado.

Las listas admiten hasta **10 filas** en total. El título de cada fila admite hasta **24 caracteres**.

#### 7.2 Capturar el pedido completo

**Capturar respuesta**:

- **Mensaje de la pregunta:** `Escribe tu pedido completo: platos, cantidades y notas.`
- **Guardar la respuesta como:** `pedido`.

Ejemplo de respuesta del cliente: `2 pastas carbonara, una limonada y una ensalada sin cebolla`.

#### 7.3 Capturar la dirección

**Capturar respuesta**:

- **Mensaje de la pregunta:** `¿Cuál es la dirección de entrega? Si vas a recoger, escribe RECOGER.`
- **Guardar la respuesta como:** `direccion`.

#### 7.4 Guardar la dirección en el contacto

**Actualizar campo del contacto**:

- **Campo:** `direccion_entrega` (campo personalizado).
- **Valor:** `{{ vars.direccion }}`.

Así la dirección queda guardada para próximos pedidos y para el equipo de despacho.

#### 7.5 Aplicar el menú del día

**Condición (Si/Si no)**:

- **Sujeto:** Hora del día.
- **Operando:** `12:00-15:00`.
- **Zona horaria:** la de tu restaurante, por ejemplo `America/Bogota`.

En la columna **Sí**, agrega un **Enviar mensaje**:

```text
Estás pidiendo en horario de almuerzo 🍲.
Recuerda que el menú del día incluye sopa, plato fuerte y bebida.
```

La columna **No** puede quedar vacía.

#### 7.6 Reconocer clientes VIP

**Condición (Si/Si no)**:

- **Sujeto:** Presencia de etiqueta.
- **Operando:** `vip`.

En la columna **Sí**, agrega un **Enviar mensaje**:

```text
Como cliente VIP, tu postre va por cortesía 🍰.
¡Gracias por pedir con nosotros!
```

#### 7.7 Factura corporativa

**Condición (Si/Si no)**:

- **Sujeto:** Campo del contacto.
- **Operando:** `company`.
- **Valor:** `Empresa`.

En la columna **Sí**, agrega un **Enviar mensaje**:

```text
Registramos tu pedido como consumo corporativo.
Enviaremos la factura a nombre de la empresa.
```

Este ejemplo usa el campo integrado **Empresa**. Si tu restaurante factura a empresas, puedes crear un campo personalizado y usarlo en tus mensajes.

#### 7.8 Elegir el método de pago

**Enviar botones**:

- **Cuerpo:** `¿Cómo vas a pagar?`
- **Botones:**

| Texto del botón | ID interno |
|---|---|
| Efectivo | `efectivo` |
| Tarjeta | `tarjeta` |
| Transferencia | `transferencia` |

- **Esperar respuesta antes de continuar:** activado.

#### 7.9 Validar transferencias

**Condición (Si/Si no)**:

- **Sujeto:** Contenido del mensaje.
- **Valor:** `transferencia`.

En la columna **Sí**, agrega **Esperar aprobación humana**:

- **Título de la aprobación:** `Validar transferencia de {{ contact.name }}`.
- **Instrucciones para quien revisa:** `Verifica el comprobante de pago antes de aprobar el pedido. Pedido: {{ vars.pedido }}.`
- **Enviar la aprobación a:** el compañero o equipo de caja.

La automatización se detiene y aparece un aviso en la conversación del inbox con los botones **Aprobar** y **Rechazar**:

- **Aprobar** continúa con los pasos siguientes.
- **Rechazar** termina el proceso y devuelve la conversación a la IA.

La columna **No** puede quedar vacía: los pagos en efectivo o con tarjeta siguen de largo.

#### 7.10 Marcar el pedido como confirmado

1. **Agregar etiqueta:** `pedido_confirmado`.
2. **Quitar etiqueta:** `carrito_abandonado`.

Usar **Quitar etiqueta** evita que el cliente siga apareciendo en una campaña de recuperación de carritos abandonados.

#### 7.11 Registrar el pedido en el embudo

**Crear negocio**:

- **Pipeline:** `Ventas`.
- **Etapa:** `Pedidos nuevos`.
- **Título:** `Pedido – {{ contact.name }}: {{ vars.pedido }}`.
- **Valor:** `0` si el precio se confirma en caja. También puedes dejar un valor fijo.

#### 7.12 Enviar el pedido a cocina o al punto de venta

**Enviar webhook**:

- **URL:** la URL pública de tu sistema, por ejemplo `https://pos.mirestaurante.com/api/pedidos`.
- **Encabezados:**

```json
{
  "Authorization": "Bearer TU_TOKEN",
  "Content-Type": "application/json"
}
```

- **Plantilla del cuerpo:**

```json
{
  "cliente": "{{ contact.name }}",
  "telefono": "{{ contact.phone }}",
  "pedido": "{{ vars.pedido }}",
  "direccion": "{{ vars.direccion }}",
  "pago": "{{ message.text }}",
  "origen": "whatsapp"
}
```

`{{ message.text }}` en este punto contiene el método de pago elegido, porque el último paso interactivo fue el menú de pago.

:::warning
La URL del webhook debe ser **pública** y no puede apuntar a una dirección privada, localhost ni a tu red interna. Urbox rechaza esas direcciones por seguridad. El webhook espera una respuesta exitosa en menos de 10 segundos.
:::

#### 7.13 Esperar mientras la cocina confirma

**Esperar**:

- **Cantidad:** `3`.
- **Unidad:** Minutos.

La automatización se pausa y un proceso programado la reanuda cuando se cumple el tiempo. Las unidades disponibles son **minutos**, **horas** y **días**.

#### 7.14 Enviar la plantilla de confirmación

**Enviar plantilla**:

- **Plantilla:** `confirmacion_pedido`.
- **Idioma:** `es`.
- **Variables:**

| Variable | Valor |
|---|---|
| `1` | `{{ contact.name }}` |
| `2` | `{{ vars.pedido }}` |

La plantilla debe estar aprobada por Meta. Las variables posicionales se envían en orden numérico.

#### 7.15 Enviar el estado del pedido

**Enviar mensaje**:

```text
Tu pedido ya está en cocina 👨‍🍳.
Te avisaremos cuando salga para entrega.
```

#### 7.16 Asignar la conversación

**Asignar conversación**:

- **Modo:** `Rotativo` para repartir entre el equipo, o `Agente específico` para enviarla siempre a la persona de despacho.

Si eliges **Agente específico**, selecciona el agente en el campo **Agente**.

#### 7.17 Cerrar la conversación

**Cerrar conversación**.

El paso no necesita configuración: cambia el estado de la conversación a «cerrada». Si el cliente vuelve a escribir, la conversación se reabre y puede iniciar otra automatización.

## 5. Cobertura: todos los pasos usados

| # | Paso | Dónde se usa en este ejemplo |
|---|---|---|
| 1 | Enviar mensaje | Bienvenida, menú del día, estado del pedido y confirmación de reserva. |
| 2 | Enviar imagen, video o archivo | Carta en PDF al inicio. |
| 3 | Enviar botones | Menú principal y método de pago. |
| 4 | Enviar lista | Elección entre domicilio y recoger en el local. |
| 5 | Enviar plantilla | Confirmación del pedido con `confirmacion_pedido`. |
| 6 | Capturar respuesta | Pedido, dirección, fecha y horas de la reserva. |
| 7 | Esperar aprobación humana | Validación de transferencias. |
| 8 | Devolver a la IA | Cuando el cliente pide hablar con un asesor. |
| 9 | Agregar etiqueta | `pedido_confirmado` y `reserva`. |
| 10 | Quitar etiqueta | `carrito_abandonado` al confirmar el pedido. |
| 11 | Asignar conversación | Enviar el pedido al equipo de despacho. |
| 12 | Actualizar campo del contacto | Guardar `direccion_entrega`. |
| 13 | Crear negocio | Registrar el pedido en el embudo. |
| 14 | Esperar | Pausa de 3 minutos mientras cocina confirma. |
| 15 | Condición (Si/Si no) | Asesor, reserva, horario, VIP, empresa y transferencia. |
| 16 | Enviar webhook | Enviar el pedido al punto de venta o a cocina. |
| 17 | Cerrar conversación | Al terminar la reserva o el pedido. |
| 18 | Crear evento de calendario | Reserva de mesa. |
| 19 | Verificar disponibilidad | Consulta de mesas antes de crear la reserva. |

### Todos los sujetos de condición

El ejemplo usa los cuatro sujetos disponibles:

| Sujeto | Para qué sirve | Ejemplo del restaurante |
|---|---|---|
| **Contenido del mensaje** | Compara la última respuesta del cliente. | Detectar `asesor`, `reservar` o `transferencia`. |
| **Presencia de etiqueta** | Comprueba si el contacto tiene una etiqueta. | Cliente `vip` recibe postre de cortesía. |
| **Campo del contacto** | Compara un campo integrado del contacto. | Empresa igual a `Empresa` para factura corporativa. |
| **Hora del día** | Comprueba una franja horaria. | Menú del día entre `12:00` y `15:00`. |

## 6. Todos los disparadores y cómo usarlos en un restaurante

Cada automatización tiene **un solo disparador**. Para usar varios, crea automatizaciones separadas y encadénalas. Estos son los 9 tipos disponibles:

| Disparador | Cuándo usarlo en un restaurante | Configuración clave |
|---|---|---|
| **Nuevo mensaje recibido** | Responder fuera de horario o avisar que el pedido se recibió. | No requiere configuración. Puedes combinarlo con una condición **Hora del día**. |
| **Primer mensaje del contacto** | Dar la bienvenida a clientes nuevos y enviar la carta. | No requiere configuración. Funciona también con contactos agregados o importados. |
| **Palabra clave** | Automatización principal de pedidos. | Lista de palabras y **Tipo de coincidencia**: `Contiene`, `Palabra completa` o `Exacta`. |
| **Respuesta de botón / lista** | Encadenar menús entre automatizaciones, por ejemplo el menú de postres después del plato fuerte. | **IDs de respuesta** separados por comas, por ejemplo `postre_si, postre_no`. |
| **Solicitud del agente IA** | La IA conversa, reúne producto, cantidad y dirección, y luego entrega el control a la automatización. | Descripción de la intención y **Datos que la IA debe recopilar antes**. |
| **Nuevo contacto creado** | Etiquetar automáticamente a los clientes nuevos con `nuevo_cliente`. | No requiere configuración. |
| **Conversación asignada** | Avisar al cliente quién lo atenderá o notificar al equipo. | No requiere configuración. |
| **Etiqueta agregada** | Cuando se agrega la etiqueta `vip`, enviar un cupón o un saludo especial. | Selecciona la etiqueta que activa la automatización. |
| **Por horario** | Publicar el menú del día a las 11:00 o enviar un recordatorio recurrente. | **Programación** en formato cron, por ejemplo `0 11 * * 1-5`. |

### Ejemplos de configuración por disparador

**Palabra clave**

```text
Palabras clave: pedido, pedidos, pedir, ordenar, carta, menu, reservar
Tipo de coincidencia: Contiene
```

**Respuesta de botón / lista**

```text
IDs de respuesta: postre_si, postre_no, llamar_mesero
```

Usa exactamente los mismos IDs que definiste en un paso **Enviar botones** o **Enviar lista**.

**Solicitud del agente IA**

```text
¿Cuándo debe iniciar el agente IA esta automatización?
El cliente quiere hacer un pedido de comida para domicilio o para recoger.

Datos que la IA debe recopilar antes:
- Producto (texto, obligatorio)
- Cantidad (número, obligatorio)
- Dirección (texto, obligatorio para domicilio)
- Método de pago (opciones: efectivo, tarjeta, transferencia, obligatorio)
```

La IA pedirá esos datos conversando y solo iniciará la automatización cuando estén completos los obligatorios. Después podrás usar los valores con `{{ vars.producto }}`, `{{ vars.cantidad }}`, `{{ vars.direccion }}` y `{{ vars.metodo_pago }}`.

**Por horario**

```text
Programación: 0 11 * * 1-5
```

La expresión anterior se ejecuta de lunes a viernes a las 11:00. Revisa la zona horaria de tu cuenta para que coincida con la del restaurante.

## 7. Otras opciones que conviene conocer

### Tipos de coincidencia de palabra clave

| Opción | Comportamiento | Cuándo usarla |
|---|---|---|
| **Contiene** | El mensaje incluye la palabra en cualquier parte. | Frases naturales como «quiero pedir». |
| **Palabra completa** | Solo coincide si la palabra aparece completa. | Palabras cortas como `menu` o `pedir`. |
| **Exacta** | El mensaje debe ser idéntico a la palabra clave. | Respuestas muy controladas. |

### Pasos interactivos y espera de respuesta

- **Enviar botones:** hasta **3 botones**; cada texto admite **20 caracteres**.
- **Enviar lista:** hasta **10 filas** entre todas las secciones; cada título de fila admite **24 caracteres**.
- **Esperar respuesta antes de continuar:** solo aparece en **Enviar botones** y **Enviar lista**. Si no lo activas, la automatización no se detiene y los pasos siguientes no reciben la respuesta.
- **Capturar respuesta:** siempre espera la respuesta y la guarda en una variable.
- **Espera máxima:** **24 horas**. Si el cliente no responde, la ejecución se cierra y no continúa.

### Archivos

- **Imagen:** PNG, JPG o WEBP.
- **Video:** MP4 o 3GP.
- **Documento:** PDF, Word, Excel, PowerPoint o texto plano.
- **Tamaño máximo al subir desde Urbox:** 16 MB.
- **URL pública:** WhatsApp descarga el archivo desde la URL. Si pegas una URL manual, debe ser pública y no requerir inicio de sesión.

### Variables disponibles

| Variable | Contenido |
|---|---|
| `{{ message.text }}` | Última respuesta del cliente. |
| `{{ vars.nombre }}` | Valor capturado en un paso **Capturar respuesta**. |
| `{{ contact.name }}` | Nombre del contacto. |
| `{{ contact.phone }}` | Teléfono del contacto. |
| `{{ contact.email }}` | Correo del contacto. |
| `{{ contact.company }}` | Empresa del contacto. |

Los nombres de variables solo pueden tener letras, números y guiones bajos, y deben empezar por una letra o guion bajo. Ejemplos válidos: `pedido`, `direccion`, `reserva_fecha`. No uses espacios ni acentos.

### Asignación de conversaciones

- **Rotativo:** reparte la conversación entre los miembros del equipo.
- **Agente específico:** la envía siempre a la persona que elijas.

### Aprobaciones humanas

El paso **Esperar aprobación humana** es útil para validar transferencias, pedidos grandes, descuentos especiales o reservas para grupos. La persona revisora ve el título y las instrucciones en el inbox y decide con **Aprobar** o **Rechazar**.

## 8. Límites y buenas prácticas

- **Prueba con tu propio número** antes de activar la automatización.
- **No prometas precios ni stock** que no controlas. Deja que caja o cocina confirme el valor final.
- **Revisa las etiquetas:** si borras `pedido_confirmado`, `reserva`, `vip` o `carrito_abandonado`, los pasos de etiqueta fallarán.
- **Revisa el campo personalizado:** si borras `direccion_entrega`, el paso **Actualizar campo del contacto** fallará.
- **Mantén la plantilla aprobada:** si Meta rechaza o elimina `confirmacion_pedido`, el paso **Enviar plantilla** fallará.
- **Cuida el webhook:** debe ser público, responder rápido y aceptar el formato JSON que definiste.
- **Una respuesta a la vez:** `{{ message.text }}` contiene la última respuesta del cliente. Si el pedido necesita muchos datos, usa varios pasos **Capturar respuesta** o deja que la IA los recopile antes con el disparador **Solicitud del agente IA**.
- **No abuses de las esperas:** una espera de 3 minutos es razonable para cocina; una espera de días puede dejar al cliente sin respuesta.
- **Revisa los registros:** en **Automatizaciones → Ver registros** ves cada paso ejecutado y el error exacto del paso que falló.

## 9. Problemas comunes

| Problema | Causa probable | Solución |
|---|---|---|
| La automatización no se activa | El mensaje no coincide con las palabras clave o la automatización está apagada | Revisa las palabras clave, el tipo de coincidencia y el interruptor **Activa**. |
| El cliente elige una opción y la conversación no continúa | No activaste **Esperar respuesta antes de continuar** en el paso interactivo | Edita **Enviar botones** o **Enviar lista** y activa la casilla. |
| La reserva no se crea | El calendario no está conectado o la fecha no tiene el formato `AAAA-MM-DD` | Conecta el calendario y valida el formato de fecha con una prueba. |
| El evento de calendario falla | La hora no tiene el formato `HH:MM` o la fecha es inválida | Ajusta las preguntas para pedir los formatos correctos. |
| El pedido no llega a cocina | La URL del webhook es privada, está caída o devuelve un error | Usa una URL pública, revisa el token y prueba el endpoint por separado. |
| La plantilla no se envía | La plantilla no está aprobada o el idioma no coincide | Aprueba la plantilla en Meta y revisa el idioma configurado. |
| La aprobación de transferencia no aparece | La automatización no llegó a ese paso o el pago no contenía «transferencia» | Revisa el orden de los pasos y el valor de la condición. |
| El paso de etiqueta falla | La etiqueta fue eliminada | Vuelve a crear la etiqueta o elige otra en el paso. |
| El agente de IA y la automatización responden dos veces | La automatización se inició manualmente y la IA no se pausó | Revisa **Reanudar IA** en el inbox y usa **Devolver a la IA** solo cuando corresponda. |

## 10. Siguientes pasos

Cuando esta automatización funcione, puedes ampliarla:

- Crear una automatización con disparador **Etiqueta agregada** que envíe un cupón cuando se agregue `vip`.
- Crear una automatización con disparador **Respuesta de botón / lista** para ofrecer postres después del pedido.
- Crear una automatización con disparador **Por horario** que publique el menú del día cada mañana.
- Añadir un paso **Enviar webhook** adicional para avisar al repartidor cuando el pedido salga.
- Usar el disparador **Solicitud del agente IA** para que la IA converse con el cliente y recopile los datos antes de iniciar esta misma estructura.

Si prefieres empezar por algo más sencillo, consulta la guía [Crear una automatización para tomar pedidos](./automatizacion-tomar-pedido).

Si tu negocio es de comida rápida y necesitas un menú con secciones, carrito nativo, cantidades y un bucle hasta pagar, consulta [Pedidos de comida rápida: catálogo, carrito y bucle](./automatizacion-comida-rapida).
