# [Initiative]: agent entry point

Read this before working on [initiative]. The roadmap is [link].

## Execution agreement

- **Method and authorization:** [Autonomous or Owner-guided; approval source/date and scope.]
- **Delivery and owner gates:** [Permitted actions and any required owner decisions or acceptance.]
- **Reviewer:** [Another model or approved selection policy.]
- **Successor:** [Current model and settings unless directed otherwise; host and workspace/base.]

Autonomous agents drive approved work without routine approval. Ask only about unresolved material product or scope decisions, explicit owner gates, or missing access or authorization. Owner-guided agents follow the recorded authorization and acceptance boundaries.

## Current checkpoint

As of [date]:

- [Approved direction and authorization boundary.]
- [Current group and phase; completed work, work in progress and outstanding completion criteria.]
- [Verification, evidence, limitations and owner acceptance status.]
- [Next authorized slice, prerequisites, open decisions and blockers.]
- [Relevant delivery and documentation status, with links.]

Distinguish planned, implemented, technically verified, independently reviewed, delivered and owner-accepted work as applicable. Owner acceptance does not block each group unless expressly required. Link to detailed evidence instead of duplicating it here.

## Enter the work

1. Read applicable project and local instructions, the roadmap and relevant linked records listed below.
2. Inspect the current environment, actual work and delivery state. Protect unrelated changes; do not assume earlier conditions still hold.
3. Identify the authorized group and phase, prerequisites and unmet completion criteria. Read the detailed records and tools relevant to the slice.
4. Complete the authorized work and proportionate verification. Document what you did in the appropriate detailed records.
5. Update this checkpoint and the relevant records after each meaningful slice and before handing work over or ending your work, including when incomplete or blocked. Record changes, remaining work, decisions, verification, limitations and the next action. Reconcile statuses across records.
6. Follow the group completion and continuation rules below for the recorded execution method.

## Complete a group and continue

In Autonomous mode:

1. Own the group; work alone when manageable and delegate substantial separable work when useful.
2. Implement and verify, then call a read-only reviewer using another model. Supply the complete group changes, requirements, relevant design and decisions, completion criteria and evidence. Request independent findings on defects, unmet criteria and consequential improvements; skip style preferences.
3. Fix valid findings within scope, explain declined recommendations and verify fixes. Request a fresh, focused review when substantial changes or unresolved concerns warrant it. Unresolved material findings or an unavailable required reviewer leave the group incomplete.
4. Finish authorized delivery and checks, using the host's watch/resume mechanism to continue automatically. Reconcile the roadmap, evidence and handoff; final delivery-status updates may go in the successor's first commit to avoid a separate documentation PR, with actual status and that duty in its prompt. Prepare a clear report of changes, decisions and reasons, review outcomes, verification, limitations and remaining work.
5. Create one successor with the prompt below, preserving your model and settings unless directed otherwise. In T3 Code, create a new top-level thread with the correct workspace/base; elsewhere use the supported session or agent mechanism. Ensure completed work and records are accessible there.
6. Confirm creation, record and report its link, then stop. Check for an existing successor before retrying an uncertain launch. If continuation is unavailable, preserve the prompt and report the blocker without silently changing models.

The planning agent starts Group A after documentation and validation. The final group reports initiative completion without creating a successor. Owner acceptance blocks progress only where expressly required.

In Owner-guided mode, complete authorized work, maintain records and report the next step; observe recorded review and approval gates.

## Delegating to another agent

When you delegate part of this initiative to a new agent, write the prompt in this order:

1. Tell the new agent that it is working on the implementation plan "[initiative title]", which spans multiple phases, tasks and agents.
2. Give the location of this HANDOFF and tell the agent to read it and use it.
3. Say which group and phase the new agent will work on. Then add a short list of topics, each starting with `*`, with what you found that gives the agent a head start or helps it understand what it will build. Examples are considerations, earlier findings and direct details such as paths.

Keep the topics brief. They are a head start, not a briefing. The agent has the handoff and the linked records for everything else, so don't copy their contents into the prompt.

### Successor prompt

Fill this structure from the execution agreement and live state. For Owner-guided work, replace the autonomous instructions with the authorized work and stopping point. Keep extra notes brief.

```text
You are working on “[initiative]”, an implementation plan spanning
multiple groups, phases and agents. Read and use [HANDOFF location].

Method: Autonomous. Approval: [scope and source].
Complete Group [identifier/title], phases [identifiers], without
routine approval: implement, verify, obtain another-model review,
fix findings, update records and complete authorized delivery.

Criteria: [reference]. Starting state: [workspace/branch/base].
Delivery permissions and owner gates: [details]. Reviewer: [policy/model].

Prepare a clear completion report, then start [next group] using your
current model and this protocol. If this is the final group, report
initiative completion without creating a successor.

Head-start notes:
* [Useful finding, decision, path or known issue.]
```

## Constraints that must survive handoffs

- [Chosen execution method and approval provenance, approved scope, dependencies and ordering, review gates, working rules and authorization boundaries.]
- Update roadmap group and phase statuses and completion evidence. Mark either complete only when its criteria and required acceptance are satisfied; record partial progress and outstanding criteria otherwise.
- Keep this handoff current and concise. Put detailed rationale, history, procedures and evidence in the appropriate linked records.

## Documentation and evidence

[Link the roadmap, decisions, working guidance, evidence and other authoritative records. Explain what each contains and when to read it. Note private or unversioned artifacts and how authorized readers can find them without exposing secrets.]

## Dependency and delivery ledger

[Record relevant dependencies, branches, PRs or equivalent deliverables, their status and the next valid starting point. Verify live state before acting. Omit this section only when it does not apply.]

## Environment note

[Record environment-specific context, access constraints and checks a new agent must perform. Omit this section only when it does not apply.]

## Suggested task wording

“Read [handoff location] and its linked roadmap. Continue [initiative] from the recorded checkpoint under its execution agreement, respect its completion and review gates, and keep the handoff and supporting records current.”
