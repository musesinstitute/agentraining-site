# PR68 — Protected Highlights & Revision Control
Status: review candidate, not founder-approved for release. 2026-11-29.
Scope: PR81 Part 1 only. Source of truth for current playback: sibling index.html CUES, SCENES and TPL at the same commit. Do not edit Claude's Part 2 or Mission Control.

## Protected content (mandatory retention)
| ID | Protected line or concept | Acceptance |
| --- | --- | --- |
| H01 | Two doors closed. But what about David? | Immediately after both rejections, not at the ending. |
| H02 | Repeated rejection; David's confidence and retention risk | Risk, not a promised retention outcome. |
| H03 | Think of the time and effort it takes to recruit, train, and coach a new agent. | Spoken and visually represented. |
| H04 | Large standalone question mark; Can you hear what they are saying? How can you coach a conversation you never saw? | Visible during crisis; preserve 2.6-second intentional silence before solution. |
| H05 | Help David before the next rejection; company-approved knowledge | Preserve intervention logic and honest illustrative labels. |
| H06 | Michael: family priorities, budget, client supplies the reason | No sales outcome claim; avoid excessive silence; former six-second beat reduced to one second. |
| H07 | Wealthy clients want to be understood, not sold. Ask about what he built. | Exact wording in AI Coach narration and screen. |
| H08 | Michael needs patience. Richard needs depth. Your team needs to practice both. | Exact wording in narration and screen. |
| H09 | The AI recommends. You decide. | Show manager evidence and decision, not automated authority. |
| H10 | Distinguish AI simulation from fictional dramatized meeting; 1.5-second photo pause; handoff to Four Studios | No real client, recording or verified outcome claims. |

## Version and approval process
1. Pin the exact baseline commit SHA; preserve the complete cue script in Git history. Do not replace approved lines without explicit founder approval.
2. Record old wording, new wording, reason, visual timing and changed file for every revision. Do not edit another collaborator's assigned file.
3. Before delivery, compare protected highlights against actual rendered cues and screen text, validate cue continuity and scene bounds, and test real playback, seeking, pauses and handoff.
4. Distinguish static checks, Netlify deployment and actual audiovisual acceptance. Browser TTS is not final recorded narration.
5. Share the exact commit, Netlify preview, changes, test outcomes and remaining acceptance items. No master merge without founder's explicit approval of that exact PR version. New changes invalidate approval.
6. Retain prior released versions unchanged. All collaborators review the same pinned revision.

## Revision log
- 95ce6d7a99dd999f7ec78815f4be944829e614f1: restored manager investment line, two protected sales philosophy lines, large question mark, shortened six-second practice silence to one second, re-timed nominal storyboard to 03:45. Static cue continuity passed (40 cues, six scenes). Actual playback and deploy confirmation pending.
