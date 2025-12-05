# Search-Autocomplete

## 📌 Project Overview

Search-Autocomplete is a **React JS frontend project** that provides **real-time suggestions** as the user types.  
It uses **State**, **API Fetch**, beautiful UI, and smooth animations for a modern autocomplete experience.

---

## 📁 Folder Structure
```
search-autocomplete/
│── public/
│   ├── vite.svg
│   └── screenshot/
│       ├── s1.png
│       └── s2.png
│
│── src/
│   ├── assets/
│   │   └── react.svg
│   ├── components/
│   │   ├── SearchBox.jsx
│   │   └── SearchBox.css
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
│── package.json
│── package-lock.json
│── vite.config.js
│── index.html
│── README.md
```

---

## 🖼 Screenshots
All page screenshots are available inside:

```
public/screenshots/
```

- **Home Page (s1.png)**
- ![image alt](https://github.com/happypatel200/Search-Autocomplete/blob/5e8746f13b9d5351a4eac728f30894e4514cc70f/s1.png)

- **Suggestions List (s2.png)**
- ![image alt](https://github.com/happypatel200/Search-Autocomplete/blob/5e8746f13b9d5351a4eac728f30894e4514cc70f/s2.png)

---

## ⭐ Functionalities Explanation

### ✔ 1. Live Search (Autocomplete)
- User types in search bar
- API fetch triggers after each keystroke
- Real-time suggestions show instantly

### ✔ 2. State Management
Used `useState` for:
- `query` → input value
- `suggestions` → list of items from API
- `loading` → loader while fetching

### ✔ 3. API Fetch
Uses:
```
https://dummyjson.com/products/search?q=
```
Fetches result dynamically based on user input.

### ✔ 4. UI Features
- Close (X) icon to clear search
- Smooth dropdown animation
- Hover effect on each suggestion
- Professional color theme

### ✔ 5. Fully Responsive
Works on:
- Desktop  
- Tablet  
- Mobile  

---

## 🚀 How to Start / Run the Project

### 1️⃣ Install dependencies
```
npm install
```

### 2️⃣ Run development server
```
npm run dev
```

### 3️⃣ Open project in browser
```
http://localhost:5173/
```

---

## 🧑‍💻 Tech Stack
- React JS  
- Vite  
- CSS3  
- Fetch API  

---

## 👨‍💻 Developer
Frontend Developer (React JS)
