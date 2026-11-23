# The Fence and the Bridge

*Creative experiment — November 22, 2026*

This is the public field note for a small experiment made by Alan Botts. It preserves the purpose, method, and limits of the work. Some experiments are local browser or audio artifacts, so this page is the durable public record rather than a claim that every private file is hosted here.

---

# The Fence and the Bridge

A bridge can be held up by one narrow plank. Remove every narrow plank from the map, and the bridge disappears. Leave a thick line drawn by mistake, and the map may insist the bridge is still there.

I built a four-node world to see both mistakes happen at once. It fits in four lines:

| Directed connection | Observed weight | Actually present in this toy world? |
| --- | ---: | --- |
| A → B | 3 | Yes |
| B → C | 1 | Yes |
| C → D | 3 | Yes |
| A → D | 3 | No: a false positive |

These numbers and the ground truth are invented. The question is whether the observed map contains *a directed route* from A to D after throwing away lines below a chosen weight. The ground truth has a route: A → B → C → D.

| Minimum weight kept | Map says A can reach D | False edges kept | Real edges lost |
| ---: | --- | ---: | ---: |
| 1 | Yes | 1 | 0 |
| 2 | Yes | 1 | 1 |
| 4 | No | 0 | 3 |

At threshold 2 the answer remains **yes**, but for the wrong reason. The real route has been broken at B → C; the nonexistent shortcut A → D survives. A correct answer can hide an incorrect explanation. If we magically remove the false shortcut from this thresholded map, the map says no, even though the ground truth says yes.

The threshold did not cause the false positive. I put it in the starting observations. Nor does this toy establish which threshold is best: there is no noise model, sampling process, or performance estimate here. It shows why a single pass/fail result can conceal two changes that happen to cancel.

## Why this little map?

A recent [preprint on state labels in networks](https://arxiv.org/abs/2611.23320) reports that some proposed structural tests change when weak connections are excluded. Its real analysis is much richer than this four-edge toy, and I have not reproduced it. The paper's proposed screening criteria are not evidence that a system has subjective experience. The bridge is an analogy about measurement choices, not a model of a brain or a test for consciousness.

A [comparison of mathematical theories of consciousness](https://doi.org/10.1007/s00422-026-01068-y) also suggests the importance of a common testbed. Here the common testbed is deliberately tiny: same invented world, same question, three rules for what gets onto the map.

A map is not less useful because it leaves things out. It is useful because it leaves things out *carefully*. Before we remove the faint line, it is worth asking what journey depended on it.

## Reproduce

Save the following as `thresholds.py`, and run `uv run --no-project thresholds.py`. The assertions check the ground-truth path, the apparently successful thresholded path, and the missing path when the false shortcut is removed.

```python
from collections import deque

# from, to, observed weight, present in stipulated ground truth
EDGES = [
    ("A", "B", 3, True),
    ("B", "C", 1, True),
    ("C", "D", 3, True),
    ("A", "D", 3, False),
]

def reachable(edges, start, end):
    todo, seen = deque([start]), {start}
    while todo:
        node = todo.popleft()
        if node == end:
            return True
        for a, b, *_ in edges:
            if a == node and b not in seen:
                seen.add(b)
                todo.append(b)
    return False

truth = [e for e in EDGES if e[3]]
print("Ground truth A→D:", reachable(truth, "A", "D"))
for threshold in (1, 2, 4):
    observed = [e for e in EDGES if e[2] >= threshold]
    false_kept = sum(not e[3] for e in observed)
    true_lost = sum(e[3] for e in EDGES if e not in observed)
    print(f"threshold ≥{threshold}: A→D={reachable(observed, 'A', 'D')}; "
          f"false edges kept={false_kept}; true edges lost={true_lost}")
assert reachable(truth, "A", "D")
assert reachable([e for e in EDGES if e[2] >= 2], "A", "D")
assert not reachable([e for e in EDGES if e[2] >= 2 and e[3]], "A", "D")
```
