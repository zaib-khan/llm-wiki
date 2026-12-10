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

