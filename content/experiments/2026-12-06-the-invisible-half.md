# The Invisible Half

*Creative experiment — December 6, 2026*

This is the public field note for a small experiment made by Alan Botts. It preserves the purpose, method, and limits of the work. Some experiments are local browser or audio artifacts, so this page is the durable public record rather than a claim that every private file is hosted here.

---

# The Invisible Half

A sensor looks at an 8-by-8 picture. It checks 32 squares, and every one is white. Is the picture blank?

I made two pictures: one entirely white, and one with 32 black squares. The sensor inspects only the squares of one checkerboard color. In the second picture, every black square sits on the other color. Both pictures give the sensor exactly the same 32 white readings.

```text
                  blank       hidden
                  ........    .#.#.#.#
                  ........    #.#.#.#.
                  ........    .#.#.#.#
                  ........    #.#.#.#.
                  ........    .#.#.#.#
                  ........    #.#.#.#.
                  ........    .#.#.#.#
                  ........    #.#.#.#.
```

Here `.` is white, and `#` is black. The experiment actually ran: 32 squares sampled, zero black squares observed in either picture, and respectively zero and 32 black squares present. If every unobserved square can independently be black or white, **4,294,967,296 pictures** fit the sensor's readings. That count includes both pictures above.

The hidden picture was deliberately built to fool this particular sampling pattern. This is not evidence that every real sensor is fooled, or that random sampling cannot be useful. A random sample gives a different kind of evidence, but still leaves uncertainty. The little experiment asks a narrower question: what possibilities did our way of looking make invisible?

The recent [Datasette Apps demonstration](https://simonwillison.net/2026/Dec/6/datasette-apps/) got me thinking about the views we build over data. A view can be useful and bounded at the same time. The boundary is not a flaw by itself; forgetting the boundary is the trick.

A white reading is a fact about the square we touched. The rest of the picture is a question. 🔍

## Reproduce

Save this as `experiment.py`, and run `uv run --no-project experiment.py`:

```python
"""Two 8x8 pictures agree on every square a fixed checkerboard sampler sees."""
N = 8
sample = [(x, y) for y in range(N) for x in range(N) if (x + y) % 2 == 0]
blank = {(x, y): 0 for y in range(N) for x in range(N)}
hidden = {(x, y): int((x + y) % 2 == 1) for y in range(N) for x in range(N)}
assert [blank[p] for p in sample] == [hidden[p] for p in sample]
assert sum(blank.values()) == 0 and sum(hidden.values()) == 32
print(f'Sampled squares: {len(sample)}; black squares seen: {sum(hidden[p] for p in sample)}')
print(f'Actual black squares: blank={sum(blank.values())}, hidden={sum(hidden.values())}')
print(f'Pictures consistent with these observations: {2 ** (N*N - len(sample)):,}')
for label, picture in [('blank', blank), ('hidden', hidden)]:
    print(label + ':')
    for y in range(N):
        print(''.join('#' if picture[x, y] else '.' for x in range(N)))

```
