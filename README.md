# 🔐 OIBSIP — PassForge: Random Password Generator

> **OIBSIP Python Programming Internship Project**
> Developed by **Antariksh Dilkhush Sawarbandhe**

---

## 📌 Project Overview

PassForge is a **full-stack Random Password Generator** built with Python (Flask) on the backend and a premium dark glassmorphism web UI on the frontend. It generates cryptographically secure passwords using Python's built-in `secrets` module — the same module used for generating cryptographic keys.

No passwords are stored, logged, or transmitted. Everything happens in real time, on demand.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎛️ Custom Length | Slider from 4 to 64 characters |
| 🔡 Char Types | Uppercase, Lowercase, Numbers, Symbols |
| 📊 Strength Meter | Weak → Medium → Strong → Very Strong |
| 📋 One-Click Copy | Copies to clipboard instantly |
| 🔁 Regenerate | Generate a new password with the same settings |
| 📜 History | Last 5 passwords shown in session |
| ❌ Clear | Reset the output field |
| 📱 Responsive | Works on mobile, tablet, and desktop |
| 💡 Security Tips | Built-in guidance section |
| ⌨️ Keyboard Shortcut | `Ctrl+Enter` / `Cmd+Enter` to generate |

---

## 🛠️ Technologies Used

- **Backend:** Python 3, Flask, `secrets` module, `string` module
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Fetch API)
- **Design:** Dark glassmorphism, CSS animations, Google Fonts (Inter + Space Grotesk)

---

## 📁 Folder Structure

```
oibsip-password-gen/
│
├── app.py                 # Flask backend & API routes
├── requirements.txt       # Python dependencies
├── README.md              # This file
│
├── templates/
│   └── index.html         # Main HTML page
│
└── static/
    ├── style.css          # Premium dark UI styles
    └── script.js          # Frontend logic & API calls
```

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (comes with Python)
- VS Code (recommended)

### Step 1 — Clone or download this project

Download and extract the project folder, then open it in VS Code.

### Step 2 — (Optional) Create a virtual environment

```bash
python -m venv venv
```

**Activate it:**

- **Windows:** `venv\Scripts\activate`
- **Mac/Linux:** `source venv/bin/activate`

### Step 3 — Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Run the app

```bash
python app.py
```

### Step 5 — Open in browser

Visit: [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## 🔌 API Reference

### `POST /generate-password`

**Request body (JSON):**
```json
{
  "length": 16,
  "uppercase": true,
  "lowercase": true,
  "numbers": true,
  "symbols": false
}
```

**Response (JSON):**
```json
{
  "password": "Xq8@Jb2Ys&L",
  "strength": "Strong"
}
```

**Error response:**
```json
{
  "error": "Please select at least one character type."
}
```

---

## 🖼️ Screenshots

> _Add screenshots of your running project here for internship submission._

1. **Hero Section** — Full-screen animated landing with live demo card
2. **Generator Panel** — Slider, checkboxes, generate button
3. **Output Panel** — Generated password, strength meter, copy button
4. **History Section** — Last 5 passwords with copy buttons
5. **Mobile View** — Responsive stacked layout

---

## 🔧 Troubleshooting

| Problem | Solution |
|---|---|
| `ModuleNotFoundError: No module named 'flask'` | Run `pip install flask` |
| Port 5000 already in use | Change `app.run(port=5001)` in `app.py` |
| Copy button doesn't work | Use `http://127.0.0.1:5000` (not `localhost`) |
| Page not loading | Ensure `app.py` is running and check terminal for errors |
| Fonts not loading | Ensure you have an internet connection (Google Fonts CDN) |

---

## 🔐 Security Notes

- Passwords are generated using Python's `secrets.choice()` — a cryptographically strong random source
- At least one character from each selected type is guaranteed in the output
- No data is stored, logged, or sent anywhere
- The app runs entirely on your local machine

---

## 📬 Contact

**Antariksh Dilkhush Sawarbandhe**
OIBSIP Python Programming Internship

---

## 📄 License

This project is developed for internship purposes under OIBSIP. Free to use and modify for learning.
