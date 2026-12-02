---
id: automatizacion-comida-rapida
title: "Pedidos de comida rápida: catálogo, carrito y bucle"
sidebar_position: 5
description: Ejemplo de automatización para un restaurante de comida rápida con catálogo, carrito nativo, cantidades, total y bucle hasta pagar.
---

# Pedidos de comida rápida: catálogo, carrito y bucle

Esta guía arma el flujo típico de un restaurante pequeño de comida rápida:

1. El cliente escribe `menú` o `pedido`.
2. Recibe una **lista con secciones**: hot dogs, hamburguesas, acompañamientos y bebidas.
3. Toca un producto, por ejemplo **Hot dog especial**.
4. La automatización lo agrega al **carrito nativo** y pregunta **cuántas unidades** quiere.
5. Suma la cantidad y le pregunta si quiere **agregar algo más**.
6. Si dice que sí, vuelve a mostrar el menú. Si elige otro producto, se repite el ciclo.
7. El carrito conserva todos los productos y calcula el **total**.
8. Cuando el cliente toca **No, pagar**, se muestra el resumen, se elige el método de pago y se cierra el pedido.

El carrito vive en Urbox, asociado a la conversación. No necesitas un punto de venta ni webhooks: los pasos **Agregar al carrito**, **Mostrar carrito**, **Vaciar carrito** y **Cerrar carrito** hacen el trabajo.

:::tip Vocabulario
En Urbox un “artículo” puede ser un producto, un servicio o un combo. El catálogo y el carrito son genéricos: sirven igual para comida, ferretería, cosméticos o cualquier negocio que venda varios ítems.
:::

## 1. Cómo se arma el bucle

El ejemplo usa cinco automatizaciones:

```text
Cliente escribe «menú» o «pedido»
        │
        ▼
A. Menú inicial (palabra clave)
   Envía lista con secciones
        │
        ├── Toca un producto ──────► B. Agregar producto
        │                              ├─ Agrega el artículo al carrito
        │                              ├─ Pregunta cantidad
        │                              ├─ Suma la cantidad
        │                              ├─ Muestra el total
        │                              └─ ¿Quieres agregar algo más?
        │                                   ├─ Sí, ver menú ──► C. Mostrar menú
        │                                   │                     │
        │                                   │                     └── Toca producto ──► B otra vez
        │                                   └─ No, pagar ─────► D. Pago
        │
        └── Toca «Hablar con asesor» ─► E. Asesor
```

La pieza que hace que el ciclo funcione es el botón **Sí, ver menú**: no debe tener activada la opción **Esperar respuesta**, para que el toque dispare la automatización **C. Mostrar menú**. Esa automatización vuelve a enviar la lista y, al tocar otro producto, se ejecuta de nuevo **B. Agregar producto**.

:::warning El error más común
Si activas **Esperar respuesta antes de continuar** en el menú o en el botón **Sí, ver menú**, la misma ejecución se queda esperando y el toque **no dispara** la siguiente automatización. Para este patrón de bucle, esos pasos deben enviarse **sin esperar respuesta**.
:::

## 2. Prepara el catálogo

Ve a **Configuración → Catálogo** y crea cada producto con:

- **Nombre:** el texto que verá el cliente, por ejemplo `Hot dog especial`.
- **Categoría:** `Hot dogs`, `Hamburguesas`, `Acompañamientos`, `Bebidas`.
- **Precio:** el valor unitario. El carrito lo congela al agregarlo.
- **SKU o código:** opcional, pero muy útil para menús.
- **Activo:** encendido.

### Cómo relacionar el menú con el catálogo

El paso **Agregar al carrito** acepta dos formas de identificar el artículo:

1. **Elegir el artículo en el paso.** Úsalo cuando una automatización procesa un solo producto.
2. **Usar el id de la respuesta.** Si dejas el artículo vacío, el paso toma el id del botón o de la fila de lista que tocó el cliente. Ese id se busca en el catálogo por **SKU**, y si no coincide, por `metadata.menu_id` o `metadata.reply_id`.

Para este ejemplo usaremos la segunda forma: el **SKU** de cada artículo del catálogo será exactamente el mismo id de su fila en el menú.

| Producto | SKU / id de fila | Precio |
|---|---|---:|
| Hot dog sencillo | `hot_dog_sencillo` | 8.000 |
| Hot dog especial | `hot_dog_especial` | 11.000 |
| Hot dog ranchero | `hot_dog_ranchero` | 12.000 |
| Hamburguesa clásica | `hamburguesa_clasica` | 15.000 |
| Hamburguesa doble | `hamburguesa_doble` | 19.000 |
| Papas a la francesa | `papas` | 5.000 |
| Aros de cebolla | `aros` | 5.500 |
| Gaseosa | `gaseosa` | 3.500 |
| Agua | `agua` | 2.500 |

También puedes crear las filas del menú con el **UUID** del artículo como id; el paso lo reconoce directamente. Los SKU cortos son más fáciles de mantener.

## 3. Antes de empezar

Ten a mano:

- [ ] Tu **WhatsApp Business** conectado.
- [ ] El **catálogo** cargado en **Configuración → Catálogo**.
- [ ] Un **embudo** con la etapa `Pedidos nuevos`.
- [ ] Las etiquetas `pedido_confirmado` y `carrito_abandonado`.
- [ ] Una **plantilla aprobada** llamada `pedido_confirmado` (opcional, para el cierre).

## 4. Automatización A: Menú inicial

### Disparador

Crea una automatización llamada `A. Menú inicial`.

- **Tipo de disparador:** Palabra clave.
- **Palabras clave:**

```text
menu, menú, pedido, pedir, ordenar, comida, hamburguesa, hot dog
```

- **Tipo de coincidencia:** Contiene.

### Pasos

#### Paso 1. Bienvenida

**Enviar mensaje**:

```text
¡Hola, {{ contact.name }}! 👋 Bienvenido a La Esquina Rápida.
Este es nuestro menú. Toca un producto para agregarlo a tu pedido.
```

#### Paso 2. Foto del menú (opcional)

**Enviar imagen, video o archivo**:

- **Tipo de archivo:** Imagen.
- **Archivo:** una foto del menú o una URL pública.
- **Texto debajo del archivo:** `Menú de La Esquina Rápida`.

#### Paso 3. Menú con secciones

**Enviar lista**:

- **Cuerpo:** `Elige un producto. Puedes agregar varios antes de pagar.`
- **Título de la sección 1:** `Hot dogs`
- **Título de la sección 2:** `Hamburguesas`
- **Título de la sección 3:** `Acompañamientos`
- **Título de la sección 4:** `Bebidas`
- **Título de la sección 5:** `Ayuda`
- **Esperar respuesta antes de continuar:** **desactivado**.

| Sección | Título de la fila | ID interno (= SKU) |
|---|---|---|
| Hot dogs | Hot dog sencillo | `hot_dog_sencillo` |
| Hot dogs | Hot dog especial | `hot_dog_especial` |
| Hot dogs | Hot dog ranchero | `hot_dog_ranchero` |
| Hamburguesas | Hamburguesa clásica | `hamburguesa_clasica` |
| Hamburguesas | Hamburguesa doble | `hamburguesa_doble` |
| Acompañamientos | Papas a la francesa | `papas` |
| Acompañamientos | Aros de cebolla | `aros` |
| Bebidas | Gaseosa | `gaseosa` |
| Bebidas | Agua | `agua` |
| Ayuda | Hablar con asesor | `asesor` |

Son **10 filas en total**, el máximo de una lista de WhatsApp. Si tienes más productos, agrúpalos en categorías o usa una lista por categoría.

Después de enviar la lista, la automatización termina. No agregues más pasos: el toque del cliente lo procesan las automatizaciones B y E.

## 5. Automatización B: Agregar un producto

Esta automatización se ejecuta **cada vez que el cliente toca un producto**. Agrega el artículo, pregunta la cantidad y ofrece agregar algo más.

### Disparador

Crea una automatización llamada `B. Agregar producto`.

- **Tipo de disparador:** Respuesta de botón / lista.
- **IDs de respuesta:**

```text
hot_dog_sencillo, hot_dog_especial, hot_dog_ranchero, hamburguesa_clasica, hamburguesa_doble, papas, aros, gaseosa, agua
```

No incluyas `asesor` aquí: ese ID lo maneja la automatización E.

### Paso 1. Agregar el artículo al carrito

**Agregar al carrito**:

- **Artículo del catálogo:** déjalo vacío para usar el id de la respuesta.
- **Cantidad:** `1`.
- **Cómo aplicar la cantidad:** Sumar.
- **Guardar total en variable:** `total`.

El paso busca el artículo por el id que tocó el cliente (en este ejemplo, su SKU), lo agrega al carrito y actualiza el total. La cantidad `1` es provisional: sirve para reservar la línea y congelar el precio mientras preguntas cuántas unidades quiere.

### Paso 2. Preguntar la cantidad

**Capturar respuesta**:

- **Mensaje de la pregunta:** `¿Cuántas unidades de {{ message.text }} quieres?`
- **Guardar la respuesta como:** `cantidad`.

El cliente responde `2` y la automatización guarda `2` en `{{ vars.cantidad }}`.

:::tip Por qué el producto no se pierde
El carrito ya guarda el artículo antes de preguntar la cantidad. Aunque `{{ message.text }}` cambie cuando el cliente responde `2`, el carrito conserva el producto y su precio. Después solo hay que ajustar la cantidad.
:::

### Paso 3. Sumar la cantidad

**Agregar al carrito** otra vez, con la misma configuración del paso 1, pero:

- **Artículo del catálogo:** vacío (reutiliza el artículo que ya se guardó).
- **Cantidad:** `{{ vars.cantidad }}`.
- **Cómo aplicar la cantidad:** Reemplazar.

Este segundo paso **reemplaza** la cantidad provisional por la respuesta del cliente, sin duplicar unidades. El total se recalcula solo.

:::info

El paso **Agregar al carrito** recuerda internamente el artículo de la primera vez, por lo que el segundo paso apunta al mismo producto aunque el cliente ya haya escrito la cantidad.

:::

### Paso 4. Mostrar el carrito

**Mostrar carrito**:

- **Texto inicial:** `Esto es lo que llevas:`
- **Texto final:** `¿Quieres agregar algo más?`
- **Texto si está vacío:** `Tu carrito está vacío.`
- **Mostrar precios por línea:** activado.

El mensaje sale con las líneas, la cantidad, el subtotal por línea y el total:

```text
Esto es lo que llevas:

• 2 × Hot dog especial — $22.000
• 1 × Gaseosa — $3.500

Total: $25.500

¿Quieres agregar algo más?
```

### Paso 5. Preguntar si quiere agregar algo más

**Enviar botones**:

- **Cuerpo:** `¿Quieres agregar algo más?`
- **Botones:**

| Texto del botón | ID interno |
|---|---|
| Sí, ver menú | `ver_menu` |
| No, pagar | `ir_pagar` |

- **Esperar respuesta antes de continuar:** **desactivado**.

No agregues más pasos. Cuando el cliente toca:

- **Sí, ver menú** → se ejecuta la automatización **C. Mostrar menú**.
- **No, pagar** → se ejecuta la automatización **D. Pago**.

## 6. Automatización C: Mostrar el menú otra vez

Esta es la automatización que hace el bucle.

### Disparador

Crea una automatización llamada `C. Mostrar menú`.

- **Tipo de disparador:** Respuesta de botón / lista.
- **IDs de respuesta:**

```text
ver_menu
```

### Pasos

**Enviar lista** con exactamente el mismo menú de la automatización A:

- mismas secciones;
- mismas filas;
- mismos IDs internos;
- **Esperar respuesta antes de continuar:** **desactivado**.

Cuando el cliente toca un producto, se vuelve a ejecutar **B. Agregar producto**. Cuando toca **Hablar con asesor**, se ejecuta **E. Asesor**.

:::tip Evita mantener dos menús a mano
Crea la automatización C **clonando** la A y cambiando solo el disparador. Si agregas o cambias un producto, actualiza las dos listas. También puedes dejar una nota en el nombre, por ejemplo `C. Mostrar menú (duplicar cambios en A)`.
:::

## 7. Automatización D: Pago y cierre

### Disparador

Crea una automatización llamada `D. Pago`.

- **Tipo de disparador:** Respuesta de botón / lista.
- **IDs de respuesta:**

```text
ir_pagar
```

### Pasos

#### Paso 1. Mostrar el resumen final

**Mostrar carrito**:

- **Texto inicial:** `Este es tu pedido:`
- **Texto final:** `Total a pagar: {{ cart.total_formatted }}`
- **Texto si está vacío:** `No hay productos en tu pedido.`

El resumen usa el total real del carrito, no un valor escrito a mano. Si el cliente agregó o quitó productos, el total siempre coincide.

#### Paso 2. Elegir el método de pago

**Enviar botones**:

- **Cuerpo:** `¿Cómo vas a pagar?`
- **Botones:**

| Texto del botón | ID interno |
|---|---|
| Efectivo | `efectivo` |
| Tarjeta | `tarjeta` |
| Transferencia | `transferencia` |

- **Esperar respuesta antes de continuar:** activado.

#### Paso 3. Validar transferencias

**Condición (Si/Si no)**:

- **Sujeto:** Contenido del mensaje.
- **Valor:** `transferencia`.

En la columna **Sí**, agrega **Esperar aprobación humana**:

- **Título de la aprobación:** `Validar transferencia de {{ contact.name }} por {{ cart.total_formatted }}`.
- **Instrucciones para quien revisa:** `Verifica el comprobante antes de cerrar el pedido.`
- **Enviar la aprobación a:** el compañero o equipo de caja.

La columna **No** puede quedar vacía. Al aprobar, el flujo continúa con el paso siguiente. Al rechazar, el proceso termina y la conversación vuelve a la IA.

#### Paso 4. Cerrar el carrito

**Cerrar carrito**:

- **Crear un negocio con el total:** activado.
- **Título del negocio:** `Pedido – {{ contact.name }}`.
- **Pipeline:** `Ventas`.
- **Etapa:** `Pedidos nuevos`.
- **Cerrar la conversación al finalizar:** desactivado (primero envía la confirmación).

Al cerrar, el carrito queda como `completado` y se crea un negocio con el **total real**. El carrito deja de estar abierto, así que el próximo pedido del mismo cliente empieza limpio.

#### Paso 5. Marcar el pedido

1. **Agregar etiqueta:** `pedido_confirmado`.
2. **Quitar etiqueta:** `carrito_abandonado`.

#### Paso 6. Enviar la confirmación

**Enviar plantilla**:

- **Plantilla:** `pedido_confirmado`.
- **Idioma:** `es`.
- **Variables:**

| Variable | Valor |
|---|---|
| `1` | `{{ contact.name }}` |
| `2` | `{{ cart.total_formatted }}` |

#### Paso 7. Enviar el estado

**Enviar mensaje**:

```text
Tu pedido por {{ cart.total_formatted }} ya está en cocina 🍔.
Te avisamos cuando esté listo para recoger o enviar.
```

#### Paso 8. Asignar la conversación

**Asignar conversación**:

- **Modo:** Rotativo o Agente específico.

### Opcional: programar la recogida con la agenda

Si el restaurante acepta pedidos para una hora específica, agrega esta rama **antes de cerrar el carrito**:

1. **Enviar botones**:
   - Cuerpo: `¿Cuándo quieres recoger tu pedido?`
   - Botones: `Ahora` (`ahora`) y `Programar` (`programar`).
   - **Esperar respuesta:** activado.

2. **Condición (Si/Si no)**:
   - Sujeto: Contenido del mensaje.
   - Valor: `programar`.

3. En la columna **Sí**:
   - **Capturar respuesta**: `¿Para qué fecha? Escribe AAAA-MM-DD.` → `fecha_recogida`.
   - **Capturar respuesta**: `¿A qué hora empieza? Escribe HH:MM.` → `hora_recogida`.
   - **Verificar disponibilidad**: fecha `{{ vars.fecha_recogida }}`, duración `15`, recurso `Cocina` (o el recurso que corresponda), guardar en `slots_recogida`.
   - **Crear evento de calendario**: título `Recogida – {{ contact.name }}`, inicio `{{ vars.fecha_recogida }}T{{ vars.hora_recogida }}:00`, fin `{{ vars.fecha_recogida }}T{{ vars.hora_recogida }}:00` más la duración, recurso `Cocina`.
   - **Enviar mensaje**: confirma la fecha y la hora.

4. En la columna **No**:
   - **Enviar mensaje**: `Tu pedido estará listo en aproximadamente 20 minutos.`

## 8. Automatización E: Hablar con un asesor

### Disparador

Crea una automatización llamada `E. Asesor`.

- **Tipo de disparador:** Respuesta de botón / lista.
- **IDs de respuesta:**

```text
asesor
```

### Paso

**Devolver a la IA**:

- **Nota para la IA:** `El cliente pidió hablar con una persona. Retoma la conversación y ayúdalo con su pedido.`

Si no tienes agente de IA, cambia este paso por **Asignar conversación** con el modo **Agente específico** o **Rotativo**.

## 9. Resumen de las cinco automatizaciones

| Automatización | Disparador | Función |
|---|---|---|
| **A. Menú inicial** | Palabra clave | Envía la bienvenida y el menú con secciones. |
| **B. Agregar producto** | Respuesta de botón / lista con los IDs de los productos | Agrega el artículo, pregunta cantidad y suma al carrito. |
| **C. Mostrar menú** | Respuesta de botón / lista `ver_menu` | Vuelve a mostrar el menú para agregar otro producto. |
| **D. Pago** | Respuesta de botón / lista `ir_pagar` | Muestra el total, pide el método de pago y cierra el carrito. |
| **E. Asesor** | Respuesta de botón / lista `asesor` | Deriva a una persona o devuelve el control a la IA. |

## 10. Variables del carrito

Puedes usar estas variables en cualquier mensaje, condición o plantilla:

| Variable | Qué muestra |
|---|---|
| `{{ cart.total }}` | Total numérico, por ejemplo `25500`. |
| `{{ cart.total_formatted }}` | Total con moneda, por ejemplo `$25.500`. |
| `{{ cart.currency }}` | Código de moneda, por ejemplo `COP`. |
| `{{ cart.item_count }}` | Cantidad total de unidades. |
| `{{ cart.summary }}` | Resumen completo con líneas y total. |
| `{{ reply.id }}` | Id del botón o fila de lista que tocó el cliente. |

El carrito es **uno por conversación**. Si el cliente vuelve a escribir más tarde, el carrito abierto sigue ahí hasta que se cierre o se vacíe.

## 11. Cobertura de pasos de automatización

Este ejemplo cubre los pasos nuevos y los clásicos, repartidos entre las cinco automatizaciones. La foto del menú y la agenda son opcionales:

| Paso | Dónde se usa |
|---|---|
| **Enviar mensaje** | Bienvenida, cierre del pedido, confirmaciones. |
| **Enviar imagen, video o archivo** | Foto del menú antes de la lista (opcional). |
| **Enviar botones** | Agregar más, método de pago y recogida. |
| **Enviar lista** | Menú con secciones en A y C. |
| **Enviar plantilla** | Confirmación del pedido en D. |
| **Capturar respuesta** | Cantidad del producto y datos de recogida. |
| **Esperar aprobación humana** | Validar transferencias. |
| **Devolver a la IA** | Automatización E. |
| **Agregar etiqueta** | `pedido_confirmado`. |
| **Quitar etiqueta** | `carrito_abandonado`. |
| **Asignar conversación** | Enviar el pedido al equipo. |
| **Crear negocio** | Registrar el pedido en el embudo. |
| **Condición (Si/Si no)** | Transferencia, programación de recogida y ramas del menú. |
| **Agregar al carrito** | Producto y cantidad en B. |
| **Mostrar carrito** | Resumen con total en B y D. |
| **Cerrar carrito** | Confirmar el pedido y crear el negocio en D. |
| **Crear evento de calendario** | Rama opcional de recogida programada. |
| **Verificar disponibilidad** | Rama opcional de recogida programada. |

## 12. Límites y buenas prácticas

- **Una lista admite 10 filas** en total entre todas las secciones. El título de cada fila admite 24 caracteres.
- **Los botones admiten 3 opciones** y 20 caracteres por texto.
- **Los IDs de las filas deben coincidir** con el SKU del artículo o con su UUID. Si cambias uno sin el otro, el producto deja de agregarse.
- **No actives “Esperar respuesta”** en el menú ni en el botón **Sí, ver menú**; si lo haces, se rompe el bucle.
- **Sí puedes activar “Esperar respuesta”** en el menú de pago: ahí quieres que la misma ejecución reciba el método de pago.
- **El precio se congela al agregar**. Si cambias el precio en el catálogo, los carritos ya abiertos conservan el precio anterior.
- **Un carrito abierto por conversación**. Cerrar el carrito libera el siguiente pedido.
- **Prueba el bucle completo**: producto → cantidad → sí → otro producto → cantidad → no → pago.
- **Revisa los registros** en **Automatizaciones → Ver registros** para ver qué automatización se ejecutó en cada toque.

## 13. Problemas comunes

| Problema | Causa probable | Solución |
|---|---|---|
| El cliente toca un producto y no pasa nada | El ID de la fila no coincide con el ID del disparador de B, o B está apagada | Revisa los IDs y activa la automatización. |
| El producto no se agrega al carrito | El SKU no coincide con el id de la fila y el artículo no está activo | Revisa el SKU en **Catálogo** y que el artículo esté activo. |
| La cantidad sale mal o se duplica | El segundo **Agregar al carrito** está en modo “Sumar” o no usa `{{ vars.cantidad }}` | Ponlo en modo **Reemplazar** y revisa que **Capturar respuesta** guarde en `cantidad`. |
| El botón «Sí, ver menú» no vuelve a mostrar el menú | El botón tiene **Esperar respuesta** activado y consume el toque | Desactiva **Esperar respuesta** en ese paso. |
| El menú no aparece después de elegir «Sí» | La automatización C no existe, está apagada o su disparador no es `ver_menu` | Créala con el disparador **Respuesta de botón / lista** y el ID `ver_menu`. |
| El cliente puede pedir un producto pero no pagar | El botón «No, pagar» no tiene el ID `ir_pagar` o la automatización D no está activa | Revisa el ID y activa D. |
| El total no aparece en el mensaje | La automatización no tiene un carrito abierto o la variable está mal escrita | Usa `{{ cart.total_formatted }}` y verifica que el carrito tenga líneas. |
| La transferencia no se valida | La condición no detecta `transferencia` o la automatización no llega a ese paso | Revisa el texto del botón y el valor de la condición. |

## 14. Alternativas

### Si prefieres una sola automatización

Puedes hacer una sola automatización con **rondas fijas**: menú, cantidad, “¿algo más?”, y repetir el bloque 2 o 3 veces. Es más simple de mantener, pero el cliente solo puede agregar un número limitado de productos. El bucle encadenado de esta guía no tiene ese límite.

### Si quieres que la IA converse y arme el pedido

Puedes usar un agente de IA con el disparador **Solicitud del agente IA** y darle las herramientas `catalog_list`, `cart_add_item` y `cart_get`. La IA conversa, pregunta cantidades y arma el resumen; luego inicia una automatización para el pago y la confirmación. Es más flexible, pero depende de la calidad de la IA y de que esté bien entrenada con tu catálogo.

### Si necesitas agendas por recurso

Cada calendario importado puede marcarse como **recurso** en **Configuración → Recursos**: una persona, una sala, un equipo, una bahía o una sucursal. Cada recurso tiene su propia disponibilidad, así que dos recursos nunca se bloquean entre sí. Consulta el [ejemplo completo de pedidos para un restaurante](./automatizacion-pedidos-restaurante), que incluye agenda y otros pasos avanzados.
