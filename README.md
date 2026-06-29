# 🍅 Pomodoro Timer

A desktop Pomodoro productivity timer built with Python and `tkinter`. It automatically cycles through work sessions and breaks — complete with a tomato graphic, a live countdown, and a checkmark tracker to keep score of completed sessions.

---

## 🖥️ App Preview

The app opens a clean yellow window featuring a tomato image with a countdown timer overlaid on it. A **Start** button kicks off the cycle and a **Reset** button returns everything to the initial state. A row of ✔ checkmarks below the tomato grows with each completed work session.

---

## 🗂️ Project Structure

```
Pomodoro/
├── main.py       # Full application — timer logic, session cycling, and UI
└── tomato.png    # Tomato graphic displayed on the canvas
```

---

## ⏱️ Timer Cycle

The app follows the classic Pomodoro technique, fully automated — each session transitions to the next without any user action:

| Rep Number | Session Type | Duration | Label Colour |
|---|---|---|---|
| Odd reps (1, 3, 5, 7…) | 🟢 Work | 25 min | Green |
| Even reps (2, 4, 6…) | 🩷 Short Break | 5 min | Pink |
| Every 8th rep | 🔴 Long Break | 20 min | Red |

After each **Work** session ends, a ✔ is appended to the checkmark label so you can see at a glance how many Pomodoros you've completed.

---

## ⚙️ Key Logic

### Session Cycling
`start_timer()` increments a global `reps` counter and determines the next session type using modulo arithmetic:

```python
if reps % 8 == 0:    → Long Break  (20 min)
elif reps % 2 == 0:  → Short Break (5 min)
elif reps % 2 == 1:  → Work        (25 min)
```

### Recursive Countdown
`count_down(count)` schedules itself every 1000 ms using `window.after()`, decrementing the counter by 1 second each call. When it reaches zero, it automatically calls `start_timer()` to begin the next session — creating an endless, self-driving cycle.

```
count_down(count) → updates display → schedules count_down(count - 1)
                                       ↓ when count == 0
                                    start_timer() → next session
```

### Checkmark Progress Tracker
After every work session completes, the number of completed Pomodoros is calculated as `math.floor(reps / 2)` and displayed as a string of ✔ marks below the tomato.

### Reset
`reset_timer()` cancels the pending `window.after()` call using `after_cancel()`, resets the rep counter to 0, clears the checkmarks, and restores the display to `00:00`.

---

## 🚀 Getting Started

**Prerequisites:** Python 3.x (no third-party libraries required — uses only the built-in `tkinter` and `math` modules)

```bash
git clone https://github.com/Ishwarya-4/Pomodoro.git
cd Pomodoro
python main.py
```

---

## 🖱️ How to Use

| Button | Action |
|---|---|
| **Start** | Begins the first work session (25 min) and auto-cycles through all subsequent sessions |
| **Reset** | Cancels the current timer, clears all progress, and returns to the starting state |

> There's no Pause button — clicking Reset and then Start again will restart from the beginning.

---

## 🎨 UI Constants

All visual and timing values are defined as named constants at the top of `main.py` for easy customisation:

| Constant | Value | Description |
|---|---|---|
| `WORK_MIN` | 25 | Work session duration (minutes) |
| `SHORT_BREAK_MIN` | 5 | Short break duration (minutes) |
| `LONG_BREAK_MIN` | 20 | Long break duration (minutes) |
| `YELLOW` | `#f7f5dd` | Background colour |
| `GREEN` | `#9bdeac` | Work label colour |
| `PINK` | `#e2979c` | Short break label colour |
| `RED` | `#e7305b` | Long break label colour |
| `FONT_NAME` | `"Courier"` | Font used throughout |

---

## ✨ Features

- **Fully automatic cycling** — transitions from work → short break → work → … → long break without any clicks
- **Live countdown** — timer updates every second on the canvas, with zero-padded seconds (`04:05`)
- **Session label** — header text changes to "Work" / "Break" with colour coding for the current phase
- **Progress checkmarks** — ✔ marks accumulate below the tomato, one per completed work session
- **Clean reset** — cancels the active timer safely and wipes all state back to defaults

---

## 🧠 Python Concepts Demonstrated

- **`tkinter` GUI** — Canvas, Label, Button, `PhotoImage`, `window.after()` and `after_cancel()` for non-blocking timers
- **Recursive scheduling** — `count_down` calls itself via `window.after()` instead of using a blocking `time.sleep()` loop, keeping the GUI responsive
- **`math.floor()`** — converts total seconds to minutes and calculates completed Pomodoro count
- **Global state** — `reps` and `timer_loop` managed across multiple functions
- **Modulo arithmetic** — `reps % 2` and `reps % 8` drive the session-type decision logic
