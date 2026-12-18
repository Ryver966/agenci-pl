# Maintainer notes

## Layout

```
agenci-pl/
├── .claude-plugin/marketplace.json      catalog: marketplace "agenci-pl", one plugin "agenci"
├── plugins/agenci/
│   ├── .claude-plugin/plugin.json       plugin manifest (name must stay "agenci")
│   └── skills/
│       ├── kreator/SKILL.md             the builder → /agenci:kreator
│       └── sklep/
│           ├── SKILL.md                 the store  → /agenci:sklep
│           └── katalog/
│               ├── INDEKS.md            list the store shows
│               └── <command>/AGENT.md   ready agents (SKILL.md format, different file name)
├── README.md                            Polish install guide for end users
└── docs/DLA-AUTORA.md                   this file
```

## Decisions

- **Plugin skills are prefixed with the plugin name**, so the commands are `/agenci:kreator` and `/agenci:sklep`. Don't rename the plugin: it is the install id, and a rename breaks existing installs unless you add a `renames` map to marketplace.json. To change only the label users see, edit `displayName`.
- **No `version` field** in plugin.json or marketplace.json, so users follow your commits and every push is a release. If you add `version` later, you must bump it on every release or users won't get changes. Never set it in both files.
- **Catalog agents are named `AGENT.md`, not `SKILL.md`**, so they don't load automatically as part of the plugin. The store installs a copy as the user's **own** skill, so the builder's "Ulepszanie agenta" flow can update it. Plugin skills can't be edited by the user.
- **Agents built by the builder are personal skills**, not part of this plugin. Their commands have no prefix (`/nazwa`).

## Language policy

- **Instructions for Claude are in English**: the builder, the store, and every agent the builder creates or the store ships. Claude follows long instructions most reliably in English.
- **Everything the user sees is in Polish**: messages, questions, cards, summaries, results. Fixed user-facing texts are written in Polish inside the English instructions.
- **`description` fields stay in Polish.** They show in the Plugins list and are matched against users' Polish messages to decide when a skill is used.
- Agents built before this change (fully Polish) keep working. The builder keeps their language when updating them unless the user asks to convert.

## Adding a ready agent to the store

1. Build it with `/agenci:kreator` (or write it by hand from the builder's template, including the "Ulepszanie agenta" section).
2. Save it as `plugins/agenci/skills/sklep/katalog/<command>/AGENT.md`. Its `name` must equal `<command>`. Follow the language policy above (English instructions, Polish `description` and user-facing texts).
3. Add an entry to `katalog/INDEKS.md` (template at the bottom of the file).
4. Commit and push. Users with Sync automatically get it; others get it via "Check for updates".

## Before every push

```
claude plugin validate .
```

## Publishing

1. Owner name and login are set to Ryver966; change them in marketplace.json, plugin.json and README.md if needed.
2. Push to a **public** GitHub repo named `agenci-pl`. A private repo makes every user connect GitHub.
3. Test as a user on a fresh paid account: Plugins → + → Add marketplace → Add from a repository → URL → add "Agenci PL" → new chat → `/agenci:kreator`, then `/agenci:sklep`.
4. Add screenshots at the `<!-- ZRZUT EKRANU -->` markers in README.md.
5. Optional: submit to Anthropic's community directory from claude.ai/settings/plugins/submit.

## Not verified yet

- That the store can read `katalog/` files in claude.ai chat. It should, because skill folders are readable in the code sandbox, but test it.
- That `propose_skills` (the save card) appears in chats started from a plugin skill on your users' plans. If it doesn't, the store falls back to a downloadable ZIP.
- The exact button labels on the claude.ai Plugins page. They change, so keep the README screenshots current.

## Free plan

Plugins require a paid plan. For Free users, offer the builder as a plain skill ZIP (folder `kreator-agentow/` with SKILL.md). Note that this copy's commands won't have the `agenci:` prefix.
