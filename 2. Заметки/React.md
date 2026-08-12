# React

> **React** — это библиотека JavaScript, которая используется для создания пользовательского интерфейса, в частности одностраничных приложений, где контент обновляется динамически, не требуя полной перезагрузки страницы. React значительно позволяет разработчикам создание динамических и интерактивных веб-приложений.
 
React отвечает в основном за компоненты и их состояние; сборку, dev-сервер, маршрутизацию, SSR и т. п. дают отдельные инструменты.

Первоначально React предназначался для веба, для создания веб-сайтов, однако позже появилась платформа **React Native**, которая уже предназначалась для мобильных устройств.

! Create React App официально deprecated, заменён на `create-react-router`.

## ???

```sh
# Ubuntu
sudo apt install nodejs
sudo apt install npm

node -v
npm --version

# https://reactrouter.com/start/framework/installation
npx create-react-router@latest my-react-app
npx create-react-router@latest my-react-app --template remix-run/react-router-templates/node-custom-server

npx create-expo-app@latest

# Здесь:
# my-react-app — имя вашего проекта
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

```sh
docker build -t my-react-app .
# Run the container
docker run -p 3000:3000 my-react-app
```

| Библиотека                                    | Ключевая особенность                                                                                                                                                                                                                                                      |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **HeroUI v3** _(бывшая NextUI)_               | Очень удачный вариант «из коробки»: готовый внешний вид, Tailwind CSS v4, React Aria, без обязательного Provider; минимум настройки. Есть какой-то прикол с **Figma**. [HeroUI](https://heroui.com/docs/introduction)                                                     |
| **Chakra UI v3**                              | Очень простая модель компонентов и стилизации; хороший баланс между готовым UI и кастомизацией. Есть какой-то прикол с **Figma**. [chakra-ui](https://chakra-ui.com/docs/get-started/installation)                                                                        |
| **shadcn/ui**                                 | Компоненты добавляются в проект через CLI, а не подключаются как «чёрный ящик». Очень удобно для лендинга и дальнейшей кастомизации. поддерживается непосредственно CLI. Есть какой-то прикол с **Figma**. [Shadcn](https://ui.shadcn.com/docs/installation/react-router) |
| **PrimeReact**                                | Огромный набор готовых компонентов, есть полностью готовый styled-слой. Можно получить много функциональности практически без ручного кода. [PrimeReact](https://primereact.dev/)                                                                                         |
| **Tailwind CSS**                              | Минимум абстракций и очень высокая скорость создания уникального лендинга. Но сам по себе это CSS-фреймворк, а не набор UI-компонентов. [Tailwind](https://tailwindcss.com/)                                                                                              |
| **Mantine**                                   | Полноценная React UI-библиотека с большим набором готовых компонентов, layout-компонентами, hooks и формами; не требует Tailwind и позволяет быстро собрать интерфейс с минимумом собственного кода. [Mantine](https://mantine.dev/guides/react-router/)                  |
| **DaisyUI**                                   | Обёртка над **Tailwind CSS**. Очень низкий порог входа: классы вроде `btn`, `card`, `hero`, `navbar`. Для простого лендинга может быть самым быстрым вариантом. [daisyui.com](https://daisyui.com/docs/install/react/)                                                    |
| **Radix UI + Tailwind CSS**                   | Radix берёт на себя сложную интерактивность и доступность, Tailwind — внешний вид. Но по настройке сложнее, чем HeroUI/Chakra. [Radix UI](https://www.radix-ui.com/primitives/docs/overview/introduction)                                                                 |
| **Ant Design**                                | Очень много готовых компонентов и хорошая зрелость. Особенно хорош, когда хочется «почти всё готово», но визуально он сильнее ассоциируется с корпоративными приложениями, чем с маркетинговыми лендингами. [ant.design](https://ant.design/docs/react/introduce)         |
| **Material UI (MUI)**                         | Огромная, зрелая экосистема и много готовых компонентов. Однако установка требует Emotion, а кастомизация брендового лендинга обычно требует больше работы. [MUI](https://mui.com/material-ui/getting-started/)                                                           |
| **CoreUI React**                              | Bootstrap-подобный готовый UI с большим набором компонентов. [CoreUI](https://coreui.io/react/docs/getting-started/introduction/)                                                                                                                                         |
| **React Suite (RSuite)**                      | Большой набор компонентов и готовые стили. Практичен, но по ощущениям больше ориентирован на приложения, чем на маркетинговые страницы. Частично делит ковёр с **React Router**. [rsuitejs.com](https://www.rsuitejs.com/components/overview/)                            |
| **Headless UI**                               | Доступные интерактивные компоненты без визуального дизайна. Хорошо, если внешний вид полностью делаете через Tailwind. [Headless UI](https://headlessui.com/)                                                                                                             |
| **Motion for React** _(бывший Framer Motion)_ | Простые анимации и переходы без ручной анимационной логики. Есть встроенная поддержка `prefers-reduced-motion`. [Motion](https://motion.dev/docs/react)                                                                                                                   |
| **React Hook Form**                           | Не UI-библиотека, но очень полезна именно для формы «Оставить заявку»: сильно сокращает ручную работу с состоянием и валидацией. [React Hook Form](https://react-hook-form.com/get-started)                                                                               |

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

## Источники

[^1]: [Creating a React App – React](https://react.dev/learn/creating-a-react-app)
[^2]: [React | Введение](https://metanit.com/web/react/1.1.php)
[^3]: 
[^4]: 
[^5]: 
