---
publish: true
permalink: /3. Other Notes/Ghostiary/Categories of Ghost/Summoned Ghosts
created: 2026-12-09T12:36:00.980Z
modified: 2026-09-21T11:46:40.786Z
published: 2026-09-21T11:46:40.786Z
aliases: []
tags: []
---


```base
views:
  - type: table
    name: Summoned Ghosts
    filters:
      and:
        - ghost_category == "Summoned Ghosts"
    order:
      - file.name
      - aliases
      - danger

```
