# TDTC — Temporal Derivative Theory of Consciousness
## Toy model, quick plots, nothing overengineered.

This repo contains a tiny demo of the core TDTC idea:

**Consciousness = the temporal derivative of a low-dimensional brain state.**

That’s it.  
No metaphysics, no “AI consciousness”, no 200-page framework.
Just a clean intuition: *if the global neural state barely moves → experience fades;  
if it changes fast and richly → vivid consciousness.*

This is NOT a biological model.  
It’s a minimal sketch for intuition building.

---

## What’s here
- A small function that generates 3 "regimes":
  - `anesthesia` → slow drift / low derivative  
  - `wake` → structured dynamics  
  - `psychedelic` → multi-harmonic chaos  
- Numerical derivative = our proxy for “consciousness level”
- A couple of plots.  
- Literally like 20 lines of code.  
- Enough to illustrate the point without pretending it's a full brain simulator.

If you’re looking for deep theory → check the PDF in the repo.

---

## Code

```python
import numpy as np
import matplotlib.pyplot as plt

def toy_consciousness(t, regime='wake'):
    if regime == 'anesthesia':
        s = 1.0 - 0.02 * t
    elif regime == 'wake':
        s = np.sin(np.deg2rad(t)) - 0.1 * t
    elif regime == 'psychedelic':
        s = (
            np.sin(np.deg2rad(t)) +
            0.5 * np.sin(np.deg2rad(3 * t)) +
            0.3 * np.sin(np.deg2rad(7 * t))
        )
    else:
        raise ValueError("regime must be 'anesthesia', 'wake', or 'psychedelic'")

    c = np.gradient(s, t)
    return s, c


if __name__ == "__main__":
    t = np.linspace(0, 10, 1000)

    for regime in ['anesthesia', 'wake', 'psychedelic']:
        s, c = toy_consciousness(t, regime)
        plt.figure(figsize=(12, 4))
        plt.subplot(1, 2, 1); plt.plot(t, s); plt.title(f"S_t ({regime})")
        plt.subplot(1, 2, 2); plt.plot(t, c); plt.title(f"C_t = dS/dt ({regime})")
        plt.show()
