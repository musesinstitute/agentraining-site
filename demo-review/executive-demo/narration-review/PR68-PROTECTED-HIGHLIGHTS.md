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
| H05 | Help David prepare before the next rejection; company-approved knowledge | Preserve intervention logic and honest illustrative labels: an unrecorded meeting cannot be replayed. |
| H06 | Michael: family priorities, budget, client supplies the reason | No sales outcome claim; avoid excessive silence; former six-second beat reduced to one second. |
| H07 | Wealthy clients want to be understood, not sold. Ask about what he built. | Exact wording in AI Coach narration and screen. |
| H08 | Michael needs patience. Richard needs depth. Your team needs to practice both. | Exact wording in narration and screen. |
| H09 | The AI recommends. You decide. | Show manager evidence and decision, not automated authority. |
| H10 | Distinguish AI simulation from fictional dramatized meeting; 1.5-second photo pause; handoff to Four Studios | No real client, recording or verified outcome claims. |

| H11 | Third, half-open door for David; Develop your people. Give them a reason to stay. | Visual metaphor for support, not a prediction of attrition. Closing tagline on screen. |

## Version and approval process
1. Pin the exact baseline commit SHA; preserve the complete cue script in Git history. Do not replace approved lines without explicit founder approval.
2. Record old wording, new wording, reason, visual timing and changed file for every revision. Do not edit another collaborator's assigned file.
3. Before delivery, compare protected highlights against actual rendered cues and screen text, validate cue continuity and scene bounds, and test real playback, seeking, pauses and handoff.
4. Distinguish static checks, Netlify deployment and actual audiovisual acceptance. Browser TTS is not final recorded narration.
5. Share the exact commit, Netlify preview, changes, test outcomes and remaining acceptance items. No master merge without founder's explicit approval of that exact PR version. New changes invalidate approval.
6. Retain prior released versions unchanged. All collaborators review the same pinned revision.

## Revision log
- 95ce6d7a99dd999f7ec78815f4be944829e614f1: restored manager investment line, two protected sales philosophy lines, large question mark, shortened six-second practice silence to one second, re-timed nominal storyboard to 03:45. Static cue continuity passed (40 cues, six scenes). Actual playback and deploy confirmation pending.

- 01c3dfbd8bd6289ba42b01a41ecdcc4f5ac9d2c5: Review 03B retains prior restored lines and timing. Changed 'Could David be the next promising agent to leave?' to 'Could David be the next to leave?'; replaced the intervention question with the unrecorded-meeting boundary and preparation bridge; added virtual AI clients wording, half-open door and closing tagline; visible revision label. No Part 2 change. Static checks: 40 contiguous cues, six contiguous scenes, 225 seconds nominal, pauses 2.6/1/1.5 seconds, protected phrases, question mark, CTA. Actual browser playback and deployment verification remain required.

## Master script snapshot — Review 03B

Exact source commit: `01c3dfbd8bd6289ba42b01a41ecdcc4f5ac9d2c5`; `index.html` blob: `2922d4dd0896b3a48a618a5689811887acfb8053`. This is a generated reference snapshot for review, not a second editable source of truth. Update the playback source and snapshot together for each approved change. No release approval implied.

| Cue | Nominal seconds | Speaker | Text |
| --- | --- | --- | --- |
| E68-01 | 0–4 | NARRATOR | You know how many agents finish training. |
| E68-02 | 4–9 | NARRATOR | But can you see what happens when a client says no? |
| E68-03 | 9–13 | NARRATOR | Meet David, one of your newer agents. Two very different prospects. |
| E68-04 | 13–19 | NARRATOR | Michael is raising two young children, on a tight family budget. |
| E68-05 | 19–25 | NARRATOR | Richard built a business over fifteen years. Last year, two new partners. |
| E68-06 | 25–31 | DAVID | Michael, I've been putting together plans for families like yours. Can I show you one? |
| E68-07 | 31–35 | MICHAEL | Not right now. Our budget is tight. |
| E68-08 | 35–41 | DAVID | Richard, may I show you a new policy for your business? |
| E68-09 | 41–46 | RICHARD | I already have an insurance agent. We're covered. |
| E68-10 | 46–52 | NARRATOR | Two doors closed. But what about David? |
| E68-11 | 52–60 | NARRATOR | Repeated rejection can erode his confidence. Could David be the next to leave? |
| E68-12 | 60–68 | NARRATOR | Think of the time and effort it takes to recruit, train, and coach a new agent. |
| E68-13 | 68–74.4 | NARRATOR | Can you hear what they are saying? How can you coach a conversation you never saw? |
| E68-14 | 74.4–77 | Silence | Intentional visual hold |
| E68-15 | 77–83 | NARRATOR | You cannot replay an unrecorded meeting. But you can help David prepare for the next one. |
| E68-16 | 83–89 | NARRATOR | Let him rehearse both conversations with virtual AI clients, using knowledge your company approves. |
| E68-17 | 89–94 | NARRATOR | First, Michael. A tight budget isn't a reason to pitch harder. |
| E68-18 | 94–95 | Silence | Intentional visual hold |
| E68-19 | 95–105 | DAVID · FICTIONAL SCENARIO | Michael, I hear you about the budget. If your income changed, what would you most want protected for your kids? |
| E68-20 | 105–115 | MICHAEL · FICTIONAL SCENARIO | Keeping them secure. Staying in our home. My wife and I keep meaning to talk about it. |
| E68-21 | 115–120 | DAVID · FICTIONAL SCENARIO | Would fifteen minutes together help us explore options within your budget? |
| E68-22 | 120–125 | NARRATOR | The first door opens. Michael supplies the reason. |
| E68-23 | 125–130 | NARRATOR | Richard has heard every pitch. David first rehearses with a simulated client. |
| E68-24 | 130–134 | DAVID · AI CLIENT PRACTICE | Richard, I have a plan to protect your wealth. |
| E68-25 | 134–138 | AI RICHARD · SIMULATED | Everyone says that. What do you actually know about my business? |
| E68-26 | 138–147 | AI COACH · ILLUSTRATIVE | Wealthy clients want to be understood, not sold. Ask about what he built. |
| E68-27 | 147–151 | NARRATOR | He practices again, with a more specific question. |
| E68-28 | 151–153 | NARRATOR | Now, imagine the meeting. |
| E68-29 | 153–162 | DAVID · FICTIONAL SCENARIO | You've built this for fifteen years. If a partner could no longer work, what happens to their share? |
| E68-30 | 162–163.5 | Silence | Intentional visual hold |
| E68-31 | 163.5–172 | RICHARD · FICTIONAL SCENARIO | Honestly? It goes to their family. Our agreement is older than the new partners. I'm not sure it covers them. |
| E68-32 | 172–176 | DAVID · FICTIONAL SCENARIO | Would it help to review it with your agent and attorney? |
| E68-33 | 176–179 | RICHARD · FICTIONAL SCENARIO | Yes. I'm glad you asked. |
| E68-34 | 179–181 | NARRATOR | Richard is open to a conversation. |
| E68-35 | 181–187 | NARRATOR | Michael needs patience. Richard needs depth. Your team needs to practice both. |
| E68-36 | 187–193 | NARRATOR | Now you have something you can act on: evidence of how David practices. |
| E68-37 | 193–201 | NARRATOR | You can see what changed, what still needs work, and where your coaching could make a difference. |
| E68-38 | 201–206 | NARRATOR | The goal is not just a better conversation. It is helping David keep developing with your team. |
| E68-39 | 206–211 | NARRATOR | The AI recommends. You decide. |
| E68-40 | 211–225 | NARRATOR | How do you make this kind of development repeatable across your team? Explore the Four Studios. |
