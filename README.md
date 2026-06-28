<img width="811" height="643" alt="image" src="https://github.com/user-attachments/assets/2b983589-c47e-4478-8827-eae3c30012dc" />

<img width="1115" height="637" alt="image" src="https://github.com/user-attachments/assets/72016931-aecd-4888-bef7-36aaa165661e" />
# kamee-overview
# kamee — a relevance engine

*“I love it when a plan comes together.”*

> **What this is:** a small, domain-agnostic engine that, given a goal, decides **which of
> many competing things deserves attention first — and what information is even worth
> fetching to decide that.** Instead of *ingest everything, then filter*, it does the
> opposite: it derives what’s relevant, then asks only for that.
>
> Open, non-commercial research project. Nothing to sell.

---

## The idea in one line

**Relevance isn’t stored data — it’s a computation.** You derive what matters from the gap
between a *goal* and the *current state*. A sharper consequence:

> The information needed to answer a question is a **result** of relevance-discovery, not a
> precondition of it.

You don’t gather everything and then filter. You work out the goal and what you can act on,
and *that* tells you what to even fetch.

## How it works

Everything reduces to one chain:

```
GOAL  →  GAP  →  PRESSURE  →  ATTENTION  →  ACTION
(what     (how far   (how urgent /   (what to       (what to do,
 you want) off it is) cascading?)     look at now)    if you can)
```

A few principles fall out:

- Only a tiny slice of knowledge is relevant at any moment → never scan everything.
- A “problem” only exists *relative to a goal*. With no goal, it’s just data, not a problem.
- Something is only worth acting on — or worth fetching info about — if you have a **lever**
  that can actually change it.

## Architecture

A domain-agnostic **kernel** does only the relevance math and **never changes**. Each new
domain is an **adapter** that translates it into the kernel’s vocabulary (goals, gaps,
consequences, capabilities). Dependencies are strictly one-way:

```
tools  →  adapters  →  kernel        (the kernel imports nothing domain-specific)
```

Written in **Go**. The kernel stores nothing but append-only facts and materializes derived
state in in-memory SQLite, so every ranking is **reproducible** and **traceable** back to a
source fact (no black box).

## What it’s been tested on

The **same unchanged kernel**, across six very different domains:

| Domain | What it showed |
|---|---|
| ✈️ Aircraft **cockpit disaster** sim | surfaces the fixable **root cause**, not the loudest symptom, through heavy noise |
| 🩺 Medical-style **triage** | one reality, many perspectives → different relevance rankings |
| 💹 **Forex** on real recorded tick data | with *no* relationships given, the relevance pattern re-discovers the market’s hidden factor structure |
| 📐 **Controlled ground-truth** (randomized worlds) | picks the true root cause first **94%** of the time, beating every baseline at **p < 0.001** |
| 🧭 **Causal-discovery** prototype | recovers dependency *direction* from time-ordering (**~0.98** when cause precedes effect; a coin flip without it — the honest result) |
| 🛩️ Simulated **drone** | decides **which of its sensor feeds to even read** |

## The clearest demo: the drone

A drone must reach an objective and survive. **24 channels** stream in — navigation, radar
warning, intel, ECM, weapons… and a lot of junk (cabin pressure, battery voltage, gyro
bias). The on-board kamee decides, each step, which channels are even worth pulling.

Measured over 12 missions:

- ~**3.6 ms** per “what should I attend to?” decision (~280/sec)
- requested **~52%** of available data, ignored the other **48%**
- the **10 noise channels were never fetched at all** (42% of all possible reads avoided)
- a controller acting on its #1 risk **survived better AND reached the objective** vs. flying
  straight (survives less) or acting randomly (dies)

And it’s auditable — for every channel it pulls, it says *why*:

```
INFORMATION ECONOMY   relevance decides what to even ask for
 available 24 · requested 13 · ignored 11 · noise 10/10 suppressed
 REQUESTED (why):
   ✓ RadarWarn      ← RadarDetect (sensor)
   ✓ ReconRadarMap  ← RadarDetect → Descend
   ✓ ECMStatus      ← RadarDetect → Jam
 IGNORED ✗ Comms ✗ IFF ✗ CabinPress ✗ BattVolt …
```

## What it is **not**

- It **doesn’t decide or optimize for you.** It surfaces what’s relevant and *why*; the
  actual call — especially when trade-offs conflict — is left to a human or a separate layer.
  (In the drone test the winning move was genuinely a judgment call: every lever has a
  downside.)
- Its output is only as good as the **goal graph** it’s given. Garbage goals → garbage
  relevance. That’s exactly why the current research phase is *discovering* the goal graph
  from data instead of hand-feeding it.
- It’s **not an LLM**. Relevance is derived deterministically and is fully traceable; an LLM
  would sit *on top* — reading the small filtered slice — with this as the filter and auditor.

## Status

- The theoretical core is **closed** (the goal → gap → pressure → attention → action chain is
  proven; primitive vs. derived concepts separated).
- Six domains validated, each with its own write-up.
- **Phase 2 — Goal Discovery** has started: first prototype shows the goal graph can be
  recovered from data (structure well; causal direction needs temporal precedence).

---

*Open, non-commercial research — not a product. Feedback and critique very welcome.*
