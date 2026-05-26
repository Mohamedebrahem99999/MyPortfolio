# 🌐 Mohamed Ebrahim — Frontend Developer Portfolio

A personal portfolio website showcasing my skills, services, and projects as a Frontend Developer. Built with pure HTML and TailwindCSS, fully responsive across all screen sizes.

---

## 🔗 Live Demo

> _Add your GitHub Pages / Netlify / Vercel link here_

---

## 📸 Preview

> _Add a screenshot of your portfolio here_

---

## ✨ Features

- **Animated Hero Section** — Smooth text-step animation cycling between name and title
- **About Section** — Personal introduction with social contact links
- **Services Section** — Auto-scrolling card carousel showcasing offered services
- **Works Section** — Project cards with live demo and GitHub repo links
- **Contact Form** — Functional form connected to Google Sheets via Google Apps Script
- **Fully Responsive** — Mobile-first design that works on all screen sizes
- **Dark Theme** — Sleek slate/cyan color palette throughout

---

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Structure & markup |
| TailwindCSS | Styling & responsive layout |
| JavaScript | Form handling & DOM interaction |
| Font Awesome 7 | Icons |
| Google Apps Script | Contact form backend |

---

## 📁 Project Structure

```
portfolio/
├── index.html               # Main HTML file
├── output.css               # Compiled TailwindCSS output
├── images/
│   ├── MyImage.png          # Profile photo
│   ├── My_photo_background.jpg  # Hero background (mobile)
│   ├── BG-Img.jpeg          # Hero background (desktop)
│   ├── Botol.png            # Project screenshot
│   ├── IT-Company.png       # Project screenshot
│   ├── Password-Generator.png   # Project screenshot
│   ├── Frontend-Development-Services-714x430.webp
│   ├── responsive_web_design.webp
│   ├── Tailwind.jpeg
│   └── Figma-to-code.png
└── README.md
```

---

## 🚀 Getting Started

### Option 1 — Open directly
Just open `index.html` in your browser. No build step needed if you're using the precompiled `output.css`.

### Option 2 — Recompile Tailwind (if you modify classes)

```bash
# Install Tailwind CLI
npm install -D tailwindcss

# Watch and recompile
npx tailwindcss -i ./input.css -o ./output.css --watch
```

---

## 📬 Contact Form Setup

The contact form submits to a **Google Apps Script** endpoint that saves entries to a Google Sheet.

To set it up yourself:
1. Create a new Google Sheet
2. Go to **Extensions → Apps Script** and paste your handler script
3. Deploy as a Web App (set access to **Anyone**)
4. Replace the `scriptUrl` in the `<script>` tag at the bottom of `index.html` with your deployment URL

---

## 📌 Projects Showcased

| Project | Live Demo | Repo |
|---|---|---|
| Botol Landing Page | [Live](https://mohamedebrahem99999.github.io/Botol/) | [GitHub](https://github.com/Mohamedebrahem99999/Botol) |
| IT Company Page | [Live](https://mohamedebrahem99999.github.io/IT-Company--Software-Company-Business-Website/) | [GitHub](https://github.com/Mohamedebrahem99999/IT-Company--Software-Company-Business-Website) |
| Password Generator | [Live](https://mohamedebrahem99999.github.io/password-generator-page/) | [GitHub](https://github.com/Mohamedebrahem99999/password-generator-page) |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Made with ❤️ by <a href="https://github.com/Mohamedebrahem99999">Mohamed Ebrahim</a></p>
