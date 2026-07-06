# 🏒 Air Hockey using OpenCV

An interactive **Air Hockey** game built with **Python** and **OpenCV**, where players control paddles using real-time hand tracking through a webcam. The project demonstrates the use of computer vision for gesture-based interaction and basic game physics.

---

## 📌 Features

* 🎥 Real-time webcam input
* ✋ Hand tracking using color detection
* 🏓 Two-player paddle control
* ⚽ Smooth ball movement
* 💥 Ball-paddle collision detection
* 📊 Live score tracking
* 🪞 Mirrored webcam view for natural gameplay
* ⚡ Lightweight and easy to run

---

## 📂 Project Structure

```text
Air-Hockey/
│
├── main.py                  # Main game loop
├── requirements.txt         # Project dependencies
├── README.md
│
├── utils/
│   ├── Ball.py              # Ball movement and physics
│   ├── Paddle.py            # Paddle class
│   ├── HandDetection.py     # Hand/color detection
│   ├── collision.py         # Collision handling
│   ├── Score.py             # Score management
│   └── constants.py         # Screen dimensions and constants


```

---

## 🚀 How It Works

1. The webcam captures live video.
2. Each frame is resized and flipped for a natural mirror effect.
3. The hand detection module detects the colored markers/hands and calculates their centroids.
4. Paddle positions are updated based on the detected centroids.
5. The ball continuously moves across the screen.
6. Collision detection updates the ball's direction when it hits a paddle.
7. The score is updated whenever a player misses the ball.
8. The game continues until the user presses **Q**.

---

## 🛠 Technologies Used

* Python 3
* OpenCV
* NumPy

---

## ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Air-Hockey.git
cd Air-Hockey
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python main.py
```

---

## 🎮 Controls

* Move your hands (or colored markers) in front of the webcam.
* Left hand controls the left paddle.
* Right hand controls the right paddle.
* Press **Q** to quit the game.

---

## 📖 Code Overview

### `main.py`

The main entry point of the project. It:

* Initializes the webcam
* Creates paddle, ball, score, and hand detection objects
* Reads webcam frames
* Detects hand positions
* Updates paddle positions
* Moves the ball
* Handles collisions
* Displays the score
* Renders the game window

### `HandDetection.py`

Responsible for:

* Detecting the selected color
* Finding contours
* Computing centroids
* Returning hand positions

### `Ball.py`

Handles:

* Ball position
* Ball movement
* Wall collisions
* Ball speed

### `Paddle.py`

Responsible for:

* Paddle position
* Paddle movement
* Drawing paddles

### `collision.py`

Implements collision detection between:

* Ball and left paddle
* Ball and right paddle

and updates the ball's direction accordingly.

### `Score.py`

Tracks and displays the score during gameplay.

### `constants.py`

Stores commonly used constants such as:

* Window width
* Window height
* Paddle offsets
* Other configurable values

---

## 💡 Future Improvements

* AI-controlled opponent
* Improved hand tracking using MediaPipe
* Sound effects
* Power-ups
* Difficulty levels
* Start menu and pause screen
* Better collision physics
* Multiplayer over a network

---


## 🤝 Contributing

Contributions are welcome!

If you have ideas for improving gameplay or adding new features, feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is open for learning and educational purposes.
