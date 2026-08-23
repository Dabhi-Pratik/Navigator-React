# 🧭 Navigator-React

A multi-page website built with **React**, **React Router DOM v7**, and **React-Bootstrap**, created to practice client-side routing, nested layouts, and reusable UI components.

**🔗 Live Demo:** [navigator-router-react.vercel.app](https://navigator-router-react.vercel.app)
**📦 Repository:** [github.com/Dabhi-Pratik/Navigator-React](https://github.com/Dabhi-Pratik/Navigator-React)
Video:
---

## 📖 About the Project

**Navigator-React** is a responsive multi-page web app that demonstrates how to structure a React application using **`react-router-dom`**'s `createBrowserRouter` API with a shared layout (Header + Footer) and nested child routes. It was built as a hands-on project to understand:

- How client-side routing works in React (no page reloads between "pages")
- How to create a shared layout using `<Outlet />` so the Header/Footer persist across routes
- How to build clean, responsive UI quickly using React-Bootstrap components
- How to handle unknown routes with a custom 404 error page

The site itself is a simple business/agency-style template with a Home, About, Services, and Products page.

---

## ✨ Features

- 🧭 **Client-side routing** with `react-router-dom` (v7) using `createBrowserRouter`
- 🗂️ **Shared layout system** — Header and Footer wrap every page via a `MainLayout` + `<Outlet />`
- 🏠 **Home page** — hero banner, feature highlights, services preview, and call-to-action sections
- ℹ️ **About page** — company intro, "why choose us" cards, mission statement, and stats counter
- 🛠️ **Services page** — dynamically rendered service cards from a data array
- 🛒 **Products page** — dynamically rendered product cards with name, price, and description
- 🚫 **Custom 404 page** — friendly error page with a "Go Back Home" button for unmatched routes
- 📱 **Fully responsive UI** built entirely with **React-Bootstrap** components (Navbar, Container, Row/Col, Card, Button)
- ⚡ **Fast dev/build experience** powered by **Vite**

---

## 📸 Screenshots

> Add your screenshots to a `screenshots/` folder in the repo root and update the paths below.

| Home Page | About Page |
|---|---|
| <img width="1919" height="948" alt="image" src="https://github.com/user-attachments/assets/b026c39b-04ea-4a61-8610-d2a78fce7bf8" /> | <img width="1919" height="953" alt="image" src="https://github.com/user-attachments/assets/893832da-196f-4fa3-a544-bc826f5e8b77" />


| Services Page | Products Page |
|---|---|
| <img width="1919" height="959" alt="image" src="https://github.com/user-attachments/assets/7a0c3f84-f3c0-4a1b-80b4-5893a68ddd81" /> | <img width="1919" height="951" alt="image" src="https://github.com/user-attachments/assets/ee994f77-0851-4a97-a065-d5b3f3a3063e" />


---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Library | [React 19](https://react.dev/) |
| Routing | [React Router DOM v7](https://reactrouter.com/) |
| UI Framework | [React-Bootstrap](https://react-bootstrap.github.io/) + [Bootstrap 5](https://getbootstrap.com/) |
| Build Tool | [Vite](https://vitejs.dev/) |
| Linter | [Oxlint](https://oxc.rs/) |
| Deployment | [Vercel](https://vercel.com/) |

---

## 📂 Project Structure

```
Navigator-React/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/
│   │   └── hero.png
│   ├── Components/
│   │   ├── Header.jsx        # Navbar with route links
│   │   ├── Footer.jsx        # Footer with company info & quick links
│   │   ├── Home.jsx          # Landing page
│   │   ├── About.jsx         # About page
│   │   ├── Service.jsx       # Services page (data-driven cards)
│   │   ├── Product.jsx       # Products page (data-driven cards)
│   │   └── Error.jsx         # 404 Not Found page
│   ├── Router/
│   │   └── MainLayout.jsx    # Shared layout using <Outlet />
│   ├── App.jsx                # Router configuration (createBrowserRouter)
│   ├── main.jsx                # App entry point
│   └── index.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## 🧭 Routes

| Path | Component | Description |
|---|---|---|
| `/` | `Home.jsx` | Landing page with hero, features, and services preview |
| `/about` | `About.jsx` | Company info, mission, and stats |
| `/service` | `Service.jsx` | List of offered services |
| `/product` | `Product.jsx` | List of products |
| `*` (any unmatched route) | `Error.jsx` | Custom 404 page |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm (comes with Node.js)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Dabhi-Pratik/Navigator-React.git
   cd Navigator-React
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:5173` (default Vite port).

### Other Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the local development server with hot reload |
| `npm run build` | Builds the app for production into the `dist/` folder |
| `npm run preview` | Locally preview the production build |
| `npm run lint` | Runs Oxlint to check code quality |

---

## 🌱 What I Learned / Practiced

- Setting up `createBrowserRouter` with nested routes and an `errorElement`
- Using `<Outlet />` to render child routes inside a persistent layout
- Highlighting the active nav link with React Router's `NavLink`
- Building reusable, data-driven UI (services & products rendered from arrays)
- Styling a full responsive site quickly using React-Bootstrap's grid and components

---

## 🗺️ Roadmap / Ideas for Improvement

- [ ] Add real product/service images instead of placeholders
- [ ] Add a working Contact page with a form
- [ ] Add page transition animations
- [ ] Add dark mode toggle
- [ ] Deploy environment-based configuration

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Feel free to check the [issues page](https://github.com/Dabhi-Pratik/Navigator-React/issues).

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Pratik Dabhi**

- GitHub: [@Dabhi-Pratik](https://github.com/Dabhi-Pratik)

---

⭐️ If you found this project useful, consider giving it a star on GitHub!
