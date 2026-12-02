---
id: intro
title: Documentación de Urbox
slug: /
sidebar_position: 1
description: Guías de uso y configuración de Urbox.
---

# Documentación de Urbox

Bienvenido a la documentación de **Urbox**, el CRM para WhatsApp.

Aquí encontrarás guías paso a paso pensadas para equipos de negocio: cómo conectar tu WhatsApp, configurar la IA, organizar conversaciones y sacar provecho de tus datos.

## Primeros pasos

- [Configuración de agentes IA](./guias/configuracion-agentes-ia) — cómo activar la IA, entrenarla con tu información y probarla antes de que responda a clientes.
- [Crear una automatización para tomar pedidos](./automatizacion-tomar-pedido) — ejemplo paso a paso de una automatización que recibe un pedido y lo registra en el embudo.
- [Catálogo y carrito](./catalogo-y-carrito) — cómo cargar artículos, precios y categorías, y cómo se arma un pedido con totales.
- [Agenda por recursos](./agenda-por-recursos) — cómo cada calendario se convierte en un recurso con disponibilidad propia.
- [Ejemplo completo de pedidos para un restaurante](./automatizacion-pedidos-restaurante) — automatización avanzada que usa muchos tipos de paso, con agenda, pagos, webhook y aprobaciones.
- [Pedidos de comida rápida: catálogo, carrito y bucle](./automatizacion-comida-rapida) — menú con secciones, carrito nativo, cantidades, total y repetición hasta que el cliente paga.

## Cómo está organizada

Cada guía es independiente y se puede leer en orden o consultar por tema. Si eres nuevo, empieza por la guía de configuración de agentes IA.

:::tip ¿Buscas algo concreto?
Usa el buscador de la barra superior o el menú lateral para ir directo a un tema.
:::

## Añadir nueva documentación

Las guías viven en el repositorio, en `docs-site/docs/`. Para publicar una nueva:

1. Crea un archivo Markdown con un título.
2. Sigue el formato de las guías existentes.
3. Abre un pull request. Al integrarse en `main`, el sitio se publica automáticamente.
