# Propose and obtain approval

Present a coherent proposal that a non-specialist owner can read and judge. Lead with the intended outcome and explain what will change, the overall approach and how its parts connect. Include scope and exclusions, stages and dependencies, key decisions and tradeoffs, acceptance and review gates, working and documentation practices, unresolved questions and the next step as applicable. Use concrete language and only the technical detail needed to assess the direction. Distinguish observed facts, recommendations, assumptions and decisions deferred for evidence.

Explain where the initiative's documentation will live, how readers will navigate it, and how it will be maintained. Follow the user's preferences and applicable project conventions. If no approach is defined, propose the linked Markdown structure described in [the documentation stage](document.md#default-documentation-structure).

Organize the whole implementation into groups labeled A, B, C and so on, with phases numbered 1, 2, 3 and so on within each group. Use stable identifiers such as A1 and B2. For every group and phase, state its objective and observable completion criteria. Explain dependencies and any owner review or acceptance required before work proceeds. Choose boundaries that fit the objective; a group may contain one phase when that is appropriate.

## Choose the execution method with plan approval

Offer **Autonomous (default)** or **Owner-guided** with explicit plan approval. Autonomous authorizes implementation, routine decisions, independent review, fixes, documentation and continuation across approved groups. Owner-guided preserves existing authorization and acceptance boundaries.

State delivery permissions and retained owner gates, plus another reviewer model or a selection policy. Successors inherit the current agent's model and applicable settings unless directed otherwise.

For example:

> Do you approve this plan? Choose Autonomous (default) or Owner-guided. Autonomous agents implement, review, fix and continue across groups within the stated permissions and owner gates. Approval without a method selects Autonomous.

End the turn and wait for explicit approval before documentation. Apply the default only if it and its authorization were clearly presented; silence or ambiguity is not approval. If the user requests changes, investigate and interview as needed, then obtain approval of the revised proposal.
