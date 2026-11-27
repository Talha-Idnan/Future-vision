---
tags: [python, computer-vision, face-recognition, mtcnn, notes]
created: 2026-11-26
---

# find_faces

> Detect and identify all faces in one frame. Returns a list of dictionaries, sorted left to right.

---

## One-line idea

Take one video frame in, get back a list of `{box, fingerprint, name, dist}` for every face, leftmost first.

---

## Big picture: the assembly line

Think of it like a factory line. Each face goes through the same stations, and any face that fails a check gets thrown off the line.

```
frame
  │
  ▼
[1] Convert colors (BGR → RGB)
  │
  ▼
[2] Detect faces (boxes + confidence)
  │
  ▼
[3] Quality checks ──── fail → skip (continue)
  │  • confident enough?
  │  • big enough?
  │  • crop not empty?
  ▼
[4] Fingerprint + identify name
  │
  ▼
[5] Save as dictionary
  │
  ▼
[6] Sort left to right
  │
  ▼
return faces
```

---

## Dependencies (defined elsewhere)

This function calls helpers that live outside it:

| Name | What it does |
|------|--------------|
| `face_detector` | MTCNN detector object. Finds faces in an image. |
| `crop_face(frame, box)` | Cuts the face region out of the frame. |
| `make_fingerprint(crop)` | Turns a face image into a numeric fingerprint (embedding). |
| `db.identify(fingerprint)` | Compares to known faces, returns `(name, dist)`. |
| `config` | Settings: `FACE_MIN_CONFIDENCE`, `MIN_FACE_SIZE`. |
| `cv2` | OpenCV, used for color conversion. |

---

## The code, step by step

### Step 0: Empty result list

```python
faces = []
if boxes is None:          # no faces in this frame
    return faces
```

If the detector found nothing, `boxes` is `None`. Return an empty list right away so the next lines don't crash.

Visual:
```
no faces → boxes = None → return []
```

---

### Step 1: Convert colors

```python
rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
```

OpenCV stores colors as **BGR** (blue, green, red). MTCNN expects **RGB**. Swapping channels fixes the colors.

```
frame pixel:  [B, G, R]  →  [R, G, B]
```

---

### Step 2: Detect faces

```python
boxes, probs = face_detector.detect(rgb)
```

The detector returns two parallel lists:

- `boxes`: one `[x1, y1, x2, y2]` rectangle per face (top-left and bottom-right corners).
- `probs`: one confidence score per face (0 to 1).

```
boxes = [ [50, 40, 150, 160],  [300, 60, 380, 170] ]
probs = [ 0.98,                0.41               ]
```

---

### Step 3: Loop through each detected face

```python
for box, prob in zip(boxes, probs):
```

`zip` pairs each box with its matching score:

```
(box 1, 0.98)
(box 2, 0.41)
```

---

### Step 4: Skip weak detections

```python
if prob is None or prob < config.FACE_MIN_CONFIDENCE:
    continue
```

- `prob is None`: no score, so we can't trust this face.
- `prob < FACE_MIN_CONFIDENCE`: detector isn't sure enough. Example: threshold 0.9, so 0.41 is skipped.

`continue` means "throw this face away and move to the next one."

---

### Step 5: Skip tiny faces

```python
x1, y1, x2, y2 = box
if min(x2 - x1, y2 - y1) < config.MIN_FACE_SIZE:
    continue
```

- `x2 - x1` is the width, `y2 - y1` is the height.
- `min(...)` picks the smaller side.
- If even the smaller side is below `MIN_FACE_SIZE`, the face is too small to recognize reliably.

```
MIN_FACE_SIZE = 40

box A: 120 wide × 120 tall → min = 120 → keep
box B: 30 wide × 90 tall   → min = 30  → skip
```

---

### Step 6: Cut out the face and check it

```python
crop = crop_face(frame, box)
if crop.size == 0:
    continue
```

`crop_face` cuts the box region out of the frame. If the box was outside the image or had zero area, `crop.size` is `0`, so there's nothing to process.

Visual:
```
frame ──┐
        │  box → crop_face → crop (the face only)
        ▼
     [face]
```

---

### Step 7: Fingerprint and identify

```python
fingerprint = make_fingerprint(crop)
name, dist = db.identify(fingerprint)
```

- `make_fingerprint` converts the face image into a list of numbers that represent the face.
- `db.identify` compares that fingerprint to known faces and returns:
  - `name`: best match (like `"Talha"` or `"Unknown"`)
  - `dist`: how far apart the fingerprints are. Usually, **lower = closer match** (check your `db.identify` to confirm).

```
fingerprint → [0.12, -0.44, 0.91, ...]
db.identify → ("Talha", 0.35)
```

---

### Step 8: Save the result

```python
faces.append({"box": box, "fingerprint": fingerprint, "name": name, "dist": dist})
```

Each face becomes one dictionary:

```python
{
    "box": [50, 40, 150, 160],
    "fingerprint": [0.12, -0.44, ...],
    "name": "Talha",
    "dist": 0.35
}
```

---

### Step 9: Sort left to right

```python
faces.sort(key=lambda f: f["box"][0])
```

`f["box"][0]` is `x1`, the left edge of each box. Sorting by it puts the leftmost face first.

```
Before:  [x=300, x=50, x=150]
After:   [x=50,  x=150, x=300]
```

This matters for [[LabelSmoother]]: slot `0` is always the leftmost face.

---

### Step 10: Return

```python
return faces
```

Sends the finished list back to the caller.

---

## Full flow with an example

Frame has 3 faces. Config: `FACE_MIN_CONFIDENCE = 0.9`, `MIN_FACE_SIZE = 40`.

| Face | x1 | Confidence | Size (min side) | Result |
|------|----|------------|-----------------|--------|
| A    | 300 | 0.98 | 120 | ✅ kept, name = "Talha" |
| B    | 50  | 0.41 | 100 | ❌ skipped (low confidence) |
| C    | 150 | 0.95 | 25  | ❌ skipped (too small) |

Only face A survives, so the output is one dictionary. If there had been another good face at x1 = 50, it would come first in the list.

---

## Gotchas

- **Order matters.** Sorting happens last, so only the surviving faces get sorted.
- **Empty frames are safe.** The early `return` prevents crashes when no faces are found.
- **`continue` skips the rest of that loop iteration only.** The other faces still get processed.
- **Cost:** the fingerprint and database lookup run for every face that passes the checks. Filtering early saves time.
- **Check `db.identify`'s distance meaning.** The note assumes lower distance = better match.

---

## Related
- [[LabelSmoother]]
- [[future-vision]]
- [[face-attendance-system]]