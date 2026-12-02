---
id: agenda-por-recursos
title: Agenda por recursos
sidebar_position: 6
description: Cómo convertir cada calendario en un recurso agendable y hacer que cada persona, sala o sucursal tenga su propia disponibilidad.
---

# Agenda por recursos

Un **recurso** es cualquier cosa que el negocio agenda de forma independiente: una persona, una sala, un equipo, una bahía de servicio o una sucursal.

En Urbox cada recurso es un **calendario importado** marcado como agendable. Así puedes tener varios recursos con calendarios distintos y disponibilidades separadas.

## 1. Configurar recursos

1. Conecta Google Calendar en **Configuración → Google Calendar**.
2. Importa o actualiza los calendarios.
3. Ve a **Configuración → Recursos**.
4. Activa **Agendable** en cada calendario que quieras usar.
5. Ajusta:
   - **Nombre visible:** cómo se muestra en el selector y en los mensajes.
   - **Grupo o área:** por ejemplo `Consulta general`, `Especialidades`, `Sucursal norte`.
   - **Orden:** para ordenar el selector.
   - **Servicios que atiende:** si no eliges ninguno, el recurso atiende todos.

Los recursos se usan en:

- el constructor de automatizaciones (pasos de calendario);
- los flujos;
- las herramientas del agente de IA;
- la API.

## 2. Disponibilidad separada

Cada recurso tiene su propio calendario. Las comprobaciones de disponibilidad y los bloqueos se hacen por recurso:

- Ocupar el recurso A no bloquea el recurso B.
- Dos recursos pueden atender a la misma hora si sus calendarios están libres.
- La zona horaria, el horario, la duración de hueco, los márgenes y el aviso previo se pueden sobrescribir por recurso.

Si un recurso no tiene configuración propia, hereda la configuración general de la cuenta.

## 3. Servicios y recursos

Un servicio puede estar disponible en uno o varios recursos.

- Si un servicio **no tiene recursos asignados**, se ofrece en todos.
- Si un servicio **tiene recursos asignados**, solo esos recursos pueden atenderlo.

Así puedes modelar, por ejemplo, una consulta general disponible en varios profesionales y una especialidad disponible solo en uno.

## 4. En automatizaciones y flujos

Los pasos de calendario tienen un selector de **Recurso**:

- **Crear evento de calendario**
- **Verificar disponibilidad**

Déjalo vacío para usar el recurso predeterminado de la cuenta. Elige uno para que el paso opere solo sobre ese recurso.

## 5. En el agente de IA

El agente puede listar recursos y elegir uno cuando el cliente no dijo con quién quiere atenderse:

- `calendar_list_resources`: lista los recursos agendables con sus servicios.
- `calendar_check_availability`: acepta `resource_id`.
- `calendar_create_booking`: acepta `resource_id`.
- `calendar_create_event`: acepta `resource_id`.
- `calendar_list_events`: acepta `resource_id`.

El agente debe preguntar por el recurso solo cuando haya más de uno y la elección importe. Si el negocio tiene un solo recurso, no hace falta preguntar.

## 6. Buenas prácticas

- Usa nombres visibles claros: el cliente verá “Dra. Gómez” o “Sala 2”, no el correo del calendario.
- Agrupa recursos por área para que el selector no se vuelva una lista larga.
- Revisa qué servicios atiende cada recurso antes de activar la agenda.
- Prueba dos recursos en paralelo: agenda el mismo horario en ambos y confirma que ninguno bloquea al otro.
- Si un recurso deja de estar disponible, desactiva **Agendable** en lugar de borrar el calendario.
