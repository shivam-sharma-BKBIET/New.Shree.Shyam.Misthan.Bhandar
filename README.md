# Shree Shyam Misthan Bhandar

![React](https://img.shields.io/badge/Frontend-React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Build-Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![JavaScript](https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

An e-commerce website for a traditional Indian sweets business, built around product browsing, customer accounts, checkout and order management. It demonstrates a modular full-stack storefront rather than a static landing page.

## Application workflows

| Area | Pages and modules |
| --- | --- |
| Storefront | Home, product catalog, product details, about and contact |
| Shopping | Wishlist, checkout and order tracking |
| Account | Registration, login, password recovery and profile |
| Administration | Admin login and admin dashboard |
| Backend | API endpoint, server routes, models and services |

## Architecture

```mermaid
flowchart LR
    A[Customer storefront] --> B[React / Vite frontend]
    C[Admin dashboard] --> B
    B --> D[Application API]
    D --> E[Server routes and services]
    E --> F[Data models]
```

## Repository structure

- `src/pages/`: customer and administrator pages
- `src/components/`: reusable UI components
- `src/context/`: shared application state
- `src/data/` and `src/utils/`: data and utility modules
- `server/`: backend application, models, routes and services
- `api/`: deployment API entry point
- `public/`: static assets
- `vercel.json`: deployment configuration

## Local development

```bash
git clone https://github.com/shivam-sharma-BKBIET/New.Shree.Shyam.Misthan.Bhandar.git
cd New.Shree.Shyam.Misthan.Bhandar
npm install
npm run dev
```

For backend-dependent features, install the server dependencies separately and configure the environment using `server/.env.example`. Run the server's documented package scripts. Keep credentials, customer data and API keys out of version control.

## QA checklist

- Browse the catalog and open a product detail page.
- Check responsive layout and navigation.
- Verify login, registration and form validation using test accounts.
- Exercise wishlist, checkout and order tracking with a test order (not a real purchase).
- Verify administrative access controls and error states in a development environment.

## Author

Shivam Sharma · [GitHub](https://github.com/shivam-sharma-BKBIET) · [LinkedIn](https://www.linkedin.com/in/shivam-sharma-91123127b/)
