Welcome to the for-my-valentine wiki!

# 💘 For My Valentine

A fun and cute Valentine’s Day web project that lets you create **personalized date proposals** and share them through a custom link 💝  
Built to deliver smiles, vibes, and a little magic ✨

---

## ✨ Features

- 💌 **Link Generator**  
  Create a custom link using **your name** and **your Valentine’s name**.

- 💕 **Personalized Experience**  
  The page greets your Valentine by name and **skips inputs automatically** when details are already provided via the link.

- ✨ **Vibe Match**  
  A fun compatibility calculator based on the **first letter of their name**.

- 📅 **Date Planner**  
  Fully interactive date planner:
  - Food 🍕  
  - Location 📍  
  - Movie 🎬  
  - Time ⏰  

- 💾 **Auto-Save**  
  All responses are safely stored in the browser using **LocalStorage**.

- 📥 **Downloadable Plan**  
  Once completed, the date plan is **automatically downloaded** as a `.txt` file for memories 💖

---

## 🌸 Live Demo

👉 **Live Demo:**  
_https://ishandhakalofficial.github.io/for-my-valentine/_

---

## 🛠 Tech Used

- **HTML5 & CSS3**  
  Animations, Glassmorphism UI, responsive layout

- **JavaScript (ES6+)**  
  Application logic, LocalStorage handling, URL parsing, and dynamic UI updates

---

## 📂 Project Structure
for-my-valentine/
│
├── index.html # Main application & UI
├── js/
│ ├── app.js # Core logic, URL handling, UI interactions
│ └── responses.js # Data persistence & storage logic
│
├── README.md # Documentation
├── LICENSE # MIT License
├── .gitignore # Git ignore rules
├── CONTRIBUTING.md # Contribution guidelines
└── CODE_OF_CONDUCT.md # Community standards


---

## 🚀 How to Use

1. **Open the App**  
   You’ll see the **“Create Your Valentine Link”** screen.

2. **Generate the Link**  
   Enter:
   - Your Name  
   - Their Name  
   A special shareable URL will be created.

3. **Send It 💌**  
   Share the generated link with your Valentine.

4. **They Click the Link**  
   - They see a personalized greeting  
     👉 *“Hey [Name]”*  
   - Play the **Vibe Match** game  
   - Plan the date (Food, Place, Time, Movie)  
   - Click **“Make it Official” 💖**

5. **View Responses (Developer Mode)**  
   - Open the app on the **same device**
   - Open Developer Tools → Console  
   - Run:
     ```js
     getResponses()
     ```
   - A backup `.txt` file is also downloaded automatically.

---

## 📧 Getting Responses via Email

Since this is a **static project**, you can receive responses via email using **Formspree** (Free).

### Steps:
1. Visit **Formspree.io** and create an account.
2. Create a new form named **“Valentine App”**.
3. Copy your Form Endpoint  
   (Example: `https://formspree.io/f/xyz123`)
4. Open:
5. Find:
```js
const EMAIL_ENDPOINT = "";
6. Paste your Formspree URL inside the quotes. Save & Deploy 🚀
7. Now every “Yes” lands directly in your inbox 💌



📜 License

MIT License © 2026 Ishan Dhakal

❤️ Footer

Created with love by Ishan Dhakal
