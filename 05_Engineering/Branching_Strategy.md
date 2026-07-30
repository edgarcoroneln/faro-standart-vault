---
id: DOC-BRANCHING
title: "Branching Strategy"
owner: "{{PM_NAME}}"
status: approved
tags: [engineering, git]
---

# Branching Strategy — {{PROJECT_NAME}}

> → [[05_Engineering/_index]] · nombres en [[_Meta/Naming_Conventions]]

## Modelo: trunk-based con feature branches cortas
```
main (protegida, siempre desplegable)
├── feat/...
├── fix/...
├── docs/...
└── sec/...
```

## Reglas
- Ramas de vida corta (< pocos días); rebasar sobre `main` a menudo.
- Una tarea = una rama = un PR.
- Sin force-push a `main` (ver [[05_Engineering/Branch_Protection]]).
- Squash o merge según convención del equipo (definir aquí).
