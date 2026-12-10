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

