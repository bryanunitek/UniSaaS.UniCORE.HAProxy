# UniCORE.HAProxy

**SCAFFOLD-ANCHOR repository — UniCORE standard-format alignment.**

Author: **Bryan Fred, Unitek Systems Limited, Bedford, United Kingdom.**

---

## What this repository is

`bryanunitek/UniCORE.HAProxy` is the **HAProxy** family member: On-prem-deployment-shape public gift surface. Documentation today; source-code additions layered on the `unicore` branch as the work matures.

**Family purpose:** Open-source TCP/HTTP load balancer + reverse proxy — high-availability edge balancing and failover for UniCORE.GVB services.

---

## Upstream

- **Upstream project:** https://github.com/haproxy/haproxy
- **Upstream licence:** GPL-2.0 (core), with LGPL-2.1 for the exportable include files (HAProxy's documented dual position).
- **Our relationship:** Fork-and-extend. Upstream codebase is consumed verbatim under its original licence; our additions sit on top under CC BY 4.0.

The merge discipline that governs how this repository absorbs upstream changes is documented in [`UPSTREAM-MERGE-DISCIPLINE.md`](UPSTREAM-MERGE-DISCIPLINE.md). The fork-anchor point is recorded in [`STARTING-POINT.md`](STARTING-POINT.md).

---

## Platforms

Linux · (containers / VM appliances)

---

## Family — the four-repo pattern

UniCORE.HAProxy is published as a **four-repo family**:

- `bryanunitek/UniCORE.HAProxy` — public on-prem-deployment-shape gift surface ← **this repo**
- `bryanunitek/UniSaaS.UniCORE.HAProxy` — public SaaS-deployment-shape gift surface
- `bryanunitek/UniCORE.HAProxy-Claw` (private) — on-prem-shape working repository
- `bryanunitek/UniSaaS.UniCORE.HAProxy-Claw` (private) — SaaS-shape working repository

---

## Status

See [`STATUS.md`](STATUS.md) for the full status breakdown.

---

## Files in the UniCORE standard layer

- [`README.md`](README.md) — this file
- [`LICENSE.md`](LICENSE.md) — UniCORE additions licence
- [`STATUS.md`](STATUS.md) — status breakdown
- [`STARTING-POINT.md`](STARTING-POINT.md) — fork-anchor reference
- [`UPSTREAM-MERGE-DISCIPLINE.md`](UPSTREAM-MERGE-DISCIPLINE.md) — canonical merge discipline
- [`AI-AUTHORSHIP.md`](AI-AUTHORSHIP.md) — AI authorship disclosure

Upstream files retain their original names; the upstream README and licence are preserved as [`README.upstream.md`](README.upstream.md) and [`LICENSE.upstream`](LICENSE.upstream).

---

## Related repositories — UniCORE programme

**Foundation triad (gift, public, CC BY 4.0):**
- [`UniVERSE`](https://git.unitek-systems.com/UniCORE/UniVERSE) (mirror: [GitHub](https://github.com/bryanunitek/UniVERSE)) — programme
- [`TrueAI`](https://git.unitek-systems.com/UniCORE/TrueAI) (mirror: [GitHub](https://github.com/bryanunitek/TrueAI)) — Foundation (Nine Invariants)
- [`UniCORE-AI`](https://git.unitek-systems.com/UniCORE/UniCORE-AI) (mirror: [GitHub](https://github.com/bryanunitek/UniCORE-AI)) — reference architecture (12 Levels)

**Implementation reference (deployment-shape pair):**
- [`UniCORE`](https://git.unitek-systems.com/UniCORE/UniCORE) (mirror: [GitHub](https://github.com/bryanunitek/UniCORE)) — on-prem-shape
- [`UniSaaS.UniCORE`](https://git.unitek-systems.com/UniCORE/UniSaaS.UniCORE) (mirror: [GitHub](https://github.com/bryanunitek/UniSaaS.UniCORE)) — SaaS-shape

**Substrate-services layer (deployment-shape pair):**
- [`UniCORE.GVB`](https://git.unitek-systems.com/UniCORE/UniCORE.GVB) (mirror: [GitHub](https://github.com/bryanunitek/UniCORE.GVB)) — on-prem-shape
- [`UniSaaS.UniCORE.GVB`](https://git.unitek-systems.com/UniCORE/UniSaaS.UniCORE.GVB) (mirror: [GitHub](https://github.com/bryanunitek/UniSaaS.UniCORE.GVB)) — SaaS-shape

---

## Contact

- **Public discussion:** [GitHub Discussions](https://github.com/bryanunitek/UniCORE.HAProxy/discussions)
- **Private contact / connection request:** [LinkedIn — Bryan Fred](https://www.linkedin.com/in/bryan-fred-02209753/)

---

*Author: Bryan Fred, Unitek Systems Limited, Bedford, United Kingdom. Public. Given, not sold. Irrevocable.*
