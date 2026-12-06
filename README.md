# Data Analysis

Analyzes data, diagnoses metric changes and writes data reports with a rigorous descriptive, diagnostic and predictive method — denominators declared first, no number without context, segments never silently merged, seasonality and confounders named, correlation never passed off as causation. Works with pasted tables, uploaded files, connected analytics or BI tools, database exports or dashboard links. Use whenever someone asks to analyze data, explain why a metric moved, or interpret quantitative results, in any language.

Written in English. It replies in the user's language and works with any assistant that can read and write text. When the assistant can also read files, run code, browse or write into a native editor, the skill uses that; when it can't, it gives the closest text output.

## Example requests

- "Why did weekly active users drop 12% last month?"
- "Analyze this CSV and tell me what stands out."
- "Write a metrics report from this dashboard export."

## Contents

```
SKILL.md        instructions with frontmatter
```

## Installation

### Assistants that support the Agent Skills format

Clone this repository into the assistant's skills directory, or download it as a .zip and upload it through the skills settings. The folder name must be `data-analysis`, matching the `name` field in `SKILL.md`.

```bash
git clone https://github.com/caldeira-maia/data-analysis.git
```

### Other assistants

Create a custom assistant, project or workspace with instructions and knowledge files, then:

1. Paste the body of `SKILL.md` into the instructions field.

## License

MIT. See [LICENSE](LICENSE).
