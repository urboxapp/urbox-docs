---
id: catalogo-y-carrito
title: Catálogo y carrito
sidebar_position: 2
description: Cómo cargar artículos, precios y categorías, y cómo las automatizaciones arman un carrito por conversación con totales.
---

# Catálogo y carrito

El catálogo y el carrito son piezas genéricas: sirven para vender productos, servicios o combos en cualquier negocio. No están atados a un tipo de comercio.

- **Catálogo:** los artículos que puedes ofrecer, con nombre, categoría, precio y estado.
- **Carrito:** la selección de un cliente dentro de una conversación, con cantidades y total.
- **Pedido:** el carrito cerrado. Puede crear un negocio en el embudo con el total real.

## 1. Cargar el catálogo

Ve a **Configuración → Catálogo** y crea cada artículo:

| Campo | Para qué sirve |
|---|---|
| **Nombre** | Lo que ve el cliente y el equipo. |
| **Categoría** | Agrupa el menú o la lista de servicios. |
| **Precio** | Valor unitario. Se congela al agregarlo al carrito. |
| **Moneda** | Si se deja vacía, se usa la moneda de la cuenta. |
| **SKU o código** | Identificador corto; útil para menús y para relacionar filas de una lista. |
| **Activo** | Un artículo inactivo no se puede agregar, pero sigue en pedidos antiguos. |

Puedes desactivar un artículo sin borrarlo. Los carritos abiertos conservan el nombre y el precio que tenían al agregarlo.

## 2. Pasos de carrito

Las automatizaciones tienen cuatro pasos:

### Agregar al carrito

Agrega un artículo y recalcula el total.

- **Artículo del catálogo:** elige un artículo o déjalo vacío para usar el id del botón o fila de lista que tocó el cliente.
- **Cantidad:** un número o una variable, por ejemplo `{{ vars.cantidad }}`.
- **Cómo aplicar la cantidad:**
  - **Sumar:** agrega unidades a la línea existente.
  - **Reemplazar:** cambia la cantidad de la línea. Úsalo después de preguntar “¿cuántas unidades?”.
- **Guardar total en variable:** opcional; deja el total disponible como `{{ vars.<clave> }}`.

Si el mismo artículo se agrega dos veces, se fusiona en una sola línea.

### Mostrar carrito

Envía un resumen con las líneas, las cantidades, los precios por línea y el total.

- **Texto inicial** y **texto final:** opcionales.
- **Texto si está vacío:** qué decir cuando no hay artículos.
- **Mostrar precios por línea:** activado por defecto.

### Vaciar carrito

Elimina todas las líneas del carrito abierto. No requiere configuración.

### Cerrar carrito

Marca el carrito como completado.

- **Crear un negocio con el total:** crea un negocio en el embudo con el total real del carrito.
- **Título del negocio:** admite variables, por ejemplo `Pedido – {{ contact.name }}`.
- **Cerrar la conversación al finalizar:** opcional.

Un carrito cerrado deja de estar abierto: el próximo pedido del mismo cliente empieza limpio.

## 3. Variables disponibles

| Variable | Qué muestra |
|---|---|
| `{{ cart.total }}` | Total numérico, por ejemplo `25500`. |
| `{{ cart.total_formatted }}` | Total con moneda, por ejemplo `$25.500`. |
| `{{ cart.currency }}` | Código de moneda, por ejemplo `COP`. |
| `{{ cart.item_count }}` | Cantidad total de unidades. |
| `{{ cart.summary }}` | Resumen completo con líneas y total. |
| `{{ reply.id }}` | Id del botón o fila de lista que tocó el cliente. |

## 4. Cómo relacionar un menú con el carrito

Un paso **Agregar al carrito** sin artículo usa el id de la respuesta. Ese id se busca en el catálogo así:

1. Si es un UUID, se usa directamente.
2. Si no, se busca un artículo cuyo **SKU** coincida.
3. Si no, se busca `metadata.menu_id` o `metadata.reply_id`.

Por eso puedes poner en la fila de la lista un id corto como `hot_dog_especial` y usar el mismo valor como **SKU** del artículo.

## 5. Un carrito por conversación

- Solo puede haber **un carrito abierto por conversación**.
- El carrito se guarda en la base de datos, no en la memoria de una ejecución.
- Un carrito puede sobrevivir a varias automatizaciones y a una espera de respuesta.
- Al cerrarlo, queda como historial y no bloquea el siguiente pedido.

## 6. Ejemplo completo

Consulta [Pedidos de comida rápida: catálogo, carrito y bucle](./automatizacion-comida-rapida) para ver el flujo paso a paso, con menú por secciones, cantidades y total.
