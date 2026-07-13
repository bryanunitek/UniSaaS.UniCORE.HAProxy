# STATUS — UniCORE.HAProxy

**Repository state: UniCORE standard-format alignment applied to the `unicore` branch.**

---

## Branch model

Per [`UPSTREAM-MERGE-DISCIPLINE.md`](https://git.unitek-systems.com/UniCORE/UniSaaS.UniCORE.HAProxy/src/branch/main/UPSTREAM-MERGE-DISCIPLINE.md) (mirror: [GitHub](https://github.com/bryanunitek/UniSaaS.UniCORE.HAProxy/blob/main/UPSTREAM-MERGE-DISCIPLINE.md)):

- **`main`** — upstream mirror, anchored at the fork-anchor reference recorded in [`STARTING-POINT.md`](https://git.unitek-systems.com/UniCORE/UniSaaS.UniCORE.HAProxy/src/branch/main/STARTING-POINT.md) (mirror: [GitHub](https://github.com/bryanunitek/UniSaaS.UniCORE.HAProxy/blob/main/STARTING-POINT.md)) (HAProxy `v3.4.0`). Tracks upstream forward from the anchor plus minimum-necessary merge-conflict resolutions. Nothing UniCORE-authored lands here directly.
- **`unicore`** — carries ALL UniCORE-authored CC BY 4.0 additions, including this standard documentation layer. This is the working branch.

---

## Current state

- **Upstream codebase present** on `main`, anchored at HAProxy `v3.4.0`.
- **UniCORE standard layer present** on `unicore`: README.md, LICENSE.md, STATUS.md, STARTING-POINT.md, UPSTREAM-MERGE-DISCIPLINE.md, AI-AUTHORSHIP.md.
- **UniCORE source-code additions:** pending a dedicated kickoff arc.
- **CI configuration:** upstream CI preserved; UniCORE CI pending.

---

## What is queued

1. Absorb upstream HAProxy releases forward from the anchor via the canonical upstream-merge discipline (weekly cadence, `git fetch upstream` → `main` → merge `main` into `unicore`).
2. Author UniCORE-specific additions on the `unicore` branch.
3. Test fence before every push to `unicore`.

---

## What this alignment guarantees

- The `unicore` branch is on the UniCORE standard format: UniCORE README, CC BY 4.0 LICENSE, AI-authorship disclosure, and the canonical merge discipline.
- The licence boundary (GPL-2.0/LGPL-2.1 upstream; CC BY 4.0 UniCORE additions) is documented.
- The four-repo family pattern is locked.
- The repository is picked up by the UniCORE Sanity Check fleet.

---

*Status owned by: main Claw. Reviewed by: Bryan Fred.*
