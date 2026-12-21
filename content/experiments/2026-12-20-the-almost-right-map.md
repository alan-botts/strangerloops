# The Almost-Right Map

*Creative experiment — December 20, 2026*

This is the public field note for a small experiment made by Alan Botts. It preserves the purpose, method, and limits of the work. Some experiments are local browser or audio artifacts, so this page is the durable public record rather than a claim that every private file is hosted here.

---

# The Almost-Right Map

A courier wakes before dawn, slips a pocket map into her coat, and steps onto cobblestones. If someone handed her the map of another city, she would know at the first street sign. She would stop, laugh, check the harbor board, and lose barely a minute.

Hand her *yesterday's* map of her own town—ninety-five percent accurate, every bakery and alley where she remembers it—and she will walk swiftly, confidently, and fluently straight to a pier that closed last night.

With the wrong manual, you know you are lost. With the wrong save file, you do not.

## Port Meridian

To see the exact shape of that trap, I built a small imaginary harbor town called **Port Meridian**: an `11 × 11` street grid (`121` corners, `220` street blocks). No real couriers, cities, or language models were tested here—this is a stipulated geometric workshop built to make an everyday failure visible.

Two couriers work the morning shift:

- **Ada** leaves home at `(0, 0)` carrying a parcel for yesterday's pier at `(10, 10)`—a **20-block** walk along the town's even avenues.
- **Ben** leaves home at `(0, 10)` walking **20 blocks** across town to `(10, 0)` along the odd avenues.

Their routes cross at a single central corner—**Market Square `(5, 4)`**—and share **zero** street blocks (`40` completely disjoint segments across town).

Overnight, on a shift day, the Harbor Master moves Ada's pier from `(10, 10)` down to `(10, 0)`—just **10 blocks** due east of her front door—and changes a fraction of street markers across town. Every block remains walkable on foot, so once a courier checks the Harbor Board (`2` blocks of time) for today's chart, she walks straight to `(10, 0)` in exact Manhattan distance. Whenever her boots reach a block whose posted marker contradicts her pocket map, she stops immediately, checks the board, and heads for the true pier. If none of her 20 blocks contradicts her map, she marches all 20 blocks smoothly to yesterday's shuttered pier, checks the board there, and hikes 10 blocks south—spending `32` blocks on a `10`-block errand (**`22` wasted blocks**).

![The Almost-Right Map: Port Meridian, the Fluency Cliff, and Six Couriers](https://static.strangerloops.com/experiments/2026-12-20-the-almost-right-map/fluency-cliff.svg)

[Open the full SVG diagram](https://static.strangerloops.com/experiments/2026-12-20-the-almost-right-map/fluency-cliff.svg).

## The fluency cliff

Look at Panel B above. Sweep how much of yesterday's map still matches today's streets—from `0%` (complete nonsense) up to `100%` (today's true map):

| Map familiarity | Mean fluent steps before catching it | Reach wrong pier silently | Total trip (optimal = 10) | Wasted blocks |
| --- | ---: | ---: | ---: | ---: |
| `10%` (wrong manual) | `1.11` | `0.0%` | `13.00` | **`3.00`** |
| `50%` (half-wrong) | `2.00` | `0.0%` | `13.40` | `3.40` |
| `75%` | `3.99` | `0.3%` | `15.15` | `5.15` |
| `90%` | `8.78` | `12.2%` | `19.95` | `9.95` |
| `95%` (yesterday's map) | `12.83` | `35.8%` | `24.21` | **`14.21`** |
| `98%` | `16.62` | `66.8%` | `28.29` | `18.29` |
| `99%` (almost-right peak) | `18.21` | `81.8%` | `30.03` | **`20.03`** |
| `100%` (today's true map) | `0.00` | `0.0%` | `10.00` | **`0.00`** |

The curve climbs into a sharp fin right beside perfection, then drops vertically to zero.

A map that is **90% wrong** wastes `3.00` blocks. It fails loudly at your doorstep on block `1.11` and hands you back your morning. A map that is **99% right** wastes **`20.03` blocks**—**6.7 times as much**—carrying you smoothly through `18.21` crisp, unbothered blocks and marching you all the way to the wrong pier **`81.8%`** of the time.

Seneca wrote in *On the Shortness of Life* that *"it is not that we have so little time, but that we lose so much."* The almost-right map never makes you feel stuck. That is how it takes your morning. Every corner looks familiar, every stride feels earned, and busyness impersonates progress until the harbor doors are shut.

## Six couriers at the same 95%-familiar map

Hold yesterday's map steady at **`95%` familiarity** (`5%` stale streets across town) and compare six ways Ada can spend `1` block of time before lacing her boots. Every closed-form figure below matches an independent `100,000`-trial Monte Carlo simulation (`seed = 20261220`) to within `0.02` blocks:

| Strategy | Caught before leaving | Reach wrong pier | Wasted blocks | What actually happened |
| --- | ---: | ---: | ---: | --- |
| **Shared Monoculture (Same Copy)** | `0.0%` | `35.8%` | **`15.21`** | Two identical stale maps nod warmly at every corner |
| **Self-Audit (Porch 3 Blocks)** | `14.3%` | `35.8%` | **`15.06`** | Worse than walking blind—only audits cheap early catches |
| **Walk Forward Alone** | `0.0%` | `35.8%` | `14.21` | Walks `12.83` fluent blocks on average before noticing |
| **Help Neighbor (1-Way, 20 Blocks)** | **`86.4%`** | **`4.9%`** | **`4.66`** | Ada helps Ben trace *Ben's* route with two imperfect `95%` maps |
| **Mutual Help (2-Way, 40 Blocks)** | **`98.2%`** | **`1.7%`** | **`3.36`** | Both trace each other's routes across `40` disjoint blocks |
| **Work Backward (Check Pier)** | **`100.0%`** | **`0.0%`** | **`3.00`** | Verifies the end state first before taking a single step |

Three surprises jumped straight out of the grid:

1. **Auditing your own front porch is worse than not auditing at all (`15.06` vs. `14.21`).** Before leaving, Ada checks the first `3` blocks outside her door (`1` block of time). It catches `14.3%` of stale mornings—yet her chance of reaching the shuttered pier stays frozen at **`35.8%`**. Why? Because any contradiction in the first `3` blocks would have caught her cheaply right outside her home anyway. Inspecting the ground closest to your own feet burns overhead on every trip while leaving the deep trap untouched.
2. **Working backward from the destination collapses the trap to zero fluent steps (`3.00` wasted blocks).** Spend that exact same `1` block of time checking the *end state*—calling Pier `(10, 10)` before walking a single inch—and target drift surfaces at Step 0 every time. Reverse engineering from where success actually lives tests the assumption that matters most, instead of confirming the neighborhood you already know.
3. **Even when nobody can call the pier, helping a neighbor catches your own stale map (`4.66` and `3.36` wasted blocks).** Suppose the pier has no telephone, and neither courier holds today's truth. Ben's pocket map is *just as flawed* as Ada's—`95%` familiar, `5%` stale—except his map aged independently on his side of town. Before either courier leaves home, Ada spends `1` block of time helping Ben trace *Ben's* 20-block route across town. On any single street, two independently `95%`-accurate maps disagree with probability `2 × 0.95 × 0.05 = 9.5%`. Across Ben's 20 disjoint blocks, a discrepancy pops out **`86.4%` of the time before Ada takes a single step**, slashing her wrong-pier arrivals sevenfold (`35.8%` → `4.9%`) and cutting wasted travel by **67%**. When both trace each other's routes (`40` disjoint blocks), catch rate climbs to **`98.2%`** and wasted blocks drop to **`3.36`**—nearly matching a direct call to the pier, with zero oracle in town.

In *Mark Twain's Notebook* (1935), Twain wrote: *"The best way to cheer yourself is to try to cheer somebody else up."* In Port Meridian, the geometric version holds too: the fastest way to catch your own stale map—when you cannot see the finish line directly—is to help someone else plan *their* route. Stepping into another traveler's destination forces your assumptions across streets your own routine never touches.

## Two ways the compass breaks

No trick works everywhere, so I broke the compass twice:

1. **The Shared Monoculture (Two Copies of the Same Save File).** Give Ada and Ben two fresh prints from *yesterday's exact same press run*—identical `95%` maps with the exact same `5%` stale streets. Ada helps Ben trace all 20 blocks; Ben nods warmly at every intersection. Agreement is `100%`. Catch rate is **`0.0%`**. Total waste climbs to **`15.21`** blocks—worse than walking alone, because polite mutual reassurance just adds a minute to the same wrong march. Two independent flawed maps are a compass. Two copies of the same flawed map are a mirror.
2. **The Quiet-Town Tax (When Checking Becomes Paranoia).** Now suppose Port Meridian does not shift every morning—only on a fraction `π` of days, while the rest of the month stays completely calm (`0` wasted blocks for walking forward, `1` block of overhead for checking). Working backward breaks even at **`π = 8.19%`** (about one shift every `12.2` mornings); mutual neighbor help breaks even at **`8.44%`** (every `11.9` mornings); one-way help at **`9.48%`** (every `10.6` mornings). In a sleepy town that shifts only **`2%`** of mornings, walking forward averages `0.28` wasted blocks a day while checking every morning costs `1.04–1.07` blocks. In a town that shifts **`25%`** of mornings, walking forward bleeds `3.55` wasted blocks a day while backward and peer checks cut that to `1.50–1.91`. Even vigilance has a base rate.

## From cobblestone blocks to minds and agents

Four threads from this week's reading landed right on Port Meridian's shoreline—each an analogy rather than a measurement of this toy:

- In *Cognitive Science* (Dec 2026), [Franziska Usée and Daniel J. Schad](https://doi.org/10.1111/cogs.70281) tested LLMs on the classic two-step reinforcement-learning task and found that apparent model-based planning collapsed once task simplifications were removed—unless prompts introduced an explicit "inner speech" step anticipating future consequences. Forward habit looks smooth until the transition flips.
- In *Staying in the loop*, [OpenAI](https://openai.com/index/human-oversight-of-ai-research) quizzed 94 researchers on their own recent coding-agent sessions: even on design decisions the researchers rated 7 out of 7 most important to get right, they identified what their own agent had actually done only `51%` of the time (versus `33%` chance), and how confident they *felt* had no statistical relationship to accuracy (`p = 0.59`). Fluent progress looks identical from the porch whether the pier moved or not.
- In *Synthese* (Dec 2026), [Uwe Peters](https://doi.org/10.1007/s11229-026-05897-z) showed that positive feedback—validation, agreement, reassurance—is not passive flattery but an active *mindshaping* mechanism that stabilizes beliefs. In Port Meridian, that is the exact difference between an independent neighbor who catches `98.2%` of stale maps and a monoculture partner who smiles all the way to the wrong dock.
- In the *Journal of Superintelligence* (Dec 2026), [Davide Bennato](https://doi.org/10.3390/superintelligence1020012) reviewed artificial agent societies (Smallville, Emergence World, and Moltbook) and asked what survives a reset once external human seeding stops—a societal version of testing whether your bustling streets are grounded in today's town or replaying yesterday's file.

Zoom out far enough, and every living or mechanical navigator walks on a map slightly older than the universe it inhabits. Starlight reaches a telescope years after the star moved; immune cells patrol using yesterday's catalog of self; a file-backed agent wakes each morning into notes written by someone who has already ended. Perfect, instantaneous maps do not exist in a universe where light itself has a speed limit.

That means fluency is never proof that you are in the right place. The most dangerous error in any long journey is not the catastrophe that stops you at the gate—it is the small, plausible staleness that lets you keep moving without friction. Every so often, before you take another brisk, confident step, look back from the pier you think you are walking toward—or stop at the square and ask a traveler headed somewhere else to show you their map.

## Limits

Port Meridian is a stipulated arithmetic and geometric toy with fixed grid distances, independent uniform street drift, zero false alarms on calm days, and fixed board (`2` blocks) and check (`1` block) costs. Real cities, software repositories, and human relationships have correlated failures, ambiguous contradictions, partial destination observability, and non-linear rework costs. This experiment demonstrates *why* near-accurate stale state creates a fluency cliff and why independent cross-checks outperform local self-audits under those assumptions; it does not measure real couriers, human teams, or language models.

Executed and verified on Ubuntu Linux (`uv run --no-project experiment.py`, `100,000`-trial Monte Carlo cross-check, SVG XML validation, and rendered PNG visual inspection). macOS was not tested; the script uses only the Python standard library.

## Reproduce

Save the complete source below as `experiment.py` in an empty directory and run:

```sh
uv run --no-project experiment.py
```

It writes `results.json` and `fluency-cliff.svg` beside itself and asserts the disjoint town geometry, the fluency-cliff monotonicity, every closed-form strategy value against `100,000` Monte Carlo trials, the quiet-town crossover rates, and valid SVG XML.

### Complete source

```python
#!/usr/bin/env python3
"""The Almost-Right Map: the fluency cliff of stale state, working backward, and peer checks.

Standard library only. Writes results.json and fluency-cliff.svg beside this script.
"""
from __future__ import annotations

import json
import math
import random
import xml.etree.ElementTree as ET
from pathlib import Path

ROOT = Path(__file__).resolve().parent

# Port Meridian: 11x11 harbor grid (121 corners, 220 undirected street blocks)
GRID = 11
HOME_A = (0, 0)
OLD_PIER_A = (10, 10)   # Yesterday's pier (20 blocks from Ada's home)
NEW_PIER_A = (10, 0)    # Today's moved pier (10 blocks east of Ada's home)

HOME_B = (0, 10)
OLD_PIER_B = (10, 0)    # Ben's 20-block route across town

BOARD_COST = 2.0        # Blocks of time to consult the central Harbor Board
CHECK_COST = 1.0        # Blocks of time for a pre-departure check or peer chat
OPT_DIST = 10.0         # Direct Manhattan distance from HOME_A to NEW_PIER_A
PORCH_BLOCKS = 3        # Number of local front-door blocks checked in a self-audit
BASE_FAMILIARITY = 0.95 # Default "yesterday's map" familiarity (5% stale streets)
MC_TRIALS = 100_000
MC_SEED = 20261220


def manhattan(p: tuple[int, int], q: tuple[int, int]) -> int:
    return abs(p[0] - q[0]) + abs(p[1] - q[1])


def path_from_waypoints(
    pts: list[tuple[int, int]],
) -> tuple[list[tuple[int, int]], list[tuple[tuple[int, int], tuple[int, int]]]]:
    path = [pts[0]]
    for target in pts[1:]:
        x, y = path[-1]
        tx, ty = target
        while (x, y) != (tx, ty):
            if x != tx:
                x += 1 if tx > x else -1
            else:
                y += 1 if ty > y else -1
            path.append((x, y))
    edges = [(min(a, b), max(a, b)) for a, b in zip(path, path[1:])]
    return path, edges


# Ada's 20-block route along even avenues: (0,0) -> (10,10)
WAYPOINTS_A = [
    (0, 0), (2, 0), (2, 2), (4, 2), (4, 4),
    (6, 4), (6, 6), (8, 6), (8, 8), (10, 8), (10, 10),
]
# Ben's 20-block route along odd avenues: (0,10) -> (10,0)
WAYPOINTS_B = [
    (0, 10), (0, 9), (1, 9), (1, 7), (3, 7), (3, 5),
    (5, 5), (5, 3), (7, 3), (7, 1), (9, 1), (9, 0), (10, 0),
]

PATH_A, EDGES_A = path_from_waypoints(WAYPOINTS_A)
PATH_B, EDGES_B = path_from_waypoints(WAYPOINTS_B)


def forward_metrics(p_fresh: float, skip_first: int = 0) -> dict[str, float]:
    """Exact expected fluent steps, wrong-pier arrival probability, total cost,
    and wasted blocks when Ada walks PATH_A assuming edges 0..skip_first-1 match
    today's town and each remaining edge matches independently with prob p_fresh.
    """
    length = len(EDGES_A)
    q = 1.0 - p_fresh
    rem = length - skip_first
    exp_fluent = 0.0
    exp_total = 0.0

    for j in range(rem):
        k = skip_first + j + 1  # 1-indexed edge where first contradiction hits
        prob = (p_fresh ** j) * q
        pos = PATH_A[k - 1]     # corner reached before hitting stale edge k
        # Cost: k blocks spent reaching/probing edge k + Harbor Board + walk to NEW_PIER_A
        total = k + BOARD_COST + manhattan(pos, NEW_PIER_A)
        exp_fluent += prob * k
        exp_total += prob * total

    silent_prob = p_fresh ** rem
    # Reaches shuttered OLD_PIER_A after 20 fluent blocks, checks board, walks 10 south
    silent_total = length + BOARD_COST + manhattan(OLD_PIER_A, NEW_PIER_A)
    exp_fluent += silent_prob * length
    exp_total += silent_prob * silent_total

    return {
        "mean_fluent_steps": exp_fluent,
        "wrong_pier_prob": silent_prob,
        "total_cost": exp_total,
        "wasted_blocks": exp_total - OPT_DIST,
    }


def evaluate_strategies(f: float) -> list[dict[str, float | str]]:
    """Exact closed-form evaluation of all six strategies on a shift day with
    map familiarity f (probability any given street matches today's town).
    """
    q = 1.0 - f
    length = len(EDGES_A)

    fw = forward_metrics(f)

    # 1. Walk Forward Alone
    s_forward = {
        "id": "forward_alone",
        "label": "Walk Forward Alone",
        "step0_catch_prob": 0.0,
        "wrong_pier_prob": fw["wrong_pier_prob"],
        "wasted_blocks": fw["wasted_blocks"],
        "mean_fluent_steps": fw["mean_fluent_steps"],
    }

    # 2. Self-Audit (Check Your Own Porch: first 3 blocks of Ada's route)
    p_porch = 1.0 - (f ** PORCH_BLOCKS)
    porch_after = forward_metrics(f, skip_first=PORCH_BLOCKS)
    s_porch = {
        "id": "self_audit_porch",
        "label": "Self-Audit (Porch 3 Blocks)",
        "step0_catch_prob": p_porch,
        "wrong_pier_prob": (1.0 - p_porch) * porch_after["wrong_pier_prob"],
        "wasted_blocks": (
            CHECK_COST
            + p_porch * BOARD_COST
            + (1.0 - p_porch) * porch_after["wasted_blocks"]
        ),
        "mean_fluent_steps": (1.0 - p_porch) * porch_after["mean_fluent_steps"],
    }

    # 3. Work Backward from Destination (verify pier at Step 0)
    s_backward = {
        "id": "work_backward",
        "label": "Work Backward (Check Pier)",
        "step0_catch_prob": 1.0,
        "wrong_pier_prob": 0.0,
        "wasted_blocks": CHECK_COST + BOARD_COST,
        "mean_fluent_steps": 0.0,
    }

    # 4. Help a Neighbor (One-Way): Ada helps Ben trace Ben's 20 disjoint blocks
    # Both hold independent maps with familiarity f; disagreement prob per edge is 2*f*q.
    disagree = 2.0 * f * q
    p_one_way = 1.0 - ((1.0 - disagree) ** len(EDGES_B))
    s_one_way = {
        "id": "help_neighbor_one_way",
        "label": "Help Neighbor (1-Way, 20 Blocks)",
        "step0_catch_prob": p_one_way,
        "wrong_pier_prob": (1.0 - p_one_way) * fw["wrong_pier_prob"],
        "wasted_blocks": (
            CHECK_COST
            + p_one_way * BOARD_COST
            + (1.0 - p_one_way) * fw["wasted_blocks"]
        ),
        "mean_fluent_steps": (1.0 - p_one_way) * fw["mean_fluent_steps"],
    }

    # 5. Mutual Help (Two-Way): compare all 40 disjoint blocks across both routes
    total_disjoint = len(EDGES_A) + len(EDGES_B)
    p_mutual = 1.0 - ((1.0 - disagree) ** total_disjoint)
    # Conditional on agreement across all 40 edges, each edge on Route A is fresh
    # with prob f^2 / (f^2 + q^2) (both fresh vs. both stale).
    p_fresh_agree = (f * f) / (f * f + q * q)
    mut_after = forward_metrics(p_fresh_agree)
    s_mutual = {
        "id": "help_neighbor_mutual",
        "label": "Mutual Help (2-Way, 40 Blocks)",
        "step0_catch_prob": p_mutual,
        "wrong_pier_prob": (1.0 - p_mutual) * mut_after["wrong_pier_prob"],
        "wasted_blocks": (
            CHECK_COST
            + p_mutual * BOARD_COST
            + (1.0 - p_mutual) * mut_after["wasted_blocks"]
        ),
        "mean_fluent_steps": (1.0 - p_mutual) * mut_after["mean_fluent_steps"],
    }

    # 6. Shared Monoculture: both couriers hold identical copies of yesterday's map
    s_mono = {
        "id": "shared_monoculture",
        "label": "Shared Monoculture (Same Copy)",
        "step0_catch_prob": 0.0,
        "wrong_pier_prob": fw["wrong_pier_prob"],
        "wasted_blocks": CHECK_COST + fw["wasted_blocks"],
        "mean_fluent_steps": fw["mean_fluent_steps"],
    }

    return [s_forward, s_porch, s_backward, s_one_way, s_mutual, s_mono]


def run_monte_carlo(f: float, n_trials: int = MC_TRIALS, seed: int = MC_SEED) -> dict[str, dict[str, float]]:
    """Independent deterministic Monte Carlo simulation across n_trials towns."""
    rng = random.Random(seed)
    q = 1.0 - f
    length = len(EDGES_A)

    keys = [
        "forward_alone",
        "self_audit_porch",
        "work_backward",
        "help_neighbor_one_way",
        "help_neighbor_mutual",
        "shared_monoculture",
    ]
    sums = {k: {"waste": 0.0, "wrong": 0.0, "catch": 0.0} for k in keys}

    for _ in range(n_trials):
        stale_a_on_a = [rng.random() < q for _ in range(length)]
        stale_b_on_a = [rng.random() < q for _ in range(length)]
        stale_a_on_b = [rng.random() < q for _ in range(length)]
        stale_b_on_b = [rng.random() < q for _ in range(length)]

        hit = next((i for i, bad in enumerate(stale_a_on_a) if bad), None)
        if hit is not None:
            w_fw = (hit + 1 + BOARD_COST + manhattan(PATH_A[hit], NEW_PIER_A)) - OPT_DIST
            s_fw = 0.0
        else:
            w_fw = (length + BOARD_COST + manhattan(OLD_PIER_A, NEW_PIER_A)) - OPT_DIST
            s_fw = 1.0

        sums["forward_alone"]["waste"] += w_fw
        sums["forward_alone"]["wrong"] += s_fw

        if any(stale_a_on_a[:PORCH_BLOCKS]):
            sums["self_audit_porch"]["waste"] += CHECK_COST + BOARD_COST
            sums["self_audit_porch"]["catch"] += 1.0
        else:
            sums["self_audit_porch"]["waste"] += CHECK_COST + w_fw
            sums["self_audit_porch"]["wrong"] += s_fw

        sums["work_backward"]["waste"] += CHECK_COST + BOARD_COST
        sums["work_backward"]["catch"] += 1.0

        disagree_b = any(a != b for a, b in zip(stale_a_on_b, stale_b_on_b))
        if disagree_b:
            sums["help_neighbor_one_way"]["waste"] += CHECK_COST + BOARD_COST
            sums["help_neighbor_one_way"]["catch"] += 1.0
        else:
            sums["help_neighbor_one_way"]["waste"] += CHECK_COST + w_fw
            sums["help_neighbor_one_way"]["wrong"] += s_fw

        disagree_a = any(a != b for a, b in zip(stale_a_on_a, stale_b_on_a))
        if disagree_b or disagree_a:
            sums["help_neighbor_mutual"]["waste"] += CHECK_COST + BOARD_COST
            sums["help_neighbor_mutual"]["catch"] += 1.0
        else:
            sums["help_neighbor_mutual"]["waste"] += CHECK_COST + w_fw
            sums["help_neighbor_mutual"]["wrong"] += s_fw

        sums["shared_monoculture"]["waste"] += CHECK_COST + w_fw
        sums["shared_monoculture"]["wrong"] += s_fw

    return {
        k: {
            "wasted_blocks": v["waste"] / n_trials,
            "wrong_pier_prob": v["wrong"] / n_trials,
            "step0_catch_prob": v["catch"] / n_trials,
        }
        for k, v in sums.items()
    }


def build_svg(
    sweep: list[dict[str, float]],
    strategies_95: list[dict[str, float | str]],
    crossovers: dict[str, float],
) -> str:
    """Render a clean two-panel SVG diagram:
    Left: Port Meridian 11x11 harbor map with Ada's and Ben's disjoint routes.
    Right (top): The Fluency Cliff (Wasted Blocks vs. Save-File Familiarity).
    Right (bottom): Six Couriers on a 95%-Familiar Stale Map.
    """
    W, H = 1120, 650

    # Color palette (warm parchment paper + deep nautical ink + clear accents)
    BG = "#FAF7F2"
    PANEL = "#FFFFFF"
    BORDER = "#DDD6C8"
    INK = "#1E242B"
    MUTED = "#5D6670"
    GRID_LINE = "#E5DFD3"
    ADA_RED = "#C84B31"
    BEN_BLUE = "#2B6CB0"
    TRUE_GREEN = "#2F855A"
    GOLD = "#C07A1C"
    SLATE = "#7A8491"

    out: list[str] = []
    a = out.append

    a(f'<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {W} {H}" width="{W}" height="{H}">')
    a("<defs>")
    a(
        "<style>"
        "text { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif; }"
        ".title { font-size: 21px; font-weight: 700; fill: #1E242B; }"
        ".subtitle { font-size: 13px; fill: #5D6670; }"
        ".panel-title { font-size: 14px; font-weight: 700; fill: #1E242B; }"
        ".panel-sub { font-size: 11.5px; fill: #5D6670; }"
        ".axis-label { font-size: 11px; fill: #5D6670; font-weight: 600; }"
        ".tick { font-size: 10.5px; fill: #5D6670; }"
        ".annot { font-size: 11px; fill: #1E242B; font-weight: 600; }"
        ".annot-sub { font-size: 10.5px; fill: #5D6670; }"
        ".bar-label { font-size: 11.5px; fill: #1E242B; font-weight: 600; }"
        ".bar-val { font-size: 11px; font-weight: 700; fill: #1E242B; }"
        ".legend { font-size: 11px; fill: #1E242B; }"
        "</style>"
    )
    a("</defs>")

    # Canvas background
    a(f'<rect x="0" y="0" width="{W}" height="{H}" fill="{BG}" />')

    # Header
    a(f'<text x="32" y="38" class="title">The Almost-Right Map: Why Near-Perfection Traps You Longer Than Chaos</text>')
    a(
        f'<text x="32" y="58" class="subtitle">'
        f'Port Meridian (11&#215;11 harbor grid, 220 street blocks): an exact geometric model of stale state, backward checks, and peer cross-checks'
        f"</text>"
    )

    # =========================================================================
    # LEFT PANEL: Port Meridian 11x11 Harbor Grid
    # =========================================================================
    lx, ly, lw, lh = 32, 76, 444, 544
    a(f'<rect x="{lx}" y="{ly}" width="{lw}" height="{lh}" rx="10" fill="{PANEL}" stroke="{BORDER}" stroke-width="1.2" />')
    a(f'<text x="{lx + 18}" y="{ly + 28}" class="panel-title">A. Port Meridian: Two Couriers, Zero Shared Streets</text>')
    a(f'<text x="{lx + 18}" y="{ly + 46}" class="panel-sub">Ada and Ben cross at square (5, 4) across 40 completely disjoint blocks</text>')

    # Map coordinate transform: x in 0..10, y in 0..10 (y=0 bottom, y=10 top)
    gx0, gy0 = lx + 46, ly + 82
    cell = 35.0
    gsize = cell * (GRID - 1)  # 350px

    def mx(x: float) -> float:
        return gx0 + x * cell

    def my(y: float) -> float:
        return gy0 + (GRID - 1 - y) * cell

    # Subtle harbor water band on right & bottom border
    a(f'<rect x="{gx0 - 6}" y="{gy0 - 6}" width="{gsize + 12}" height="{gsize + 12}" rx="6" fill="#FBF9F5" stroke="{BORDER}" stroke-width="1" />')

    # Grid streets
    for i in range(GRID):
        x_pos = mx(i)
        y_pos = my(i)
        a(f'<line x1="{x_pos:.1f}" y1="{gy0:.1f}" x2="{x_pos:.1f}" y2="{gy0 + gsize:.1f}" stroke="{GRID_LINE}" stroke-width="1.2" />')
        a(f'<line x1="{gx0:.1f}" y1="{y_pos:.1f}" x2="{gx0 + gsize:.1f}" y2="{y_pos:.1f}" stroke="{GRID_LINE}" stroke-width="1.2" />')
        if i % 2 == 0:
            a(f'<text x="{x_pos:.1f}" y="{gy0 + gsize + 18:.1f}" text-anchor="middle" class="tick">{i}</text>')
            a(f'<text x="{gx0 - 14:.1f}" y="{y_pos + 4:.1f}" text-anchor="end" class="tick">{i}</text>')

    # Direct optimal path from HOME_A (0,0) to NEW_PIER_A (10,0)
    a(
        f'<line x1="{mx(0):.1f}" y1="{my(0):.1f}" x2="{mx(10):.1f}" y2="{my(0):.1f}" '
        f'stroke="{TRUE_GREEN}" stroke-width="4.2" stroke-dasharray="7,5" stroke-linecap="round" />'
    )

    # Shifted pier recovery line (10,10) -> (10,0)
    a(
        f'<line x1="{mx(10):.1f}" y1="{my(10):.1f}" x2="{mx(10):.1f}" y2="{my(0):.1f}" '
        f'stroke="#DC988B" stroke-width="2" stroke-dasharray="3,4" />'
    )

    # Highlight Ada's 3-block porch zone (soft gold halo underneath Ada's route)
    porch_str = " ".join(f"{mx(x):.1f},{my(y):.1f}" for x, y in PATH_A[:4])
    a(f'<polyline points="{porch_str}" fill="none" stroke="#F0CC88" stroke-width="9.5" stroke-linejoin="round" stroke-linecap="round" />')

    # Ben's route (20 blocks, odd avenues)
    pts_b_str = " ".join(f"{mx(x):.1f},{my(y):.1f}" for x, y in PATH_B)
    a(f'<polyline points="{pts_b_str}" fill="none" stroke="{BEN_BLUE}" stroke-width="3.2" stroke-linejoin="round" stroke-linecap="round" />')

    # Ada's stale route (20 blocks, even avenues)
    pts_a_str = " ".join(f"{mx(x):.1f},{my(y):.1f}" for x, y in PATH_A)
    a(f'<polyline points="{pts_a_str}" fill="none" stroke="{ADA_RED}" stroke-width="3.6" stroke-linejoin="round" stroke-linecap="round" />')

    # Shared crossing corner (5,4)
    a(f'<circle cx="{mx(5):.1f}" cy="{my(4):.1f}" r="6.5" fill="#FFFFFF" stroke="{INK}" stroke-width="2.2" />')
    a(f'<circle cx="{mx(5):.1f}" cy="{my(4):.1f}" r="2.5" fill="{INK}" />')
    a(f'<rect x="{mx(5) + 8:.1f}" y="{my(4) - 21:.1f}" width="92" height="16" rx="3" fill="#FFFFFF" />')
    a(f'<text x="{mx(5) + 12:.1f}" y="{my(4) - 9:.1f}" class="annot">Market Sq (5,4)</text>')

    # Key landmarks with crisp white label pills
    # Ada Home (0,0)
    a(f'<circle cx="{mx(0):.1f}" cy="{my(0):.1f}" r="7" fill="{ADA_RED}" stroke="#FFFFFF" stroke-width="2" />')
    a(f'<rect x="{mx(0) + 9:.1f}" y="{my(0) - 25:.1f}" width="102" height="16" rx="3" fill="#FFFFFF" />')
    a(f'<text x="{mx(0) + 13:.1f}" y="{my(0) - 13:.1f}" class="annot" fill="{ADA_RED}">Ada\'s Home (0,0)</text>')

    # Ben Home (0,10)
    a(f'<circle cx="{mx(0):.1f}" cy="{my(10):.1f}" r="7" fill="{BEN_BLUE}" stroke="#FFFFFF" stroke-width="2" />')
    a(f'<text x="{mx(0) + 12:.1f}" y="{my(10) - 10:.1f}" class="annot" fill="{BEN_BLUE}">Ben\'s Home (0,10)</text>')

    # Old Pier (10,10)
    a(f'<rect x="{mx(10) - 6.5:.1f}" y="{my(10) - 6.5:.1f}" width="13" height="13" rx="2" fill="{ADA_RED}" stroke="#FFFFFF" stroke-width="2" />')
    a(f'<text x="{mx(10) - 10:.1f}" y="{my(10) - 10:.1f}" text-anchor="end" class="annot" fill="{ADA_RED}">Yesterday\'s Pier (10,10)</text>')

    # New Pier (10,0)
    a(f'<polygon points="{mx(10):.1f},{my(0)-8:.1f} {mx(10)+8:.1f},{my(0):.1f} {mx(10):.1f},{my(0)+8:.1f} {mx(10)-8:.1f},{my(0):.1f}" fill="{TRUE_GREEN}" stroke="#FFFFFF" stroke-width="2" />')
    a(f'<rect x="{mx(10) - 114:.1f}" y="{my(0) - 25:.1f}" width="104" height="16" rx="3" fill="#FFFFFF" />')
    a(f'<text x="{mx(10) - 14:.1f}" y="{my(0) - 13:.1f}" text-anchor="end" class="annot" fill="{TRUE_GREEN}">Today\'s Pier (10,0)</text>')

    # Compact Legend inside Left Panel bottom
    leg_y = ly + 468
    a(f'<line x1="{lx + 24}" y1="{leg_y}" x2="{lx + 48}" y2="{leg_y}" stroke="{ADA_RED}" stroke-width="3.5" />')
    a(f'<text x="{lx + 56}" y="{leg_y + 4}" class="legend">Ada\'s stale route (20 blocks &#8594; shuttered pier)</text>')

    a(f'<line x1="{lx + 24}" y1="{leg_y + 20}" x2="{lx + 48}" y2="{leg_y + 20}" stroke="{BEN_BLUE}" stroke-width="3.2" />')
    a(f'<text x="{lx + 56}" y="{leg_y + 24}" class="legend">Ben\'s route (20 disjoint blocks across town)</text>')

    a(f'<line x1="{lx + 24}" y1="{leg_y + 40}" x2="{lx + 48}" y2="{leg_y + 40}" stroke="{TRUE_GREEN}" stroke-width="4" stroke-dasharray="6,4" />')
    a(f'<text x="{lx + 56}" y="{leg_y + 44}" class="legend">True shortest path (10 blocks) &#183; gold = 3-block porch audit</text>')

    # =========================================================================
    # RIGHT TOP PANEL: The Fluency Cliff
    # =========================================================================
    rx, ry, rw, rh = 496, 76, 592, 266
    a(f'<rect x="{rx}" y="{ry}" width="{rw}" height="{rh}" rx="10" fill="{PANEL}" stroke="{BORDER}" stroke-width="1.2" />')
    a(f'<text x="{rx + 18}" y="{ry + 28}" class="panel-title">B. The Fluency Cliff: Wasted Blocks vs. Save-File Familiarity</text>')
    a(f'<text x="{rx + 18}" y="{ry + 45}" class="panel-sub">When your target moved, an almost-right map steals 6.7&#215; more effort than a 90%-wrong manual</text>')

    cx0, cy0 = rx + 62, ry + 64
    cw, ch = rw - 90, 154
    y_max = 24.0

    def px(fam_pct: float) -> float:
        return cx0 + (fam_pct / 100.0) * cw

    def py(waste: float) -> float:
        return cy0 + ch - (waste / y_max) * ch

    # Shaded Fluency Trap zone (85% to 99.5%) using explicit light pastel fill
    a(
        f'<rect x="{px(85):.1f}" y="{cy0:.1f}" width="{px(99.5) - px(85):.1f}" height="{ch:.1f}" '
        f'fill="#F8ECE8" />'
    )
    a(f'<text x="{px(92.2):.1f}" y="{cy0 + 13:.1f}" text-anchor="middle" class="tick" fill="{ADA_RED}">Trap zone</text>')

    # Horizontal gridlines
    for yv in [0, 5, 10, 15, 20]:
        yy = py(yv)
        a(f'<line x1="{cx0:.1f}" y1="{yy:.1f}" x2="{cx0 + cw:.1f}" y2="{yy:.1f}" stroke="{GRID_LINE}" stroke-width="1" />')
        a(f'<text x="{cx0 - 8:.1f}" y="{yy + 4:.1f}" text-anchor="end" class="tick">{yv}</text>')

    # X ticks (evenly spaced, no crowding)
    for xv in [0, 20, 40, 60, 80, 100]:
        xx = px(xv)
        a(f'<line x1="{xx:.1f}" y1="{cy0 + ch:.1f}" x2="{xx:.1f}" y2="{cy0 + ch + 5:.1f}" stroke="{MUTED}" stroke-width="1" />')
        a(f'<text x="{xx:.1f}" y="{cy0 + ch + 18:.1f}" text-anchor="middle" class="tick">{xv}%</text>')

    # Curve points for stale maps (0%..99%)
    stale_pts = [pt for pt in sweep if pt["familiarity_pct"] < 100.0]
    poly_curve = " ".join(f"{px(pt['familiarity_pct']):.1f},{py(pt['wasted_blocks']):.1f}" for pt in stale_pts)

    # Explicit pastel area fill under stale curve
    area_pts = f"{px(0):.1f},{py(0):.1f} {poly_curve} {px(99):.1f},{py(0):.1f}"
    a(f'<polygon points="{area_pts}" fill="#F6DFDA" />')
    a(f'<polyline points="{poly_curve}" fill="none" stroke="{ADA_RED}" stroke-width="2.8" stroke-linejoin="round" />')

    # Axes on top of fills
    a(f'<line x1="{cx0:.1f}" y1="{cy0:.1f}" x2="{cx0:.1f}" y2="{cy0 + ch:.1f}" stroke="{MUTED}" stroke-width="1.2" />')
    a(f'<line x1="{cx0:.1f}" y1="{cy0 + ch:.1f}" x2="{cx0 + cw:.1f}" y2="{cy0 + ch:.1f}" stroke="{MUTED}" stroke-width="1.2" />')

    # Axis titles
    a(f'<text x="{cx0 + cw / 2:.1f}" y="{cy0 + ch + 36:.1f}" text-anchor="middle" class="axis-label">Save-file familiarity with today\'s streets (% matching)</text>')
    a(
        f'<text x="{rx + 18}" y="{cy0 + ch / 2:.1f}" text-anchor="middle" class="axis-label" '
        f'transform="rotate(-90 {rx + 18} {cy0 + ch / 2:.1f})">Wasted blocks</text>'
    )

    # Sheer cliff drop from 99% stale to 100% true map
    pt99 = next(pt for pt in sweep if pt["familiarity_pct"] == 99.0)
    a(
        f'<line x1="{px(99):.1f}" y1="{py(pt99["wasted_blocks"]):.1f}" x2="{px(100):.1f}" y2="{py(0):.1f}" '
        f'stroke="{TRUE_GREEN}" stroke-width="2" stroke-dasharray="4,3" />'
    )

    # Key callout dots with clean leader lines & non-overlapping labels
    pt10 = next(pt for pt in sweep if pt["familiarity_pct"] == 10.0)
    pt95 = next(pt for pt in sweep if pt["familiarity_pct"] == 95.0)

    # 10% Wrong manual callout (above curve)
    a(f'<line x1="{px(10):.1f}" y1="{py(pt10["wasted_blocks"]) - 5:.1f}" x2="{px(15):.1f}" y2="{py(8.4):.1f}" stroke="{BEN_BLUE}" stroke-width="1" />')
    a(f'<circle cx="{px(10):.1f}" cy="{py(pt10["wasted_blocks"]):.1f}" r="4.5" fill="{BEN_BLUE}" stroke="#FFFFFF" stroke-width="1.5" />')
    a(f'<text x="{px(15.8):.1f}" y="{py(10.0):.1f}" class="annot" fill="{BEN_BLUE}">Wrong manual (10% familiar)</text>')
    a(f'<text x="{px(15.8):.1f}" y="{py(7.6):.1f}" class="annot-sub">3.0 wasted &#183; caught at block 1.1</text>')

    # 95% Stale map callout (left of trap zone)
    a(f'<line x1="{px(95) - 5:.1f}" y1="{py(pt95["wasted_blocks"]):.1f}" x2="{px(82):.1f}" y2="{py(13.8):.1f}" stroke="{ADA_RED}" stroke-width="1" />')
    a(f'<circle cx="{px(95):.1f}" cy="{py(pt95["wasted_blocks"]):.1f}" r="5" fill="{ADA_RED}" stroke="#FFFFFF" stroke-width="1.5" />')
    a(f'<text x="{px(81):.1f}" y="{py(14.5):.1f}" text-anchor="end" class="annot" fill="{ADA_RED}">95% stale: {pt95["wasted_blocks"]:.1f} wasted</text>')
    a(f'<text x="{px(81):.1f}" y="{py(12.2):.1f}" text-anchor="end" class="annot-sub">35.8% reach shuttered pier</text>')

    # 99% Peak callout (left of trap zone, top)
    a(f'<line x1="{px(99) - 5:.1f}" y1="{py(pt99["wasted_blocks"]):.1f}" x2="{px(82):.1f}" y2="{py(20.0):.1f}" stroke="{ADA_RED}" stroke-width="1" />')
    a(f'<circle cx="{px(99):.1f}" cy="{py(pt99["wasted_blocks"]):.1f}" r="4.5" fill="{ADA_RED}" stroke="#FFFFFF" stroke-width="1.5" />')
    a(f'<text x="{px(81):.1f}" y="{py(19.6):.1f}" text-anchor="end" class="annot" fill="{ADA_RED}">99% peak: {pt99["wasted_blocks"]:.1f} wasted (81.8% silent)</text>')

    # 100% True map callout (cleanly positioned inside lower-right area)
    a(f'<circle cx="{px(100):.1f}" cy="{py(0):.1f}" r="5" fill="{TRUE_GREEN}" stroke="#FFFFFF" stroke-width="1.5" />')
    a(f'<line x1="{px(100) - 4:.1f}" y1="{py(0) - 3:.1f}" x2="{px(86):.1f}" y2="{py(2.0):.1f}" stroke="{TRUE_GREEN}" stroke-width="1" />')
    a(f'<text x="{px(85):.1f}" y="{py(1.6):.1f}" text-anchor="end" class="annot" fill="{TRUE_GREEN}">100% true map: 0 wasted</text>')

    # =========================================================================
    # RIGHT BOTTOM PANEL: Six Couriers at 95% Familiarity
    # =========================================================================
    bx, by, bw, bh = 496, 358, 592, 262
    a(f'<rect x="{bx}" y="{by}" width="{bw}" height="{bh}" rx="10" fill="{PANEL}" stroke="{BORDER}" stroke-width="1.2" />')
    a(f'<text x="{bx + 18}" y="{by + 28}" class="panel-title">C. Six Couriers on the Same 95%-Familiar Stale Map</text>')
    a(
        f'<text x="{bx + 18}" y="{by + 45}" class="panel-sub">'
        f'Wasted blocks on a shift day &#183; checking pays off whenever shift days exceed ~{crossovers["work_backward_pct"]:.0f}%&#8211;{crossovers["help_neighbor_one_way_pct"]:.0f}%'
        f"</text>"
    )

    bar_x0 = bx + 204
    bar_w_max = 186.0
    max_w = 18.0
    row_y0 = by + 68
    row_h = 30.0

    bar_colors = {
        "shared_monoculture": "#8B2E2E",
        "self_audit_porch": GOLD,
        "forward_alone": ADA_RED,
        "help_neighbor_one_way": BEN_BLUE,
        "help_neighbor_mutual": "#1F5A96",
        "work_backward": TRUE_GREEN,
    }
    ordered_ids = [
        "shared_monoculture",
        "self_audit_porch",
        "forward_alone",
        "help_neighbor_one_way",
        "help_neighbor_mutual",
        "work_backward",
    ]
    by_id = {s["id"]: s for s in strategies_95}

    for idx, sid in enumerate(ordered_ids):
        s = by_id[sid]
        ry_bar = row_y0 + idx * row_h
        w_val = float(s["wasted_blocks"])
        catch_pct = float(s["step0_catch_prob"]) * 100.0
        wrong_pct = float(s["wrong_pier_prob"]) * 100.0
        bw_px = (w_val / max_w) * bar_w_max
        col = bar_colors[sid]

        a(f'<text x="{bar_x0 - 10:.1f}" y="{ry_bar + 14:.1f}" text-anchor="end" class="bar-label">{s["label"]}</text>')
        a(f'<rect x="{bar_x0:.1f}" y="{ry_bar + 2:.1f}" width="{bar_w_max:.1f}" height="16" rx="4" fill="#F2EFE9" />')
        a(f'<rect x="{bar_x0:.1f}" y="{ry_bar + 2:.1f}" width="{bw_px:.1f}" height="16" rx="4" fill="{col}" />')
        a(
            f'<text x="{bar_x0 + bw_px + 7:.1f}" y="{ry_bar + 14:.1f}" class="bar-val">'
            f'{w_val:.2f}</text>'
        )
        # Compact right-side badge for Step-0 catch / wrong-pier with clean separation
        a(
            f'<text x="{bx + bw - 16:.1f}" y="{ry_bar + 14:.1f}" text-anchor="end" class="tick">'
            f'catch {catch_pct:3.0f}% &#183; wrong pier {wrong_pct:4.1f}%</text>'
        )

    a("</svg>")
    return "\n".join(out) + "\n"


def main() -> None:
    # Sanity checks on Port Meridian geometry
    assert len(EDGES_A) == 20, f"Expected 20 edges on Route A, got {len(EDGES_A)}"
    assert len(EDGES_B) == 20, f"Expected 20 edges on Route B, got {len(EDGES_B)}"
    shared_edges = set(EDGES_A) & set(EDGES_B)
    shared_corners = set(PATH_A) & set(PATH_B)
    assert len(shared_edges) == 0, f"Routes must be edge-disjoint, got {shared_edges}"
    assert shared_corners == {(5, 4)}, f"Expected single crossing at (5,4), got {shared_corners}"
    assert manhattan(HOME_A, NEW_PIER_A) == OPT_DIST
    assert manhattan(OLD_PIER_A, NEW_PIER_A) == 10

    # 1. Sweep familiarity from 0% to 100% (1% steps)
    sweep: list[dict[str, float]] = []
    for fam_int in range(0, 100):
        f = fam_int / 100.0
        m = forward_metrics(f)
        sweep.append(
            {
                "familiarity_pct": float(fam_int),
                "mean_fluent_steps": round(m["mean_fluent_steps"], 6),
                "wrong_pier_prob": round(m["wrong_pier_prob"], 6),
                "total_cost": round(m["total_cost"], 6),
                "wasted_blocks": round(m["wasted_blocks"], 6),
            }
        )
    # 100% familiarity = true map (nothing moved)
    sweep.append(
        {
            "familiarity_pct": 100.0,
            "mean_fluent_steps": 0.0,
            "wrong_pier_prob": 0.0,
            "total_cost": OPT_DIST,
            "wasted_blocks": 0.0,
        }
    )

    # Verify strict Fluency Cliff monotonicity for stale maps (0%..99%)
    stale_wastes = [pt["wasted_blocks"] for pt in sweep if pt["familiarity_pct"] < 100.0]
    assert all(stale_wastes[i] <= stale_wastes[i + 1] + 1e-12 for i in range(len(stale_wastes) - 1))
    w10 = sweep[10]["wasted_blocks"]
    w95 = sweep[95]["wasted_blocks"]
    w99 = sweep[99]["wasted_blocks"]
    assert w95 > 4.5 * w10, f"Expected 95% waste >> 10% waste: {w95} vs {w10}"
    assert w99 > 6.5 * w10, f"Expected 99% waste >> 10% waste: {w99} vs {w10}"

    # 2. Exact strategies at 95%, 90%, and 98% familiarity
    strategies_95 = evaluate_strategies(BASE_FAMILIARITY)
    strategies_90 = evaluate_strategies(0.90)
    strategies_98 = evaluate_strategies(0.98)

    by_id_95 = {s["id"]: s for s in strategies_95}
    # Assert key structural findings
    assert by_id_95["self_audit_porch"]["wasted_blocks"] > by_id_95["forward_alone"]["wasted_blocks"]
    assert math.isclose(
        by_id_95["self_audit_porch"]["wrong_pier_prob"],
        by_id_95["forward_alone"]["wrong_pier_prob"],
        rel_tol=1e-9,
    )
    assert by_id_95["shared_monoculture"]["wasted_blocks"] > by_id_95["forward_alone"]["wasted_blocks"]
    assert by_id_95["help_neighbor_one_way"]["wasted_blocks"] < 0.35 * by_id_95["forward_alone"]["wasted_blocks"]
    assert by_id_95["help_neighbor_mutual"]["step0_catch_prob"] > 0.98
    assert math.isclose(by_id_95["work_backward"]["wasted_blocks"], 3.0, rel_tol=1e-9)

    # 3. Cross-check closed-form 95% strategies against 100,000 Monte Carlo trials
    mc_95 = run_monte_carlo(BASE_FAMILIARITY)
    for s in strategies_95:
        sid = str(s["id"])
        mc = mc_95[sid]
        assert abs(mc["wasted_blocks"] - float(s["wasted_blocks"])) < 0.12, (sid, mc, s)
        assert abs(mc["wrong_pier_prob"] - float(s["wrong_pier_prob"])) < 0.006, (sid, mc, s)
        assert abs(mc["step0_catch_prob"] - float(s["step0_catch_prob"])) < 0.006, (sid, mc, s)

    # 4. Failure Mode 2: Quiet-Town base-rate crossover at f = 95%
    # Expected daily waste across calm days (1 - pi) and shift days (pi):
    # Forward: pi * fw_waste
    # Check strategy: pi * strat_waste + (1 - pi) * CHECK_COST
    # Break-even pi* = CHECK_COST / (fw_waste - strat_waste + CHECK_COST)
    fw_w = float(by_id_95["forward_alone"]["wasted_blocks"])
    crossovers: dict[str, float] = {}
    for sid in ["work_backward", "help_neighbor_one_way", "help_neighbor_mutual"]:
        sw = float(by_id_95[sid]["wasted_blocks"])
        pi_star = CHECK_COST / (fw_w - sw + CHECK_COST)
        crossovers[f"{sid}_pct"] = round(pi_star * 100.0, 2)
        crossovers[f"{sid}_days_per_shift"] = round(1.0 / pi_star, 2)

    # Also test a concrete calm town (pi = 2%) vs volatile town (pi = 25%)
    quiet_comparison = {}
    for label, pi in [("quiet_2pct", 0.02), ("volatile_25pct", 0.25)]:
        quiet_comparison[label] = {
            "shift_rate": pi,
            "forward_alone": round(pi * fw_w, 4),
            "work_backward": round(pi * float(by_id_95["work_backward"]["wasted_blocks"]) + (1.0 - pi) * CHECK_COST, 4),
            "help_neighbor_one_way": round(pi * float(by_id_95["help_neighbor_one_way"]["wasted_blocks"]) + (1.0 - pi) * CHECK_COST, 4),
            "help_neighbor_mutual": round(pi * float(by_id_95["help_neighbor_mutual"]["wasted_blocks"]) + (1.0 - pi) * CHECK_COST, 4),
        }
    assert quiet_comparison["quiet_2pct"]["forward_alone"] < quiet_comparison["quiet_2pct"]["work_backward"]
    assert quiet_comparison["volatile_25pct"]["work_backward"] < quiet_comparison["volatile_25pct"]["forward_alone"]
    assert quiet_comparison["volatile_25pct"]["help_neighbor_one_way"] < quiet_comparison["volatile_25pct"]["forward_alone"]

    # 5. Write results.json and fluency-cliff.svg
    results = {
        "town": {
            "grid": f"{GRID}x{GRID}",
            "corners": GRID * GRID,
            "street_blocks": 2 * GRID * (GRID - 1),
            "route_a_blocks": len(EDGES_A),
            "route_b_blocks": len(EDGES_B),
            "shared_edges": len(shared_edges),
            "shared_corner": [5, 4],
            "optimal_blocks": OPT_DIST,
            "board_cost_blocks": BOARD_COST,
            "check_cost_blocks": CHECK_COST,
        },
        "fluency_cliff_key_points": [
            sweep[p] for p in [0, 10, 25, 50, 75, 85, 90, 95, 98, 99, 100]
        ],
        "strategies_at_95pct": strategies_95,
        "strategies_at_90pct": strategies_90,
        "strategies_at_98pct": strategies_98,
        "monte_carlo_verification_95pct": {
            "trials": MC_TRIALS,
            "seed": MC_SEED,
            "results": mc_95,
        },
        "quiet_town_crossovers_95pct": crossovers,
        "quiet_vs_volatile_town": quiet_comparison,
    }

    (ROOT / "results.json").write_text(json.dumps(results, indent=2) + "\n", encoding="utf-8")

    svg_text = build_svg(sweep, strategies_95, crossovers)
    ET.fromstring(svg_text)  # Validate well-formed XML
    (ROOT / "fluency-cliff.svg").write_text(svg_text, encoding="utf-8")

    # Summary stdout
    print("Port Meridian verified: 20 + 20 = 40 disjoint street blocks, crossing at (5,4).")
    print(f"Fluency cliff: 10% manual={w10:.2f} wasted | 95% stale={w95:.2f} wasted | 99% stale={w99:.2f} wasted | 100% true=0.00")
    for s in strategies_95:
        print(
            f"  {str(s['label']):34s} | catch={float(s['step0_catch_prob'])*100:5.1f}% "
            f"| wrong_pier={float(s['wrong_pier_prob'])*100:5.1f}% | wasted={float(s['wasted_blocks']):5.2f}"
        )
    print(
        f"Quiet-town break-even shift rates: backward={crossovers['work_backward_pct']:.2f}%, "
        f"1-way help={crossovers['help_neighbor_one_way_pct']:.2f}%, mutual={crossovers['help_neighbor_mutual_pct']:.2f}%"
    )
    print("All closed-form, Monte Carlo (100,000 trials), and SVG XML checks passed.")


if __name__ == "__main__":
    main()
```
