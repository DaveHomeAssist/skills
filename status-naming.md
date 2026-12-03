---
name: Status Naming
category: Operating Convention
purpose: Stable session identity with established project emoji categories
---

# Session naming

Canonical rule, updated at Dave's direction on 2026-12-02. Repository adapters,
logging skills, memories and communications instructions defer here. Direct
current user instructions and deliberate manual titles take precedence. This
replaces the 2026-11-17 `<group emoji> | PHASE | Durable Purpose | MM-DD h:mm AM/PM`
rule and every earlier status-light (🚦, "→ state, reason"), project-name-first
and time-in-the-middle scheme.

## Format

`emoji | Project/Category | Phase | Title | MM-DD`

- `📸 | Tech | Research | Canon ELPH 340 HS Teardown | 08-18`
- `🖥️ | Mickey | Build | Mac Studio Workstation Setup | 12-01`
- `🎙️ | Audio Gear | Research | SM7B Preamp Booster Options | 12-01`
- `👪 | Family | Build | Parents Contact Cards and Summary DB Cleanup | 12-02`

Exactly five fields, separated by ` | `.

- **Emoji:** one emoji that fits the subject. For a session about an
  established project, prefer that project's emoji from the registry below so
  the category stays recognizable.
- **Project/Category:** the project or area the session covers, in Title Case
  (for example Prompt Lab, Garden OS, Family, Smart Home, Mickey, Dev Tools).
  Use the canonical project name when one exists.
- **Phase:** whichever of **Research, Design, Build, Audit or Scheduled** best
  matches what the session did, in Title Case. Orchestrator is reserved for a
  group's orchestrator session, which uses its persona emoji (☃️ for Frozen)
  and stays pinned.
- **Title:** a short Title Case description of the work: the dominant
  deliverable, not every topic. Keep useful identifiers such as `(PR 463)` or
  `BUS073`, and keep a marker Dave added himself, such as KEEP.
- **MM-DD:** the session date: the day the session was created (`createdAt`)
  in America/New_York. Late-evening UTC times fall on the previous day. No
  clock time.

Keep the whole title under about 80 characters.

## Stability

The date never changes: it identifies the session. Rename only when the
session's subject or phase has really changed, or on Dave's request.
Status, verification results, traffic lights and "→ state" clauses belong in
the report body, never in the title. A status change is not a reason to rename.

## Emoji registry

This registry supplies the preferred emoji for established projects. Sessions
outside them use one emoji that fits the subject. Add a category only for
substantial ongoing work, and record it here first.

| Established project or category | Emoji |
| --- | --- |
| MixMash and its catalog | 🕹️ |
| BlockBiz / Block Business | 🔫 |
| Front of House | 🎤 |
| EMPIRES | 🏰 |
| Horseshoes | 🐴 |
| Curling Simulator / CurlPlan | 🥌 |
| Zelda2MarioCoop | 🍄 |
| FMP | 🏟️ |
| DaveLLM / DaveHarness | 👾 |
| PromptLab | 🧪 |
| System by Dave / System Workflows | ⚙️ |
| AVbyDave | 🎥 |
| CueForge | 🎟️ |
| NoteForge | 📝 |
| Garden OS | 🌿 |
| Syrum | 🌊 |
| Workspace organization | 🗂️ |
| Dave computer workspace | 💻 |
| Network + Homelab | 🌐 |
| Notion Agent | 🧩 |
| Stream Deck | 🎛️ |

The registry preserves established categories and does not change ownership or
merge projects that share an emoji. Current deliberate project headings take
precedence over an older registry symbol. For an unlisted project, preserve its
verified existing emoji; add a new category only under the ongoing-work rule above.

## Purposeful exceptions and boundaries

- Preserve any title Dave sets manually, even if nonconforming. Only an explicit
  request to rename that particular title overrides it.
- Bulk cleanup excludes active, pinned, reference, owner, automation and uncertain
  sessions. Their existing names remain protected. An explicit scoped request may
  name a specific exception; this policy itself does not authorize touching them.
- Existing project/sidebar labels (including repeated emojis), cloud/clock workflow
  labels and durable owner labels are separate surfaces. Preserve them until their
  purpose and specific change authority are known.
- Historical logs, Notion records, filenames, routing tokens, database IDs, product
  labels and scheduled-job identifiers retain their own contracts. Do not retrofit
  them or synchronize them automatically with a chat title.
- A communications entry records the existing manual title, or a canonical proposed
  title if needed. Writing the entry does not rename the chat.
- A requested status report follows the active workspace reporting contract and
  its approved status vocabulary. This naming rule defines no separate status
  system. Verification requirements remain intact. A title proves no completion,
  merge, deployment or physical acceptance.
- An independently authorized new log or Notion record may use the session title;
  its schema, status fields, routing and write/readback rules still govern it.

## Propagation and validation

Adapters link here instead of copying the map or date rules. Remove superseded
local title schemas, automatic RENAME directives and status-triggered Notion writes.
A deliberate local exception must identify its scope and purpose and stay within
higher authority. A report-only audit checks format and mapping only for eligible,
agent-generated titles; it reports protected and uncertain titles without mutation.
Changing this policy does not authorize a bulk rename or wake existing sessions.
