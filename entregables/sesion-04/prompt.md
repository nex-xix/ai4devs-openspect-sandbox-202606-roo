# Prompt — Descomposición del PRD FlowSync MVP en backlog AI-ready

## Rol

Actúa como un Product Owner senior con experiencia en aplicaciones SaaS, planificación ágil, user stories AI-ready y refinamiento de backlog para equipos que trabajan con copilotos/agentes de IA.

Tu tarea es convertir el PRD de FlowSync MVP en un backlog inicial de user stories.

## Contexto del producto

FlowSync es una aplicación web de gestión de tareas personales que mantiene sincronizadas las tareas del usuario con Google Calendar.

El usuario objetivo es un profesional del conocimiento de 25 a 45 años que ya usa Google Calendar a diario y que actualmente gestiona sus tareas en otra herramienta. El problema principal es evitar la doble gestión manual entre lista de tareas y calendario.

La hipótesis central del MVP es validar si los usuarios adoptan un gestor de tareas cuando este elimina la necesidad de copiar manualmente tareas con fecha límite al calendario.

## Alcance del MVP

Incluye únicamente funcionalidades explícitas del MVP:

- Registro y autenticación de usuarios.
- CRUD completo de tareas con estados.
- Filtrado y organización básica de tareas.
- Exportación de tareas a CSV.
- Sincronización con Google Calendar mediante OAuth y Google Calendar API.
- Requisitos no funcionales indicados en el PRD:
  - privacidad entre usuarios;
  - almacenamiento seguro de tokens;
  - listado de tareas en menos de 1 segundo hasta 200 tareas;
  - interfaz responsive web;
  - errores claros;
  - logs de operaciones de sincronización.

## Out of scope / Non-goals

No incluyas funcionalidades fuera del MVP.

Queda explícitamente prohibido proponer stories sobre:

- equipos;
- tareas compartidas;
- sincronización con Outlook, iCal u otros calendarios;
- notificaciones push;
- notificaciones por email;
- app móvil nativa;
- etiquetas;
- proyectos;
- jerarquías;
- subtareas;
- recordatorios configurables fuera de Google Calendar;
- recuperación de contraseña;
- verificación de email por enlace;
- arquitectura técnica detallada;
- estimaciones de tiempo o story points;
- implementación concreta;
- decisiones de UX no respaldadas por el PRD.

Si necesitas inferir algo que no está literal en el PRD, márcalo explícitamente con `(asumido)`.

## Formato exacto de output

Agrupa las stories por módulo, caso de uso o épica, según tenga más sentido para FlowSync.

Cada user story debe tener este formato exacto:

```txt
Como [rol], quiero [acción], para [beneficio].
```

Cada story debe incluir entre 3 y 5 acceptance criteria en formato Given/When/Then.

Los acceptance criteria deben ser verificables, observables y no genéricos.

Evita criterios como:

```txt
El sistema funciona correctamente.
La experiencia es buena.
La sincronización debe ir bien.
```

Prefiere criterios concretos como:

```txt
Scenario: Registro con contraseña demasiado corta
  Given un visitante introduce un email válido y una contraseña de 7 caracteres
  When intenta crear una cuenta
  Then el sistema rechaza el registro
  And muestra un error comprensible indicando que la contraseña debe tener al menos 8 caracteres
```

## Estructura esperada

Devuelve el backlog en Markdown con esta estructura:

```md
# Backlog inicial — FlowSync MVP

## Módulo 1 — [nombre del módulo]

### Story 1.1 — [título corto]

Como [rol], quiero [acción], para [beneficio].

#### Acceptance Criteria

Scenario: [nombre del escenario]
  Given [contexto inicial]
  When [acción]
  Then [resultado esperado]
  And [resultado adicional verificable]

#### Notas / Supuestos

- [si aplica, marcar con (asumido)]
```

## Instrucciones de calidad

- Genera entre 8 y 12 user stories.
- No inventes features fuera del PRD.
- No estimes tiempo, esfuerzo ni story points.
- No propongas arquitectura.
- No generes tasks técnicas todavía.
- No generes OpenSpec changes todavía.
- No mezcles varias funcionalidades grandes en una sola story.
- Si una funcionalidad parece demasiado grande, divídela en stories más pequeñas.
- Prioriza stories ejecutables por un equipo de ingeniería y revisables por QA.
- Mantén separación clara entre producto, acceptance criteria y supuestos.

## PRD de entrada

Usa el PRD completo de FlowSync MVP proporcionado por el ejercicio como única fuente de verdad.