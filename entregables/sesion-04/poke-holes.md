# Poke-holes — Story 5.2 Crear eventos en Google Calendar para tareas con fecha límite

## Story analizada

Como usuario autenticado con Google conectado, quiero que mis tareas con fecha límite aparezcan como eventos en Google Calendar, para no copiar manualmente mis pendientes al calendario.

## Hallazgos genuinos

### 1. No está definido cómo convertir una “fecha límite” en evento de calendario

La story asume que una fecha límite puede convertirse directamente en un evento de Google Calendar, pero el PRD no define si debe ser:

- evento de todo el día;
- evento con hora fija;
- evento con duración por defecto;
- evento en la zona horaria del usuario;
- evento en la zona horaria del navegador;
- evento en la zona horaria de Google Calendar.

Este gap es importante porque el propio PRD identifica zonas horarias como riesgo conocido.

### 2. No está definido qué datos mínimos debe tener el evento creado

La story dice que se crea un evento correspondiente, pero no define qué campos deben mapearse:

- título de tarea → título del evento;
- descripción de tarea → descripción del evento;
- fecha límite → fecha/hora del evento;
- estado de tarea → algún atributo del evento;
- identificador de tarea → metadata del evento.

Sin ese mapping, el agente podría inventar una estructura de evento distinta a la esperada.

### 3. Falta criterio sobre duplicados e idempotencia

Si una tarea con fecha límite se guarda dos veces, se reintenta la sincronización o se repite una petición, la story no dice cómo evitar crear eventos duplicados en Google Calendar.

Este caso es relevante porque el PRD pide reintentos cuando Google falla.

Una operación de reintento sin idempotencia puede crear varios eventos para la misma tarea.

### 4. Falta definir qué ocurre si Google está conectado pero el token ya no es válido

La story cubre “Google Calendar API no disponible o devuelve error”, pero no separa casos como:

- token expirado;
- token revocado;
- permisos insuficientes;
- usuario revocó acceso desde Google;
- scopes incorrectos.

Esto puede requerir un comportamiento distinto al de un fallo temporal recuperable.

### 5. La story mezcla creación de tarea y sincronización externa en un mismo éxito visible

El AC correcto dice que FlowSync debe guardar la tarea aunque Google falle, pero todavía falta precisar cómo se comunica al usuario que la tarea se guardó pero la sincronización quedó pendiente o fallida.

Sin esa distinción, el usuario podría pensar que la tarea ya está en Google Calendar cuando solo existe en FlowSync.

## Ruido descartado

- No añado notificaciones push/email porque están explícitamente fuera del MVP.
- No añado Outlook/iCal porque están fuera del MVP.
- No añado subtareas, etiquetas o proyectos porque están fuera del MVP.
- No exijo sincronización inversa completa porque el PRD la deja condicionada a spike técnico.