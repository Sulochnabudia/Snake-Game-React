# 🐍 Responsive Snake Game (React + Vite)

A classic, interactive browser-based Snake Game built with **React** and **Vite**. Designed with a sleek dark neon theme, progressive speed mechanics, and responsive on-screen D-pad controls for seamless play on both desktop and mobile devices.

Run And Play ➜  Local:   http://localhost:5173/

## 🚀 Live Demo
🔗 **[Play Live on Vercel](#)**  ➜   (https://snake-game-react-eight-woad.vercel.app/)

---

## ✨ Features
- **Dual Controls:** Play smoothly using desktop keyboard arrow keys or mobile-friendly on-screen directional buttons (`UP`, `DOWN`, `LEFT`, `RIGHT`).
- **Progressive Difficulty:** The snake's movement speed automatically increases each time it eats food.
- **Collision & Boundary Detection:** Accurate detection for wall boundaries and self-collision with instant Game Over score alerts.
- **Responsive Design:** Adapts cleanly across desktop monitors and mobile viewports (`360px` and above).

---

## 🛠️ Tech Stack
- **Frontend:** React.js (Component Architecture & State Management)
- **Build Tool:** Vite
- **Styling:** Custom CSS3 & Media Queries

---

## 📂 Project Structure
```text
snake-game-react/
├── public/
├── src/
│   ├── components/
│   │   ├── Button.jsx
│   │   ├── Button.css
│   │   ├── Food.jsx
│   │   ├── Menu.jsx
│   │   ├── Menu.css
│   │   └── Snake.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── README.md
```

---

## 💻 Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```

2. **Navigate to the project folder:**
   ```bash
   cd snake-game-react
   ```

3. **Install dependencies:**
   ```bash
   npm install
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```

---

## 🎮 How to Play
1. Click **start game** on the main menu screen.
2. Guide the red snake toward the white food dots to grow longer and increase your score.
3. Avoid hitting the red border walls or running into the snake's own body!
