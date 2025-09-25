# 🚀 React Kolkata

Official website for the **React Kolkata** community.

- 🌐 Website: [reactkolkata.com](https://reactkolkata.com)
- 📅 Events: [lu.ma/reactkolkata](https://lu.ma/reactkolkata)

---

## ✨ Features

- **Next.js**: Framework for server-rendered React applications.
- **TypeScript**: Static typing for improved development experience.
- **Tailwind CSS**: Utility-first CSS framework for styling.
- **ESLint & Prettier**: Ensure code quality and consistent formatting.
- **Husky**: Pre-commit hooks for linting and formatting checks.
- **Docker Support**: Run the app inside containers.

  ```bash
  # Start the application using Docker
  docker-compose up

  # This will:
  # 1. Build the application container
  # 2. Install dependencies
  # 3. Start the development server
  # 4. Make the app available at http://localhost:3000

- **Internationalization (i18n)**: Built-in support for multiple languages using ```next-intl```.
- **Testing**: Includes both **Vitest** (unit/integration) and **Playwright** (E2E).


## 🛠Getting Started

### Prerequisites

- Node.js 20+
- pnpm (install with ``` npm install -g pnpm ```)
- (Optional) Docker and docker-compose

### Installation

Clone the repository and install dependencies:
```bash
git clone https://github.com/reactplay/react-kolkata.git
cd react-kolkata
pnpm install
```
### Run locally
```bash
pnpm dev
```
This app will be live at The app will be live at 👉 http://localhost:3000

### Run with Docker
```bash
docker-compose up
```

## Internationalization (i18n)
This project supports multiple languages using **next-intl**.

Translation files are stored in ```content/``` (```en.json```, ```fr.json```, etc.).

To add a new language:

Add a new JSON file in ```content/```.

Add the language code to the ```locales``` array in ```navigation.ts```.

Example usage in a component:

``` tsx
import { useTranslations } from "next-intl";

const t = useTranslations("Home");

<h1>{t("welcomeMessage")}</h1>
```

## 🧪 Testing

### Run unit/integration tests (Vitest)
```bash
pnpm vitest
```
### Run end-to-end tests (Playwright)
```bash
pnpm playwright
```

Configs can be found in:

- vitest.config.mts
- playwright.config.ts

## 📦 Scripts
```bash
pnpm dev           # start dev server
pnpm build         # production build
pnpm start         # run built app
pnpm lint          # lint the codebase
pnpm test          # run all tests
docker-compose up  # run with Docker
```

## 🤝 Contributing

Contributions are always welcome! 🎉

1. Fork this repo and create a branch:
```bash
git checkout -b docs/readme-refresh
```

2. Make your changes and test locally.

3. Commit using the required format:
```bash
git commit -m "docs(readme): improve structure and add lu.ma link"
````

4. Push your branch and open a Pull Request.


See [CONTRIBUTING.md](https://github.com/CreoWis/next-js-launchpad/blob/main/CONTRIBUTING.md) for ways to get started.

Please adhere to this project's [code of conduct](https://github.com/CreoWis/next-js-launchpad/blob/main/CODE_OF_CONDUCT.md).


## 📸 Preview

![React Kolkata Homepage](./public/images/React-Kolkata-homepage.png)

## Acknowledgements

- [Next.JS](https://nextjs.org/)
- [TailwindCSS](https://tailwindcss.com/)
