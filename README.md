<img width="811" height="643" alt="image" src="https://github.com/user-attachments/assets/2b983589-c47e-4478-8827-eae3c30012dc" />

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

The **same unchanged kernel**, across seven very different domains:

| Domain | What it showed |
|---|---|
| ✈️ Aircraft **cockpit disaster** sim | surfaces the fixable **root cause**, not the loudest symptom, through heavy noise |
| 🩺 Medical-style **triage** | one reality, many perspectives → different relevance rankings |
| 💹 **Forex** on real recorded tick data | with *no* relationships given, the relevance pattern re-discovers the market’s hidden factor structure |
| 📐 **Controlled ground-truth** (randomized worlds) | picks the true root cause first **94%** of the time, beating every baseline at **p < 0.001** |
| 🧭 **Causal-discovery** prototype | recovers dependency *direction* from time-ordering (**~0.98** when cause precedes effect; a coin flip without it — the honest result) |
| 🛩️ Simulated **drone** | decides **which of its 24 sensor feeds to even read** |
| 🚗 Simulated **self-driving car** | the same idea at **~1000+ channels** — decides which objects to attend to and which feeds to fetch, in real time |

## The flagship demo: a self-driving car, at scale

A car in dense urban traffic sees **hundreds of dynamic objects** and a flood of sensor
channels — **~1000+** of them: navigation, the per-object detail of every nearby car /
pedestrian / cyclist, plus a lot of junk (tire pressures, cabin temp, infotainment, door
sensors…). Almost none of it matters to the next driving decision. The on-board kamee decides,
every step, which objects to even look at closely and which channels to fetch.

Measured over 8 city runs (~1000 channels each):

- it **requested ~4%** of the available channels — and **never** a noise channel — yet had
  **100%** of the info it actually needed,
- at ~**4 ms** per “what should I attend to?” decision,
- and a controller acting on its #1 risk had the **fewest near-misses** *and* **reached the
  destination**, vs. driving straight (unsafe) or acting randomly (worse).

The striking part is what happens as the world gets bigger:

| objects / channels | fraction of channels pulled | latency |
|---|---|---|
| 80 obj · 287 ch | 8.9% | ~4 ms |
| 320 obj · 1007 ch | **3.9%** | ~4 ms |
| 800 obj · 2447 ch | **2.7%** | ~5 ms |

**The more data floods in, the *smaller* the fraction it pulls — and latency stays flat.** More
noise is not more work. A cheap, always-on coarse pass (geometry: what’s near my path) gates
the expensive detail, so the kernel only ever sees a tiny *local* sub-graph — never the hundreds
of objects. That’s how relevance scales.

### Dormant relevances wake up on their own

Some channels are normally noise — until a condition makes them critical, and the *needed* set
shifts with it:

- **Fog rolls in** → the camera degrades, and the normally-dormant **radar + lidar** group
  becomes the sensor set kamee actually pulls (a sensor-group switch, mid-drive).
- **Icy road** → a `WheelSlip` channel that was irrelevant a second ago wakes up.
- **A sensor fault** → its fault-detail channel wakes up.
- **A child runs into the road** → instantly the #1 risk.

This is the sharpest form of the thesis: *the information you need depends on the situation* —
a channel lights up exactly when its condition activates, and goes quiet when it passes. (There
is a small live browser visualization that shows the scene, the “information economy” counters,
and these relevances flashing awake and fading back.)

> The drone test (24 channels) is the smaller predecessor of this — same idea, where it also
> emits a full audit trail for every channel it pulls (“RadarMap ← because RadarDetect is
> pressing and Descend is a lever that needs it”).

## What it is **not**

- It **doesn’t decide or optimize for you.** It surfaces what’s relevant and *why*; the
  actual call — especially when trade-offs conflict — is left to a human or a separate layer.
  (In the car and drone tests the winning move was a genuine judgment call: every lever has a
  downside, and braking for everything just stalls the car.)
- Its output is only as good as the **goal graph** it’s given. Garbage goals → garbage
  relevance. That’s exactly why the current research phase is *discovering* the goal graph
  from data instead of hand-feeding it.
- It’s **not an LLM**, and **not a perception/AV stack**. Relevance is derived deterministically
  and is fully traceable; the heavy lifting (perception, prediction, language) would sit *on
  top*, reading the small filtered slice, with this as the **attention filter and auditor**.

## Status

- The theoretical core is **closed** (the goal → gap → pressure → attention → action chain is
  proven; primitive vs. derived concepts separated).
- Seven domains validated, each with its own write-up.
- **Phase 2 — Goal Discovery** has started: a first prototype shows the goal graph can be
  recovered from data (structure recovers well; causal direction needs temporal precedence).

---

*Open, non-commercial research — not a product. Feedback and critique very welcome.*
<img width="560" height="360" alt="kamee-car" src="https://github.com/user-attachments/assets/2175cfb8-1889-487a-b8c6-01455aeffbd3" />

