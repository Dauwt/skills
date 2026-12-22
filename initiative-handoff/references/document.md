# Establish the documentation framework

After proposal approval, inspect the user's preferred documentation system and existing project conventions. Choose durable locations future agents can access. Reuse and update suitable records; create new ones where they have a distinct purpose. Give each initiative its own folder (for example `<docs-root>/<initiative-slug>/`) holding its records and `HANDOFF.md`, so several can coexist. Check for existing initiatives first. Never overwrite or repurpose another initiative's records, and ask the user if unsure whether one is the same initiative. A repository, knowledge base, issue tracker or shared document may each hold part of the framework. Identify which location is authoritative for each kind of information and link records in both directions where practical. Do not assume a particular tool or create a fixed set of files for every task.

Cover the following functions in records suited to the initiative:

- **Roadmap:** approved outcome and scope, implementation groups A, B, C and so on, and phases 1, 2, 3 and so on within each group. Use stable identifiers such as A1 and B2. For every group and phase record its objective, observable completion criteria, dependencies, status and required review or acceptance. Identify the next work and separate future possibilities from committed scope.
- **Decisions:** choices, status, rationale, meaningful alternatives, consequences, evidence and date or source. Preserve history and link superseded directions to their replacements.
- **Working guidance:** chosen execution method and approval provenance, how agents enter and perform the work, required conventions, tools, review boundaries, documentation duties and relevant branch or delivery practices. For Autonomous execution, include [the group cycle and continuation rules](execute.md), reviewer selection and successor model inheritance.
- **Evidence:** verification methods and results, failures, limitations, evaluation or research records where applicable, and references to supporting artifacts. Record what was actually checked and the conditions under which it was checked.
- **Current handoff:** the concise entry point described below. Link detailed records rather than copying their contents into it.

## Default documentation structure

When the user and working environment do not define a documentation approach, create a linked collection of Markdown notes in the initiative's own folder. Use `HANDOFF.md` as the concise entry point. Link it to a roadmap or overview, and link from there to more specific records as the initiative requires.

Organize the notes so a reader can move from the initiative's purpose and current state to its groups, phases, decisions, working guidance and evidence. Each group or phase should link to the detail needed to understand and carry out that part of the work. Related notes should link to one another where those links help navigation.

Capture the material outcomes of investigation, discussion and planning: approved scope and exclusions, requirements, decisions and rationale, alternatives, constraints, dependencies, acceptance criteria, open questions and deferred work. Record uncertainty and distinguish decisions from proposals. The records should give a future agent the context it needs without access to the original conversation.

Keep each note focused on a coherent subject. Create a separate note when the subject has a distinct purpose or enough detail to benefit from one; do not create empty notes merely to fill a template. Keep summaries brief and link to the authoritative detail instead of copying it across files.

Use relative Markdown links that work in ordinary Markdown viewers and Obsidian. Choose names and folders that make the collection easy to browse. The following is an example, not a required set of files:

```text
<docs-root>/<initiative-slug>/
├── HANDOFF.md
├── roadmap.md
├── groups/
│   └── A-<group>/
│       ├── overview.md
│       └── A1-<phase>.md
├── decisions/
└── evidence/
```

As work progresses, update the authoritative detailed note, relevant parent summaries and the handoff when their contents change. Preserve decision history and update links when records move or are superseded.

## The living handoff

Create or update this initiative's discoverable `HANDOFF.md`, titled with the initiative's name, or an equivalent named handoff if the user's chosen system cannot use files. Start from [the handoff template](../assets/HANDOFF.md) and adapt its structure and placeholders to the initiative and documentation system. Preserve its instructions for every implementation agent, including maintenance, completion criteria, delegation to new agents and user reporting, in the resulting handoff. Its purpose is to bring a new agent into the work without requiring access to earlier conversations. It provides enough specific context to understand the initiative, assess its current state and choose the next action, then points the agent to deeper records for the work it needs to perform.

Include the objective, approved direction and constraints, chosen execution method and its authorization source, current checkpoint and date, a concise account of completed and remaining work, the next actionable slice and its prerequisites, open decisions and blockers, approval and acceptance status, and relevant delivery dependencies. Record delivery permissions, retained owner gates, reviewer selection and the next group's continuation instructions. Distinguish planned, implemented, technically verified, independently reviewed, delivered and owner-accepted states as applicable; owner acceptance is not a prerequisite for each group unless expressly required. Link the roadmap, decisions, working guidance, evidence and other authoritative records, explaining what each contains and when an agent should read it. Identify private, inaccessible or unversioned artifacts and where authorized readers can find them; do not expose secrets or private data.

Identify the current group and phase by their roadmap identifiers, summarize their status and remaining completion criteria, and name the next group or phase when known. Keep full objectives and completion criteria in the roadmap and link to them.

Keep detailed rationale, implementation history, procedures and test results in their appropriate records. Summarize the facts needed to resume in the handoff and link to those records for detail. Update or remove stale summaries and links as the work changes, rather than letting the handoff grow into a duplicate archive.

## Maintenance throughout implementation

Add a discoverable instruction in the appropriate agent entry point when authorized and consistent with local rules, directing implementation agents to the handoff. Keep one entry per initiative and leave the others untouched. Ensure the resulting handoff contains the template's implementation-agent instructions, including the delegation prompt format, and identifies the authoritative roadmap and supporting records. Adapt them to the project without weakening their requirements.

Record approval provenance and boundaries. Autonomous approval includes the implementation and continuation permissions presented in the proposal; Owner-guided plan approval alone does not. Keep generated instructions consistent with the chosen method and usable without the original conversation or an installed copy of this skill. Distinguish unimplemented or unaccepted work and follow project delivery rules.
