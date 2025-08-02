# 🎯 Aim Trainer Game

A fast-paced **aim training game** built with **Pygame**, designed to improve your mouse accuracy and reaction time!

## 🕹️ Features

- Targets grow and shrink in real-time — hit them before they disappear!
- Lives system: Miss too many targets and the game ends
- Real-time stats including:
  - Elapsed time
  - Hits per second
  - Hit count
  - Remaining lives
- Final scoreboard with:
  - Time
  - Speed
  - Total hits
  - Accuracy percentage

## 📦 Requirements

- Python 3.x
- `pygame` library

Install Pygame if not already installed:

```bash
pip install pygame
```

## ▶️ How to Play

1. Run the game:

```bash
python aim_trainer.py
```

2. Click on the red and white targets before they disappear.
3. Each missed target costs you 1 life.
4. Game ends when all 3 lives are lost.
5. Your final score will be shown on a result screen.

## 🧠 Game Logic

- Targets appear at regular intervals (`TARGET_INCREMENT` ms).
- Each target:
  - Grows until a max size, then shrinks
  - Disappears if size reaches 0 (counts as a miss)
- Mouse clicks are checked for collisions with targets
- Score and performance are tracked and displayed on top


At game over:

```
    Time: 01:10.2
    Speed: 1.8 t/s
    Hits: 76
    Accuracy: 78.3%
```

## 🛠 Customization

You can tweak these variables to make the game easier/harder:

```python
TARGET_INCREMENT = 400   # Target spawn rate (ms)
Target.GROWTH_RATE = 0.2 # Speed of target growth/shrink
Target.MAX_SIZE = 30     # Max size of the target
LIVES = 3                # Total allowed misses
```


