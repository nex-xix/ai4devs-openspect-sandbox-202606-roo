## Evidencia de instalación

### openspec --version
```
1.4.1
```

### ls -la
```
total 32
drwxr-xr-x 6 peter peter 4096 Jun 17 16:43 .
drwxr-xr-x 4 peter peter 4096 Jun 17 16:38 ..
drwxr-xr-x 4 peter peter 4096 Jun 17 16:40 .claude
drwxr-xr-x 3 peter peter 4096 Jun 17 16:40 .codex
drwxr-xr-x 8 peter peter 4096 Jun 17 16:38 .git
-rw-r--r-- 1 peter peter   83 Jun 17 16:43 ENTREGA.md
-rw-r--r-- 1 peter peter 2980 Jun 17 16:38 README.md
drwxr-xr-x 4 peter peter 4096 Jun 17 16:40 openspec
```

### ls -R openspec/
```
openspec/:
changes
config.yaml
specs

openspec/changes:
archive

openspec/changes/archive:

openspec/specs:
```

### config.yaml
```
schema: spec-driven

# Project context (optional)
# This is shown to AI when creating artifacts.
# Add your tech stack, conventions, style guides, domain knowledge, etc.
# Example:
#   context: |
#     Tech stack: TypeScript, React, Node.js
#     We use conventional commits
#     Domain: e-commerce platform

# Per-artifact rules (optional)
# Add custom rules for specific artifacts.
# Example:
#   rules:
#     proposal:
#       - Keep proposals under 500 words
#       - Always include a "Non-goals" section
#     tasks:
#       - Break tasks into chunks of max 2 hours
``
## Parte A — Los 3 Pilares

*Micro-tarea:* Validador de email en JavaScript

*Pilar 1 — Herramienta:* ChatGPT
¿Por qué esta y no otra? Tenía los tokens de Claude reservados para otro proyecto y ChatGPT resuelve bien tareas de código autocontenidas.

*Pilar 2 — Contexto:* Función JavaScript pura sin librerías externas, que reciba un string y devuelva true/false. Se omitió el entorno de ejecución porque no es relevante para una función pura.
¿Qué omití conscientemente? Casos edge como emails con caracteres unicode o dominios internacionales, para mantener el scope sencillo.

*Pilar 3 — Prompt:* Con rol definido (developer senior), requisitos concretos (sin librerías, regex robusta), formato de output claro (solo código) y 3 casos de test específicos pedidos explícitamente.
Prompt lanzado: "Actúa como un desarrollador JavaScript senior. Escribe una función pura llamada isValidEmail que reciba un string, devuelva true/false sin librerías externas, use regex estándar y robusta. Incluye 3 casos de test con console.log: email válido, sin @, sin dominio. Solo el código, sin explicaciones."

*Resultado:*
Funcionó a la primera sin iterar.
Una mejora: especificar en el prompt casos edge como subdominios o caracteres especiales para obtener una regex más completa desde el inicio.

## 3 Observaciones de la exploración

1. El config.yaml arranca casi vacío: solo tiene schema: spec-driven y el resto son comentarios con ejemplos. Es una configuración mínima por defecto que cumple su rol. Si se quiere personalizar el contexto del proyecto o las reglas por artefacto, se puede, pero no obliga a nada desde el inicio.

2. La estructura de carpetas sigue una lógica clara por nombres: specs/ para las especificaciones, changes/ para los cambios realizados y changes/archive/ para lo que ya se ha archivado. Las tres están vacías porque aún no se ha trabajado con el framework, pero el ciclo de vida que sugiere es evidente: se especifica, se aplica y se archiva.

3. La documentación del curso mencionaba que openspec init generaría un project.md, pero no se creó. Un compañero preguntó en el grupo y explicaron que esa funcionalidad quedó obsoleta y ahora se gestiona desde config.yaml. El framework está en evolución activa y los cambios no siempre se reflejan en el material del curso a tiempo, algo a tener en cuenta cuando se siguen tutoriales de herramientas que aún no están consolidadas.
