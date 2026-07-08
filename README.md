# 🍽️ Al Bahja — Restaurant Website

A responsive, multi-page website for **Al Bahja**, a traditional Moroccan restaurant. Built with plain **HTML5** and **CSS3** — no frameworks, no build step — as a hands-on exercise in semantic markup, responsive layout, and clean separation of content and style.

> 🎓 Originally built as an academic project for the *Programmation Web* module at **EMSI** (École Marocaine des Sciences de l'Ingénieur), 2024–2025.

---

## ✨ Features

- **4 fully-linked pages** — Home, About, Contact, and Reservation
- **Responsive layout** with a mobile-first `About` page (flex-based, breakpoint at `768px`)
- **Online reservation form** (name, date, time, guest count)
- **Contact form** with restaurant info (address, phone, email, hours)
- **Menu showcase** with hover animations on menu cards
- **W3C-validated HTML** — no markup errors or warnings
- Clean, warm color palette (`#1c4444` deep teal, `#d4a373` terracotta, `#f0ede6` sand)


---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Styling, Flexbox layout, hover/transition effects |

No JavaScript, frameworks, or dependencies — the entire site runs on static HTML/CSS.

---

## 📁 Project Structure

```
al-bahja-restaurant/
├── index.html              # Home page
├── about.html               # About page
├── contact.html              # Contact page
├── reservation.html          # Reservation page
├── css/
│   ├── style.css             # Global styles (home, nav, footer, menu)
│   ├── about.css              # About page styles
│   ├── contact.css             # Contact page styles
│   └── reservation.css          # Reservation page styles
├── images/
│   ├── README.md               # List of expected image assets
│   └── ...                      # Logo, food photos, social icons
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

No build tools or installation required — it's static HTML/CSS.

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/al-bahja-restaurant.git
   cd al-bahja-restaurant
   ```

2. **Add the image assets**
   This repo ships without binary image files. See [`images/README.md`](images/README.md) for the exact list of filenames expected by the HTML, and drop your own images into the `images/` folder.

3. **Open it in your browser**
   Simply open `index.html` directly, or serve it locally for a more realistic experience:
   ```bash
   # Python 3
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

   *(Recommended for VS Code users: the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension gives you auto-reload on save.)*

---

## 🗺️ Pages Overview

| Page | File | Description |
|---|---|---|
| Home | `index.html` | Hero section, food highlights, featured menu, footer with newsletter |
| About | `about.html` | Restaurant story and stats (clients served, food categories) |
| Contact | `contact.html` | Address, phone, email, hours + contact form |
| Reservation | `reservation.html` | Table booking form (name, date, time, guests) |

---

## ✅ Validation

All pages pass **W3C Markup Validation** with no errors or warnings, checked via the [Nu Html Checker](https://validator.w3.org/nu/).

---

## 🔭 Roadmap / Possible Improvements

- [ ] Hook up the reservation and contact forms to a real backend or a service like Formspree
- [ ] Add JavaScript form validation and success/error states
- [ ] Replace fixed `position: absolute` hero images with a fully fluid responsive layout
- [ ] Add a mobile hamburger navigation menu
- [ ] Deploy via GitHub Pages / Netlify

---

## 🤝 Contributing

This started as a student project, but suggestions and pull requests are welcome. Feel free to open an issue if you spot a bug or have an improvement idea.

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

---

## 👥 Authors

- **Marouane Younsi**
- **Mouad Mezyan**

Supervised by **Pr. Nouhaila Moussammi** — EMSI, Programmation Web module, 2024–2025.
