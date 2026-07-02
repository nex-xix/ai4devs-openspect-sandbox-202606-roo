# Backlog inicial — FlowSync MVP

## Módulo 1 — Autenticación y cuenta

### Story 1.1 — Registro de usuario

Como visitante, quiero crear una cuenta con email y contraseña, para poder usar FlowSync con mis propios datos.

#### Acceptance Criteria

Scenario: Registro exitoso con datos válidos
  Given un visitante introduce un email no registrado y una contraseña de al menos 8 caracteres
  When envía el formulario de registro
  Then el sistema crea la cuenta
  And el usuario queda autenticado o es dirigido al flujo inicial de bienvenida

Scenario: Registro con contraseña demasiado corta
  Given un visitante introduce un email válido y una contraseña de menos de 8 caracteres
  When intenta crear una cuenta
  Then el sistema rechaza el registro
  And muestra un error comprensible indicando que la contraseña debe tener al menos 8 caracteres

Scenario: Registro con email ya existente
  Given existe una cuenta registrada con el email introducido
  When el visitante intenta registrarse con ese email
  Then el sistema no crea una nueva cuenta
  And muestra un mensaje indicando que el email ya está registrado
  And ofrece ir al inicio de sesión

Scenario: Registro con email inválido
  Given un visitante introduce un email con formato inválido
  When intenta crear una cuenta
  Then el sistema rechaza el registro
  And muestra un error de validación comprensible

#### Notas / Supuestos

- No se incluye verificación de email por enlace porque está fuera del MVP.
- No se incluye recuperación de contraseña porque está fuera del MVP.

---

### Story 1.2 — Inicio de sesión

Como usuario registrado, quiero iniciar sesión con mi email y contraseña, para acceder a mis tareas personales.

#### Acceptance Criteria

Scenario: Inicio de sesión exitoso
  Given existe una cuenta registrada con email y contraseña válidos
  When el usuario introduce esas credenciales
  Then el sistema inicia sesión correctamente
  And el usuario accede a su espacio personal de FlowSync

Scenario: Inicio de sesión con contraseña incorrecta
  Given existe una cuenta registrada con el email introducido
  When el usuario introduce una contraseña incorrecta
  Then el sistema rechaza el inicio de sesión
  And muestra un error comprensible sin revelar detalles técnicos

Scenario: Inicio de sesión con email no registrado
  Given no existe ninguna cuenta con el email introducido
  When el usuario intenta iniciar sesión
  Then el sistema rechaza el acceso
  And muestra un mensaje comprensible de credenciales inválidas

Scenario: Aislamiento de datos tras iniciar sesión
  Given un usuario ha iniciado sesión correctamente
  When consulta sus tareas
  Then solo puede ver tareas asociadas a su propia cuenta

#### Notas / Supuestos

- El PRD indica que la sesión se mantiene mediante tokens de acceso.
- No se incluye “recordar contraseña” porque está fuera del MVP.

---

### Story 1.3 — Cierre de sesión y onboarding mínimo

Como usuario autenticado, quiero cerrar sesión y ver una bienvenida inicial tras registrarme, para entender el propósito de FlowSync y mantener control sobre mi sesión.

#### Acceptance Criteria

Scenario: Cierre de sesión exitoso
  Given un usuario está autenticado
  When selecciona cerrar sesión
  Then el sistema invalida o elimina su sesión activa
  And el usuario deja de tener acceso a las pantallas privadas sin volver a iniciar sesión

Scenario: Acceso a zona privada tras cerrar sesión
  Given un usuario ha cerrado sesión
  When intenta acceder al listado de tareas
  Then el sistema impide el acceso
  And solicita iniciar sesión de nuevo

Scenario: Pantalla de bienvenida tras registro
  Given un visitante completa el registro correctamente
  When accede por primera vez a FlowSync
  Then ve una pantalla de bienvenida
  And la pantalla explica en una frase qué hace FlowSync
  And invita a crear la primera tarea

#### Notas / Supuestos

- Se agrupan cierre de sesión y onboarding mínimo porque son funcionalidades pequeñas dentro de gestión de cuenta.
- La pantalla exacta de onboarding queda a diseño/refinamiento, pero el contenido mínimo sí está en el PRD.

---

## Módulo 2 — Gestión de tareas

### Story 2.1 — Crear tarea

Como usuario autenticado, quiero crear una tarea con título, descripción opcional y fecha límite opcional, para registrar mis pendientes en FlowSync.

#### Acceptance Criteria

Scenario: Crear tarea con título únicamente
  Given un usuario autenticado introduce un título válido
  When crea una tarea
  Then el sistema guarda la tarea
  And la tarea nace con estado "pending"

Scenario: Crear tarea con descripción y fecha límite
  Given un usuario autenticado introduce título, descripción y fecha límite
  When crea una tarea
  Then el sistema guarda todos los campos proporcionados
  And la tarea aparece en el listado del usuario

Scenario: Crear tarea sin título
  Given un usuario autenticado no introduce título
  When intenta crear la tarea
  Then el sistema rechaza la creación
  And muestra un error comprensible indicando que el título es obligatorio

Scenario: Aislamiento de usuario al crear tarea
  Given un usuario autenticado crea una tarea
  When otro usuario autenticado consulta su listado
  Then la tarea creada por el primer usuario no aparece

#### Notas / Supuestos

- El PRD no define longitud mínima o máxima del título; no se inventa esa restricción.
- La fecha límite es opcional según el PRD.

---

### Story 2.2 — Ver listado de tareas

Como usuario autenticado, quiero ver el listado de mis tareas, para consultar mis pendientes y su estado actual.

#### Acceptance Criteria

Scenario: Ver tareas propias
  Given un usuario autenticado tiene varias tareas creadas
  When accede al listado de tareas
  Then el sistema muestra sus tareas
  And cada tarea muestra como mínimo título, estado y fecha límite si existe

Scenario: Usuario sin tareas
  Given un usuario autenticado no tiene tareas creadas
  When accede al listado de tareas
  Then el sistema muestra un estado vacío
  And invita a crear la primera tarea

Scenario: Usuario con tareas archivadas únicamente
  Given un usuario autenticado tiene todas sus tareas archivadas
  When accede al listado principal
  Then el sistema muestra un estado vacío o una vista sin tareas activas según el filtro aplicado
  And invita a crear una tarea si no hay tareas visibles

Scenario: Rendimiento con hasta 200 tareas
  Given un usuario autenticado tiene hasta 200 tareas
  When accede al listado
  Then el listado carga en menos de 1 segundo

#### Notas / Supuestos

- Se marca como (asumido) que el listado muestra título, estado y fecha límite, porque son campos mínimos de la tarea en el PRD.
- El comportamiento exacto con tareas archivadas puede necesitar refinamiento.

---

### Story 2.3 — Editar y borrar tarea

Como usuario autenticado, quiero editar o borrar una tarea existente, para mantener actualizada mi lista de pendientes.

#### Acceptance Criteria

Scenario: Editar campos de una tarea existente
  Given un usuario autenticado tiene una tarea propia
  When modifica título, descripción, estado o fecha límite
  Then el sistema guarda los cambios
  And el listado muestra la información actualizada

Scenario: Editar una tarea de otro usuario
  Given existe una tarea propiedad de otro usuario
  When un usuario autenticado intenta modificarla
  Then el sistema impide la operación
  And los datos de la tarea original no cambian

Scenario: Borrar una tarea propia
  Given un usuario autenticado tiene una tarea propia
  When borra la tarea
  Then la tarea deja de aparecer en su listado

Scenario: Borrar una tarea inexistente
  Given un usuario autenticado intenta borrar una tarea que no existe
  When envía la petición de borrado
  Then el sistema responde con un error comprensible

#### Notas / Supuestos

- El PRD permite editar cualquier campo de una tarea existente.
- La política exacta de error para tarea inexistente queda a refinamiento técnico.

---

### Story 2.4 — Cambiar estado de tarea

Como usuario autenticado, quiero cambiar el estado de una tarea, para marcarla como pendiente, completada o archivada según corresponda.

#### Acceptance Criteria

Scenario: Marcar tarea como completada
  Given un usuario autenticado tiene una tarea en estado "pending"
  When cambia su estado a "completed"
  Then el sistema guarda el nuevo estado
  And la tarea queda marcada como completada

Scenario: Archivar una tarea
  Given un usuario autenticado tiene una tarea propia
  When cambia su estado a "archived"
  Then el sistema guarda el nuevo estado
  And la tarea puede dejar de mostrarse en la vista principal según el filtro aplicado

Scenario: Estado inválido
  Given un usuario autenticado intenta asignar un estado distinto de "pending", "completed" o "archived"
  When envía el cambio
  Then el sistema rechaza la operación
  And muestra un error comprensible con los estados válidos

Scenario: Estado inicial de nueva tarea
  Given un usuario crea una nueva tarea
  When la creación se completa correctamente
  Then la tarea nace en estado "pending"

#### Notas / Supuestos

- El PRD define exactamente los tres estados válidos.
- Se marca como (asumido) que tareas archivadas pueden ocultarse de la vista principal según filtro.

---

## Módulo 3 — Organización y filtrado

### Story 3.1 — Filtrar tareas por estado

Como usuario autenticado, quiero filtrar mis tareas por estado, para encontrar rápidamente tareas pendientes, completadas o archivadas.

#### Acceptance Criteria

Scenario: Filtrar tareas pendientes
  Given un usuario tiene tareas en estados "pending", "completed" y "archived"
  When selecciona el filtro "pending"
  Then el sistema muestra solo tareas en estado "pending"

Scenario: Filtrar tareas completadas
  Given un usuario tiene tareas en estados diferentes
  When selecciona el filtro "completed"
  Then el sistema muestra solo tareas en estado "completed"

Scenario: Filtrar tareas archivadas
  Given un usuario tiene tareas archivadas
  When selecciona el filtro "archived"
  Then el sistema muestra solo tareas en estado "archived"

Scenario: Filtro sin resultados
  Given un usuario no tiene tareas para el estado seleccionado
  When aplica ese filtro
  Then el sistema muestra un estado vacío comprensible

Scenario: Filtro con estado inválido
  Given se solicita un filtro con un estado no válido
  When el sistema procesa la petición
  Then rechaza el filtro
  And comunica los estados válidos

#### Notas / Supuestos

- El PRD pide filtrado por estado.
- No se incluyen etiquetas, proyectos ni subtareas porque están fuera del MVP.

---

### Story 3.2 — Ordenar tareas relevantes para hoy

Como usuario autenticado, quiero que el listado muestre primero las tareas más relevantes para hoy, para ver rápidamente qué requiere atención.

#### Acceptance Criteria

Scenario: Tareas con fecha límite cercana aparecen antes
  Given un usuario tiene tareas con distintas fechas límite
  When accede al listado por defecto
  Then las tareas más relevantes para hoy aparecen antes que tareas menos urgentes

Scenario: Tareas sin fecha límite
  Given un usuario tiene tareas con y sin fecha límite
  When accede al listado por defecto
  Then las tareas sin fecha límite se muestran sin impedir que las tareas relevantes para hoy sean visibles primero

Scenario: Tareas completadas o archivadas
  Given un usuario tiene tareas completadas o archivadas
  When accede al listado principal
  Then el orden por relevancia no debe hacer que tareas no activas oculten las pendientes relevantes

#### Notas / Supuestos

- El PRD indica que el criterio exacto de ordenación queda a decisión del equipo durante refinamiento.
- Por tanto, esta story necesita refinamiento adicional antes de entrar a sprint.
- La definición exacta de “relevante para hoy” está marcada como (asumido) y no debería implementarse sin decisión del equipo.

---

## Módulo 4 — Exportación

### Story 4.1 — Exportar tareas a CSV

Como usuario autenticado, quiero exportar mis tareas a un archivo CSV, para poder llevarme mis datos fuera de FlowSync.

#### Acceptance Criteria

Scenario: Exportar tareas existentes
  Given un usuario autenticado tiene tareas creadas
  When solicita la exportación
  Then el sistema genera un archivo CSV
  And el CSV incluye como mínimo título, descripción, estado y fecha límite de cada tarea

Scenario: Exportar sin tareas
  Given un usuario autenticado no tiene tareas
  When solicita la exportación
  Then el sistema genera un CSV vacío o con cabeceras
  And no muestra un error técnico

Scenario: Exportación aislada por usuario
  Given existen tareas de varios usuarios
  When un usuario exporta sus tareas
  Then el CSV contiene únicamente tareas de ese usuario

Scenario: Campos opcionales vacíos
  Given una tarea no tiene descripción o fecha límite
  When se exporta a CSV
  Then el CSV representa esos campos de forma consistente sin romper el formato

#### Notas / Supuestos

- El PRD no especifica el nombre del archivo ni separador CSV; queda para refinamiento técnico.
- No se incluyen exportaciones en otros formatos porque no están en el MVP.

---

## Módulo 5 — Conexión con Google Calendar

### Story 5.1 — Conectar cuenta de Google

Como usuario autenticado, quiero conectar mi cuenta de Google, para permitir que FlowSync sincronice mis tareas con Google Calendar.

#### Acceptance Criteria

Scenario: Conexión OAuth exitosa
  Given un usuario autenticado inicia la conexión con Google
  When completa correctamente la autorización OAuth
  Then FlowSync guarda la conexión de Google de forma segura
  And el usuario queda en estado conectado

Scenario: Usuario cancela autorización
  Given un usuario inicia el flujo OAuth
  When cancela o no concede permisos
  Then FlowSync no guarda una conexión de Google
  And muestra un mensaje comprensible

Scenario: Error durante OAuth
  Given Google devuelve un error durante el flujo OAuth
  When FlowSync recibe el error
  Then el sistema informa al usuario de forma comprensible
  And no marca la cuenta como conectada

Scenario: Privacidad de tokens
  Given un usuario conecta Google Calendar
  When otro usuario usa FlowSync
  Then nunca puede acceder a los tokens ni datos de Google del primer usuario

#### Notas / Supuestos

- El PRD indica OAuth con Google y almacenamiento seguro de tokens.
- No se detallan scopes concretos; deben definirse en refinamiento técnico.

---

### Story 5.2 — Crear eventos en Google Calendar para tareas con fecha límite

Como usuario autenticado con Google conectado, quiero que mis tareas con fecha límite aparezcan como eventos en Google Calendar, para no copiar manualmente mis pendientes al calendario.

#### Acceptance Criteria

Scenario: Crear tarea con fecha límite y Google conectado
  Given un usuario autenticado tiene Google Calendar conectado
  When crea una tarea con fecha límite
  Then FlowSync guarda la tarea
  And crea un evento correspondiente en Google Calendar

Scenario: Crear tarea sin fecha límite
  Given un usuario autenticado tiene Google Calendar conectado
  When crea una tarea sin fecha límite
  Then FlowSync guarda la tarea
  And no crea un evento en Google Calendar

Scenario: Crear tarea con fecha límite y Google no conectado
  Given un usuario autenticado no tiene Google Calendar conectado
  When crea una tarea con fecha límite
  Then FlowSync guarda la tarea
  And no intenta crear un evento en Google Calendar

Scenario: Fallo de Google Calendar al crear evento
  Given un usuario crea una tarea con fecha límite y Google conectado
  When Google Calendar API no está disponible o devuelve error
  Then FlowSync guarda la tarea
  And registra el fallo de sincronización
  And programa o marca la operación para reintento posterior

#### Notas / Supuestos

- La hora concreta del evento no está definida en el PRD.
- El tratamiento de fecha límite como evento de todo el día o con hora concreta requiere refinamiento por riesgo de zonas horarias.

---

### Story 5.3 — Actualizar o eliminar eventos al cambiar tareas

Como usuario autenticado con Google conectado, quiero que los cambios relevantes en mis tareas actualicen Google Calendar, para mantener ambas herramientas alineadas.

#### Acceptance Criteria

Scenario: Cambiar fecha límite de una tarea sincronizada
  Given una tarea con fecha límite ya tiene un evento correspondiente en Google Calendar
  When el usuario cambia la fecha límite en FlowSync
  Then el evento correspondiente se actualiza en Google Calendar

Scenario: Completar una tarea sincronizada
  Given una tarea sincronizada aparece como evento en Google Calendar
  When el usuario marca la tarea como "completed"
  Then FlowSync elimina o marca el evento según corresponda

Scenario: Borrar una tarea sincronizada
  Given una tarea sincronizada aparece como evento en Google Calendar
  When el usuario borra la tarea en FlowSync
  Then FlowSync elimina el evento correspondiente o registra la acción equivalente definida

Scenario: Fallo al actualizar o eliminar evento
  Given FlowSync intenta actualizar o eliminar un evento en Google Calendar
  When Google Calendar API devuelve error
  Then FlowSync conserva el cambio realizado en la tarea
  And registra el fallo
  And permite reintentar la sincronización más tarde

#### Notas / Supuestos

- El PRD dice “se elimina o se marca según corresponda”, pero no define la regla exacta.
- Esa decisión necesita refinamiento antes de implementación.
- La sincronización inversa completa queda fuera hasta spike técnico.

---

### Story 5.4 — Desconectar Google Calendar

Como usuario autenticado, quiero desconectar mi cuenta de Google, para detener la sincronización sin perder mis tareas en FlowSync.

#### Acceptance Criteria

Scenario: Desconexión exitosa
  Given un usuario autenticado tiene Google Calendar conectado
  When desconecta su cuenta de Google
  Then FlowSync deja de sincronizar nuevas operaciones con Google Calendar
  And mantiene las tareas ya creadas en FlowSync

Scenario: Crear tarea con fecha tras desconectar Google
  Given un usuario ha desconectado Google Calendar
  When crea una tarea con fecha límite
  Then FlowSync guarda la tarea
  And no crea evento en Google Calendar

Scenario: Desconectar sin conexión activa
  Given un usuario no tiene Google Calendar conectado
  When intenta desconectar Google
  Then el sistema responde de forma comprensible
  And no produce un error técnico

Scenario: Privacidad tras desconexión
  Given un usuario desconecta Google Calendar
  When la desconexión se completa
  Then FlowSync deja de usar la conexión para sincronización futura

#### Notas / Supuestos

- El PRD indica que al desconectar no se borran las tareas ya creadas.
- El PRD no especifica si se eliminan tokens inmediatamente o se invalidan; debe definirse técnicamente.

---

## Módulo 6 — Sincronización, errores y observabilidad

### Story 6.1 — Gestionar errores y reintentos de sincronización

Como usuario autenticado, quiero que FlowSync guarde mis tareas aunque Google Calendar falle, para no perder trabajo por errores externos.

#### Acceptance Criteria

Scenario: Google Calendar no disponible al crear evento
  Given un usuario crea una tarea con fecha límite y Google conectado
  When Google Calendar API no está disponible
  Then FlowSync guarda la tarea
  And registra un fallo de sincronización
  And marca la operación para reintento posterior

Scenario: Error recuperable en sincronización
  Given una operación de sincronización falla por un error recuperable
  When el sistema procesa el fallo
  Then no borra la tarea del usuario
  And conserva información suficiente para diagnosticar y reintentar

Scenario: Error no recuperable en sincronización
  Given una operación de sincronización falla de forma no recuperable
  When el sistema registra el fallo
  Then deja trazabilidad en logs
  And permite diagnosticar el problema sin exponer datos de otros usuarios

Scenario: Error comprensible para el usuario
  Given una operación relacionada con Google falla
  When el usuario necesita feedback
  Then FlowSync muestra un mensaje claro
  And no muestra detalles técnicos internos

#### Notas / Supuestos

- El PRD pide reintentos más tarde, pero no define política exacta.
- El número de reintentos, backoff y cola quedan para refinamiento técnico/OpenSpec.

---

### Story 6.2 — Spike técnico de sincronización inversa y conflictos

Como equipo FlowSync, queremos realizar un spike técnico sobre sincronización inversa con Google Calendar, para decidir si editar eventos en Google debe reflejarse en tareas dentro del alcance del MVP.

#### Acceptance Criteria

Scenario: Identificación de opciones técnicas
  Given el equipo investiga la sincronización inversa de Google Calendar
  When termina el spike
  Then documenta opciones viables como polling o webhooks
  And describe trade-offs de cada opción

Scenario: Evaluación de conflictos
  Given una tarea puede cambiar en FlowSync y un evento puede cambiar en Google Calendar
  When se analiza el alcance
  Then el spike identifica escenarios de conflicto
  And recomienda si entran o quedan fuera del MVP

Scenario: Evaluación de zonas horarias y eventos especiales
  Given Google Calendar puede tener eventos recurrentes, all-day y zonas horarias
  When se realiza el spike
  Then se documentan riesgos y recomendaciones para el MVP

Scenario: Decisión de alcance
  Given el spike técnico está documentado
  When el equipo revisa los hallazgos
  Then se decide si la sincronización inversa entra, se reduce o queda post-MVP

#### Notas / Supuestos

- Esta story se deriva de la nota de producto del PRD, que pide validar el alcance exacto con spike técnico.
- No implementa sincronización inversa; solo reduce incertidumbre.