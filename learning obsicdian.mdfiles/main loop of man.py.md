---
title: Future Vision - main() Loop Explained
tags: [python, opencv, face-recognition, code-walkthrough]
aliases: [main loop, main function, face recognition main]
created: 2026-11-27
---

# Future Vision: How `main()` Works

> [!summary] One-line idea
> `main()` is a **security guard watching a camera**. It sets up the camera once, then repeats the same job for every frame: **look → recognize → draw → check keys**.

---

## 1. Big Picture

```mermaid
flowchart LR
    CAM["📷 Webcam"] --> READ["Read frame"]
    READ --> OBJ["Objects<br/>(YOLO)"]
    OBJ --> FACES["Faces<br/>(find_faces)"]
    FACES --> SMOOTH["Smooth names<br/>(LabelSmoother)"]
    SMOOTH --> DRAW["Draw boxes<br/>+ text"]
    DRAW --> SCREEN["🖥️ Window"]
    SCREEN --> KEYS["⌨️ Keys<br/>c n d q"]
    KEYS --> DB[("Face database<br/>db")]
    KEYS --> READ
```

Two loops are happening at once:

| Loop | What it does | Analogy |
|---|---|---|
| **Frame loop** | Runs ~every few milliseconds | A guard scanning the room again and again |
| **Key loop** | Checks for `c`, `n`, `d`, `q` | The guard's walkie-talkie for commands |

---

## 2. Setup Phase (runs once)

```mermaid
flowchart TD
    A["Start main()"] --> B["cap = VideoCapture(CAMERA_INDEX)"]
    B --> C{"cap.isOpened()?"}
    C -- No --> ERR["❌ RuntimeError:<br/>Could not open webcam"]
    C -- Yes --> D["Set width and height"]
    D --> E["smoother = LabelSmoother(VOTE_WINDOW)"]
    E --> F["pending = []"]
    F --> G["fps = 0.0"]
    G --> H["window_name = Future Vision..."]
    H --> I["print key help"]
    I --> LOOP(["Enter while True loop"])
```

### Line-by-line setup

| Line | Code | What it means |
|---|---|---|
| 1 | `cap = cv2.VideoCapture(config.CAMERA_INDEX)` | Opens the camera. `0` = usually built-in, `1` = often external |
| 2-3 | `if not cap.isOpened(): raise ...` | Fails loudly if the camera is busy or missing |
| 4-5 | `cap.set(CAP_PROP_FRAME_WIDTH / HEIGHT, ...)` | Asks for a bigger image. Small images stretched onto big windows look blurry |
| 6 | `smoother = LabelSmoother(...)` | Creates the name-stabilizer (see section 5) |
| 7 | `pending = []` | Temporary list of face fingerprints waiting to be saved under a name |
| 8 | `fps = 0.0` | Stores the speed number shown on screen |
| 9 | `window_name = "..."` | Window title, kept in one place |
| 10 | `print(...)` | Shows the controls in the terminal |

---

## 3. The Frame Loop (one trip around)

```mermaid
sequenceDiagram
    autonumber
    participant Cam as Camera
    participant Main as main()
    participant Obj as draw_objects
    participant Face as find_faces
    participant Sm as LabelSmoother
    participant Win as Window

    Main->>Cam: cap.read()
    Cam-->>Main: success, frame
    Main->>Main: frame_start = now
    Main->>Obj: draw_objects(frame)
    Obj-->>Main: boxes drawn on frame
    Main->>Face: find_faces(frame)
    Face-->>Main: list of faces (box, name, dist, fingerprint)
    Main->>Sm: update(names)
    Sm-->>Main: stable labels
    loop each face
        Main->>Main: draw_box(text, color)
    end
    Main->>Main: calculate FPS, draw status text
    Main->>Win: imshow(frame)
    Main->>Main: waitKey(1) and check key
```

### Step by step

**Step 0: Grab a frame**
```python
success, frame = cap.read()
if not success:
    break
```
`frame` is a 3D grid of pixels (height × width × 3 colors). If the grab fails, the loop ends.

**Step 0b: Start the stopwatch**
```python
frame_start = time.perf_counter()
```

**Step A: Objects first**
```python
draw_objects(frame)
```
Draws things like cups or phones (YOLO). It runs *first* so face boxes end up on top, like painting the background before the foreground.

**Step B: Faces, then smoothing**
```python
faces = find_faces(frame)
labels = smoother.update([face["name"] for face in faces])
```

**Step C: Draw each face**
```python
for face, label in zip(faces, labels):
    ...
    draw_box(frame, face["box"], text, color)
```
`zip` pairs each face with its stable label, in order.

**Step D: Speed and status**
```python
frame_time = time.perf_counter() - frame_start
fps_now = 1.0 / max(frame_time, 1e-6)
fps = fps_now if fps == 0 else 0.9 * fps + 0.1 * fps_now
```

**Step E: Show and listen for keys**
```python
cv2.imshow(window_name, frame)
key = cv2.waitKey(1) & 0xFF
```

---

## 4. Keyboard Controls

```mermaid
stateDiagram-v2
    [*] --> Watching
    Watching --> Watching : no key / other key
    Watching --> Snapshot : c (exactly 1 face)
    Snapshot --> Watching : fingerprint added to pending
    Watching --> Enrolling : n (pending >= MIN_SNAPSHOTS)
    Enrolling --> Watching : name typed, saved, pending cleared
    Watching --> Deleting : d
    Deleting --> Watching : name deleted or cancelled
    Watching --> [*] : q (release camera)
```

| Key | Condition | Result |
|---|---|---|
| `c` | Exactly one face visible | Stores `faces[0]["fingerprint"]` in `pending` |
| `c` | 0 or 2+ faces | Prints `Snapshot skipped`, nothing saved |
| `n` | Fewer than `MIN_SNAPSHOTS` in `pending` | Prints how many more are needed |
| `n` | Enough snapshots | Asks for a name, saves person, clears `pending` |
| `d` | Any time | Lists known people, deletes one by name |
| `q` | Any time | Breaks loop, releases camera, closes windows |

> [!warning] Why `input()` pauses the video
> `input()` waits for you to type in the **terminal**, so the video window freezes until you finish. This is normal.

> [!tip] Why only one face for a snapshot?
> If two faces are in view, the program can't tell which fingerprint belongs to which person. Refusing protects the database from mixing people up.

---

## 5. Helper Concepts

### 5.1 The `face` dictionary

Every item returned by `find_faces` looks like this:

```mermaid
classDiagram
    class Face {
        +box : (x, y, w, h)
        +name : str
        +dist : float or None
        +fingerprint : vector
    }
```

| Field | Meaning | Analogy |
|---|---|---|
| `box` | Rectangle around the face | A sticky note on the photo |
| `name` | Best guess (or "Unknown") | The guard's guess |
| `dist` | Distance to closest known face. **Lower = more similar** | How alike two handwriting samples look |
| `fingerprint` | Numeric description of the face | The face's ID card number |

### 5.2 LabelSmoother: stopping the flicker

Raw recognition can flip between names frame to frame:

```
Frame:   1     2     3     4     5     6
Raw:   Talha Unknown Talha Talha Talha Unknown
Shown: Talha Talha   Talha Talha Talha Talha
```

The smoother takes a **majority vote over the last `VOTE_WINDOW` frames**.

```mermaid
flowchart LR
    F1["Frame 1: Talha"] --> BUF
    F2["Frame 2: Unknown"] --> BUF
    F3["Frame 3: Talha"] --> BUF
    BUF["Last N frames<br/>vote"] --> OUT["Stable label: Talha"]
```

> [!example] Trade-off
> - **Bigger window** = steadier, but slower to react when someone actually leaves
> - **Smaller window** = faster reaction, but more flicker

### 5.3 FPS as a smoothed number

```
FPS_shown = 0.9 × old_FPS + 0.1 × new_FPS
```

Like a bathroom scale that averages the last few readings so the number doesn't jump around.

---

## 6. Cleanup

```python
cap.release()
cv2.destroyAllWindows()
```

```python
if __name__ == "__main__":
    main()
```

| Line | Meaning |
|---|---|
| `cap.release()` | Hands the camera back to the OS so other apps can use it |
| `destroyAllWindows()` | Closes the OpenCV window |
| `if __name__ == "__main__"` | Runs `main()` only when this file is started directly, not when imported |

---

## 7. Things to Keep in Mind

- **Helpers live elsewhere:** `config`, `db`, `LabelSmoother`, `find_faces`, `draw_objects`, `draw_box` are defined in other files.
- **FPS timing** covers processing and drawing, not the camera wait. Good for comparing your own code's speed, but not total latency.
- **Distance threshold:** turn on `SHOW_DISTANCE` to see real match vs stranger values, then tune the cutoff.

---

## 8. Quick Glossary

| Term | Simple meaning |
|---|---|
| **Frame** | One still picture from the video |
| **Pixel** | One tiny colored dot in a frame |
| **FPS** | Frames processed per second |
| **Fingerprint** | Numbers that describe a face |
| **Threshold** | Cutoff that decides "same person" or "different" |
| **Enrollment** | Saving a new person into the database |
| **Waitkey** | OpenCV's "check keyboard for 1 ms" call |

#python #opencv #face-recognition