---
tags: [python, computer-vision, smoothing, yolo, notes]
created: 2026-11-26
---

# LabelSmoother

> Stops names from flickering.

A face detector can say "Talha" in one frame, "Unknown" in the next, then "Talha" again. `LabelSmoother` remembers the last few guesses for each face and shows the most common one.

---

## Imports needed

```python
from collections import deque, Counter
```

- `deque`: a list with a maximum size. Old items fall off the front automatically.
- `Counter`: counts how many times each item appears.

---

## Analogy: a row of notebooks

Imagine a row of notebooks on a shelf, numbered `0, 1, 2...`.

- Notebook `0` belongs to the **leftmost face**.
- Notebook `1` belongs to the **next face**, and so on.
- Each notebook only keeps the **last `window` names** written in it.
- Every frame, you write each face's current name into its notebook, then ask: "which name appears most in this notebook?"

```
          Shelf (self.slots)
   ┌──────────────┬──────────────┬──────────────┐
   │  Notebook 0  │  Notebook 1  │  Notebook 2  │
   │  (leftmost)  │              │              │
   │ Talha        │ Ali          │ ...          │
   │ Unknown      │ Ali          │              │
   │ Talha        │              │              │
   └──────────────┴──────────────┴──────────────┘
          ↑ majority vote → "Talha"
```

---

## The code (commented)

```python
class LabelSmoother:
    def __init__(self, window):
        self.window = window            # how many past frames to remember
        self.slots = []                 # one history (deque) per face position

    def update(self, labels):
        # labels = names for the faces in THIS frame, e.g. ["Talha", "Unknown"]
        # or [] when no face is visible

        # 1. Remove history for faces that left the frame.
        #    If 3 slots exist but only 2 faces are visible, drop the 3rd slot.
        del self.slots[len(labels):]

        smoothed = []

        # 2. Go through each face. i = position, label = its name this frame.
        for i, label in enumerate(labels):

            # 3. Make sure notebook i exists. Create new ones until it does.
            #    Usually runs 0 or 1 times per face.
            while len(self.slots) <= i:
                self.slots.append(deque(maxlen=self.window))

            # 4. Write this frame's label into that face's notebook.
            self.slots[i].append(label)

            # 5. Majority vote.
            #    Counter(["Talha", "Unknown", "Talha"]) -> {"Talha": 2, "Unknown": 1}
            #    most_common(1) -> [("Talha", 2)]
            #    [0][0]         -> "Talha"
            most_common = Counter(self.slots[i]).most_common(1)[0][0]
            smoothed.append(most_common)

        # 6. One stable name per face.
        return smoothed
```

---

## Why `while` and not `if`?

`while len(self.slots) <= i` keeps adding notebooks until notebook `i` exists.

- If 3 new faces show up at once (positions 0, 1, 2) while you have 0 slots, you need 3 notebooks.
- `if` would only create one, and then `self.slots[2]` would crash with an `IndexError`.

---

## Visual walkthrough

Settings: `window = 3`. Each notebook keeps only the last 3 labels.

### Frame 1
Input: `["Talha"]`

| Slot | History | Vote result |
|------|---------|-------------|
| 0    | `[Talha]` | **Talha** |

Output: `["Talha"]`

### Frame 2
Input: `["Unknown", "Ali"]`

| Slot | History | Vote result |
|------|---------|-------------|
| 0    | `[Talha, Unknown]` | tie 1–1, first seen wins → **Talha** |
| 1    | `[Ali]` (new notebook created) | **Ali** |

Output: `["Talha", "Ali"]`

### Frame 3
Input: `["Talha", "Ali"]`

| Slot | History | Vote result |
|------|---------|-------------|
| 0    | `[Talha, Unknown, Talha]` | **Talha** (2 of 3) |
| 1    | `[Ali, Ali]` | **Ali** |

Output: `["Talha", "Ali"]`

### Frame 4
Input: `["Unknown"]` (Ali left the frame)

Step 1: `del self.slots[1:]` removes slot 1.

| Slot | History (oldest dropped) | Vote result |
|------|--------------------------|-------------|
| 0    | `[Unknown, Talha, Unknown]` | **Unknown** (2 of 3) |

Output: `["Unknown"]`

Notice that Talha's flicker in Frame 4 didn't change the output right away. The history smoothed it out.

---

## Gotchas

- **Slots follow position, not identity.** Slot 0 is "whoever is leftmost," not "Talha." If two people swap places, their histories mix until the window catches up.
- **Ties** go to whichever name was seen first in the notebook.
- **Small window** = fast to react but still flickers. **Big window** = very stable but slow to change.
- **Works best** for a few people sitting still. Moving people can swap positions.

---

## Related
- [[future-vision]]
- [[face-attendance-system]]
- [[ai-environment-analyser]]