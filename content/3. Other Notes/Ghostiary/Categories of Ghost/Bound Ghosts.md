---
publish: true
permalink: /3. Other Notes/Ghostiary/Categories of Ghost/Bound Ghosts
created: 2026-12-09T12:36:00.976Z
modified: 2026-09-21T11:46:40.786Z
published: 2026-09-21T11:46:40.786Z
aliases: []
tags: []
---


```base
views:
  - type: table
    name: Bound Ghosts
    filters:
      and:
        - ghost_category == "Bound Ghosts"
    order:
      - file.name
      - aliases
      - danger

```
