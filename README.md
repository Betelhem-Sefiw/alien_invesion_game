## 📚 Learning Source
This project was developed while following the **"Python Crash Course"** book by **Eric Matthes**.
# 🚀 Alien Invasion Game

A classic arcade-style **Alien Invasion** game built using **Python and Pygame**.  
The player controls a spaceship, shoots bullets at incoming alien fleets, earns points, advances through levels, and tries to achieve the highest score.

This project was developed while learning game development concepts from *Python Crash Course* and expanding my Python programming skills.

---

## 🎮 Game Preview

(Add your screenshot here)

Example:

![Alien Invasion Gameplay](in the images folder)

---

## ✨ Features

### Player Controls
- Move the spaceship left and right
- Shoot bullets using the keyboard
- Smooth ship movement

### Alien System
- Randomly generated alien fleets
- Aliens move horizontally and vertically
- Collision detection between bullets and aliens
- New alien fleet appears after completing a level

### Scoring System
- Earn points by destroying aliens
- High score tracking
- Score updates dynamically during gameplay
- Level-based scoring system

### Level System
- Levels increase after destroying all aliens
- Game difficulty increases gradually
- Alien speed increases with each level

### Lives System
- Displays remaining ships
- Player loses a ship when aliens reach the ship
- Game ends when all ships are lost

### User Interface
- Score display
- High score display
- Level indicator
- Play button
- Remaining lives display

---

## 🛠️ Technologies Used

- **Python 3.12**
- **Pygame 2.6.1**

---

## 📂 Project Structure
Alien-Invasion/
│
├── images/
│ └── ship.bmp
│ └── alien.bmp
│
├── Alien_invation.py # Main game file
├── settings.py # Game settings
├── ship.py # Ship class
├── alien.py # Alien class
├── bullet.py # Bullet class
├── game_stats.py # Game statistics
├── scoreboard.py # Score and level display
├── button.py # Play button
├── game_functions.py # Game functions
│
└── README.md

---

## ▶️ How to Run the Game

### 1. Clone the repository


    git clone https://github.com/your-username/Alien-Invasion.git
    2. Navigate into the project folder
    cd Alien-Invasion
    3. Install Pygame
    pip install pygame
    4. Run the game
    python Alien_invation.py

🎯 Controls
| Key           | Action       |
| ------------- | ------------ |
| ← Left Arrow  | Move left    |
| → Right Arrow | Move right   |
| Space         | Fire bullets |
| Q             | Quit game    |
📈 Future Improvements

Planned features:

🔊 Add sound effects and background music
💥 Add explosion animations
👾 Add different alien types
🛡️ Add power-ups
🏆 Add achievements system
🎨 Improve game graphics
🌐 Add online leaderboard
📚 Learning Objectives

Through this project I practiced:

Object-oriented programming (OOP)
Classes and inheritance
Pygame sprites and groups
Event handling
Collision detection
Game loops
File organization
Debugging Python applications
👩‍💻 Author

Betelhem Sefiw

Software Engineering Student
Interested in Python, Web Development, Artificial Intelligence, and Software Engineering.

📜 License

This project is for educational purposes and learning.


### Before pushing to GitHub:
I recommend adding:
1. A screenshot of your running game:

images/gameplay.png


2. A GIF showing gameplay:

assets/demo.gif


3. A better repository name:

alien-invasion-pygame


This will look much stronger as a portfolio project.
