---
name: MonkeysLegion design rules
description: MonkeysLegion design edit rules. Use when editing MonkeysLegion source from Design Mode or for design changes in that stack.
trigger: manual
---
# MonkeysLegion: Design Mode edit rules

MonkeysLegion views are .ml.php templates in resources/views (components in components/, layouts in layouts/). Change classes in the markup and keep template expressions and directives intact. Do not invent framework classes; read the installed routes and components first.
