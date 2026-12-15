# Техническая документация проекта: AI E-Commerce платформа «Mason»

## 1. Назначение и концепция проекта

**Mason** — это полнофункциональный интернет-магазин товаров для дома и мебели с интегрированным искусственным интеллектом, созданный с нуля с использованием методологии **AI-driven разработки** (с помощью ИИ-агента **Claude Code**).

### Ключевые возможности приложения:

* **Пользовательский интерфейс (Storefront):**

  * Анимированный первый экран (Hero-секция) с плавным переходом от дневного освещения к ночному при прокрутке страницы (GSAP).

  * Каталог товаров с поиском, фильтрацией по цене/рейтингу и выбором вариаций (размер, цвет) с индивидуальными ценами и остатками.

  * Карточки товаров с фотогалереей и видеообзорами (360°), адаптирующими качество под скорость интернета пользователя.

  * Гостевая и пользовательская корзина (при входе в аккаунт гостевая корзина автоматически объединяется с аккаунтом), список желаний (Wishlist), сравнение товаров и система отзывов (доступна только для реально купленных и доставленных товаров).

* **AI-интеграция:**

  * **AI Shopping Assistant (ИИ-консультант):** встроенный чат-бот на базе OpenAI, который подбирает товары из каталога по запросу и бюджету (например, *«найди подарок до \$100»*), позволяет добавить товар в корзину прямо из чата и отслеживает статус заказов авторизованных пользователей.

  * **AI Visual Search:** поиск похожих товаров по загруженному изображению.

* **Платежи и заказы:**

  * Оформление заказов через Stripe с автоматическим расчётом налогов, выбором способов доставки, промокодами и системой резервирования остатков (защита от одновременной покупки последнего товара двумя клиентами).

  * Обработка статусов оплаты через защищённые Stripe Webhooks.

* **Панель администратора (`/admin`):**

  * Аналитика выручки, управление товарами и вариациями, контроль остатков (с автоматическими email-уведомлениями о низком запасе), управление заказами, обновление трек-номеров и оформление полных или частичных возвратов средств.

## 2. Технологический стек и архитектура

| Категория | Технология / Сервис | Назначение в проекте | 
| ----- | ----- | ----- | 
| **Фреймворк и язык** | **Next.js 16**, **TypeScript** | Full-stack архитектура (App Router, Server Actions, API Routes). | 
| **Стилизация и UI** | **Tailwind CSS**, **shadcn/ui**, **GSAP** | Адаптивный интерфейс, готовые UI-компоненты и плавные scroll-анимации. | 
| **База данных и ORM** | **PostgreSQL (Neon)**, **Drizzle ORM** | Хранение товаров, пользователей, корзин, заказов, отзывов и счётчиков лимитов. | 
| **Аутентификация** | **Neon Auth** | Регистрация/вход по Email+пароль и через Google OAuth, восстановление пароля по 6-значному коду, ролевая модель (`customer` / `admin`), удаление аккаунта. | 
| **ИИ и генерация** | **OpenAI API**, **Higgsfield MCP** | OpenAI — работа AI-ассистента в магазине. Higgsfield (модели ChatGPT 2.5 и Kling 3.0) — генерация фото и видео товаров на этапе разработки. | 
| **Антифрод и лимиты** | **Fingerprint** | Идентификация устройства (`Visitor ID`) и защита бесплатных кредитов AI-чата от обхода и ботов. | 
| **Медиа и стриминг** | **ImageKit** | Хранение, оптимизация изображений, DAM (управление активами) и адаптивный видеостриминг (ABR). | 
| **Платежи** | **Stripe** | Приём платежей (Checkout), налогообложение, промокоды, Webhooks и возвраты. | 
| **Email-рассылки** | **Resend**, **React Email** | Транзакционные письма: чеки, подтверждения заказов, статусы доставки, возвраты, коды сброса пароля и алерты админу о низком остатке. | 
| **Инструменты разработки** | **VS Code**, **Claude Code**, **Claude in Chrome**, **GitHub**, **Vercel** | Среда разработки, ИИ-агент написания кода, браузерная автоматизация, контроль версий и хостинг. | 

## 3. Подключение и настройка внешних сервисов

Все секретные ключи хранятся локально в файле `.env` (исключённом из Git через `.gitignore`), а шаблон переменных фиксируется в `.env.example`.

1. **OpenAI API:**

   * В кабинете `platform.openai.com` создаётся секретный ключ (`OPENAI_API_KEY`), на баланс вносится депозит (например, \$5). Ключ используется бэкендом для обработки запросов в AI-чате.

2. **Fingerprint:**

   * Регистрация на `fingerprint.com`.

   * Установка пакета навыков (Skills) и SDK через CLI (`npx fingerprint...`), авторизация через браузер и добавление публичного/приватного ключей в `.env`.

3. **Neon (БД + Auth + Storage):**

   * Создание проекта в консоли Neon.

   * Копирование готового промпта настройки из панели Neon в Claude Code — агент автоматически настраивает подключение к PostgreSQL, схемы Drizzle ORM и провайдеры Neon Auth (Google + Email).

4. **ImageKit:**

   * Получение трёх ключей из раздела *Developer Options*: `Public Key`, `Private Key` и `URL Endpoint`.

   * Подключение подписанной загрузки (Signed Upload) прямо из браузера для админ-панели и настройка адаптивного битрейта (ABR) для видеообзоров товаров.

5. **Resend:**

   * Генерация API-ключа на `resend.com` (`RESEND_API_KEY`) и привязка к шаблонам React Email для автоматической отправки писем по событиям заказа и аутентификации.

6. **Stripe:**

   * Настройка в режиме *Sandbox* (песочница).

   * Получение `Publishable Key`, `Secret Key` и `Webhook Secret` (настроено автоматически агентом через расширение *Claude in Chrome*).

   * Для тестирования оплат используются тестовые карты Stripe (например, `4242...` для успешной оплаты и специальные номера для имитации нехватки средств).

7. **Vercel & GitHub:**

   * Код пушится в ветку `master` репозитория GitHub.

   * Деплой выполняется через Vercel CLI или привязку репозитория с переносом всех переменных окружения из `.env` в настройки проекта Vercel.

## 4. Специальные инструменты в рабочем процессе

### 4.1. Назначение и принцип работы сервиса Fingerprint

[![fingerprint-protection-animated.gif](https://i.postimg.cc/htYJRBkf/fingerprint-protection-animated.gif)](https://postimg.cc/CRjMbWLg)

* **Проблема:** В магазине пользователю даётся **3 бесплатных сообщения** в AI-чате. Каждый запрос стоит владельцу денег (оплата токенов OpenAI). Злоумышленник может открыть окно в режиме **инкогнито**, включить **VPN** или создать десятки новых аккаунтов, чтобы бесконечно сбрасывать лимит.

* **Как работает Fingerprint:**

  * Сервис не полагается только на IP-адрес или cookies (которые легко сменить через VPN или инкогнито).

  * Он собирает десятки технических сигналов браузера и оборудования: особенности рендеринга графики и звука (**Canvas, WebGL, AudioContext**), параметры экрана, количество ядер процессора, системные шрифты, часовой пояс, сетевые заголовки и признаки автоматизации (ботов).

  * На основе этих сигналов формируется устойчивый уникальный идентификатор устройства — **`Visitor ID`**, а также оценка рисков (Bot Detection).

* **Роль в архитектуре:** Fingerprint сам не блокирует пользователя — он передаёт `Visitor ID` и сигналы на сервер приложения. Бэкенд хранит счётчик использованных кредитов в привязке к `Visitor ID`. Даже если пользователь сменит аккаунт или откроет инкогнито, сервер увидит знакомый `Visitor ID` и покажет `0` доступных сообщений.

### 4.2. Назначение и работа расширения Claude для Google Chrome (Claude in Chrome)

[![claude-chrome.gif](https://i.postimg.cc/Ss6j9zJf/claude-chrome.gif)](https://postimg.cc/9RfW50PD)

* **Назначение:** Расширение выступает «глазами и руками» ИИ-агента в живом браузере, избавляя разработчика от необходимости вручную делать скриншоты, копировать логи ошибок из консоли и ходить по сложным меню сторонних кабинетов (таких как Stripe).

* **Принцип работы:**

  * Расширение устанавливается из Chrome Web Store и связывается с локальной сессией **Claude Code** в VS Code через локальный мост (Native Messaging).

  * **Инспекция и отладка:** Агент получает доступ к структуре страницы (DOM), может делать скриншоты, читать **логи консоли браузера и сетевые запросы (Network)**, чтобы мгновенно находить причины фронтенд-ошибок.

  * **Управление браузером:** Агент может переключаться между вкладками, кликать по элементам, заполнять формы и переходить по разделам.

  * **Пример использования в проекте:** При интеграции Stripe разработчик просто открыл кабинет Stripe и попросил агента настроить песочницу. Claude сам перешёл в нужные вкладки кабинета, скопировал ключи API, настроил Webhook и прописал их в код проекта (запрашивая подтверждение у пользователя перед критическими действиями).

## 5. Структурная схема и последовательность разработки приложения

[![mason-development-workflow.gif](https://i.postimg.cc/h4V3J4ML/mason-development-workflow.gif)](https://postimg.cc/RqVTyBkh)

```
[1. Подготовка среды]
   Node.js + VS Code + Claude Code Extension + пустая папка проекта
          │
          ▼
[2. Проектирование в Plan Mode]
   Промпт-интервью ──► Ответы на уточняющие вопросы ──► Генерация и утверждение PLAN.md
          │
          ▼
[3. Каркас и первый коммит]
   Инициализация Next.js 16 ──► Сохранение PLAN.md ──► Push в GitHub (ветка master)
          │
          ▼
[4. UI/UX Дизайн на фейковых данных]
   Референс с Pinterest (папка /design) ──► Генерация главного экрана + анимация GSAP (Higgsfield)
   ──► Верстка всех страниц (каталог, карточка, корзина, профиль, админка) на заглушках
          │
          ▼
[5. Поэтапная интеграция бэкенда и сервисов (Feature-by-Feature)]
   ├── Шаг 5.1: AI-ассистент (OpenAI API) + защита лимитов (Fingerprint)
   ├── Шаг 5.2: База данных (Neon Postgres + Drizzle) и Auth (Google + Email)
   ├── Шаг 5.3: Медиа и видеообзоры товаров (ImageKit + Higgsfield) + исправление багов фильтров
   ├── Шаг 5.4: Email-уведомления (Resend)
   ├── Шаг 5.5: Платежи и Webhooks (Stripe + расширение Claude in Chrome)
   └── Шаг 5.6: Юридические страницы (/legal/terms, /legal/privacy)
          │
          ▼
[6. Доработка недостающих функций и полировка]
   Сброс пароля ──► Загрузка медиа из админки в ImageKit ──► Письма о возвратах и остатках
   ──► Финальная правка логотипа и верстки шапки
          │
          ▼
[7. Продакшен-деплой]
   Проверка безопасности (.env не в Git) ──► Деплой через Vercel CLI ──► Тест на живом URL

```

## 6. Каталог всех промптов, использованных в проекте

Ниже приведены все промпты и шаблоны инструкций, с помощью которых ИИ-агент создавал и настраивал проект на каждом этапе (с переводом сути и сохранением ключевых формулировок оригинала).

### Этап 1. Проектирование в режиме Plan Mode

#### 1.1. Системный промпт-интервьюер (включается в Plan Mode):

> *"Go ahead and interview me about this project that I'm about to describe. Do not assume anything. Let's just decide everything from the start so that later at some point you don't really guess any features."*
> *(Проведи со мной интервью по проекту, который я сейчас опишу. Ничего не додумывай самостоятельно. Давай определим всё с самого начала, чтобы позже тебе не пришлось угадывать функционал).*

#### 1.2. Описание проекта и технического стека (добавляется сразу после промпта-интервьюера):

> *"I want to build a modern full stack AI powered e-commerce application with the following features: user authentication, product catalog with search and filters, product details with images and video showcases, shopping cart and wish list, Stripe payments and checkout, order history and tracking, admin dashboard (to manage products, inventory, orders and analytics), image and video uploads.*
> *AI powered features: AI shopping assistant (recommends products based on customer needs and budget), AI visual search (allows users to upload an image and find similar products).*
> *For the tech stack we would like to use Next.js and TypeScript. For styling we're going to have Tailwind CSS and shadcn/ui. For our database and authentication we're going to be using Neon. For image and video management we are going to be using ImageKit, Stripe for payments and OpenAI API for AI features. The application should have a beautiful and modern UI design.*
> *For now just don't build anything, but create a plan and you can also generate a Next.js application."*

#### 1.3. Сохранение плана и отправка в GitHub:

> *"Now go ahead and save this entire plan under a file called PLAN.md."*
> *"I have created the GitHub repo, please go ahead and push this to the master branch: `[вставка команд git remote add / push]`"*

### Этап 2. Создание UI-дизайна и анимаций

#### 2.1. Генерация первого экрана по референсу (с прикреплением `@PLAN.md` и `@design/ui-reference.png`):

> *"Okay, so now that we have our plan ready, I have provided a design file that you can take a look at. So I want you to analyze this image in detail and come up with a similar design or just get inspired by it — I don't really want you to copy it 100%, but I like the fonts, the colors, the products. So I want you to build me a UI design and let's just first get started with the landing page. For the icon you can also create something that looks good and matches the theme of our application.*
> *Now I want you to use the Higgsfield MCP anytime you need to generate some images or videos. For image generations you can go with ChatGPT 2.5 as the image model and for the quality don't create something like 4K or 8K, let's just go with 1K at maximum. For now just only use fake data, later at some point we're going to integrate the actual backend, authentication and so on."*

#### 2.2. Корректировка Hero-секции и переход на светлую тему (со скриншотом желаемого макета):

> *"What you have generated is looking pretty cool, but to be honest, for hero section this is what I'm looking for — like a full image that you can generate and that would be similar to this one. And also by default let's go with the light mode for now, you can remove the dark mode, so from the navbar you can remove that button where we have light and dark mode switch."*

#### 2.3. Анимация перехода «День → Ночь» при скролле:

> *"Now I want you to animate the image in the hero section so when we scroll, it can turn on the light or it can be going from during the day to night. For this you can again use the Higgsfield MCP and you can use Kling 3.0 as the video model, use 1K quality, do not use too much credits, and you can integrate something like GSAP or any tool that would be better, so as we scroll it should have that animation."*

#### 2.4. Генерация всех остальных страниц интерфейса (на заглушках):

> *"Okay, so everything looks pretty fine. Now I want you to build the rest of the application, but again just use hardcoded fake data so we would like to see the end result what we're going to get. Once we have the entire UI design we will implement the actual logic. So for now go ahead and build things like the product detail page, profile page, cart, the search bar, admin dashboard and so on."*

### Этап 3. Интеграция AI-ассистента и защиты Fingerprint

#### 3.1. Подключение AI-чата OpenAI с лимитом сообщений:

> *"Now I want to build this AI chatbot in my application and for this I have already got my OpenAI API key in `.env`. So I want you to just go ahead and implement this feature only, make sure it works and we can actually talk to OpenAI. For every single user for now let's just give three free credits so every user should be able to have three questions to ask."*

#### 3.2. Интеграция Fingerprint для привязки кредитов к устройству:

> *"Add Fingerprint to my application and here is the guide: `[ссылка/гайд от Fingerprint]`.*
> *Now count the free AI credits per Fingerprint Visitor ID instead of per account, and don't let the bots use the AI."*

#### 3.3. Подтверждение после CLI-авторизации Fingerprint:

> *"So I have run the `npx fingerprint` setup. Now let's just check if everything is set up, then I'm going to test this out."*

#### 3.4. Безопасный коммит в GitHub:

> *"I have a bunch of different changes, please go ahead and commit everything then push it to GitHub. Before you do so just have a quick scan in my codebase so we are not exposing any kind of secrets or environment variables."*

### Этап 4. Подключение базы данных Neon, аутентификации, ImageKit и Resend

#### 4.1. Настройка Neon и аутентификации:

> *"I have created a Neon project and here's the entire setup guide, just go through it and set this up for this entire project: `[вставка текста конфигурации из панели Neon]`.*
> *For now I want you to implement the authentication — you can still have the fake data is fine, but make sure the authentication is working and for the options let's have Google authentication as well as email and password. If there is anything that you need from my end (that could be giving you an environment variable or updating something from the Neon dashboard) just let me know once you are done with everything."*

#### 4.2. Замена фейковых данных на реальную БД и настройка прав администратора:

> *"For now I have deleted all the test accounts and I think authentication is working as expected. Now I want you to implement the rest of the backend where we have actual data, products, orders and so on. I also want to be able to visit `/admin` if this is the account that I'm logged in: `[email администратора]` — this is the admin."*

#### 4.3. Генерация видеообзоров товаров и подключение ImageKit Adaptive Streaming:

> *"For now I think I have already provided the ImageKit keys under the `.env` file. With this in mind let's go ahead and add some product videos, so you can use my Higgsfield MCP to generate some short videos (maybe 5 to 10 seconds) and put it on some products. Store everything in the ImageKit dashboard and use the adaptive streaming for videos. Here's the documentation that you can go through and implement these features: `[ссылки на документацию ImageKit Video API и Adaptive Bitrate Streaming]`."*

#### 4.4. Исправление бага при фильтрации товаров (со скриншотом ошибки):

> *"This looks pretty cool and clean. There is one thing that I want you to fix: anytime I select a filter or any option in the attached image, the application crashes. I think that's because of the URL, so I want you to take a look at it and fix those issues."*

#### 4.5. Подключение email-уведомлений Resend:

> *"Now go ahead and wire up Resend. I have provided the Resend API key in `.env`."*

### Этап 5. Интеграция платежей Stripe (через Claude in Chrome)

#### 5.1. Автоматическая настройка Stripe Sandbox в браузере:

> *"Now I have logged into my Stripe account and I want you to use the Chrome extension (basically use my computer) — go ahead and set this up for my sandbox environment. I would like to test out the payments in my application and if you need anything just let me know."*

#### 5.2. Запрос объяснения архитектуры выполненной интеграции (для понимания разработчиком):

> *"Now as someone who doesn't know what you have done, can you please tell me what you have set up so that next time I know how can I do it by myself?"*
> *"I want to test out a failed payment, how do I do it? Do you have a different card number?"*

### Этап 6. Юридические страницы, доработки и деплой

#### 6.1. Генерация Terms of Service (`/legal/terms`):

> *"Act as a product and commercial terms counsel and investigate my entire codebase... `[полный шаблон юридического промпта автора]` ...Build it under `/legal/terms` — replace it with the production-ready Terms of Services."*

#### 6.2. Генерация Privacy Policy (`/legal/privacy`):

> *"Now do the exact same thing for `/legal/privacy`."*

#### 6.3. Реализация восстановления пароля (Forgot Password):

> *"In my application the entire authentication flow is working without really any kind of problems, but the thing is the forgot password functionality is not there yet. I want you to implement it and keep it simple, but just make sure that it is actually working."*

#### 6.4. Внедрение оставшихся функций из `PLAN.md` (аудит пробелов):

> *"What are the other features that we haven't really implemented yet?"* (запрос на проверку пробелов).
> *"These are the features that we haven't really implemented yet (admin image and video uploads to ImageKit, refund emails, low-stock alerts, account deletion). Please go ahead and set them up."*

#### 6.5. Финальные правки логотипа и шапки:

> *"Change the logo to a shopping bag icon and delete the text where it says 'goods for living'."*
> *"Vertically align this."*

#### 6.6. Деплой проекта в продакшен на Vercel:

> *"Now I want to publish this application to the web. For deployment platform we can use Vercel — deploy this app using Vercel CLI, commit and push the changes to GitHub."*