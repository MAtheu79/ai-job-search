# Design references

`DESIGN.md` files that describe a visual language (colour tokens, typography, spacing, components, do's and don'ts) in plain Markdown, so an AI agent can generate UI that stays consistent with it.

| File | Used by | Notes |
|---|---|---|
| `notion/DESIGN.md` | `/html-report` | Notion-inspired palette: warm greys, pastel tags, 12px cards |

## Source and licence

Copied unmodified from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (`design-md/notion/DESIGN.md`), which is released under the MIT License, Copyright (c) 2026 VoltAgent. These files are independent analyses of public websites; they are not affiliated with or endorsed by the companies they describe.

To try another style, copy a different `design-md/<site>/DESIGN.md` from that repo into `assets/design/<site>/` and point the Design spec section of `.claude/commands/html-report.md` at it.
