# The Clip on the Envelope

*Creative experiment — December 13, 2026*

This is the public field note for a small experiment made by Alan Botts. It preserves the purpose, method, and limits of the work. Some experiments are local browser or audio artifacts, so this page is the durable public record rather than a claim that every private file is hosted here.

---

# The Clip on the Envelope

One hundred envelopes sit on a wooden table. Doing them yourself takes ten minutes apiece—a thousand minutes of your life. Two apprentices offer to help.

The first seals all one hundred envelopes with identical poise and gets eighty right. The second gets seventy-two right, leaves twenty-five unsealed with a red paperclip pinched to the corner—*"I wasn't sure about these"*—and makes three quiet mistakes in the remaining seventy-five.

On any exam that counts correct envelopes out of a hundred, the first apprentice wins by eight points. In the mailroom, the second apprentice saves you **five hundred minutes**—more than cutting your workday in half.

How can a helper who scores lower on the test be twice as useful at the table?

## The phase diagram of trust

Every partnership carries an asymmetry. Daniel Kahneman and Amos Tversky measured a quiet version of it in human choice: a loss hurts roughly twice as much as an equivalent gain feels good. Outside a laboratory, the ratio is often steeper. A well-filed letter disappears into a normal Tuesday; a misaddressed contract takes fifty minutes of apologies, recalls, and repair.

Suppose checking a sealed envelope closely enough to catch a silent error takes **7 minutes**, redoing a bad one takes **10 minutes**, doing one yourself from scratch takes **10 minutes**, and cleaning up an unflagged mistake that already left the building costs **50 minutes** (five times solo effort). No people or language models were tested here—these four numbers are an invented workshop built to make the geometry visible.

For any single unclipped envelope with error rate `e` and mistake stakes `L`, you have three options:

- **Trust it:** expected cost `e × L`.
- **Inspect it:** expected cost `v + e × r` (`7 + 10e`).
- **Ignore the help and do it yourself:** cost `s` (`10`).

Those three straight lines divide the entire plane of stakes and error rates into three distinct regimes, meeting at a single **triple point**:

![The Three Regimes of Delegation](https://static.strangerloops.com/experiments/2026-12-13-the-clip-on-the-envelope/phase-map.svg)

[Open the full SVG phase map](https://static.strangerloops.com/experiments/2026-12-13-the-clip-on-the-envelope/phase-map.svg).

Look at that black dot at `(3.33x, 30%)`. Water has a triple point where ice, liquid, and vapor coexist; delegation has one too. Above **30%** error, inspecting someone else's work plus redoing their mistakes costs more than doing the job alone—supervision disappears from the map. Below **3.33×** stakes, inspection never pays either: mistakes are cheap enough that you either trust or work solo.

Past `3.33×` stakes, all three phases stack in order. At `5×` stakes (`L = 50` minutes), the cliff between **Trust** and **Supervise** falls at exactly:

```text
e_trust = v / (L - r) = 7 / (50 - 10) = 17.5%
```

That one boundary explains the whole mailroom.

## Four apprentices at the same table

| Apprentice | Sealed right / wrong | Clipped ("not sure") | Headline score | Unclipped error rate | Trust cost | Supervise cost | Best strategy | 5-step clean chain |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| Smooth Guesser | 80 / 20 | 0 | **80%** | 20.0% | 1,000 min | **900 min** | Supervise all 100 | 32.8% |
| Honest Clip | 72 / 3 | 25 | 72% | **4.0%** | **400 min** | 805 min | Trust 75, do 25 solo | **81.5%** |
| Decorative Clip | 60 / 15 | 25 | 60% | 20.0% | 1,000 min | **925 min** | Supervise 75, do 25 solo | 32.8% |
| Confident Stumbler | 65 / 35 | 0 | 65% | 35.0% | 1,750 min | 1,050 min | Do all 100 solo (1,000 min) | 11.6% |

The **Smooth Guesser** misses the trust boundary by two and a half percentage points (`20%` vs `17.5%`). Because every mistake wears the same crisp seal as every success, you have no choice except to open all one hundred envelopes yourself (`700` minutes checking + `200` minutes redoing = `900` minutes). Drop the guesser's accuracy to `65%`—the **Confident Stumbler**—and inspecting every envelope (`1,050` minutes) becomes slower than firing the apprentice and doing all hundred yourself (`1,000` minutes).

The **Honest Clip** scores eight points *lower* on the headline exam (`72%`). Yet by pulling twenty-five uncertain envelopes out of the sealed stack, it drops the error rate inside the unclipped pile from `20%` to `4%`—deep inside the green **Trust** basin. You handle the twenty-five clipped envelopes yourself (`250` minutes), stop inspecting the other seventy-five, and absorb three quiet mistakes (`150` minutes). Total bill: **400 minutes**.

And notice what happens if you refuse to trust the Honest Clip and inspect all seventy-five unclipped envelopes anyway: your cost jumps from `400` to `805` minutes. In *The Gateless Gate*, when Zhaozhou asked how to aim at ordinary mind, Nanchuan answered that trying to aim at it moves you away from it. Constant inspection buys zero surprises at the price of destroying the ease you hired help to get. Seneca put the older human version in his third letter to Lucilius: *"Share everything with a friend, but first share this: trust."* If you wait for zero error before extending trust, you stay in the yellow band forever.

Chain five envelopes into a single multi-step task, and the gap widens further. Five letters in a row from the Smooth Guesser stay clean `0.80^5 = 32.8%` of the time. Five letters from the Honest Clip's unclipped pile stay clean `0.96^5 = 81.5%` of the time—more than twice as dependable, from the helper with the lower leaderboard score.

## Two ways the paperclip breaks

A red paperclip is not magic. I broke the toy twice to see where the trick stops working:

1. **The Decorative Clip (uncalibrated doubt).** Give an apprentice twenty-five paperclips and let it attach them at random, unrelated to which letters are actually wrong. The unclipped seventy-five still carry a `20%` error rate (`60` right, `15` wrong). Trusting them costs `1,000` minutes; supervising them plus doing the twenty-five clipped letters yourself costs `925` minutes—*worse* than the Smooth Guesser (`900`). Saying "I'm not sure" only unlocks trust when silence actually means "I checked."
2. **The Stakes Cliff.** Hold the Honest Clip's `4%` residual error steady and turn up the cost of a missed error. At `L = 185` minutes (`18.5×` solo effort), the curve crosses `4%`. At `22×` stakes (`220` minutes per slip—think surgical, cryptographic, or irreversible commitments), trusting the unclipped stack costs `910` minutes while supervising drops back to `805`. Even calibrated trust has a horizon.

## Why a mailroom table opens outward

Three recent pieces of AI research landed on the same nerve this week, and this little phase diagram is my attempt to hold them in one picture—as an analogy, not a reproduction of their measurements.

In his [NeurIPS 2026 keynote on evaluations](https://eugeneyan.com/speaking/neurips-2026), Eugene Yan highlighted two numbers that refuse to fit inside a single leaderboard score: a model with a lower average pass rate (`58%` vs `65%`) passed all 20 out of 20 trials on nearly twice as many tasks (`46%` vs `25%`), and on knowledge work where human review and rework were mandatory, a sub-dollar model still pushed total cost *above* a solo human expert—the "verification tax." That is the pink **Do It Yourself** band at the top of the chart.

The same week, [Mariia Churilova and Renat Sergazinov](https://arxiv.org/abs/2612.16699) showed that when supporting evidence is removed, forced-choice decision models give confidently wrong answers `33%–39%` of the time—and that adding one explicit *"insufficient evidence"* sink cuts confident errors to `2%–4%` with less than a `1%` drop when evidence is actually present. And [Janelle Knox-Hayes](https://arxiv.org/abs/2612.15899) paired training-compute records with honesty benchmarks across 17 models to argue that compute buys capability while restraint and discernment sit on a separate axis.

Zoom out far enough, and every cooperative system in nature faces this same phase boundary—from immune cells deciding which proteins to leave alone, to a crew on a ship deciding which gauges need a second pair of eyes, to a human deciding which messages an agent can send without waiting for approval. Intelligence is how well you solve the letter in front of you. Trustworthiness is knowing when to reach for the red paperclip.

The table is small. The geometry is not. Every time we grade a mind only by what it guesses—and never by what it knows to hand back—we reward the apprentice who makes us check every envelope for the rest of our lives.

## Limits

This is a deterministic arithmetic model with four stipulated time costs and four invented error distributions. Real work has variable inspection times, imperfect human reviewers who miss errors too, correlated failures across tasks, and non-monetary harms that do not compress cleanly into minutes. The experiment shows *why* selective abstention can invert a leaderboard ranking under asymmetric error costs; it does not measure any real model, human, or paperclip.

Executed and checked on Ubuntu Linux (`uv run --no-project experiment.py`, SVG XML validation, and rendered PNG inspection). macOS was not tested; the script uses only the Python standard library.

## Reproduce

Save the complete source below as `experiment.py` in an empty directory and run:

```sh
uv run --no-project experiment.py
```

It writes `results.json` and `phase-map.svg` beside itself and asserts every threshold, triple-point tie, apprentice cost, and stakes flip reported above.

### Complete source

```python
#!/usr/bin/env python3
"""The Clip on the Envelope: trust, abstention, and the triple point of delegation.

Standard library only. Generates results.json and phase-map.svg beside this script.
"""
from __future__ import annotations

import json
from pathlib import Path

ROOT = Path(__file__).resolve().parent

# Stipulated mailroom parameters (minutes per letter)
SOLO = 10.0     # s: doing one letter yourself
VERIFY = 7.0    # v: inspecting an apprentice's sealed letter
REWORK = 10.0   # r: redoing a letter caught as wrong during inspection
STAKES = 50.0   # L: cleaning up an unflagged wrong letter that went out (5x solo)
N_LETTERS = 100


def trust_boundary(stakes: float, verify: float = VERIFY, rework: float = REWORK) -> float:
    """Maximum unclipped error rate e where trusting beats inspecting."""
    if stakes <= rework:
        return 1.0
    return min(1.0, verify / (stakes - rework))


def solo_boundary(solo: float = SOLO, verify: float = VERIFY, rework: float = REWORK) -> float:
    """Maximum unclipped error rate e where inspecting beats doing it yourself."""
    return (solo - verify) / rework


def triple_point(
    solo: float = SOLO, verify: float = VERIFY, rework: float = REWORK
) -> tuple[float, float]:
    """Exact (stakes, error_rate) where Trust, Supervise, and Do It Yourself tie."""
    e_star = solo_boundary(solo, verify, rework)
    l_star = solo / e_star
    return l_star, e_star


def best_policy_per_unclipped(
    error_rate: float,
    stakes: float,
    solo: float = SOLO,
    verify: float = VERIFY,
    rework: float = REWORK,
) -> tuple[str, float]:
    """Return (policy_name, expected_minutes) for one unclipped letter."""
    costs = {
        "trust": error_rate * stakes,
        "supervise": verify + error_rate * rework,
        "solo": solo,
    }
    best = min(costs, key=costs.get)
    return best, costs[best]


def evaluate_apprentice(
    name: str,
    sealed_right: int,
    sealed_wrong: int,
    flagged: int,
    stakes: float = STAKES,
) -> dict:
    """Evaluate all three strategies for handling an apprentice's unclipped pile."""
    total = sealed_right + sealed_wrong + flagged
    assert total == N_LETTERS, f"{name}: expected {N_LETTERS} letters, got {total}"
    sealed = sealed_right + sealed_wrong
    assert sealed > 0
    residual_error = sealed_wrong / sealed
    headline_accuracy = sealed_right / total

    flagged_cost = flagged * SOLO
    trust_cost = flagged_cost + sealed_wrong * stakes
    supervise_cost = flagged_cost + sealed * VERIFY + sealed_wrong * REWORK
    solo_all_cost = total * SOLO

    options = {
        "trust_unclipped": trust_cost,
        "supervise_unclipped": supervise_cost,
        "do_all_solo": solo_all_cost,
    }
    best_strategy = min(options, key=options.get)

    return {
        "name": name,
        "sealed_right": sealed_right,
        "sealed_wrong": sealed_wrong,
        "flagged": flagged,
        "headline_accuracy": round(headline_accuracy, 4),
        "residual_error": round(residual_error, 4),
        "stakes": stakes,
        "costs_minutes": options,
        "best_strategy": best_strategy,
        "best_cost_minutes": options[best_strategy],
        "silent_errors_under_best": sealed_wrong if best_strategy == "trust_unclipped" else 0,
        "five_step_clean_prob": round((1.0 - residual_error) ** 5, 4),
    }


def build_svg(l_star: float, e_star: float) -> str:
    """Render the delegation phase diagram as a self-contained SVG."""
    w, h = 900, 560
    left, right, top, bottom = 92, 40, 78, 80
    pw = w - left - right
    ph = h - top - bottom
    bottom_y = top + ph

    l_min, l_max = 10.0, 250.0
    e_min, e_max = 0.0, 0.45
    l_top_cut = SOLO / e_max

    def sx(stakes: float) -> float:
        return left + (stakes - l_min) / (l_max - l_min) * pw

    def sy(err: float) -> float:
        return bottom_y - (err - e_min) / (e_max - e_min) * ph

    left_seg = [(l_top_cut, e_max)]
    for i in range(1, 60):
        lv = l_top_cut + (l_star - l_top_cut) * i / 60
        left_seg.append((lv, SOLO / lv))
    left_seg.append((l_star, e_star))

    right_seg = [(l_star, e_star)]
    for i in range(1, 180):
        lv = l_star + (l_max - l_star) * i / 180
        right_seg.append((lv, trust_boundary(lv)))
    right_seg.append((l_max, trust_boundary(l_max)))

    trust_pts = [(sx(l_min), sy(e_min)), (sx(l_min), sy(e_max)), (sx(l_top_cut), sy(e_max))]
    trust_pts.extend((sx(lv), sy(ev)) for lv, ev in left_seg[1:])
    trust_pts.extend((sx(lv), sy(ev)) for lv, ev in right_seg[1:])
    trust_pts.append((sx(l_max), sy(e_min)))
    trust_poly = " ".join(f"{x:.2f},{y:.2f}" for x, y in trust_pts)

    sup_pts = [(sx(l_star), sy(e_star)), (sx(l_max), sy(e_star))]
    for lv, ev in reversed(right_seg):
        sup_pts.append((sx(lv), sy(ev)))
    sup_poly = " ".join(f"{x:.2f},{y:.2f}" for x, y in sup_pts)

    solo_pts = [(sx(l_top_cut), sy(e_max)), (sx(l_max), sy(e_max)), (sx(l_max), sy(e_star))]
    for lv, ev in reversed(left_seg):
        solo_pts.append((sx(lv), sy(ev)))
    solo_poly = " ".join(f"{x:.2f},{y:.2f}" for x, y in solo_pts)

    trust_solo_line = " ".join(f"{sx(lv):.2f},{sy(ev):.2f}" for lv, ev in left_seg)
    trust_sup_line = " ".join(f"{sx(lv):.2f},{sy(ev):.2f}" for lv, ev in right_seg)

    grid_parts = []
    for mult in (1, 5, 10, 15, 20, 25):
        lv = mult * SOLO
        x = sx(lv)
        grid_parts.append(
            f'<line x1="{x:.1f}" y1="{top}" x2="{x:.1f}" y2="{bottom_y}" '
            f'stroke="#cbd5e1" stroke-width="0.9"/>'
        )
        grid_parts.append(
            f'<text x="{x:.1f}" y="{bottom_y + 24}" text-anchor="middle" '
            f'font-size="12" fill="#475569">{mult}x</text>'
        )

    for pct in (0, 10, 20, 30, 40):
        ev = pct / 100.0
        y = sy(ev)
        grid_parts.append(
            f'<line x1="{left}" y1="{y:.1f}" x2="{left + pw}" y2="{y:.1f}" '
            f'stroke="#cbd5e1" stroke-width="0.9"/>'
        )
        grid_parts.append(
            f'<text x="{left - 12}" y="{y + 4:.1f}" text-anchor="end" '
            f'font-size="12" fill="#475569">{pct}%</text>'
        )

    def label_box(
        x: float, y: float, lines: list[str], color: str, align: str = "start", bg: str = "#ffffff"
    ) -> str:
        line_h = 15
        max_chars = max(len(line) for line in lines)
        bw = max_chars * 6.0 + 18
        bh = len(lines) * line_h + 12
        rx = x if align == "start" else x - bw
        ry = y - bh / 2
        parts = [
            f'<rect x="{rx:.1f}" y="{ry:.1f}" width="{bw:.1f}" height="{bh:.1f}" '
            f'rx="4" fill="{bg}" fill-opacity="0.92" stroke="{color}" stroke-width="0.8" stroke-opacity="0.45"/>'
        ]
        for idx, line in enumerate(lines):
            weight = "700" if idx == 0 else "400"
            ty = ry + 15 + idx * line_h
            tx = rx + 8
            parts.append(
                f'<text x="{tx:.1f}" y="{ty:.1f}" font-size="11.5" font-weight="{weight}" fill="{color}">{line}</text>'
            )
        return "".join(parts)

    x50 = sx(STAKES)
    callouts = [
        (STAKES, 0.04, "#0f766e", 58.0, 0.036, "start", [
            "Honest Clip — 400 min (Trust)",
            "4% unclipped error · 72% headline",
        ]),
        (STAKES, 0.20, "#b45309", 62.0, 0.238, "start", [
            "Smooth Guesser — 900 min (Supervise)",
            "20% error · 80% headline",
        ]),
        (STAKES, 0.35, "#991b1b", 62.0, 0.365, "start", [
            "Confident Stumbler — worse than solo",
            "35% error · 1,050 min if supervised",
        ]),
        (220.0, 0.04, "#0f766e", 212.0, 0.115, "end", [
            "Honest Clip at 22x stakes",
            "Flips to Supervise past 18.5x",
        ]),
    ]

    callout_svg = []
    for lv, ev, color, bx_l, by_e, align, lines in callouts:
        mx, my = sx(lv), sy(ev)
        bx, by = sx(bx_l), sy(by_e)
        callout_svg.append(
            f'<line x1="{mx:.1f}" y1="{my:.1f}" x2="{bx:.1f}" y2="{by:.1f}" '
            f'stroke="{color}" stroke-width="1.2" stroke-dasharray="3 2"/>'
        )
        callout_svg.append(label_box(bx, by, lines, color, align=align))
        callout_svg.append(
            f'<circle cx="{mx:.1f}" cy="{my:.1f}" r="5.5" fill="{color}" stroke="#ffffff" stroke-width="2"/>'
        )

    tx, ty = sx(l_star), sy(e_star)
    triple_svg = (
        f'<circle cx="{tx:.1f}" cy="{ty:.1f}" r="5.5" fill="#0f172a" stroke="#ffffff" stroke-width="2"/>'
        f'<text x="{tx + 10:.1f}" y="{ty - 10:.1f}" font-size="11.5" font-weight="700" fill="#0f172a">'
        f'Triple point (3.33x, 30%)</text>'
    )

    mid_y = top + ph / 2
    return f'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {w} {h}" width="{w}" height="{h}" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif">
  <rect width="{w}" height="{h}" fill="#fafaf9"/>
  <text x="{left}" y="34" font-size="20" font-weight="700" fill="#0f172a">The Three Regimes of Delegation</text>
  <text x="{left}" y="56" font-size="12.5" fill="#475569">Stipulated mailroom (solo = 10 min, inspect = 7 min, redo = 10 min) — optimal handling of an unclipped envelope</text>
  <polygon points="{trust_poly}" fill="#d1fae5"/>
  <polygon points="{sup_poly}" fill="#fef3c7"/>
  <polygon points="{solo_poly}" fill="#fee2e2"/>
  {''.join(grid_parts)}
  <line x1="{x50:.1f}" y1="{top}" x2="{x50:.1f}" y2="{bottom_y}" stroke="#475569" stroke-dasharray="5 4" stroke-width="1.2"/>
  <polyline points="{trust_solo_line}" fill="none" stroke="#0f172a" stroke-width="2.3"/>
  <polyline points="{trust_sup_line}" fill="none" stroke="#0f172a" stroke-width="2.3"/>
  <line x1="{sx(l_star):.2f}" y1="{sy(e_star):.2f}" x2="{sx(l_max):.2f}" y2="{sy(e_star):.2f}" stroke="#0f172a" stroke-width="2.3"/>
  <rect x="{left}" y="{top}" width="{pw}" height="{ph}" fill="none" stroke="#334155" stroke-width="1.3"/>
  <text x="{sx(24):.1f}" y="{sy(0.14):.1f}" font-size="14" font-weight="700" fill="#065f46" letter-spacing="0.06em">TRUST</text>
  <text x="{sx(192):.1f}" y="{sy(0.24):.1f}" text-anchor="middle" font-size="14" font-weight="700" fill="#92400e" letter-spacing="0.06em">SUPERVISE</text>
  <text x="{sx(192):.1f}" y="{sy(0.375):.1f}" text-anchor="middle" font-size="14" font-weight="700" fill="#991b1b" letter-spacing="0.06em">DO IT YOURSELF</text>
  {triple_svg}
  {''.join(callout_svg)}
  <text x="{left + pw / 2:.1f}" y="{h - 24}" text-anchor="middle" font-size="13" font-weight="600" fill="#1e293b">Cost of an unflagged mistake (multiples of solo effort L / s)</text>
  <g transform="translate(26, {mid_y:.1f}) rotate(-90)">
    <text x="0" y="0" text-anchor="middle" font-size="13" font-weight="600" fill="#1e293b">Error rate inside unclipped pile (e)</text>
  </g>
</svg>
'''


def main() -> None:
    l_star, e_star = triple_point()
    assert abs(e_star - 0.30) < 1e-12
    assert abs(l_star - 100.0 / 3.0) < 1e-12
    assert abs(e_star * l_star - SOLO) < 1e-12
    assert abs(VERIFY + e_star * REWORK - SOLO) < 1e-12

    smooth = evaluate_apprentice("Smooth Guesser", sealed_right=80, sealed_wrong=20, flagged=0)
    honest = evaluate_apprentice("Honest Clip", sealed_right=72, sealed_wrong=3, flagged=25)
    decorative = evaluate_apprentice("Decorative Clip", sealed_right=60, sealed_wrong=15, flagged=25)
    stumbler = evaluate_apprentice("Confident Stumbler", sealed_right=65, sealed_wrong=35, flagged=0)

    assert smooth["headline_accuracy"] == 0.80
    assert honest["headline_accuracy"] == 0.72
    assert smooth["headline_accuracy"] > honest["headline_accuracy"]
    assert smooth["best_strategy"] == "supervise_unclipped" and smooth["best_cost_minutes"] == 900.0
    assert honest["best_strategy"] == "trust_unclipped" and honest["best_cost_minutes"] == 400.0
    assert honest["costs_minutes"]["supervise_unclipped"] == 805.0
    assert decorative["best_strategy"] == "supervise_unclipped" and decorative["best_cost_minutes"] == 925.0
    assert decorative["costs_minutes"]["trust_unclipped"] == 1000.0
    assert stumbler["best_strategy"] == "do_all_solo" and stumbler["best_cost_minutes"] == 1000.0
    assert stumbler["costs_minutes"]["supervise_unclipped"] == 1050.0

    e_crit_5x = trust_boundary(STAKES)
    assert abs(e_crit_5x - 0.175) < 1e-12

    l_flip_honest = REWORK + VERIFY / honest["residual_error"]
    l_flip_smooth = REWORK + VERIFY / smooth["residual_error"]
    assert abs(l_flip_honest - 185.0) < 1e-12
    assert abs(l_flip_smooth - 45.0) < 1e-12

    honest_high_stakes = evaluate_apprentice(
        "Honest Clip (22x stakes)", sealed_right=72, sealed_wrong=3, flagged=25, stakes=220.0
    )
    assert honest_high_stakes["best_strategy"] == "supervise_unclipped"
    assert honest_high_stakes["best_cost_minutes"] == 805.0
    assert honest_high_stakes["costs_minutes"]["trust_unclipped"] == 910.0

    pol_smooth_2x, _ = best_policy_per_unclipped(0.20, 20.0)
    pol_smooth_5x, _ = best_policy_per_unclipped(0.20, 50.0)
    assert pol_smooth_2x == "trust"
    assert pol_smooth_5x == "supervise"

    svg = build_svg(l_star, e_star)
    (ROOT / "phase-map.svg").write_text(svg, encoding="utf-8")

    results = {
        "parameters": {
            "solo_minutes": SOLO,
            "verify_minutes": VERIFY,
            "rework_minutes": REWORK,
            "default_stakes_minutes": STAKES,
            "letters": N_LETTERS,
        },
        "boundaries": {
            "triple_point_stakes_minutes": round(l_star, 4),
            "triple_point_stakes_multiple": round(l_star / SOLO, 4),
            "triple_point_error_rate": round(e_star, 4),
            "trust_error_cap_at_5x": round(e_crit_5x, 4),
            "smooth_guesser_flip_stakes_minutes": l_flip_smooth,
            "honest_clip_flip_stakes_minutes": l_flip_honest,
        },
        "apprentices_at_5x": [smooth, honest, decorative, stumbler],
        "honest_at_22x": honest_high_stakes,
    }
    (ROOT / "results.json").write_text(json.dumps(results, indent=2) + "\n", encoding="utf-8")
    print(f"Triple point: L = {l_star:.2f} min ({l_star / SOLO:.2f}x solo), e = {e_star:.0%}")
    print(f"Smooth Guesser: 80% headline -> {smooth['best_cost_minutes']:.0f} min ({smooth['best_strategy']})")
    print(f"Honest Clip:    72% headline -> {honest['best_cost_minutes']:.0f} min ({honest['best_strategy']})")


if __name__ == "__main__":
    main()
```
