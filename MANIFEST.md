# MANIFEST — mission-control-2-kit v1.1.0

Every file in this repo, with its sha256 and a one-line description.
Verify before building: recompute the hashes and compare — a mismatch
stops the build (kit spec, install flow step 2). `MANIFEST.md` itself is
the one file not listed (it cannot hash itself).

| File | Bytes | sha256 | What it is |
|---|---:|---|---|
| `ACCEPTANCE-CHECKLIST.md` | 4659 | `4b7f32338279eb73f38ac1240094be6770725c7e30be8692ee80b36cb6cad836` | Panel-by-panel acceptance checklist (canonical verbatim + marked v1.0.0 additions) |
| `BUILD-PROMPT.md` | 23084 | `e6aad59790e514296cd338629169fb2fb97e848a149ac7f9d85c1deb61dc166f` | The parameterized build prompt — parameters table with exact MCP source tools, build steps, verification |
| `DEPENDENCY-MAP.md` | 3688 | `9c036213e432605672953e7e00aeb9a73f07965f2760a0d9f7bc2c75bcd2a0bf` | Dependencies by slug with honest statuses — what must exist before Mission Control works |
| `EXECUTOR.md` | 3604 | `3dbf8f8666a74e0cf4c64860b3ba91ac3dbc6311b4a4516bb7924eba82e8b3df` | The dispatch relay definition, verbatim — there is no cron for this Space |
| `KEYS.md` | 3169 | `e0d6332959f8315e3d8f48e46dfaf0c2d1c9cc33b6524021754646eaeea768d6` | Keys checklist — names + get-your-own steps only; no key values |
| `MANIFEST.json` | 8625 | `cf5358836d78be2c294da6a45bca6be358670009bd6b96680753e9d1f794ebbe` | The Space's stored replication manifest (saved into the built Space's settings; the ⧉ Replicate panel renders from it) |
| `NEW-MUSE-DIRECTION-v2.md` | 7427 | `513fdbc257f151b1d7ab557deb99055288fa4c0b57f484a97713915194fd8bd0` | Front-door direction for a receiving Muse — canonical-build ruling, build order, stop-don't-improvise rules |
| `README.md` | 7637 | `80b226f7c468a0952e3d312ead82f2f38ecc9a1bd195a489a5ca6a97489c1128` | Kit front door — publisher, private access model, the gate, read order, provenance |
| `SCHEMA.md` | 4502 | `a49c456a2b1a0c067e04869fa6f30817a2d258a0188142add6c7820513043347` | submissions table + settings/replication pair + full published-action contract and lane mapping |
| `SPEC.md` | 24771 | `087b95be976479fdc132d271e3b0b1b98968f0be485bfe337da5afcdafa2904f` | Canonical build spec — Part I: MCP data-source rule + Affiliate Manager view; Part II: exact spec (verbatim, audited 2026-11-25) |
| `VERSION` | 6 | `1575e1af4a95f12f70b4ee6a6adce8160953d93ea17dc2611b90883ccc3ad3b8` | Kit version (semver) — 1.1.0 |
| `scaffold/AGENT-SCAFFOLD.md` | 6128 | `875c7be9b8b26d522aa2bdfdea8789abcdc1dbede60d83224fa4269b202d5bd6` | The Day-1 build scaffold — connect, remember, links, gates, board, home base, first demo |
| `scaffold/BOARD-SCAFFOLD.md` | 2505 | `baad39c2199d64c291a4c075de356890d8ce5a8f47d7ece9d0bf8947cb66b02b` | The board (receipt-ledger) model — channels Create / Campaigns / Reviews / Reports, task schema, claim-under-lease |
| `scaffold/DISPATCH-RELAY.md` | 2082 | `a8b0ee2e8a50145c1fa6ee03cf6d4a9e0194e31d68137ce8920f96c4cbcbe562` | The dispatch-relay pattern summary (EXECUTOR.md is the verbatim definition) |
| `scaffold/board.seed.json` | 1716 | `16623351471fe10294fb4a6e84a93c40517a65170d9d2bd67866d511ebfc272e` | The board seed the scaffold provisions from (placeholders filled from the member's own setup) |
| `screenshots/README.md` | 713 | `0e48e8fa79a5113c1c3a2753ccc9309eef03e95f75bbe93bf133423160ea9524` | Screenshots honestly absent at v1.0.0 — why, and what is owed |
| `skills/SKILLS.md` | 3738 | `0c7613a3fd899f3d7491f5962d374909c10ab2781f5ec559e6228d9892ed169e` | Skills index — the six-skill Mission Control run set (Dave 2026-12-03: kits are the distribution channel, Skillsync not load-bearing) |
| `skills/plunder-and-riffle/SKILL.md` | 8890 | `e3b8dd1e69a93952bff0b436ae6ce84128ee03238650f444070a263dee946cde` | Bundled house skill (refreshed mirror, house 2026-12-02) — P&R MCP connect on the member's permanent bridge token, verification reads, unlock saves |
| `skills/plunder-and-riffle/skill.yaml` | 431 | `b45e2666cb7cf87d4dca8443c444341f00c5be6826003dad4cdcd6f6a5d3fdcf` | Skill registration metadata for plunder-and-riffle |
| `skills/replicate-space/SKILL.md` | 12370 | `809c45423d2d82180e483824ec4ce3f938f7edd13ea9876f88602e5ce8375ab5` | Bundled house skill (refreshed mirror, house 2026-12-03) — the replication method, Onboarding Audit, and Replicate Button standard |
| `skills/replicate-space/skill.yaml` | 282 | `ee1d4f4eca74ef6c3a0faf12d9203e8a09e7644fc8b366b6857348b738f3ba79` | Skill registration metadata for replicate-space |
| `skills/super-muse-onboarding/SKILL.md` | 43693 | `502821908dc690993c92b69b5244aceee402e2b22dfccd51d32b4515fe7283ca` | Bundled skill (mirror of the freshest copy — onboarding-kit @ 6734237) — the entire P&R onboarding route, run by the member's own Muse |
| `skills/onboarding-helper/SKILL.md` | 11079 | `f55e23b54cdd91527d1ace621e205d6421a4a8e23010b140354d20829daac808` | Bundled house skill — prepares the right handover (scoped prompt vs full-route packet) for the Space a member starts with |
| `skills/onboarding-helper/skill.yaml` | 330 | `3e86ca84a07993419e7b3d1a04579e5ee395709ba9a8a9f94a85212373373d3c` | Skill registration metadata for onboarding-helper |
| `skills/ninety-nine-nine/SKILL.md` | 10877 | `4c7a0e9c01bdf6351eed1b1eb181257510711cedc322fcdc5aafbcaaae4c8e25` | Bundled house skill — the 99.9 Framework: certainty before creation |
| `skills/sitdown-muse-callin/SKILL.md` | 9144 | `9463f850b7da216c6f685e011bb40940d1b803532157a29cd14e14e99bb91bd7` | Bundled house skill — the Sitdown + Muse Call-In format, the standing Space-demo video format |
