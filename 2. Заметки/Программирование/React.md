# React

> **React** — это библиотека JavaScript, которая используется для создания пользовательского интерфейса, в частности одностраничных приложений, где контент обновляется динамически, не требуя полной перезагрузки страницы. React значительно позволяет разработчикам создание динамических и интерактивных веб-приложений.
 
React отвечает в основном за компоненты и их состояние; сборку, dev-сервер, маршрутизацию, SSR и т. п. дают отдельные инструменты.

Первоначально React предназначался для веба, для создания веб-сайтов, однако позже появилась платформа **React Native**, которая уже предназначалась для мобильных устройств.

! Create React App официально deprecated, заменён на `create-react-router`.

## [Ubuntu](../Операционные%20системы/Linux/Ubuntu/Ubuntu.md)

```sh
sudo apt install nodejs
sudo apt install npm
```

## Get Started

```sh
node -v
npm --version

# https://reactrouter.com/start/framework/installation
npx create-react-router@latest my-react-app
npx create-react-router@latest my-react-app --template remix-run/react-router-templates/node-custom-server

npx create-expo-app@latest

# Здесь:
# my-react-app — имя проекта
# --template react — указываем, что хотим шаблон React

# ручная сборка, страницы без маршрутизации
# https://purpleschool.ru/knowledge-base/react/integration/vite-js-react
npm create vite@latest my-react-app -- --template react
# npm create vite@latest my-react-app -- --template react-ts

cd my-react-app
npm install
npm run dev
# ???
# npm run build
```

- https://metanit.com/web/react/1.1.php
- https://react.dev/learn/creating-a-react-app

## [Docker](../Контейнеры/Docker.md)

```sh
docker build -t my-react-app .
# Run the container
docker run -p 3000:3000 my-react-app
```

## Библиотеки

Ant Design
Radix UI + Tailwind
Chakra UI
Material UI
Tremor
Planby
React DnD
Advanced Cropper
React Resizable Panels
Tailwind CSS
TanStack Query
ShadCN UI
Cursify
Haiku
Zero Runtime CSS-in-JS
Shadcn UI
Chakra V3
Bit
PrimeReact
Tailwind UI
Next UI
React-Bootstrap
TanStack Query
React Motion
React Virtualized
Gestalt
React Redux
PrimeReact
Theme UI
React Router
Rebass
Evergreen
Grommet
Retool
React-admin
Headless UI
Semantic UI React
Fluent
visx
Blueprint
Core UI
Onsen UI
Semantic UI React
React Suite
Park UI
DaisyUI
Data Grid
React Table Library
Material-table
AG Grid
Tabulator
Rc-table
Zustand
React Context
Axios
Framer Motion
React Hook Form
yandex-ui,
Korus-UI
arui-feather
Semantic-UI-React
