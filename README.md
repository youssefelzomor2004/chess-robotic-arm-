# ♟️ Chess Robot Arm

A Python-based chess robot arm controller that translates chess moves into physical servo motor commands using inverse kinematics. The robot integrates with the Stockfish chess engine to play autonomously against a human opponent.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Hardware Requirements](#hardware-requirements)
- [Software Requirements](#software-requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Known Limitations](#known-limitations)

---

## Overview

This project bridges the gap between software chess AI and physical robotics. The robot arm listens to Stockfish's recommended moves, calculates the required joint angles using inverse kinematics, and sends servo commands over a serial connection to an Arduino-controlled arm — physically moving pieces on a real chessboard.

---

## ✨ Features

- **Stockfish AI Integration** — Uses Stockfish to generate optimal moves for White
- **Inverse Kinematics** — Converts board coordinates into precise shoulder and elbow angles
- **Serial Communication** — Sends real-time servo commands to an Arduino via serial port
- **Interactive Gameplay** — Supports human vs. robot gameplay (human plays Black)
- **Board Validation** — Validates all moves using the `python-chess` library

---

## 🔧 Hardware Requirements

| Component | Details |
|-----------|---------|
| Robot Arm | 2-joint arm with arm lengths of 20 cm each |
| Microcontroller | Arduino (connected via USB serial) |
| Servo Motors | 3 servos (Base, Shoulder, Elbow) |
| Chessboard | Physical board aligned with the arm's coordinate system |

---

## 💻 Software Requirements

- Python 3.7+
- [Stockfish Chess Engine](https://stockfishchess.org/download/) (Windows x86-64 AVX2 build or compatible)
- Arduino IDE (for uploading firmware to the Arduino)

### Python Libraries

```bash
pip install pyserial chess
```

---

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/chess-robot-arm.git
   cd chess-robot-arm
   ```

2. **Install Python dependencies**
   ```bash
   pip install pyserial chess
   ```

3. **Download Stockfish**  
   Download the Stockfish binary for your platform from [stockfishchess.org](https://stockfishchess.org/download/).

4. **Upload Arduino firmware**  
   Upload your servo control sketch to the Arduino using the Arduino IDE.

---

## ⚙️ Configuration

Before running the script, update the following values in the code:

### 1. Stockfish Path
```python
engine_path = "C:/users/ASUS/Desktop/stockfish/stockfish-windows-x86-64-avx2.exe"
```
Replace with the actual path to your Stockfish executable.

### 2. Serial Port
```python
serial_connection = connect_to_robot("COM9")
```
Replace `"COM9"` with the serial port your Arduino is connected to (e.g., `"COM3"` on Windows, `"/dev/ttyUSB0"` on Linux/macOS).

### 3. Arm Lengths
```python
robot = ChessRobotArm(20, 20)
```
Update `20, 20` with the actual lengths (in cm) of your robot arm's segments.

### 4. Board Offset & Square Size
```python
SQUARE_SIZE = 3.2   # cm per square
offset = 12         # board offset from arm base
```
Adjust these to match your physical chessboard placement.

---

## ▶️ Usage

Run the main script:
```bash
python chess_robot.py
```

**Gameplay loop:**
1. Stockfish calculates and displays its move (White).
2. The robot arm physically moves to the source square, then the destination square.
3. Press **Enter** after the robot completes its move.
4. Enter your move in **UCI format** (e.g., `e7e5`) when prompted.
5. Repeat until the game is over.

---

## ⚙️ How It Works

### Coordinate Mapping
Each chess square is mapped to physical (x, y) coordinates using a file map (`filemap`) and rank offsets. The `SQUARE_SIZE` and `offset` constants calibrate the arm's reach to the board layout.

### Inverse Kinematics
The `ChessRobotArm` class computes joint angles using standard 2-joint inverse kinematics:

- **Elbow angle** → derived from the law of cosines
- **Shoulder angle** → derived using `atan2` and the elbow offset
- **Base angle** → computed from the square's (x, y) position relative to the arm's base

### Serial Commands
Joint angles are sent to the Arduino in this format:
```
B:{base_angle:.2f} S:{shoulder_angle:.2f} E:{elbow_angle:.2f}
```

---

## 📁 Project Structure

```
chess-robot-arm/
│
├── chess_robot.py       # Main script
├── README.md            # This file
└── requirements.txt     # Python dependencies
```

---

## ⚠️ Known Limitations

- **Captures not handled** — The current implementation does not remove captured pieces from the board before moving.
- **Promotions not handled** — Pawn promotion moves may cause errors.
- **Single game session** — The script exits after game over; restart required for a new game.
- **Hardcoded path** — Stockfish path is hardcoded and must be updated per machine.
- **No error recovery** — If the serial connection drops mid-game, the script will need to be restarted.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
