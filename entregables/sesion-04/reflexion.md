# Reflexión — Ejercicio S4

Me sorprendió que la IA pudiera generar un backlog bastante ordenado a partir del PRD, pero también que algunas stories parecieran más completas de lo que realmente eran.

Lo que más tuve que vigilar fue que no inventara decisiones fuera del MVP, especialmente en Google Calendar, zonas horarias, sincronización inversa y comportamiento de eventos.

El patrón AI as poke-holes fue útil porque encontró gaps reales en una story que a primera vista parecía bien definida: mapping tarea-evento, idempotencia, tokens inválidos y feedback al usuario cuando la sincronización falla.

La principal lección es que la IA ayuda mucho a estructurar backlog, pero no sustituye el criterio del equipo. El output bien formateado puede esconder supuestos importantes.

Para que una story sea AI-ready no basta con que suene bien: debe tener alcance claro, AC verificables, non-goals y decisiones explícitas sobre lo que el agente no debe inventar.