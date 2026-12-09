---
publish: true
permalink: /3. Other Notes/Ghostiary/Categories of Ghost/Wandering Ghosts
created: 2026-12-09T12:36:00.983Z
modified: 2026-09-21T11:46:40.787Z
published: 2026-09-21T11:46:40.787Z
aliases: []
tags: []
---


```base
views:
  - type: table
    name: Wandering Ghosts
    filters:
      and:
        - ghost_category == "Wandering Ghosts"
    order:
      - file.name
      - aliases
      - danger

```
