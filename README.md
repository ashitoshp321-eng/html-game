Link:-https://htmlgame-umber.vercel.app/
# 🐍 Snake Game

A classic and responsive **Snake Game** built using **HTML, CSS, and JavaScript**.
Control the snake, eat food, grow longer, and try to beat your high score!

---

## 🚀 Features

* 🎮 Smooth snake movement
* 🍎 Random food generation
* 📈 Score tracking system
* 🏆 High score saved using Local Storage
* 🔄 Restart game functionality
* 🎨 Modern dark UI design
* ⌨️ Keyboard controls with arrow keys
* 💻 Fully browser-based game

---

## 🛠️ Technologies Used

* **HTML5** – Structure of the game
* **CSS3** – Styling and responsive UI
* **JavaScript (Vanilla JS)** – Game logic and interactions
* **Canvas API** – Rendering the snake and food

---

## 📂 Project Structure

```bash
snake-game/
│
├── index.html
└── README.md
```

---

## 🎯 How to Play

1. Open the game in your browser.
2. Use the arrow keys to move the snake:

   * ⬆️ Up
   * ⬇️ Down
   * ⬅️ Left
   * ➡️ Right
3. Eat the red food blocks to increase your score.
4. Avoid:

   * Hitting the walls
   * Colliding with yourself
5. Try to achieve the highest score possible!

---

## ▶️ Run the Project

Simply open the `index.html` file in any modern browser.

Or use VS Code Live Server:

```bash
Right Click → Open with Live Server
```

---

## 📸 Game Preview

* Dark modern interface
* Green snake with smooth gameplay
* Real-time score updates

---

## 🧠 Game Logic Overview

### Snake Movement

The snake moves continuously using JavaScript intervals.

### Collision Detection

The game ends when:

* Snake touches the wall
* Snake collides with itself

### Food System

Food appears randomly on the canvas and never spawns on the snake body.

### High Score

High scores are stored using:

```javascript
localStorage
```

So the score remains saved even after refreshing the browser.

---

## 🔄 Restart Feature

A restart button is included to instantly start a new game without refreshing the page.

---

## 🌟 Future Improvements

* Mobile touch controls
* Sound effects
* Difficulty levels
* Pause/Resume feature
* Game speed increase
* Multiplayer mode

---

## 👨‍💻 Author

Developed with ❤️ using HTML, CSS, and JavaScript.

---

## 📜 License

This project is open-source and free to use for learning purposes.
