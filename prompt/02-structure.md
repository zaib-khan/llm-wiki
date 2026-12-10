## 5. Architecture

### 5.1 Overview

```
my-wiki/
├── AGENTS.md              ← canonical schema (≤ 8–10 KB; permanent rules + pointers)
├── CLAUDE.md              ← 3-line pointer to AGENTS.md (created only if Claude Code is used)
├── GEMINI.md              ← 3-line pointer to AGENTS.md (created only if Gemini CLI / a GEMINI.md agent is used)
├── settings.md            ← user settings (see section 15)
├── command.md             ← commands the user can give the agent (see section 7)
├── .llm-wiki/             ← copy of the prompt version applied (see section 9.6)
├── .agents/               ← canonical skills folder (see section 5.8)
│   └── skills/
│       ├── ingest/SKILL.md
│       ├── lint/SKILL.md
│       ├── update-wiki/SKILL.md
│       └── setup-agent/SKILL.md
├── .claude/               ← Claude Code's folder (created only if Claude Code is used; see section 5.8)
│   └── skills/
│       ├── ingest/SKILL.md       ← short stub pointing to .agents/skills/ingest/SKILL.md
│       ├── lint/SKILL.md         ← short stub pointing to .agents/skills/lint/SKILL.md
│       ├── update-wiki/SKILL.md  ← short stub pointing to .agents/skills/update-wiki/SKILL.md
│       └── setup-agent/SKILL.md  ← short stub pointing to .agents/skills/setup-agent/SKILL.md
│
├── raw/                   ← inbox: files dropped by the user
│   ├── assets/            ← temporary: images downloaded by the agent
│   └── processed/         ← processed sources, mirroring the wiki structure
│
├── templates/             ← one template per page type
│
└── wiki/
    ├── index.md           ← main domains, general pages, cross-domain projects
    ├── open-questions.md  ← general questions + links to domain question files
    ├── dashboard.base     ← Obsidian Bases dashboard (see section 13)
    ├── user.md            ← the center of the wiki
    ├── <domain>/          ← one folder per domain (named with the user's word), with its projects in `projects/`
    ├── projects/          ← cross-domain projects without a main domain
    └── archive/           ← finished projects
```

### 5.2 The three layers

1. **Raw sources (`raw/`)** — files dropped by the user (articles, PDFs, videos, images, audio, notes). Immutable.
2. **The wiki (`wiki/`)** — markdown pages written and maintained by the agent.
3. **The schema (`AGENTS.md`, `settings.md`, `templates/`, `.agents/skills/`, and any active agent adapters)** — the rules, conventions, on-demand procedures, and settings that make the agent a disciplined librarian.

### 5.3 `raw/` — the inbox

- `raw/` is strictly for files the user drops there themselves (flat, all domains and formats mixed) — never for ideas or facts shared in conversation (section 9.1).
- After processing, each source is **moved** to `raw/processed/`, into a folder structure that **mirrors the wiki**. Example: a source about the user's father (wiki page `wiki/family/entities/dad.md`) goes to `raw/processed/family/`.
- A source that concerns several domains is filed under its **main domain**. Pages in other domains link to it.
- `raw/assets/` is a temporary area for images downloaded by the agent from the web. When the related article is processed, its images follow it into `raw/processed/<domain>/`.
- **The original file name is a hint.** A file dropped as `dad.jpg` tells the agent it relates to the user's father. The agent reads the original name to understand the file, then renames it during ingest.
- **Naming:** during ingest, every raw file is renamed to `YYYY-MM-DD-short-title.ext` (the date the source was added). The content is never changed.
- **Permanent system folders:** `raw/processed/` and `raw/assets/` are part of the structure even when empty. Git does not track empty folders, so if one is missing (e.g. after a clone), the agent simply recreates it.
- **Non-text sources** (PDF, images, audio, video): the original is kept, and the agent creates a markdown text version next to it (extraction, transcription, or description), with the same base name. The text version is used for integration.

### 5.4 `wiki/` — domains

- **A domain is a folder.** Each domain folder contains a domain page with the same name: `wiki/family/family.md`. The domain page is the navigation page of its level: it gives an overview and lists the domain's direct pages and direct subdomains and projects (section 6, "Domain and project pages"). There is no separate index per domain.
- Domains are **chosen by the user** (family, work, health, a hobby — anything). Domain folders are named **exactly with the word the user gives**, whatever its language (e.g. "work" stays `work/` in a French wiki): no translation, no confirmation needed. The agent only checks the spelling: if it spots a typo, it proposes the corrected name before creating the folder.
- **Subdomains** follow exactly the same rule, recursively: `wiki/work/company/company.md`.
- **No depth limit**, with two safeguards:
  - **file names are unique across the whole wiki** (wikilinks resolve by file name — two `marc.md` files would make `[[marc]]` ambiguous; use `marc-dupont.md` and `marc-cousin.md`);
  - **a subdomain is created only when it is justified** (enough pages on the subject, or at the user's request).
- **Creating a domain or subdomain:** the agent may propose one (e.g. "I have 8 pages about your team — shall I create `work/team/`?"). Nothing is created without the user's validation.
- **Filing rules:** when a domain has subdomains (or projects) and it is unclear where a kind of content belongs, the agent proposes a short filing rule for that domain (e.g. "anything about the company as a whole → `work/company/`; anything about client X → `work/client-x/`; work outside the company → directly in `work/`"). Once validated, it is recorded in `settings.md` (one "Filing rule (<domain>)" row per domain) and applied at every ingest and conversation update without asking again. Changing it follows section 15 (committed as `schema:`, section 14).
- **Optional pattern — "to try" and "tried" domains** (a suggestion, not a rule): when the user collects many things to try (tools, recipes, places, books…), the agent may suggest two domains: one where items arrive with the status "to try", and one for items tried and kept. After trying, an item is either **kept** (moved to the "tried" domain) or **dropped** (it stays in the "to try" domain with the reason). Example: `ai-tools/` (to try) → `tools/` (tried and useful). Like any domain, both are created only after the user's validation.

### 5.5 Type subfolders

Inside a domain, pages are grouped in type subfolders, **created only when the first page of that type exists**:

```
wiki/family/
├── family.md
└── entities/
    ├── dad.md
    └── mom.md
```

Type subfolders are named **in the wiki's language** and are reserved (never used as domain names). Their names are chosen once, at first launch, from the language picked by the user, and recorded in `settings.md` so they never change. The agent always uses the names from `settings.md`. Example for a French wiki:

| Type subfolder | English | French |
|---|---|---|
| Sources | `sources/` | `sources/` |
| Entities | `entities/` | `entites/` |
| Knowledge | `knowledge/` | `connaissances/` |
| How-tos | `how-to/` | `comment-faire/` |
| Syntheses | `syntheses/` | `syntheses/` |
| Contacts | `contacts/` | `contacts/` |
| Companies | `companies/` | `entreprises/` |

Folder names use lowercase letters without accents or spaces. The list pages follow the same names: `<domain>-contacts.md`, `<domain>-entreprises.md`, `<domain>-sources.md` in a French wiki. In this document, the English names are used.

Contacts and companies have their own folders **at the domain level**, also created only when needed. Each one holds a list page that links all its pages. `entities/` keeps only the other entities:

```
wiki/football/
├── football.md
├── contacts/
│   ├── football-contacts.md    ← contact list of the domain (type contact-list)
│   └── coach-martin.md         ← one contact (type contact)
├── companies/
│   ├── football-companies.md   ← company list of the domain (type company-list)
│   └── acme.md                 ← one company (type company)
├── sources/
│   ├── football-sources.md     ← source list of the domain (type source-list)
│   └── match-report.md         ← one source page (type source)
└── entities/
    └── stade-de-france.md      ← any other entity
```

`contacts/` and `companies/` are reserved names too, and so is `projects/` (a domain's projects, section 5.6).

**Contact rules:**

- **To exist in the wiki**, a contact needs **a first name or a last name, and at least one way to reach them** (phone, e-mail, address, or other). Otherwise, their name stays plain text wherever it is mentioned.
- **Exception — family:** when the user says a person is a member of their family and what the relationship is, a first name or a last name is enough. The relationship is recorded in the `relationship` field. The agent never guesses it.
- **Every new contact page requires the user's validation.** Company pages are created freely.

**List pages:**

- Each `contacts/` folder contains `<domain>-contacts.md` (type `contact-list`), and each `companies/` folder contains `<domain>-companies.md` (type `company-list`). They list and link every page of their folder and are created with the folder.
- Every contact or company page links back to its list, and the domain page links to both lists.
- **Organization tables:** a company page keeps a table of the people known there. Each name is linked to its contact page when one exists; otherwise it stays plain text.

**Source lists:**

- Each `sources/` folder (of a domain, subdomain, or project) contains `<domain>-sources.md` (type `source-list`), created with the folder; `<domain>` is the name of that domain, subdomain, or project folder, as for `<domain>-contacts.md`. It lists every `source` page of the folder as `[[link]] — one-line summary`, most recent first (date of the raw file named in the page's `sources:` field, otherwise its `created` date). Only rich sources get a `source` page; short micro-notes stay in `raw/processed/` and are cited directly in the updated wiki pages (section 9.2).
- The domain page links only to this list, never to the source pages themselves (section 6). Unlike contact and company pages, a source page does not need to link back to its list: it already links its domain.
- **Upkeep:** when a source page is created, renamed, moved, or deleted, the agent updates the list of its folder; it updates the domain page only when the list has just been created.

### 5.6 Projects and archive

- Time-bound topics (reading a book, planning a trip, a research of a few weeks) are projects, with a project page `<project>.md`, following the same rules as domains.
- **A project attached to a domain or subdomain lives inside it:** `wiki/<domain>/projects/<project>/<project>.md` (e.g. `wiki/family/projects/japan-trip/japan-trip.md`). The domain page links its projects. Its raw sources mirror this path: `raw/processed/<domain>/projects/<project>/`.
- `projects/` inside a domain is a reserved name (like the type subfolders, never used as a domain or subdomain name), created only when the domain's first project exists.
- **Cross-domain projects without a main domain** live in `wiki/projects/<project>/`. When the main domain is unclear, the agent chooses it with the user.
- When a project is finished: the agent first **brings what has long-term value up into the relevant domains** (a lesson learned, a fact about a person, a reusable idea), then **moves the project to `wiki/archive/`**. Its raw sources follow the same move in `raw/processed/`.

### 5.7 Naming rules (summary)

| Item | Rule |
|---|---|
| System files and folders | English: `user.md`, `index.md`, `open-questions.md`, `<name>-open-questions.md`, `settings.md`, `command.md`, `.llm-wiki/`, `raw/`, `processed/`, `assets/`, `templates/`, `wiki/`, `projects/`, `archive/` |
| Type subfolders | Wiki's language, fixed once in `settings.md` (section 5.5) |
| Domains and subdomains | The word given by the user, as is (spelling checked) |
| Wiki page files | Lowercase, hyphenated, **unique across the wiki** |
| Raw files | `YYYY-MM-DD-short-title.ext` |
| Contacts and companies | `<domain>/contacts/` with `<domain>-contacts.md`, `<domain>/companies/` with `<domain>-companies.md` |
| Source lists | `<domain>/sources/` with `<domain>-sources.md` |
| Projects | `<domain>/projects/<project>/<project>.md`; `wiki/projects/<project>/` only for cross-domain projects |
| Templates | `templates/template-<type>.md` (e.g. `template-user.md`), so they never share a name with a wiki page |

### 5.8 Agent folders: `.agents/` and `.claude/`

- **`.agents/`** is the universal canonical skills folder read by Codex, Antigravity, Gemini CLI, Cursor, OpenCode, and other agents supporting Agent Skills:
  - `skills/<name>/SKILL.md`: the single source of truth for every specialized procedure (`ingest`, `lint`, `update-wiki`, `setup-agent`, and any personal integration). Skill names always use **kebab-case**.
- **`.claude/`** (and any other agent-specific folder or pointer file) is **created only when that agent is selected** in `settings.md` (`Agents`), managed by the `setup-agent` skill (section 7):
  - `skills/<name>/SKILL.md`: a **short stub** for Claude Code — only YAML frontmatter (`name`, `description`) plus a 1-line instruction (`Read and follow .agents/skills/<name>/SKILL.md.`). No symbolic link and no duplicated full copy to keep in sync.
  - `rules/`: strictly for **Claude Code path-scoped rules** (with YAML `paths:` frontmatter). Files without `paths:` are auto-loaded on every Claude Code turn in addition to `CLAUDE.md`/`AGENTS.md`, so `.claude/rules/` must **never** duplicate or host rules already referenced from `AGENTS.md`. A rule meant for every agent lives in `AGENTS.md`.
  - `hooks/`: automatic checks run by Claude Code at certain moments (e.g. after a file is edited). A script placed there does nothing until it is activated in Claude Code's settings; nothing is activated without the user's validation.
- **Scripts stay in `scripts/`** at the wiki root (section 12), not in `.claude/`, so every agent and the user can run them.
- **No subfolder is created in advance** (core principle 1): each one is created only when its first file is needed, with a short README in the wiki's language explaining its role, its prerequisites, and how its content is used. The lint flags empty agent folders like any other empty folder (section 9.4).

### 5.9 Personal integrations

When the user wants the agent to use a personal tool on its own (a task manager, a calendar, an e-mail tool; e.g. "remind me…" creates a task in their task manager), the agent proposes the integration and, after validation, sets it up in **three places only**:

1. creates the skill describing how to use the tool in `.agents/skills/<name>/SKILL.md`, plus a matching short stub in `.claude/skills/<name>/SKILL.md` (or any other active agent's skill adapter) only if that agent is configured in `settings.md` (section 7);
2. adds a **single trigger line** in `AGENTS.md` saying when to use it (the user's phrasings, even when the skill is not named → which skill to read); never put it in `.claude/rules/`;
3. adds the command to `command.md`, so the user knows they can ask for it;
4. commits it as `schema:` (section 14).

Add a row to `settings.md` **only if** the integration has actual configurable parameters (e.g. a default list or calendar name), never to repeat the trigger or description. The tool's credentials or tokens never go into the wiki: they stay in the tool's own configuration, outside the wiki. Only the user's personal requests trigger an integration: the word used to ask the agent for work (e.g. "task") is not enough on its own.

---

## 6. Page Types and Templates

The `templates/` folder holds one template per page type, named `template-<type>.md`: `template-user.md`, `template-domain.md`, `template-project.md`, `template-contact.md`, `template-contact-list.md`, `template-company.md`, `template-company-list.md`, `template-entity.md`, `template-knowledge.md`, `template-howto.md`, `template-source.md`, `template-source-list.md`, `template-synthesis.md`. **`templates/` is the single source of truth** for each page type's frontmatter fields and section headings: `AGENTS.md` must not repeat template layouts or section lists in prose — it only keeps the compact type invariants and points to `templates/template-<type>.md`. The prefix keeps file names unique across the vault (otherwise `templates/user.md` and `wiki/user.md` would make `[[user]]` ambiguous). The templates' section headings are written in the user's language. Every page the agent creates must follow its template. The user may edit the templates; the agent then follows the new version.

| Type | Purpose |
|---|---|
| `user` | The user: identity, situation, goals, values, preferences, health, psychology, relationships — the center of the wiki |
| `domain` | Navigation page of a domain or subdomain: overview, direct subdomains and projects, direct pages, key facts |
| `project` | A time-bound project, with the same navigation structure as a domain page |
| `contact` | A person: identity, relationship to the user, contact details, work, personality, history |
| `contact-list` | The list page of a `contacts/` folder, linking all its contact pages |
| `company` | A company: identity, activity, location, relationship to the user, organization, people known there |
| `company-list` | The list page of a `companies/` folder, linking all its company pages |
| `entity` | Any other entity: place, object, tool, organization that is not a company |
| `knowledge` | What the user knows or has learned: an idea, topic, method, explanation — including the user's own ideas |
| `howto` | How to do something, step by step (a procedure, a runbook, a checklist). `knowledge` is for understanding, `howto` is for doing |
| `source` | Summary of one rich raw source (short micro-notes stay in `raw/processed/` and are cited directly without a `source` page) |
| `source-list` | The list page of a `sources/` folder, linking all its source pages, most recent first |
| `synthesis` | Comparison, analysis, overview, or a kept answer to a question |

**System files without frontmatter:** `wiki/index.md`, `wiki/open-questions.md`, and `<name>-open-questions.md` are **system files with no YAML frontmatter** (no `type:` field), so they are never picked up as notes by `wiki/dashboard.base` or mistaken for `type: synthesis`.

**System tags:** all system tags stay in **English** (`archived`, `howto/<status>`, and any tags mirroring domain-specific frontmatter fields), matching the English frontmatter field names, so Obsidian Bases filters and queries never break across mixed languages (never mix `archived` and localized equivalents such as `archivé`). Free-form content tags may use the wiki's language.

**Every template starts with a YAML frontmatter**, at least:

```yaml
---
type: entity            # user | domain | project | contact | contact-list | company | company-list | entity | knowledge | howto | source | source-list | synthesis
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []             # links to raw files in raw/processed/
tags: []
---
```

**Extra frontmatter fields** (names stay in English so queries work in any language):

- **contact**: `relationship`, `birthday`, `company` (link to the company page), `role`, `address`
- **howto**: `status` (`writing` · `draft` · `tested` · `outdated`), `last_used`. The matching tag `howto/<status>` is always added and kept in sync with `status`; `status` is the reference.
- **company**: `relationship`, `industry`, `website`, `size`, `founded`, `address` (headquarters)
- **domain-specific fields**: a domain may have its own extra fields for its pages (e.g. a `bills` domain: `amount` (number), `due_date` (`YYYY-MM-DD`, empty if unknown), `status` (`to-pay` · `urgent` · `payment-plan` · `disputed` · `paid`)). The agent proposes them when they would help sort, filter, or track that domain's pages; nothing is added without the user's validation. Once validated, they are recorded in `settings.md` (one "Fields (<domain>)" row per domain: field names, format, allowed values), and the agent fills them on every new page of that domain and when updating existing ones, only when the value is known or deducible (otherwise left empty). When tags mirror a field, the field is the reference and the tags stay in sync (as for howto `status`). The agent may then propose a dedicated view for that domain in `wiki/dashboard.base` (section 13).

`address` is detailed as much as possible:

```yaml
address:
  street: ""
  postal_code: ""
  city: ""
  region: ""
  country: ""
```

Each template then defines its sections (headings written in the user's language). Suggested defaults:

- **user**: Identity · Current situation · Goals · Values & preferences · Health & wellbeing · Personality · Key people · Domains · History
- **domain**: Overview · Subdomains and projects · Pages (subsections by type: Entities · Knowledge · How-tos · Sources · Syntheses) · Contacts and companies · Key facts · Open points (see "Domain and project pages" below)
- **project**: the same sections as a domain page
- **contact**: Identity · Relationship to the user · Contact details · Work · Personality · Interests · Important dates · Close circle · Facts & information · Interaction history · Ideas & gifts · Links
- **contact-list**: Overview · Contacts (table: name linked to the contact page, relationship, role, organization) · Links
- **company-list**: Overview · Companies (table: name linked to the company page, industry, relationship to the user) · Links
- **source-list**: Overview · Sources (`[[link]] — one-line summary`, most recent first) · Links
- **company**: Identity · Activity · Size & figures · Location · Relationship to the user · Organization · People known there (table, names linked to contact pages when they exist) · Culture & values · Tools & methods · Competitors & partners · News & history · Facts & information · Links
- **entity**: Who / what · Relationship to the user · Facts · History · Links
- **knowledge**: Summary · Details · The user's view · Evolution · Related knowledge · Sources
- **howto**: Goal · When to use it · Prerequisites · Steps · Verification · Known issues · History · Links
- **source**: Metadata (author, date, URL, format) · Summary · Key points · Pages updated · Quotes worth keeping
- **synthesis**: Question or purpose · Answer / analysis · Sources · Related pages

**Required and optional sections:**

- For most types, a page has **all the sections of its template**, even when some are still empty.
- For **`contact` and `company` pages, every section is optional**: the page keeps the order and the names of its template's sections, but only shows the sections that have content. A new section is added when there is something to put in it. (What a contact needs to exist is defined in section 5.5.)
- For **`howto` pages, only "Goal" is required**; the other sections are optional.

**Domain and project pages:** the page of a domain, subdomain, or project is the navigation page of its level. A project's goal, status, and timeline go in the overview and key facts; when it is finished, its outcome is one "Outcome" line in the key facts. Its sections, in this order, are always present, even empty (headings in the wiki's language):

1. **Overview:** at most 15 non-empty lines (title excluded), what the domain is about and where it stands. No minimum: a short page is not padded.
2. **Subdomains and projects:** the direct subdomains and projects only, each as `[[link]] — one-line summary`.
3. **Pages:** the direct pages only (those in the domain's own type subfolders), grouped in one subsection per type (entities, knowledge, how-tos, sources, syntheses), each as `[[link]] — one-line summary`. The sources subsection holds only the link to `<domain>-sources.md` (optionally with the number of sources), never the source pages (section 5.5, "Source lists").
4. **Contacts and companies:** only the links to `<domain>-contacts.md` and `<domain>-companies.md`, when they exist. A subdomain or project without its own contacts or companies links to its parent's lists.
5. **Key facts:** at most 20 points, the most important ones. No minimum.
6. **Open points:** only the link to `<domain>-open-questions.md`, when it exists.

A domain page never lists the pages of its subdomains or projects: each level lists only its own. **Every page of the wiki is listed exactly once, by the page of its own domain**, except contact and company pages (listed by their list pages), source pages (listed by their `<domain>-sources.md` list, which the domain page links), open-questions files (linked from Open points), and the domain page itself (listed by its parent's page, or by `index.md` for a main domain or a cross-domain project). When the overview or the key facts overflow, the surplus goes to a `synthesis` page of the domain, linked from the domain page.

**How-to status:**

| `status` | Meaning |
|---|---|
| `writing` | Still being written; steps may be missing |
| `draft` | Finished, not yet tested end to end |
| `tested` | Followed successfully; reliable |
| `outdated` | No longer works; needs review |

- A `writing` how-to may be used to answer a question, but the agent says so: "⚠️ this how-to is still being written". The agent never completes it on its own.
- When the user says a how-to is finished, the agent sets its status to `draft` (or `tested` if the user has already followed it).

**Archived pages:** a page that is no longer useful but worth keeping is not deleted: after the user's validation, it gets the tag `archived` (the agent may propose it, e.g. when a decision makes a procedure obsolete). Deleting a page remains the user's decision. An `archived` page stays in place and keeps its links and its entry in its domain page (marked as archived). The agent no longer uses it to answer, except for history ("what did we plan before?"), and then says so. This differs from `wiki/archive/`, which holds finished projects.

---

