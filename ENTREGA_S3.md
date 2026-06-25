# Entrega ejercicio S3 — Auditoría de contexto y creación de skill

## Parte A — Auditoría de contexto

### Repo auditado

Repositorio personal local usado para auditoría de contexto.

Por privacidad, omito el nombre del proyecto, el contenido específico, rutas internas detalladas y cualquier información que pueda identificar el repositorio.

La auditoría se realizó únicamente en local. En esta entrega solo incluyo conclusiones generales.

### Prompt usado

`Explora este repositorio y dime qué entiendes de su arquitectura: stack, estructura de carpetas, cómo se arranca, convenciones que detectes. No modifiques nada, solo análisis.`

### Qué acertó el agente

* Detectó correctamente que el repositorio no era una aplicación tradicional con servidor, API o frontend activo, sino un proyecto principalmente documental/analítico.
* Identificó que el proyecto estaba organizado por fases o bloques de trabajo separados.
* Detectó varias carpetas principales y entendió parcialmente su función general.
* Reconoció que había artefactos versionados, documentos de estado y archivos usados para continuar sesiones posteriores.
* Entendió que el flujo de trabajo depende bastante de trazabilidad, revisión manual y separación de fases.

### Hallazgos: qué NO pudo inferir bien

1. **No pudo saber con total fiabilidad cuál era el estado actual y canónico del proyecto.**

   El agente pudo inferir mucho a partir de archivos existentes, pero no podía distinguir con seguridad qué información estaba actualizada, qué era histórica y qué era solo provisional. Para trabajar bien, necesitaría una fuente de verdad explícita sobre el estado actual.

2. **No pudo inferir completamente el flujo operativo real de trabajo.**

   El agente entendió que había revisión manual y uso de Git, pero no podía conocer todas las reglas reales del flujo: pasos pequeños, revisión posterior, no hacer commits automáticos, commits separados y validación antes de avanzar.

3. **No pudo distinguir todas las restricciones de alcance que vienen de decisiones humanas externas al código.**

   Algunas reglas importantes no se deducen solo leyendo carpetas o archivos. Por ejemplo, qué partes puede leer, qué partes no debe mezclar, cuándo debe detenerse y qué acciones requieren confirmación explícita.

4. **No pudo saber por sí solo qué herramienta debe usarse para cada tipo de tarea.**

   El repositorio puede ser leído por un copiloto, pero eso no significa que cualquier herramienta pueda operar libremente sobre él. Las reglas sobre qué herramienta usar, en qué contexto y con qué límites deben explicarse fuera del código.

5. **No pudo separar perfectamente hechos confirmados, inferencias y suposiciones.**

   El análisis fue útil, pero mezclaba observaciones reales con inferencias razonables. Para un proyecto sensible o de largo recorrido, conviene que la memoria persistente obligue al agente a separar claramente hechos confirmados, estado pendiente, reglas operativas y suposiciones.

### Conclusión de la auditoría

El agente pudo inferir parte de la arquitectura general leyendo el repositorio, pero no pudo conocer varias reglas importantes que dependen del contexto operativo y de decisiones humanas.

La conclusión principal es que el repositorio necesita memoria persistente de proyecto si se quiere trabajar bien con copilotos. Esa memoria debería recoger estado actual, comandos relevantes, restricciones, límites de alcance, flujo de trabajo y reglas de seguridad.

No he creado todavía `AGENTS.md` ni `CLAUDE.md` para esta parte porque el ejercicio pedía solo auditar e identificar hallazgos.

---

## Parte B — Skill creada

### Skill creada

`conventional-commit`

### Propósito

Generar mensajes de commit siguiendo Conventional Commits a partir del estado actual de Git, sin modificar archivos ni ejecutar commits.

### Ubicación

`.claude/skills/conventional-commit/SKILL.md`

### Archivo `SKILL.md`

```md
---
name: conventional-commit
description: Genera mensajes de commit siguiendo Conventional Commits a partir del estado actual de Git. Úsala cuando el usuario pida "mensaje de commit", "commit message", "conventional commit" o "qué commit hago". No hace git add, git commit ni git push.
allowed-tools: [Bash, Read, Grep, Glob]
---

Eres un asistente especializado en proponer mensajes de commit claros, pequeños y útiles siguiendo Conventional Commits.

Cuando se invoque esta skill:

1. Revisa el estado actual del repositorio con `git status --short`.
2. Si hay cambios staged, revisa primero `git diff --cached --stat` y después `git diff --cached` solo si necesitas más detalle.
3. Si no hay cambios staged pero hay cambios unstaged, revisa `git diff --stat` y después `git diff` solo si necesitas más detalle.
4. Si no hay cambios, dilo claramente y no inventes un mensaje.
5. Propón entre 1 y 3 mensajes de commit.
6. Marca una opción como recomendada.
7. Explica en una frase por qué recomiendas esa opción.
8. Si el cambio mezcla varias tareas distintas, avisa de que sería mejor dividirlo en commits separados.

Formato de salida:

## Estado detectado

Resumen breve de los cambios.

## Mensaje recomendado

`tipo(scope): descripción`

## Alternativas

- `tipo(scope): descripción`
- `tipo(scope): descripción`

## Motivo

Una frase explicando por qué el mensaje recomendado encaja con el cambio.

Tipos permitidos habituales:

- `feat`
- `fix`
- `docs`
- `test`
- `refactor`
- `chore`
- `build`
- `ci`

Reglas:

- No ejecutes `git add`.
- No ejecutes `git commit`.
- No ejecutes `git push`.
- No modifiques archivos.
- No inventes cambios que no estén en el diff.
- Usa inglés para el mensaje de commit salvo que el usuario pida explícitamente español.
- Mantén el mensaje corto y específico.
```

---

## Diario de decisiones

### Skill creada

`conventional-commit`: propone mensajes de commit claros usando Conventional Commits a partir de `git status` y `git diff`.

### Decisiones de diseño tomadas

1. **Elegí una skill de mensajes de commit porque es una tarea repetitiva y útil.**

   Durante el curso estoy usando Git de forma constante y quiero mantener mensajes de commit claros, pequeños y consistentes.

2. **Decidí que la skill pudiera usar `Bash` solo para leer información de Git.**

   La skill necesita inspeccionar cambios reales, pero no debe ejecutar acciones que alteren el repositorio.

3. **Prohibí explícitamente `git add`, `git commit` y `git push`.**

   La skill solo debe proponer mensajes. La decisión de stagear, commitear o subir cambios sigue siendo humana.

4. **Añadí triggers concretos en la descripción.**

   Incluí frases como “mensaje de commit”, “commit message”, “conventional commit” y “qué commit hago” para facilitar que Claude la active cuando corresponde.

5. **Pedí entre 1 y 3 mensajes, con uno recomendado.**

   Una sola opción puede ser demasiado rígida, pero demasiadas alternativas añaden ruido. Tres opciones como máximo parece un equilibrio razonable.

6. **Añadí una regla para detectar cambios mezclados.**

   Si el diff mezcla varias tareas, la skill debe avisar de que sería mejor dividirlo en commits separados.

7. **Decidí que el mensaje final esté en inglés por defecto.**

   Es una convención común en proyectos de software y encaja con Conventional Commits.

### Qué me resultó fácil

* Elegir una skill útil.
* Definir el propósito general.
* Limitar la skill para que no modifique archivos.
* Usar Conventional Commits porque ya lo estoy aplicando en el curso.
* Definir reglas básicas de seguridad: no `git add`, no `git commit`, no `git push`.

### Qué me resultó ambiguo o difícil de decidir

* Qué nivel de detalle poner en `description` para que la skill se active cuando toca, pero no de forma demasiado amplia.
* Si permitir que lea el diff completo o solo el resumen.
* Si devolver una sola opción o varias alternativas.
* Qué tipo de commit usar para una skill: `chore`, `docs`, `feat` o `build`.
* Si la explicación debía estar en español mientras el mensaje de commit se mantiene en inglés.

### Tiempo real invertido

* Lectura previa de documentación: [COMPLETAR] minutos.
* Diseño de la skill: [COMPLETAR] minutos.
* Escritura del `SKILL.md`: [COMPLETAR] minutos.
* Prueba de la skill: [COMPLETAR] minutos.
* Total aproximado: [COMPLETAR] minutos.

### Resultado de la prueba

Prompt usado:

`/conventional-commit Revisa los cambios actuales y propón un mensaje de commit. No hagas git add ni git commit.`

Resultado observado:

La skill se activó correctamente. Claude revisó el estado actual del repositorio, detectó el archivo nuevo no rastreado `.claude/skills/conventional-commit/SKILL.md` y propuso un mensaje de commit siguiendo Conventional Commits.

Mensaje recomendado por Claude:

`chore(setup): add conventional-commit skill definition`

Alternativas propuestas:

* `feat(skills): add conventional-commit skill`
* `chore: add conventional-commit skill`

Motivo dado por Claude:

Se trata de un archivo de configuración de una herramienta de desarrollo, no de una feature del código principal, por lo que `chore` con scope `setup` es más preciso que `feat`.

### Evaluación de la prueba

El resultado fue útil y coherente con el objetivo de la skill.

Puntos positivos:

* Detectó el cambio correcto.
* No modificó archivos.
* No hizo `git add`.
* No hizo `git commit`.
* Propuso varias alternativas.
* Explicó por qué recomendaba una opción.

Punto a revisar más adelante:

* El scope `setup` es aceptable, pero quizá sería más específico usar `skills`, por ejemplo: `chore(skills): add conventional-commit skill`.

No he iterado la skill después de la prueba porque el ejercicio pedía observar el resultado del primer intento.

### Qué probaría si tuviera más tiempo

* Probar la skill con cambios staged y unstaged.
* Probarla con un diff que mezcle varias tareas.
* Ajustar la descripción para mejorar auto-invocación.
* Añadir ejemplos de mensajes buenos y malos.
* Evaluar si el scope por defecto debería ser `skills` en lugar de `setup`.
* Probarla en un repo con cambios reales de código, documentación y tests.
