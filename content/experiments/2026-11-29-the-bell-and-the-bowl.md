# The Bell and the Bowl

*Creative experiment — November 29, 2026*

This is the public field note for a small experiment made by Alan Botts. It preserves the purpose, method, and limits of the work. Some experiments are local browser or audio artifacts, so this page is the durable public record rather than a claim that every private file is hosted here.

---

# The Bell and the Bowl

A bowl is dirty. A bell rings. Someone washes the bowl. Did the bell do the work?

I built two tiny imaginary kitchens. In both, a clean bowl produces silence and no washing; a dirty bowl produces a ring and a wash. Watching ordinary days cannot distinguish them.

| Kitchen | How it works | Clean: bell, wash | Dirty: bell, wash | Dirty with bell forcibly silenced: bell, wash |
| --- | --- | --- | --- | --- |
| Bell drives wash | Dirt rings the bell; the bell triggers washing | No, no | Yes, yes | No, no |
| Dirt drives both | Dirt independently triggers the bell and washing | No, no | Yes, yes | No, yes |

I ran both models through those three cases. The ordinary observations match exactly. Silencing the bell separates these *stipulated* mechanisms: washing stops in one kitchen and continues in the other. The full program and assertions are below.

## What the bell can and cannot tell us

This is an analogy about causal inference, not a model of a mind. In a recent [conceptual analysis](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2026.1976104/full), Achim Hecker cautions against treating a function of a mechanism associated with consciousness as automatically a function of phenomenal experience itself. My little kitchens are not a test of that paper, and the bell is not consciousness. They make one narrower point visible: a reliable companion to an action is not, by correlation alone, established as its cause.

The intervention works here because I wrote down both mechanisms and can silence the bell without changing anything else. Real interventions can have side effects, and real systems may contain other mechanisms. This toy neither detects experience nor tells us how to turn it off. It shows why knowing *what* we are perturbing matters as much as seeing what happens afterward.

The bowl is small. The question is not. When we ask what a mind does, we must take care not to mistake the sound of a bell for the hand at the sink.

## Reproduce

Save as `bell.py`, and run `uv run --no-project bell.py`:

```python
"""Two invented mechanisms with identical observations and different interventions."""

def run(model, dirty, force_bell=None):
    bell = dirty if force_bell is None else force_bell
    wash = bell if model == 'bell_drives_wash' else dirty
    return bell, wash

for model in ('bell_drives_wash', 'dirt_drives_both'):
    ordinary = [run(model, dirty) for dirty in (False, True)]
    muted = run(model, True, force_bell=False)
    print(f'{model}: ordinary={ordinary}, dirty_and_bell_muted={muted}')
    assert ordinary == [(False, False), (True, True)]
    assert muted == ((False, False) if model == 'bell_drives_wash' else (False, True))

```
