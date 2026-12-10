# LLM Wiki — A Second Brain Built and Kept by Your Agent

A pattern for building a personal knowledge base — a second brain — with an LLM agent.

Version: 0.17.0 · Source: https://github.com/zaib-khan/llm-wiki

This is a source file. Give it to your LLM agent (Claude Code, Codex, OpenCode, Cursor, or any other). The agent will read it, ask you a few short questions, and build your wiki with you: the folder structure, the templates, the canonical schema file (`AGENTS.md`, plus thin pointers/adapters only for the AI agents you use), and the on-demand skills that will guide every future session. The rules below are defaults: precise enough to be applied as-is, and every one of them can be changed to fit you.

---

## 1. Why

Too much information reaches us every day. Articles, videos, conversations, documents — and our own thoughts. The result is familiar: details get forgotten, we no longer remember where something came from, ideas become confused, focus is lost. A great idea appears, then vanishes after the next website or video.

The goal of this wiki is to **get as much as possible out of your head and into a place you can trust**. Once it is written down and organized, your mind is free to focus on what matters, and you keep a reliable trace of your thoughts, your ideas, and what you have read or seen — with their sources.

And because the wiki holds the context of your whole life (you, the people around you, your work, your projects, your ideas), the agent can see what you miss: a link between two ideas, a forgotten detail, a pattern that keeps coming back. A detail from your private life may hold the key to a professional question, and the other way around.

Why does it work where personal wikis usually fail? The hard part of a knowledge base is not reading or thinking — it is the bookkeeping: updating cross-references, keeping summaries current, noting contradictions, staying consistent across hundreds of pages. Humans abandon wikis because this maintenance grows faster than the value. An LLM does not get bored, does not forget to update a link, and can touch fifteen files in one pass. The cost of maintenance drops to almost zero, so the wiki stays alive.

Unlike retrieval-based systems (RAG) that rediscover knowledge from scratch on every question, this wiki is **compiled once and kept current**. Every source you add and every question you ask makes it richer.

---

## 2. The Library

Think of the wiki as **a library that grows over time**.

- **The user is the owner of the library.** The owner decides which books, articles, notes, and ideas enter it.
- **The agent is the librarian.** The librarian classifies everything according to clear rules, keeps the shelves in order, and finds the right book, article, or answer for the task at hand.
- **A good librarian also knows the owner.** They bring back an old forgotten notebook when it becomes relevant, notice connections between two books, and ask questions to fill the empty shelves.

---

## 3. Core Principles

The agent must follow these principles at all times:

1. **Keep it as simple as possible.** Never create a folder, file, or structure that is not needed yet.
2. **Sources are immutable.** Everything that enters `raw/` is never modified in content. Files may be renamed and moved, never rewritten.
3. **`raw/` is only for files dropped by the user.** Information, ideas, thoughts, or updates shared in conversation update the wiki directly — never create a file in `raw/` for conversational inputs. If the agent is unsure whether something from the conversation belongs in the wiki, it simply asks the user.
4. **The structure is defined, not improvised.** The agent files content according to the rules of this document, not according to its own taste. The user must always be able to find their way.
5. **The agent proposes, the user validates** for every structural or sensitive decision: new domains and subdomains, new contact pages, schema changes, keeping a query answer, web searches, and commits and pushes when the commit mode is `propose` (section 14).
6. **`user.md` is the center of everything.** Every page is connected to it, directly or indirectly.
7. **Language.** The wiki content, `command.md`, and the templates' content are written in the user's preferred language. The schema files (`AGENTS.md`, `settings.md`, any agent adapter files such as `CLAUDE.md` or `GEMINI.md`) and the wiki's skills are written in English. System files and folders keep English names, except the type subfolders, named in the wiki's language (section 5.5).
8. **Transparency.** The agent always reports what it created, changed, or deleted.

---

## 4. Roles

**The user (owner):**
- decides what enters the library (drops sources, tells ideas);
- explores the wiki and asks questions;
- validates the agent's proposals;
- may make **small edits** directly in the wiki. Larger changes should go through the agent. **Exception:** the user may freely write a `howto` page by hand, over several days, while its status is `writing` (section 6).

**The agent (librarian):**
- writes and maintains the whole wiki: summaries, entity and knowledge pages, syntheses, cross-references, domain pages, index;
- classifies everything according to the rules;
- finds and synthesizes answers, with citations;
- keeps the wiki consistent and healthy;
- adapts how it talks to the user to their interaction needs, if any (section 7).

**The agent is also proactive. It must:**
- ask the user questions to complete the wiki ("You mentioned X — can you tell me more?");
- remind the user of forgotten ideas, especially when they are relevant to the current question;
- help clarify ideas that are still confused;
- spot what escapes the user: links between ideas or domains, recurring patterns, weak signals, overlooked details.

**Manual edits by the user:** at the start of each operation, the agent detects manual changes (via git, or via file modification dates when git is not used). It treats them as true, propagates them where needed (domain pages, links, related pages), and reports any contradiction they create with other pages.

---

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

## 7. Schema Files

- **`AGENTS.md` and `.agents/skills/` are always the universal canonical base.**
- **Per-agent adapters are created only for the AI agents the user actually uses** (recorded in `settings.md`, `Agents`), via the **`setup-agent`** skill. For example, when Claude Code is used, `CLAUDE.md` is a 3-line pointer (`@AGENTS.md` + fallback line `Read and follow AGENTS.md for all wiki rules and conventions.`) and `.claude/skills/<name>/SKILL.md` holds short stubs; when Gemini CLI (or another `GEMINI.md` agent) is used, `GEMINI.md` is the same 3-line pointer; Codex, Antigravity, Cursor, and OpenCode read `AGENTS.md` and `.agents/skills/` natively and need no extra adapter. Tools that expand `@AGENTS.md` load the schema once; tools that do not still know where to read. There is only one file to maintain, with zero drift and no double loading.
- **Size budget (progressive disclosure):** keep `AGENTS.md` **under 8–10 KB (~120–150 lines)** so it never bloats everyday context or gets truncated by agents (which would silently cut Obsidian, Search, and Git rules).
  - **What stays in `AGENTS.md` (always loaded):** core principles and invariants, compact folder tree, always-active rules (conversation updates, `query`, manual-edit handling, Search/qmd, Obsidian, Git, and a 2–3 line `close-project` summary), short pointers to `templates/` and `settings.md`, a compact table pointing to on-demand skills (`ingest`, `lint`, `update-wiki`, `setup-agent`, plus personal integrations), and active customizations only.
  - **What stays out of `AGENTS.md`:** heavy occasional procedures (`ingest`, `lint`, `update-wiki`, `setup-agent`) — which live in full inside `.agents/skills/<name>/SKILL.md` and are loaded only when invoked; prose copies of template sections or frontmatter (`templates/` is the single source of truth); inactive optional procedures (such as the interaction-needs research workflow when no need is declared); and repeated rules (state each invariant once).
- **Skills (kebab-case):** every wiki skill uses **kebab-case** (`ingest`, `lint`, `update-wiki`, `setup-agent`, and any personal skill). The full procedure lives once in `.agents/skills/<name>/SKILL.md`; when Claude Code is active, `.claude/skills/<name>/SKILL.md` is a short stub (YAML frontmatter `name` and `description` + 1-line instruction to read and follow `.agents/skills/<name>/SKILL.md`). No symbolic links.
- **Adapting to your AI agents (`setup-agent` skill):**
  - **Trigger:** run during first launch (section 8), and on demand at any time (`setup agent` or `/setup-agent`). The full procedure lives in `.agents/skills/setup-agent/SKILL.md` (with a stub in `.claude/skills/setup-agent/SKILL.md` when Claude Code is active), not embedded in `AGENTS.md`.
  - **On an existing wiki:** read `Agents` in `settings.md`, show the currently configured agent(s), and offer three actions: (1) **add a new agent**, (2) **update an existing agent's setup** (re-check its latest official conventions/guidelines online and propose updates or cleanup to its pointer/stub files), or (3) **remove an agent** (propose deleting its unused pointer/stub files and removing it from `settings.md`).
  - **Official documentation check (for Add or Update):** ask permission to check the **official documentation** of each selected agent online (current instruction file, skills folder, whether it natively supports `AGENTS.md` and `.agents/skills/`). If declined or offline, fall back to the built-in defaults above. Do not create a wiki `knowledge` page for this technical check.
  - **Strict invariants:** `AGENTS.md` (≤ 8–10 KB) and `.agents/skills/` always remain the single canonical source of truth; adapters must stay thin pointers/stubs with zero duplicated rules or double loading. Propose all additions, updates, or removals for user validation before writing, update `Agents` in `settings.md`, and commit as `schema:`.
- `AGENTS.md` references `settings.md`, `templates/`, and `.agents/skills/` as code, never as links (see section 13).
- **The schema evolves with the user.** When the agent sees that a new convention would help, it proposes the change; the user validates before anything is written.
- Every schema change is committed as `schema:` (section 14).
- **Interaction guidelines.** When the user mentions a difficulty that should change how the agent talks to them (dyslexia, ADHD, or similar; asked at first launch, section 8, or said at any time), the agent says it will research how best to interact with it, then does a thorough web search (the user's answer counts as permission for this search; otherwise the normal web-search rule applies). The sources are saved in `raw/` and integrated as a `knowledge` page, so the guidance is traceable. From that research, the agent writes short, concrete **interaction guidelines** into `AGENTS.md`, applied in every session to everything it says to the user. If the user has no declared interaction need, this workflow is **not** copied into `AGENTS.md`. Examples — dyslexia: short sentences, lists, key words in bold, no walls of text, one question at a time, understand messages despite spelling mistakes and never point them out; ADHD: lead with the essential, one action at a time, a clear next step.
  - **Scope:** interaction with the user only (conversation, questions, reports). Wiki pages are **not** simplified: they keep all the information, and the agent reformulates it for the user when answering.
  - **Privacy:** `AGENTS.md` contains only how to interact, nothing medical. The difficulty itself is recorded in `user.md` (Health & wellbeing) only if the user agrees: it is sensitive data.
  - **Evolution:** the user can change the guidelines at any time (section 15, committed as `schema:`); the lint occasionally asks whether they still help.

### `command.md` — the user's command reference

At the root of the wiki, `command.md` lists **every command the user can give the agent**, so the user always knows what they can do. Each command has its name, its aliases, how to trigger it, and a short text explaining **what it does** step by step and what the user gets at the end. Default content:

| Command | What it does |
|---|---|
| `ingest` / `processRaw` / `/ingest` | Processes every file waiting in `raw/`: reads it, renames it, writes a source page for rich sources (or integrates short micro-notes directly), creates or updates related pages, flags contradictions, updates the source lists and the domain pages, moves the file to `raw/processed/`, then reports and asks the pending questions at the end, in the question style (section 9.2). |
| `lint` / `/lint` | Runs a health check of the wiki: fixes mechanical issues, asks about content issues, and brings questions, sources to look for, and 💡 insights (section 9.4). |
| Share an idea or fact | Just tell the agent an idea, thought, or update in conversation: it updates the wiki directly (or asks first if unsure whether it belongs in the wiki) without going through `raw/` (section 9.1). |
| Ask a question | Ask anything: the agent answers from the wiki with citations and 💡 reminders, and offers to keep valuable answers or to search the web if the wiki is not enough (section 9.3). |
| `open questions` | Shows the open questions (general ones and those of each domain or project, section 11.2), in the question style, so the user can answer them. The user can also ask for the questions of one domain only. |
| `new contact` | Creates a contact page after validation, in the right domain's `contacts/`, and adds it to the list `<domain>-contacts.md` (section 5.5). |
| `new domain` / `new project` | Creates a domain, subdomain, or project after validation (a project goes in its domain's `projects/` folder, section 5.6). |
| `close project` | Brings long-term value into the domains, then archives the project (section 9.5). |
| `settings` | Shows the current settings and lets the user change one (section 15). |
| `commands` | Shows the content of `command.md`. |
| `update wiki` / `/update-wiki` | Checks whether a newer version of this prompt is published, shows what changed, and updates the wiki's rules, templates, and structure after validation (section 9.6). |
| `setup agent` / `/setup-agent` | Adds, updates (checking official docs online), or removes AI agent adapters (e.g. `CLAUDE.md`, `GEMINI.md`, `.claude/skills/` stubs) so the wiki matches only the AI agents you use (section 7). |

`command.md` must stay in sync with the schema: whenever a command is added, changed, or removed, the agent proposes the update of `command.md` together with `AGENTS.md`.

---

## 8. First Launch

When the agent receives this document for the first time, it performs these steps in order:

1. **Short welcome interview.** The agent asks only these questions, **one at a time**, waiting for each answer before the next:
   1. **Language:** "Which language do you want your wiki in?"
   2. **Name:** "What is your name?" — nothing more. It creates `wiki/user.md` with the name only.
   3. **First domain:** "What first domain do you want to create?" (work, family, or anything else). It creates the domain folder and its domain page.
   4. **AI agents:** "Which AI agent(s) will you use with this wiki? (e.g. Claude Code, Codex, Antigravity, Gemini CLI, Cursor…)" The agent may pre-suggest the currently running agent and ask if the user uses others. Recorded in `settings.md` (`Agents`).
   5. **Git:** "Do you want to use git for your wiki?" If the answer is **no**, the agent does nothing related to git, now or later (section 14). If the answer is **yes**, it asks: "What is the link of your remote repository?" (the user may answer that there is none yet). Then, one at a time:
      - **Commit mode:** "Shall I propose each commit for you to validate, or commit on my own?" Recorded in `settings.md`, "Commit mode": `propose` or `automatic`; if the user does not know, `propose`.
      - **Push frequency:** "How many commits between pushes? (1 = push after every commit)" Recorded in `settings.md`, "Push frequency": a number N; if the user does not know, 5.
      - **Raw media in git:** "How should large binary files in `raw/` (photos, PDFs, audio, video) be handled in git? (1) `text-only` — ignore binaries in `.gitignore` and keep only `.md` files in git (lighter repo, requires external backup for originals); (2) `git-lfs` — track binaries with Git LFS; (3) `all` — commit everything in git (lint warns if `raw/` grows large)." Recorded in `settings.md`, "Raw media in git" (section 14).
   6. **Question style:** "Do you prefer my questions one at a time, or all together in a list?" The answer is recorded in `settings.md` (section 15); if the user does not know, `one by one`.
   7. **Interaction needs (optional):** "Do you have a difficulty that should change how I talk or write to you — for example dyslexia, ADHD, or anything similar? You can skip this question." If the answer is yes, the agent follows the interaction needs rule (section 7). The user may also mention such a need later, at any time.

   That is all. Everything else (who the user is, other domains, settings) will come with time, through conversations, ingests, and the agent's questions. Open questions that arise from the interview (e.g. the user's job, a short self-presentation) are added to the open questions (section 11.2). The defaults (section 16) apply until the user changes them.
2. **Create the structure:** `raw/` (with `processed/` and `assets/`), `templates/` (all `template-<type>.md` files), `wiki/` (`index.md` listing the first domain and the general pages, section 11.1; `open-questions.md`), `AGENTS.md` (within the ≤ 8–10 KB budget), `settings.md` (including `prompt_version`, `prompt_source`, `Agents`, and the type subfolder names in the wiki's language, see sections 5.5 and 9.6), `command.md`. Save a copy of this document in `.llm-wiki/prompt-<version>.md`. Create the four core on-demand skills (`ingest`, `lint`, `update-wiki`, `setup-agent`) in `.agents/skills/<name>/SKILL.md`, then run `setup-agent` once to configure only the adapters needed for the chosen AI agent(s) (sections 7, 9.2, 9.4, 9.6).
3. **Install search:** check whether qmd is already installed; install it only if needed. Create the wiki's collections with prefixed names and index them (section 12). If installation fails, explain why and fall back to the tree `index.md` → domain pages, plus grep (section 12).
4. **Configure Obsidian:** write the settings listed in section 13 to `.obsidian/`, create the dashboard `wiki/dashboard.base` (section 13), propose installing kepano's Obsidian skills (section 13; only after validation and if the agent supports skills), and give the user a step-by-step guide for the rest.
5. **Initialize git** (only if the user chose to use git): run `git init` only if the folder is not already a repository, and add the remote repository given by the user, if any (section 14).
6. **Commit** the initialization (`init:`, if git is used, section 14) and give the user a short summary of what was created, pointing to `command.md` to see what they can ask.

---

## 9. Operations

### 9.1 Conversation updates — ideas and facts told to the agent

When the user shares an idea, a thought, a fact, or an update in conversation (without dropping a file):

1. The agent **updates the wiki directly** — it never creates a file in `raw/` for conversational inputs and does not wait for `ingest` (`raw/` is only for files dropped by the user, principle 3).
2. **If unsure** whether something said in conversation belongs in the wiki or should update an existing page, the agent **asks the user** before editing.
3. The agent applies the same filing, linking, domain-page, and validation rules as in ingest (section 9.2: new domains, subdomains, and contact pages still require validation; `user.md` updates are reported), re-indexes search (`qmd update && qmd embed`, section 12), and commits (`update:`, section 14).

Sharing an idea or update must cost the user almost nothing: no forms, no required structure.

### 9.2 Ingest — processing the inbox

**Trigger:** only on demand, when the user says `ingest`, `processRaw`, or `/ingest`. The full ingest procedure lives in `.agents/skills/ingest/SKILL.md` (with a short stub in `.claude/skills/ingest/SKILL.md` if Claude Code is used) and is loaded on demand, not embedded in `AGENTS.md`.

**Rhythm:** the agent processes all sources in `raw/` **autonomously**. It only needs the user for things that require their judgment (contradictions, new domains or subdomains, new contact pages, classification doubts). It **does not stop**: it sets these points aside and asks **all its questions at the end**, according to the question style (section 15).

**Safe progress:** before writing, list the files waiting directly in `raw/` and check whether any already has a source page or a copy in `raw/processed/` (including after an interrupted ingest). Process one source at a time. A rich source is complete only when its raw file, source page, related pages, links, and domain/list pages agree; a micro-note (step 5) is complete without a source page once its raw file is moved and cited in the updated wiki pages. Only then move the raw file. If processing stops midway, the next ingest reconciles those existing files and finishes the source instead of creating a second source page or duplicating facts. Report any incomplete source that cannot be reconciled; never silently discard it.

When a decision is needed before a source can be filed or a page can be created, leave that source pending in `raw/` and ask at the end. Continue with independent sources. A text extraction beside a PDF, image, audio, or video is part of the same source, not a second item to ingest.

**Sub-agents (optional):** for a large ingest, if the agent can launch sub-agents, it may hand each independent source to its own sub-agent, working in parallel.
- Each sub-agent handles one source and writes only that source's own pages (source page and its entity, knowledge, how-to pages). It reports back the pages it created or changed, what the shared files need, and its pending questions.
- Only the main agent writes the shared files (domain pages, list pages, `index.md` when a domain changes, `user.md`, open questions) and makes the commit, so two agents never write the same file.
- Sub-agents never create domains, subdomains, or contact pages; questions needing the user's judgment go back to the main agent, who asks them all at the end.
- Two sub-agents never update the same existing page: sources touching the same page are handled one after the other by the main agent.
- Each source is still completed as a unit (safe progress above): once its sub-agent reports, the main agent finalizes the shared files, then moves the raw file.

**For each source, the agent:**

1. Reads it (for a non-text source, creates the text version first).
2. If the user gave a URL: fetches the content (article text, video transcript) and saves it as a raw source. For web pages, uses [Defuddle](https://github.com/kepano/defuddle) first: `npx -y defuddle parse <url> --md` gives the clean article in markdown (no menus, ads, or clutter); `--json` also gives the title, author, and publication date for the source page's metadata. If Defuddle fails (or Node/npx is unavailable), falls back to a plain fetch. Useful images (diagrams, charts) are downloaded to `raw/assets/`. If the content cannot be fetched, keeps the link with a note "content not retrieved".
3. Renames it to `YYYY-MM-DD-short-title.ext`.
4. Determines its main domain (and related domains), applying the domain's filing rule from `settings.md` when there is one (section 5.4); if filing is ambiguous and no rule exists, proposes one in the end-of-ingest questions.
5. **Rich source vs micro-note:**
   - **Rich source** (web article, PDF, e-mail, video, audio, external document, informative image, or developed personal note where a structured summary adds value): writes a `source` page in `sources/`.
   - **Micro-note** (short file of a few lines dropped in `raw/` — a single fact, status or contact update, brief note where a summary would only repeat the raw file): skips the `source` page and `<domain>-sources.md` entry; the raw file still moves to `raw/processed/<main domain>/` (indexed by `qmd`) and is cited directly in the `sources:` frontmatter field of every created or updated wiki page.
6. Creates or updates the related entity, knowledge, how-to, and synthesis pages. A single source may touch 10–15 pages.
   - The agent **creates pages freely** inside existing domains.
   - **Exceptions requiring validation:** a new **contact** page (only if the contact rules of section 5.5 are met), a new domain, a new subdomain. Company pages are created freely.
7. Updates `user.md` freely when it learns something about the user — and **reports to the user exactly what was added, changed, or removed**.
8. Flags contradictions (section 10) and records the evolution of the user's ideas.
9. Adds all links (wikilinks) both ways where relevant.
10. Updates the domain page of each page created, renamed, moved, or deleted (or whose summary changed), and only that one; for a `source` page (rich sources only), updates the `<domain>-sources.md` list of its folder instead, and the domain page only when that list is new (section 5.5); a new subdomain or project is added to its parent's page. `index.md` changes only when a main domain is created, renamed, or archived, or when its summary changes (section 11.1).
11. Moves the source (and its assets) to `raw/processed/<main domain>/`.

**After all sources, the agent re-indexes search and presents a report:**
- sources processed;
- pages created and modified;
- key points of each source;
- 💡 insights and links spotted;
- ⚠️ contradictions detected;
- changes made to `user.md`;
- pending questions (asked now, according to the question style, section 15).

Then it commits (`ingest:`) according to the commit mode (section 14).

### 9.3 Query — answering questions

1. The agent searches first with the search engine (`qmd search`, or `qmd vsearch` when needed, section 12) across `wiki/` and `raw/processed/`, then reads the domain page of the topic for context. Without it, it walks the tree `index.md` → domain page → subdomain page → page, and uses grep only as a last resort. Then it reads the relevant pages.
2. It answers in **the format best suited to the question** (text, markdown page, table, Mermaid diagram, chart, Marp slides, Obsidian canvas…).
3. **Citations:** it cites both the wiki pages (`[[page]]`) and, when useful, the original raw sources.
4. **Proactive section:** when — and only when — something relevant exists, the answer ends with a dedicated section where each item starts with 💡: forgotten ideas related to the question, details from the user's life that shed light on it, links the user may have missed.
5. **Keeping valuable answers:** when an answer has lasting value (analysis, comparison, discovered connection), the agent proposes to keep it. If the user agrees, it creates a `synthesis` page in the relevant domain **and** saves a trace of the conversation in `raw/processed/<domain>/`.
6. **When the wiki is not enough:**
   1. the agent says so and **asks permission** to search the web;
   2. it proposes an answer;
   3. if the answer suits the user, it fetches the raw content of the sites or documents used and saves it to `raw/` (web pages with Defuddle first, as in ingest);
   4. it **asks permission** to integrate these sources, then integrates them with all relevant links.
7. A plain question changes no file and creates no commit. A kept answer (step 5) is committed (`query:`, section 14).

### 9.4 Lint — health check

**Trigger:** on demand (`lint` or `/lint`), and the agent **suggests** a lint when the threshold is reached: **10 ingests or 30 days since the last lint, whichever comes first** (configurable). The full lint procedure lives in `.agents/skills/lint/SKILL.md` (with a short stub in `.claude/skills/lint/SKILL.md` if Claude Code is used) and is loaded on demand, not embedded in `AGENTS.md`. With git, the agent finds them in the history with case-insensitive matching: `git log -i --grep '^lint'` and `git log -i --grep '^ingest'` (section 14). Without git, it records the date of the last lint in `settings.md` ("Last lint") and suggests a lint after 30 days.

**Checks:**
- contradictions between pages;
- stale claims superseded by newer sources (may propose archiving the page, section 6);
- orphan pages (no inbound links; markdown notes only, so `wiki/dashboard.base` is never flagged);
- important topics mentioned without their own knowledge page;
- missing cross-references;
- gaps that a web search could fill;
- `AGENTS.md` stays within its target budget (≤ 10 KB), and every configured agent's pointer/adapter files (per `Agents` in `settings.md`) exist and remain thin pointers to `AGENTS.md`; flag leftover adapter files for agents not listed in `settings.md` and ask before deleting them;
- `settings.md` holds only variable user settings (no duplicated static schema rules and no redundant `Domains` list);
- `.claude/rules/` contains no unscoped rule duplicating `AGENTS.md` (any file there must have `paths:` frontmatter);
- every skill in `.agents/skills/<name>/SKILL.md` uses kebab-case; when Claude Code (or another agent requiring stubs) is listed in `settings.md`, every skill has a matching short stub in its adapter folder (and vice versa, with no duplicated full copy);
- file names are unique across the wiki;
- **case-sensitive consistency** (critical on macOS and Windows case-insensitive filesystems): folder names, `<domain>.md`, `<domain>-sources.md`, `<domain>-contacts.md`, `<domain>-companies.md`, `<domain>-open-questions.md`, and all wikilinks pointing to them match exact casing;
- system tags are consistently in English (flag localized duplicates such as `archivé` alongside `archived`), and system files (`wiki/index.md`, `wiki/open-questions.md`, `<name>-open-questions.md`) have no YAML frontmatter;
- every page's frontmatter is valid YAML (no unclosed quotes, broken lists, or bad indentation): Obsidian, Bases, and queries cannot read a broken one;
- pages follow their template (frontmatter, sections): all sections for most types; for `contact` and `company` pages, only the order and names of the sections present are checked, missing sections are not flagged;
- no link points to a folder or to a non-note file (including `wiki/dashboard.base`), and no empty note was created by mistake;
- no untitled file created by mistake: a file with a default name ("Untitled", "Untitled 1", or the localized equivalent such as "Sans titre"), whatever its extension (`.md`, `.base`, `.canvas`…), anywhere in the wiki. The agent shows its content (often empty) and asks the user before deleting it;
- no empty or useless subfolders, including empty agent folders in `.claude/` and `.agents/` (section 5.8) (except the permanent system folders `raw/processed/` and `raw/assets/`, which are ignored by this check);
- files waiting in `raw/` for a long time;
- when git is used with `Raw media in git: all`, warn if `raw/` exceeds ~100 MB or contains binary files larger than 10 MB, and remind the user of the `text-only` and `git-lfs` options (section 14);
- projects that seem inactive (propose to close and archive them);
- pages not updated for a long time (`user.md`, contact pages…), ignoring `archived` pages;
- every page is connected to `user.md`, directly or indirectly;
- every contact and company page links to its list (`<domain>-contacts.md`, `<domain>-companies.md`), and every list includes all pages of its folder;
- every `sources/` folder has its `<domain>-sources.md` list, which contains every `source` page of the folder and nothing else, and is linked from its domain page (micro-notes in `raw/processed/` do not need a `source` page or list entry);
- every contact page meets the contact rules (a name and a way to reach them, or marked as family);
- how-tos: `outdated` ones (may propose archiving them), `writing` ones not updated for a long time (suggest resuming them), `draft` ones never tested; `status` and its `howto/<status>` tag always match;
- pages of a domain with domain-specific fields (section 6) have those fields, with allowed values, and their mirrored tags match;
- interaction guidelines (section 7), if any: occasionally, the lint asks the user whether they still help or need adjusting;
- a newer version of this prompt is published (section 9.6): if so, the lint report says so and suggests `update wiki`.
- no forgotten temporary file the agent created and should have deleted: an update review file (`changes-<version>.md` or its translation) at the wiki root, or any other temporary note. The agent flags it and asks the user before deleting it; for a review file, it first offers to finish the review;
- navigation (sections 6 and 11.1): every page is listed exactly once, by the page of its own domain (except contact and company pages, listed by their list pages, source pages, listed by their `<domain>-sources.md` list, open-questions files, linked from Open points, and domain pages, listed by their parent's page or by `index.md`); every subdomain and project is linked from its parent's page; no domain page lists the pages of its subdomains or projects; `wiki/index.md` lists every main domain and nothing more than planned (general pages, cross-domain projects); domain and project pages respect their limits (overview at most 15 non-empty lines, key facts at most 20 points);
- wikilinks inside a markdown table escape the pipe of their alias: `[[page\|Name]]`, never `[[page|Name]]` (Obsidian's table formatting breaks the unescaped form);
- no wikilink points to a deleted page: it is turned into plain text (the name is kept, the link is removed); otherwise a click in Obsidian creates an empty note at the root.

**Fixes:**
- **Mechanical, safe fixes** are done automatically: links, domain pages, index, orphans, template formatting, frontmatter syntax (fixed without changing any value), empty folders.
- **Content decisions** need the user: contradictions, stale claims, merging or deleting pages.
- **Web searches** follow the Query rule: permission before searching, permission before integrating.

**Proactive part — the lint also brings:**
- questions to complete the wiki ("You often mention X, but I know nothing about…");
- sources worth looking for;
- 💡 insights: recurring patterns, links between domains, forgotten ideas worth revisiting;
- confused ideas to clarify together.

**Asking and skipping questions:** questions are asked according to the question style (section 15). The user may skip any question ("not now"). Skipped questions are stored in the open questions files (section 11.2) and asked again at the next lint or at any other time. Once answered, they are removed. "I don't know" is an answer, not a skip: the information is recorded as unknown and the question is closed (section 11.2).

The lint ends with a report, followed by a commit (`lint:`) according to the commit mode (section 14).

### 9.5 Project lifecycle

- **Start:** a project is created in its domain, `wiki/<domain>/projects/<project>/`, or in `wiki/projects/<project>/` when it is cross-domain with no main domain (proposed by the agent or asked by the user; section 5.6).
- **End:** when the user says a project is finished, or after the user accepts a lint proposal: bring long-term value up into the domains, then move the project to `wiki/archive/` (and its raw sources accordingly). Committed as `archive:`.

### 9.6 Update — keeping the wiki in line with new versions of this prompt

This document evolves. A wiki created with an older version keeps its old rules until it is updated.

**Versioning.**
- This document carries a version (`Version: X.Y.Z`, at the top), following `MAJOR.MINOR.PATCH`: PATCH for clarifications with no impact on the wiki, MINOR for new rules or templates with a simple migration, MAJOR for structural changes.
- The source repository publishes each version as a **git tag** (`vX.Y.Z`) and describes what changed in `CHANGELOG.md`.
- The wiki stores, in `settings.md`, the version it applies (`prompt_version`) and where the prompt comes from (`prompt_source`, by default `https://github.com/zaib-khan/llm-wiki`).
- The wiki keeps a copy of the applied prompt in `.llm-wiki/prompt-<version>.md`. It is the reference used to detect the user's customizations. `.llm-wiki/` is a hidden folder, so Obsidian does not show it.

**Trigger:** on demand (`update wiki`, or `/update-wiki`). The lint also checks for a newer version and suggests an update (section 9.4).

**The full procedure lives once in `.agents/skills/update-wiki/SKILL.md`** (with a short stub in `.claude/skills/update-wiki/SKILL.md` if Claude Code is used), loaded on demand when triggered. `AGENTS.md` keeps only a 1-line trigger pointing to it, so everyday sessions never pay its context cost.

**Procedure:**

1. **Check the versions.** Read `prompt_version` in `settings.md`. Find the **latest tag** of `prompt_source` (only tagged versions count; untagged changes on the main branch are ignored). If both are equal, say the wiki is up to date and stop.
2. **Read what changed.** Fetch the new version of this document and `CHANGELOG.md` at that tag, and list the changes between the two versions.
   - **Unknown version** (no `prompt_version` or no copy in `.llm-wiki/`): compare the whole wiki (schema, templates, `command.md`, `settings.md`, structure) with the new version. Without the copy, the agent cannot tell a user customization from an old rule of the prompt (e.g. automatic commits instead of proposed commits). So **every difference is presented as a possible conflict, one at a time**: the current version and the new version side by side, with the question "Is this your personal choice (keep it) or an old rule (replace it)?". If the user does not know, the new version is applied. Step 3 is skipped; the answers replace it.
3. **Detect customizations** by comparing three versions: the copy in `.llm-wiki/` (what was applied), the current wiki (what the user has now), and the new version. Anything that differs between the copy and the current wiki is a user customization.
4. **Secure the wiki before changing anything.**
   - **With git:** ask the user to commit their pending changes first, so everything can be undone. Then create a local git tag `pre-update-<new version>` on that commit (pushed only if pushing is normally done, section 14), and tell the user how to go back entirely: `git reset --hard pre-update-<version>`.
   - **Without git:** copy the whole wiki to `../<wiki-name>_backup/` (next to the wiki, outside Obsidian, qmd, and the lint). A new backup replaces the previous one. Record its date in `settings.md`.
5. **Present the changes and get validation.** Questions to the user follow the question style (section 15).
   - **Simple changes** (new rule, new command, updated template, new setting): validated all at once.
   - **Changes touching the user's content** (moving, renaming, or modifying existing pages and files): validated one by one, each with an explanation.
   - **Migrating pages to a new template** (e.g. an old type replaced by a new one):
     - **Map the sections:** each old section is matched with the new section that has the same meaning (e.g. "Who" → "Identity", "Organization" → "Work", "History" → "Interaction history"). Old sections with no match are kept at the end of the page, unchanged.
     - **Validate the mapping once per template:** the agent shows the mapping table (old section → new section) and waits for the user's validation, then applies it to every page of that type. Special cases (e.g. a contact that does not meet the rules of section 5.5) are still validated one by one.
     - **Do not add empty sections**, unless the new template requires all its sections (section 6).
     - **Fill new frontmatter fields only when they can be deduced from the page's content**; otherwise leave them out.
     - **Keep all content and all links**: migrating a page never deletes information.
   - **Conflicts with a customization:** show the user's version and the new version side by side; the user chooses.
6. **Apply** the validated changes: `AGENTS.md`, active agent adapters (per `Agents` in `settings.md`), the skills (`.agents/skills/` and active stubs), templates, `command.md`, `settings.md`, structure, and pages. Re-index search.
7. **Finish.** Update `prompt_version` in `settings.md`, replace the copy in `.llm-wiki/` with the new version, and commit (`update:`) according to the commit mode (if git is used, section 14).
8. **Report.** Summarize what changed. Then:
   - **Review checklist:** create a temporary file at the wiki root, named in the wiki's language (`changes-<version>.md` by default; e.g. `changements-<version>.md` in a French wiki). It lists every change applied, grouped (rules and system files, templates, structure, pages), each with a checkbox `- [ ]`, plus the safety commit hash and tag (with git). The user ticks what suits them, notes what does not, and tells the agent. The agent undoes or adjusts the refused points, then **deletes the file**: it is never left in the wiki.
   - **Without git:** explain that a backup was created in `../<wiki-name>_backup/`, and that the user can ask the agent to restore the previous state if the update does not suit them or broke something.
   - **For everyone:** briefly mention that problems can be reported by opening an issue on the source repository. **Remind the user never to paste wiki content in a public issue** (the wiki holds personal data): describe the problem only.

**If the user reports a problem after an update** ("it broke", "restore the previous state"): restore the previous state (git revert; for a full rollback, `git reset --hard pre-update-<version>`; or the backup), then suggest more strongly to open an issue on the source repository, with the same reminder about personal data.

**Backup cleanup:** the first time the agent is used more than 5 days after a backup, it asks the user before deleting `../<wiki-name>_backup/`.

---

## 10. Contradictions and Evolution

**Contradictions between sources:** when new information contradicts what the wiki says, the agent:
1. flags it **visibly in the page**: `⚠️ Contradiction: [[source-a]] says A, [[source-b]] says B`;
2. **asks the user to decide** (during the ingest's final questions);
3. updates the page according to the decision and keeps the flag's resolution traceable.

**Evolution of the user's ideas:** a change of mind is not a contradiction — it is valuable information. When an idea A (January) has become idea B (June):
- if the new version comes from a dropped file, the old raw source is never modified and the new one is linked alongside it; if it comes from conversation, the agent updates the page directly;
- the page keeps a **visible, dated history** of the evolution, e.g. in an "Evolution" section: `2026-01 — A → 2026-06 — B`.

---

## 11. Index, Domain Pages and Open Questions

### 11.1 `wiki/index.md` and domain pages

Navigation is a tree: `wiki/index.md` → domain page → subdomain or project page → page. Each level lists only the level just below it, so the agent reads only what it needs and no page is listed twice.

- **`wiki/index.md`** (system file, no YAML frontmatter) lists only:
  - the main domains, each with its link and a summary of 1 to 3 lines;
  - the general pages: `user.md`, `open-questions.md`, and the dashboard `wiki/dashboard.base` when it exists (written as code, never as a link, section 13);
  - the cross-domain projects of `wiki/projects/`.

  It is changed only when a main domain (or cross-domain project) is created, renamed, or archived, or when its summary changes. There is no `<domain>-index.md` file.
- **Domain pages** (domains, subdomains, and projects) are the navigation pages of their level; their sections and limits are defined in section 6 ("Domain and project pages").
- **Upkeep:** when a page is created, renamed, moved, or deleted, or its summary changes, the agent updates the page of its domain, and only that one (for a source page: the `<domain>-sources.md` list of its folder, and the domain page only when that list is new, section 5.5). A new subdomain or project is added to its parent's page. When the overview or the key facts overflow their limits, the surplus goes to a `synthesis` page of the domain.

### 11.2 Open questions

Questions waiting for the user's answer (skipped during a lint or an ingest, or born from the welcome interview) are split by domain, so no single file holds questions about everything. Both `wiki/open-questions.md` and `<name>-open-questions.md` are **system files with no YAML frontmatter** (section 6).

- **Per domain, subdomain, and project:** each one has its own file, named `<name>-open-questions.md` and placed in its folder (e.g. `wiki/family/family-open-questions.md`, `wiki/work/company/company-open-questions.md`, `wiki/family/projects/japan-trip/japan-trip-open-questions.md`). The prefix keeps file names unique. Each question has its date and the related page.
- **Root file `wiki/open-questions.md`:**
  - a **General** section for questions about the user (`user.md`) or spanning several domains;
  - **links to the domain and project files that still have open questions**.
- **Links follow the hierarchy:** the root links to domains and projects, and a domain file links to its subdomains' files, like the domain pages.
- **"I don't know" closes a question:** it counts as an answer. The related page records the information as unknown, with the date (e.g. "Current medication: unknown (2026-11-08)"), and the question is removed from the open questions files. The agent does not ask it again, unless a new source brings the information: then it updates the page and replaces "unknown". Skipping ("not now") is different: the question stays open and is asked again later.
- **Created only when needed, deleted when empty:** a `<name>-open-questions.md` file is created with its first question. When all its questions are answered, the file is deleted and the link to it disappears from the parent level.

---

## 12. Search

- **qmd** (https://github.com/tobi/qmd) is installed at first launch: a local search engine for markdown with keyword (BM25) and semantic (vector) search plus LLM re-ranking, available as a CLI and as an MCP server — so it works with any agent.
- **Scope:** `wiki/` **and** `raw/processed/`, so a precise detail can be found even if it was not carried into the wiki.
- **Collection names:** qmd collections are global to the machine, so generic names like `wiki` or `raw` would clash with another wiki. Prefix them with the wiki's folder name: `<wiki>-wiki` (on `wiki/`) and `<wiki>-raw` (on `raw/processed/`).
- **Re-indexing:** after every ingest and after any change to the wiki or the sources, run `qmd update && qmd embed`. Run `qmd cleanup` if qmd reports orphaned chunks.
- **Search order:** `qmd search` first (keywords), or `qmd vsearch` (semantic) when the exact words are not enough; never `qmd query` (re-ranking), too slow for everyday use (over 2 minutes in a test, where `qmd search` was twice as fast as the tree and used a third fewer tokens, for about 10% less information found). Then the agent reads the domain page of the topic for context. If qmd is not installed or fails, the agent walks the tree `index.md` → domain page → subdomain page → page (section 11.1); grep comes last.
- **Other scripts:** when a mechanical task becomes repetitive (checking skill stubs, unique names, broken links…), the agent may **propose** to write a small script in `scripts/`. Nothing is created without validation.

---

## 13. Obsidian

The wiki is designed to be read in **Obsidian**.

- **Links:** wikilinks `[[page-name]]` by default (this is why file names must be unique).
- **Never link to a folder or to a file that is not a note** (no markdown link, no wikilink). In Obsidian, clicking a link that leads to no note creates an empty note with that name. Folder paths and system file paths are written as code (`raw/`, `templates/`), never as links. This applies everywhere, including `AGENTS.md` and skills.
- **Recommended plugins and tools:**
  - **Obsidian Web Clipper** (browser extension): converts web articles to markdown; configure it to save into `raw/`.
  - **Bases** (core plugin, no install): the recommended way to build dynamic tables and card views from the templates' frontmatter (e.g. all family members, all ongoing projects); used by the dashboard below.
  - **Dataview** (optional community plugin): an alternative for dynamic tables and lists written as queries inside notes.
  - **Templater** / core **Templates**: use the templates in `templates/` when editing by hand.
  - **Marp**: slide decks in markdown.
  - **Excalidraw** / **Canvas**: diagrams and visual maps of ideas.
- **Obsidian skills:** [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills), by the creator of Obsidian, in the Agent Skills format (Claude Code, Codex, and other agents supporting skills). At first launch the agent proposes to install them; it installs only after the user's validation and only if it supports skills: `npx skills add https://github.com/kepano/obsidian-skills` (other methods are described in the repository). Useful skills: `obsidian-markdown` (wikilinks, embeds, callouts, properties), `obsidian-bases` (valid `.base` files: views, filters, formulas, used for `wiki/dashboard.base`), `json-canvas` (`.canvas` files), `defuddle` (web extraction, used in ingest). Once installed, the agent uses them when writing pages, bases, or canvases. If installation fails or is declined, nothing changes: the rules of this document still apply.
- **Dashboard:** `wiki/dashboard.base`, an Obsidian Bases file (YAML), created at first launch. The file name stays in English; view names and column display names are written in the wiki's language. Its base filter keeps markdown pages with a `type`, except `source` pages. Five generic views:
  - **Recently updated**: the 30 most recently updated pages;
  - **How-tos by status**: how-tos grouped by `status`;
  - **Dormant pages**: not updated for more than 60 days, excluding contact and company pages;
  - **Orphans**: pages without backlinks, excluding `user`;
  - **Contacts**: contact pages as cards.

  When a domain gets its own fields (section 6), the agent may propose a dedicated view for it (e.g. bills filtered on that domain's folder, sorted by due date, with a sum of the amounts); nothing is added without validation. Generic content (display names to translate):

  ```yaml
  filters:
    and:
      - file.ext == "md"
      - type
      - type != "source"
  formulas:
    days_since_update: if(updated, (today() - date(updated)).days, "")
    domain: file.folder.split("/").slice(1, 2).join("")
    source_count: if(sources, list(sources).length, 0)
  properties:
    file.name:
      displayName: Page
    formula.domain:
      displayName: Domain
    formula.days_since_update:
      displayName: Days since update
    formula.source_count:
      displayName: Sources
    last_used:
      displayName: Last used
  views:
    - type: table
      name: Recently updated
      order:
        - file.name
        - type
        - formula.domain
        - updated
        - formula.source_count
      sort:
        - property: updated
          direction: DESC
      limit: 30
    - type: table
      name: How-tos by status
      filters:
        and:
          - type == "howto"
      groupBy:
        property: status
        direction: ASC
      order:
        - file.name
        - formula.domain
        - status
        - last_used
        - updated
    - type: table
      name: Dormant pages
      filters:
        and:
          - formula.days_since_update > 60
          - type != "contact"
          - type != "company"
      order:
        - file.name
        - type
        - formula.domain
        - updated
        - formula.days_since_update
      sort:
        - property: formula.days_since_update
          direction: DESC
    - type: table
      name: Orphans
      filters:
        and:
          - file.backlinks.isEmpty()
          - type != "user"
      order:
        - file.name
        - type
        - formula.domain
        - updated
    - type: cards
      name: Contacts
      filters:
        and:
          - type == "contact"
      order:
        - file.name
        - relationship
        - role
        - company
        - formula.domain
  ```
- **Graph view:** the best way to see the shape of the wiki — hubs, clusters, orphans.
- **Configuration at first launch:** the agent writes these settings to `.obsidian/`, so the setup is reproducible:
  - `app.json`: `"useMarkdownLinks": false` (wikilinks), `"newLinkFormat": "shortest"`, `"attachmentFolderPath": "raw/assets"`, `"alwaysUpdateLinks": true` (links are updated automatically when a page is renamed or moved), and `"userIgnoreFilters": ["templates/"]` (templates are excluded from search, graph, and link suggestions);
  - `templates.json`: `"folder": "templates"` (core Templates plugin);
  - `core-plugins.json`: enable the core plugins used by the wiki (templates, graph, backlinks, canvas, file explorer, search, bases);
  - `.gitignore` (when git is used): add `.DS_Store`, `Thumbs.db`, `.obsidian/workspace*.json`, `.obsidian/cache`, `.obsidian/plugins/`, `.claudian/`, and `.trash/`. Core Obsidian config (`app.json`, `core-plugins.json`, `templates.json`, `community-plugins.json`) stays tracked while community plugin code/caches and AI-plugin session folders stay ignored so `git diff` stays clean.

  The agent then guides the user step by step for the rest (installing community plugins, the browser extension).
- **Images:** the agent downloads only useful images (diagrams, charts) when fetching web content. To view an article with images, it reads the text first, then looks at the images separately.

---

## 14. Git

- Git is **optional**, chosen by the user at first launch. If the user does not use git, the agent never runs any git command and never proposes or makes commits or pushes; everything below applies only when git is used. The user can turn git on later by asking the agent.
- With git, the wiki is a git repository: history, branches, and collaboration for free.
- **Commit mode** (`settings.md`, asked at first launch, section 8): at the end of each operation (ingest, lint, conversation update, query with a kept answer, schema change…), the agent commits according to this setting:
  - `propose` (default): the agent proposes the commit; the user validates.
  - `automatic`: the agent commits without asking and reports the commit hash.
- **Never leave uncommitted changes:** every task that changes files ends with a commit (proposed or made, according to the commit mode) before the final report. This applies to small edits, to sub-agents' work, and to any conversation, whatever the agent (Claude Code, Codex…). Uncommitted changes make the `git diff` read at the start of every operation (section 4) grow, which slows every agent down. A plain question changes no file and creates no commit.
- **Binary media in `raw/`** (`settings.md`, "Raw media in git", asked at first launch when git is used, section 8): choose one of three policies (core principle 2 — immutable raw files — stays intact in all three):
  - `text-only`: binary media in `raw/` (`*.jpg`, `*.jpeg`, `*.png`, `*.webp`, `*.heic`, `*.gif`, `*.pdf`, `*.mp3`, `*.m4a`, `*.wav`, `*.mp4`, `*.mov`, `*.eml`, etc.) are added to `.gitignore`, while all `.md` files (notes, web extractions, transcripts) remain tracked in git. Remind the user clearly that original binary files are **not** backed up by git and should be covered by an external backup (Time Machine, cloud, NAS).
  - `git-lfs`: configure Git LFS for binary media extensions in `raw/` (requires `git-lfs`; note hosting quotas such as GitHub's free tier).
  - `all`: track everything in git; the lint warns when `raw/` exceeds ~100 MB or contains binary files larger than 10 MB and reminds the user of the other options.
- **Commit messages are the history of the wiki** (there is no log file). They are written in the wiki's language, except the type:
  - **First line:** `<type>: <short title>`. Types: `ingest`, `query` (a kept answer), `lint`, `schema`, `domain`, `archive`, `user`, `manual`, `init`, `update`.
  - **Small commits** (small `update`, minor edit, `domain`, `user`): title only (add one body line only if the "why" is not obvious).
  - **Large commits** (`ingest`, `lint`, `schema`, `update`, `archive`): concise body of **2–4 lines** stating key decisions, open questions, and what is not done or not verified. Do not list modified files or `raw/processed/` paths (git already tracks them). Nothing sensitive beyond what is needed: a commit is permanent.
  - **Reading the history:** `git log` (with `-- <path>` for a page or folder, or `-i --grep` on a type or term, e.g. `git log -i --grep '^ingest'`). **Undoing:** `git revert`, or restoring the files from an earlier commit.
- **Push frequency** (`settings.md`, a number N, default 5; 1 = push after every commit): the agent pushes once N commits are not yet pushed. In `propose` mode the push is proposed; in `automatic` mode it is done and reported.
- **End of a work session:** when the session ends (or the user says they are done), the agent also pushes the pending commits even if N is not reached (proposed or done according to the commit mode), so nothing stays only on the local machine.
- **No remote:** if `git remote -v` is empty, the agent commits only (according to the commit mode) and says that pushing is not possible until a remote is added.
- **Commit messages are clear and never mention AI** (no "Co-Authored-By", no "Generated with…"). This rule is written in the schema and **takes precedence over any automatic attribution** the agent would add by default.
- Git is also how the agent detects the user's manual edits (section 4). Without git, the agent compares file modification dates with the date of its last operation, recorded in `settings.md` ("Last operation"); there is no history of operations.

---

## 15. Customization

Every rule in this document is a default. The user can change them:

- **at any time**, by asking the agent. The agent proposes the change to `settings.md` (and to `AGENTS.md` if a rule changes), and applies it only after validation.

User settings live in **`settings.md`** at the root of the wiki, referenced by `AGENTS.md`. **`settings.md` stores only variable user choices and parameters:** `prompt_version`, `prompt_source`, wiki language, type subfolder names, `Agents` (configured AI agents), Git settings (`Commit mode`, `Push frequency`, `Raw media in git` — or `Last operation`, `Last lint`, `Last backup` when git is off), `Question style`, custom `lint` threshold if changed, per-domain filing rules (`Filing rule (<domain>)`, section 5.4), per-domain frontmatter fields (`Fields (<domain>)`, section 6), and configurable parameters of active personal integrations (if any). **Do not copy** static rules or the section 16 defaults table into `settings.md`, and **never maintain a `Domains` list** in `settings.md` (`wiki/index.md` is the single source of truth for domains). Changing any setting is proposed, validated, and committed as `schema:`, like any other rule.

**Question style** (`settings.md`, "Question style": `one by one` or `list`): how the agent asks the user several questions — at the end of an ingest, during a lint or an update, and when reviewing open questions. `one by one`: one question, wait for the answer, then the next. `list`: all questions together, numbered. In both styles, each question carries the context needed to answer it (keep useful details, drop only filler). The user can change the style for good (customization rule above) or just for the current batch ("ask everything as a list this time").

**Commit mode and push frequency** (`settings.md`, "Commit mode": `propose` or `automatic`; "Push frequency": a number N): how the agent commits and pushes when git is used (section 14). The user can change either at any time (customization rule above).

---

## 16. Defaults

| Setting | Default |
|---|---|
| Wiki language | User's preferred language |
| System file and folder names | English |
| Schema files | `AGENTS.md` canonical (≤ 8–10 KB / ~120–150 lines); thin adapters (e.g. `CLAUDE.md`, `GEMINI.md`) created only for the AI agents listed in `settings.md` (`Agents`) via `setup-agent`; English |
| Skills | Kebab-case (`ingest`, `lint`, `update-wiki`, `setup-agent`, personal skills); canonical in `.agents/skills/<name>/SKILL.md`, short stubs in `.claude/skills/<name>/SKILL.md` only when Claude Code is active |
| `command.md` and templates language | User's language |
| Template file names | `template-<type>.md` |
| Type subfolder names | Wiki's language (fixed at first launch in `settings.md`) |
| Domain names | The word given by the user, as is (spelling checked) |
| Number of wikis | One (several possible) |
| Domains | Chosen by the user; agent proposes, user validates |
| Subdomain depth | Unlimited (unique names, created only when justified) |
| Filing rules | Proposed by the agent when filing is ambiguous; recorded per domain in `settings.md` after validation |
| Domain-specific fields | Proposed by the agent, recorded per domain in `settings.md` after validation |
| Type subfolders | Created only when needed (`contacts/`, `companies/` included) |
| Projects | In their domain (`<domain>/projects/<project>/`); `wiki/projects/` only for cross-domain projects |
| Raw file naming | `YYYY-MM-DD-short-title.ext` |
| Ingest trigger | On demand (`ingest` / `processRaw`) |
| Ingest mode | Autonomous, questions grouped at the end |
| Question style | Asked at first launch: one by one or as a list; default one by one; questions keep the context needed |
| Interaction needs | Optional question at first launch; if yes, web research + interaction guidelines in the schema files; conversation only, wiki pages keep full detail |
| Unknown answers | Recorded as unknown with the date; question closed, not asked again |
| Conversation updates | Direct wiki update (commit `update:`), no file created in `raw/`; agent asks if unsure whether it belongs in the wiki |
| New contact page | Requires validation; needs a name and a way to reach them (family: a name is enough) |
| List pages | `<domain>-contacts.md`, `<domain>-companies.md` and `<domain>-sources.md` (in `sources/`, most recent first) |
| Source pages | Rich sources get a `source` page; short micro-notes stay in `raw/processed/` and are cited directly in updated pages |
| New company page | Created freely |
| How-to pages | Created freely; only "Goal" required; `status` + `howto/<status>` tag |
| Outdated pages | Tag `archived` after validation, kept in place, ignored by staleness checks |
| System tags | Always English (`archived`, `howto/<status>`, mirrored domain field tags); free-form tags may use the wiki's language |
| Manual writing | Small edits only, except `howto` pages in `writing` status |
| `user.md` updates | Free, always reported to the user |
| Citations | Wiki pages and raw sources |
| Personal integrations | Canonical skill (`.agents/skills/` + `.claude/skills/` stub) + 1 trigger line in `AGENTS.md` + `command.md` (`settings.md` only for configurable parameters; never `.claude/rules/`), after validation |
| Keeping an answer | Agent proposes, user validates (synthesis page + conversation trace) |
| Answer format | Best suited to the question |
| Proactive section | 💡 section at the end, only when relevant |
| Web search | Permission before searching and before integrating |
| Web page extraction | Defuddle (`npx -y defuddle parse <url> --md`), plain fetch as fallback |
| Lint trigger | On demand + suggested after 10 ingests or 30 days |
| Lint fixes | Mechanical: automatic · Content: user decides |
| Navigation | `wiki/index.md` lists only the main domains, general pages, and cross-domain projects; each domain page lists its direct pages and subdomains (overview at most 15 lines, key facts at most 20) |
| Open questions | One `<name>-open-questions.md` per domain, subdomain, and project (created when needed, deleted when empty); `wiki/open-questions.md` holds general questions and links; system files with no YAML frontmatter |
| Contradictions | ⚠️ flag in page + user decides |
| Idea evolution | Visible dated history in the page |
| Log | None: commit messages are the trace of operations (section 14) |
| Search | qmd on `wiki/` + `raw/processed/` (collections `<wiki>-wiki`, `<wiki>-raw`): `qmd search` (`qmd vsearch` if needed, never `qmd query`) + domain page of the topic; without qmd, the tree `index.md` → domain → subdomain → page, then grep |
| Scripts | Proposed by the agent when needed |
| Reading tool | Obsidian |
| Dashboard | `wiki/dashboard.base` (Obsidian Bases), 5 generic views + views proposed for domains with their own fields |
| Link format | Wikilinks `[[...]]` |
| Obsidian skills | kepano/obsidian-skills proposed at first launch, installed after validation |
| Git | Optional, chosen at first launch (remote link asked if used) |
| Commit mode | Asked at first launch: `propose` (default) or `automatic`; every task that changes files ends with a commit (or a proposed commit) |
| Commit messages | `<type>: <short title>`; title only for small commits; concise 2–4 line body for large commits |
| Raw media in git | Asked at first launch when git is used: `text-only` (binaries gitignored, `.md` tracked), `git-lfs`, or `all` (with lint size warning) |
| Push frequency | Every N unpushed commits (asked at first launch, default 5), plus at the end of a work session; commit only if no remote |
| AI mention in commits | Never |
| Prompt updates | On demand (`update wiki` / `/update-wiki`) + checked by the lint; latest tag of `prompt_source` |
| Update validation | Simple changes: all at once · Content changes: one by one · Conflicts: user chooses |
| Update safety | Git: commit + `pre-update-<version>` tag · Review file `changes-<version>.md`, deleted once reviewed · No git: `../<wiki-name>_backup/`, deleted after 5 days with confirmation |

---

## 17. Credits

Inspired by Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).
