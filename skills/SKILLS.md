# Skills — the Mission Control run set (all six, bundled in this kit)

As of 2026-12-03 (Dave's order), **the kits are the member skill-distribution
channel** — Skillsync is not load-bearing (unstable: 401 on a basic list call,
empty library at last verified read, import flow never tested end to end).
A new user's Muse gets every skill it needs to run Mission Control from
this kit's `skills/` folder: byte-identical mirrors of the house skills,
pinned with the kit. Install all six first (BUILD-PROMPT Step 0).

| Skill | What it is for | When the member's Muse loads it |
|---|---|---|
| `plunder-and-riffle` | The engine skill: the P&R MCP connection on the member's own key / permanent bridge token, the verification reads that personalize Mission Control (unlocks, offers, brand), and unlock saves. | At connect time and whenever Mission Control needs the member's engine record — read it in full before connecting. |
| `replicate-space` | The replication method and the ⧉ Replicate Button standard — how a Space is audited, manifested, and rebuilt from a kit (never cloned), and how Mission Control's own Replicate panel works. | When the member asks to copy, share, or rebuild a Space — and when this kit itself is being built from. |
| `super-muse-onboarding` | The entire Plunder & Riffle onboarding route, run end to end by the member's own Muse: connect, mail decision, unlocks, Agent37, Telegram agent, the member's Board, Mission Control + Affiliate Manager, first real work. | For a full-route member — when onboarding goes beyond the one scoped Space they started with. |
| `onboarding-helper` | Prepares the right handover for a new member based on the Space they start with: scoped Spaces get a short prompt-only handover; full-route Spaces get the Day-0 packet plus their kit link. | When the member (or their referrer) is bringing someone new in through a specific Space. |
| `ninety-nine-nine` | The 99.9 Framework — certainty before creation: homework first, certainty scored across 7 dimensions, one ranked batch of questions with defaults, verified delivery. | For any non-trivial build, strategy, or deliverable where a wrong assumption would be expensive. |
| `sitdown-muse-callin` | The Space-demo video format: Joe at the desk, the demo playing on the TV beside him, Muse calling in on the phone, a guest character closing. The standing format for Space demos and explainers. | When the member asks for a demo or explainer video of a Space — demo footage plays on the TV only, never on the phone. |

## Named by the build — house skills, NOT bundled (use if present; the fallback is stated, never fake the skill)

| Skill | Source | Fallback if absent |
|---|---|---|
| `design_engine` | House skill (Dave's workspace) — the P&R design contract used by the Step 6 finish gate | The exact design tokens in `SPEC.md` §2 *are* the contract values for this Space — use them verbatim. |
| `taste_finish_gate` | House skill (Dave's workspace) — 5-width screenshot finish gate + WCAG pass run on the finished build | Run the Acceptance Checklist (`../ACCEPTANCE-CHECKLIST.md`) panel by panel and inspect every screen at phone width manually; report the gate as not run. |
| `ultimate-muse-prompt` | House-only — the personalized onboarding prompt that connects a new member's Muse and creates their first agent | Connect by hand via the `plunder-and-riffle` skill (BUILD-PROMPT Step 0). |

## Explicitly NOT in this kit

Skills belonging to other Spaces (Clip Desk's executor/writing skills,
`seo-gaps`, and every other Space's set) travel with **their own kits**
— the dependency Spaces are built from their own kits first
(`../DEPENDENCY-MAP.md`), and their skills arrive with them.
