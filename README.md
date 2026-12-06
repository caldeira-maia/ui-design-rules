# UI Design Rules — audit and build

Audits (visual and behavior) and builds UI and visual pieces — screens, flows, components, dashboards, slides, social posts, posters — using composition principles, layout techniques and UX behavior rules, with exact fixes ranked by severity. Use when someone asks to review, critique or fix a design, says something looks off or cheap, or asks to build an interface or visual piece that should get these rules right from the start.

Written in English. It replies in the user's language and works with any assistant that can read and write text. When the assistant can also read files, run code, browse or write into a native editor, the skill uses that; when it can't, it gives the closest text output.

## Example requests

- "Review this screen. Why does it look cheap?"
- "Build a pricing page that follows these rules."
- "Critique the spacing and hierarchy on this dashboard."

## Contents

```
SKILL.md        instructions with frontmatter
references/     supporting material the skill reads when needed
```

## Installation

### Assistants that support the Agent Skills format

Clone this repository into the assistant's skills directory, or download it as a .zip and upload it through the skills settings. The folder name must be `ui-design-rules`, matching the `name` field in `SKILL.md`.

```bash
git clone https://github.com/caldeira-maia/ui-design-rules.git
```

### Other assistants

Create a custom assistant, project or workspace with instructions and knowledge files, then:

1. Paste the body of `SKILL.md` into the instructions field.
2. Upload the files in `references/` as knowledge files.

## License

MIT. See [LICENSE](LICENSE).
