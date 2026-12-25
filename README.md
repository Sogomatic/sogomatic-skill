# Sogomatic workflows skill

A skill that teaches AI agents to build good workflows ("flows") in
[Sogomatic](https://www.sogomatic.com): digital forms with steps, routing,
emails, SMS, reminders, lists, PDFs and webhooks.

The agent needs the Sogomatic connector (MCP server) to build anything. The
skill supplies what the tool descriptions don't: how the parts fit together,
what a finished flow looks like, and the behaviors that are easy to get wrong.

## Contents

```
skills/sogomatic-workflows/
  SKILL.md                 introduction, build order, main rules, final checklist
  references/
    branding.md            site settings, button texts, welcome and ending pages
    content-and-html.md    Content fields, placeholders, number formats, HTML
    fields.md              every field type, and showing fields conditionally
    routing.md             next-step rules: branches, handoffs, declines
    messages.md            emails, SMS, reminders and the final email
    lists.md               lists and the fields that read them
    pdf.md                 filling a PDF from the answers
    integrations.md        webhooks
    example.md             a complete flow, call by call
```

The agent reads `SKILL.md` first and opens a reference only when it needs it.

## Install

**Claude Code**, for all your projects:

```bash
git clone https://github.com/Sogomatic/sogomatic-skill.git
mkdir -p ~/.claude/skills
cp -R sogomatic-skill/skills/sogomatic-workflows ~/.claude/skills/
```

For one project, copy it to that project's `.claude/skills/` instead.

**Claude apps**: download this repository, zip the `sogomatic-workflows` folder and upload it as a skill
in the settings.

**Other agents**: add `SKILL.md` to the agent's instructions and make the
`references` folder readable.
