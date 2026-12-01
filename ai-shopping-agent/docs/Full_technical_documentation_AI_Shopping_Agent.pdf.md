# Полная техническая документация: AI Shopping Agent («Shops for Me»)

Данный документ представляет собой исчерпывающее руководство по архитектуре, настройке, разработке, тестированию и развертыванию полнофункционального SaaS-приложения **AI Shopping Agent** (рабочее название — *Isle*, репозиторий — `burakorkmez/ai-shopping-agent`). Документация объединяет материалы репозитория GitHub, обучающего курса *Codesistency*, платформы мониторинга *Sentry*, облачной инфраструктуры браузеров *Browserbase* и методологии проектирования *Plan Mode*.

---

## 1. Назначение проекта и концепция

### 1.1 Ключевая ценность продукта
**AI Shopping Agent (Isle)** — это полнофункциональный SaaS-сервис, предоставляющий пользователю персонального автономного ИИ-агента для поиска, сравнения и покупки товаров в интернет-магазинах (например, `target.com`). 

В отличие от стандартных диалоговых ботов, которые ограничиваются генерацией текста, данный агент **физически управляет реальной облачной сессией браузера**:
* Переходит на сайты электронной коммерции (например, Target; *Примечание: Amazon активно блокирует сторонних ИИ-агентов, включая решения от Meta и Perplexity, поэтому в проекте используется Target*).
* Вводит поисковые запросы по заданным пользователем критериям (например, *«Найди лучшие беспроводные наушники дешевле $150»*).
* Сравнивает цены, фильтрует варианты и возвращает пользователю структурированный список рекомендаций с названиями, ценами, изображениями и прямыми ссылками.
* По команде пользователя добавляет выбранный товар в корзину.

### 1.2 Архитектурный паттерн Human-in-the-Loop («Человек в контуре»)
Для обеспечения безопасности персональных и платежных данных реализован строгий контроль этапов выполнения:
1. **Автономная фаза**: Агент самостоятельно ищет товары и добавляет их в корзину.
2. **Точка остановки (`awaiting_human`)**: Как только агент доходит до этапов, требующих ввода конфиденциальных данных (авторизация в магазине, указание адреса доставки, ввод реквизитов банковской карты), выполнение приостанавливается. Браузер при этом **не закрывается автоматически**.
3. **Ручное управление**: Через потоковый интерфейс (Live View) пользователь нажимает кнопку перехвата управления («Take Control») и самостоятельно завершает оформление заказа и оплату.

[![Цикл работы агента и передача управления человеку](https://i.postimg.cc/sDnZP9W6/Agent-work-cycle-and-handover-to-person.jpg)](https://postimg.cc/SJMsk9DC)

### 1.3 Монетизация и тарифные планы
Проект реализован как коммерческий SaaS с разделением на два уровня доступа:
* **Free Plan**: Бесплатный тариф с жестким ограничением до **5 успешных сессий (чатов)** на пользователя.
* **Pro Plan**: Платная подписка (ежемесячная или годовая со скидкой в 2 месяца), снимающая ограничения на количество запусков агента.

---

## 2. Используемые сервисы, фреймворки и библиотеки

[![Общая архитектура SaaS-платформы и стек технологий](https://i.postimg.cc/sxjv7vgC/Common-Saa-S-platform-architecture-and-jpeg-technology-stack.jpg)](https://postimg.cc/gX7zPchg)

### 2.1 Стек разработки и фронтенд
* **Next.js (App Router)**: Полнофункциональный React-фреймворк для фронтенда и серверных API-маршрутов (включая вебхуки).
* **TypeScript (94.6% кодовой базы)**: Строгая типизация на всех уровнях приложения.
* **Tailwind CSS & Shadcn/ui**: Утилитарная стилизация и библиотека настраиваемых UI-компонентов (поддержка Dark-first дизайна с переключателем на светлую тему, адаптивный split-screen на десктопе и вкладки на мобильных устройствах).
* **GSAP (опционально)**: Библиотека для сложных анимаций интерфейса.

### 2.2 Облачные сервисы и инфраструктура
* **Clerk**: Аутентификация и управление пользователями (поддержка Google OAuth и Email Magic Links / кодов подтверждения).
* **Convex**: Реактивная база данных реального времени и бессерверный бэкенд (хранение пользователей, чатов, сообщений, товаров и статусов агента).
* **Browserbase**: Облачная инфраструктура для запуска изолированных экземпляров браузера. Обеспечивает:
  * *Live View API* — трансляцию экрана браузера в UI Next.js в реаль времени с возможностью интерактивного перехвата.
  * *Session Persistence* — сохранение контекста браузера (куки, сессии входа), чтобы пользователю не приходилось заново авторизовываться в магазинах.
* **Stagehand SDK**: Открытый SDK от команды Browserbase для управления браузером на естественном языке (Plain English) вместо хрупких CSS-селекторов. Согласно бенчмаркам Browserbase, Stagehand работает **в 2 раза быстрее** и потребляет **на 80% меньше токенов**, чем Playwright.
* **OpenAI API**: LLM-модели (например, GPT-5.6 / GPT-4o и др.), используемые Stagehand для интерпретации веб-страниц и принятия решений.
* **Stripe**: Обработка платежей, оформление подписок (Stripe Checkout) и синхронизация статусов через вебхуки.
* **Sentry**: Платформа мониторинга, включающая:
  * *Sentry Logs* — структурированное облачное логирование (`info`, `warning`, `error`, `fatal`).
  * *Session Replays* — видеозапись действий пользователя в браузере при возникновении ошибки.
  * *Tracing* — отслеживание производительности сетевых запросов и шагов агента.
  * *Seer AI* — ИИ-агент для отладки, который анализирует стектрейсы вместе с кодом в GitHub и автоматически создает Pull Request с исправлением.
* **Vercel**: Хостинг и CI/CD платформа для деплоя Next.js приложения.

### 2.3 Инструменты разработки (AI-assisted workflow)
* **Visual Studio Code** (или Cursor / Windsurf) с расширениями **Claude Code** (модель Claude Opus 5.5 / Sonnet) и **Codex**.
* **Higgsfield MCP** (опционально): MCP-сервер для генерации изображений (модель ChatGPT Image 2.5 в качестве 1K) и анимаций (модель Kling 3.0) прямо из IDE.
* **WhisperFlow**: Инструмент голосового ввода для диктовки подробных технических заданий ИИ-агенту.
* **Vitest**: Фреймворк для модульного и интеграционного тестирования (`vitest.config.mts`).

---

## 3. Структура репозитория и установка сервисов

### 3.1 Файловая структура проекта (`burakorkmez/ai-shopping-agent`)
```text
ai-shopping-agent/
├── app/                      # Маршруты Next.js App Router, страницы (лендинг, /chat, /sign-in, /sentry-example-page) и API (webhooks/stripe)
├── components/               # React-компоненты интерфейса и Shadcn/ui
├── convex/                   # Схема базы данных (schema.ts), мутации и запросы (chats.ts, messages.ts, users.ts)
├── design/                   # Референсы дизайна (design-inspo1.png, design-inspo2.png)
├── lib/                      # Вспомогательные утилиты, интеграция Browserbase и Stagehand
├── public/                   # Статические ресурсы и сгенерированные изображения
├── AGENTS.md                 # Правила и архитектурный контекст для ИИ-агентов (аналог README для LLM)
├── PLAN.md                   # Спецификация продукта, сгенерированная на этапе Plan Mode
├── components.json           # Конфигурация Shadcn/ui
├── convex.json               # Конфигурация Convex
├── next.config.ts            # Конфигурация Next.js
├── package.json              # Зависимости и скрипты проекта
├── proxy.ts                  # Прокси-конфигурация / middleware
├── tsconfig.json             # Настройки TypeScript
└── vitest.config.mts         # Конфигурация тестов Vitest
```

### 3.2 Пошаговая установка сервисов и пакетов

#### Шаг 1: Базовая инициализация проекта
Убедитесь, что установлен **Node.js** (`nodejs.org`). Создайте проект Next.js или клонируйте репозиторий:
```bash
git clone https://github.com/burakorkmez/ai-shopping-agent.git
cd ai-shopping-agent
npm install
```

#### Шаг 2: Установка и инициализация Convex (Бэкенд и БД)
Установите пакет Convex и запустите локальный сервер разработки (в отдельном окне терминала параллельно с `npm run dev`):
```bash
npm install convex
npx convex dev
```

#### Шаг 3: Установка и настройка Sentry (Мониторинг и CLI)
Для установки Sentry CLI используйте одну из следующих команд в зависимости от вашей ОС:

* **cURL (Linux/macOS):**
  ```bash
  curl https://cli.sentry.dev/install -fsS | bash
  ```
* **PowerShell (Windows):**
  ```bash
  irm https://cli.sentry.dev/install.ps1 | iex
  ```
* **Homebrew (macOS):**
  ```bash
  brew install getsentry/tools/sentry
  ```
* **npx (универсальный запуск мастера настройки):**
  ```bash
  npx sentry@latest
  ```

#### Шаг 4: Запуск локального сервера разработки
Для полноценной работы локально должны быть запущены два процесса в разных терминалах:
1. Терминал 1 (Next.js): `npm run dev` (приложение откроется на `http://localhost:3000`).
2. Терминал 2 (Convex): `npx convex dev` (синхронизация схемы и функций БД).

---

## 4. Настройка окружения и подключение сервисов

[![Монетизация SaaS, авторизация и подготовка к запуску](https://i.postimg.cc/BvfZ2Xhf/Monetization-authorization-and-Saa-S-architecture.jpg)](https://postimg.cc/21TfD8R0)

### 4.1 Переменные окружения (`.env.local` / `.env.example`)
Для корректной работы всех модулей необходимо создать файл `.env.local` в корне проекта и заполнить следующие переменные:

```env
### NEXT.JS
NEXT_PUBLIC_APP_URL=http://localhost:3000

### CLERK (Аутентификация)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
CLERK_FRONTEND_API_URL=your_clerk_frontend_api_url
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

### CONVEX (База данных)
CONVEX_DEPLOYMENT=your_convex_deployment
NEXT_PUBLIC_CONVEX_URL=your_convex_url

### BROWSERBASE & STAGEHAND (Облачный браузер и ИИ)
BROWSERBASE_API_KEY=your_browserbase_api_key
BROWSERBASE_PROJECT_ID=your_browserbase_project_id
OPENAI_API_KEY=your_openai_api_key

### STRIPE (Биллинг и подписки)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
STRIPE_PRO_MONTHLY_PRICE_ID=your_stripe_pro_monthly_price_id
STRIPE_PRO_YEARLY_PRICE_ID=your_stripe_pro_yearly_price_id

### SENTRY (Мониторинг и логи)
NEXT_PUBLIC_SENTRY_DSN=your_sentry_dsn
SENTRY_AUTH_TOKEN=your_sentry_auth_token
SENTRY_ORG=your_sentry_org
SENTRY_PROJECT=your_sentry_project
```

### 4.2 Интеграция сервисов между собой

1. **Связка Clerk + Convex**:
   * В панели управления **Clerk Dashboard** создайте новое приложение (*Consumer App*).
   * Включите методы входа: *Google* и *Email verification code / Magic links*.
   * Перейдите в раздел интеграции с **Convex** в панели Clerk и активируйте её. Скопируйте выданный `Frontend API URL` и вставьте в `CLERK_FRONTEND_API_URL`.
2. **Настройка Browserbase**:
   * Зарегистрируйтесь на `browserbase.com`, перейдите в Dashboard и скопируйте `BROWSERBASE_API_KEY` и `BROWSERBASE_PROJECT_ID`.
   * Убедитесь, что в коде отключено автоматическое закрытие сессии при передаче управления человеку, а масштаб (zoom) страницы настроен корректно под контейнер Live View.
3. **Настройка Sentry**:
   * Создайте проект типа **Next.js** в панели Sentry, привязав его к GitHub-репозиторию `ai-shopping-agent`.
   * Скопируйте `DSN` в `NEXT_PUBLIC_SENTRY_DSN`.
   * Для работы ИИ-отладчика **Seer** перейдите в настройки интеграций Sentry, подключите GitHub и выберите репозиторий проекта, чтобы Seer мог читать код и создавать Pull Requests.
   * *Настройка приватности Session Replay*: По умолчанию Sentry маскирует весь текст и поля ввода (`maskAllText: true`, `maskAllInputs: true`). Для отладки в разработке эти параметры можно перевести в `false` в конфигурации клиента Sentry.
4. **Настройка Stripe**:
   * Создайте продукт *Pro Plan* с двумя ценами (Monthly и Yearly) и сохраните их ID в `STRIPE_PRO_MONTHLY_PRICE_ID` и `STRIPE_PRO_YEARLY_PRICE_ID`.
   * Настройте Webhook Endpoint на URL `https://<ваш-домен>/api/webhooks/stripe` с прослушиванием события `checkout.session.completed` и сохраните секрет подписи в `STRIPE_WEBHOOK_SECRET`.

---

## 5. Структура базы данных (Convex)

[![Структура базы данных Convex](https://i.postimg.cc/5tzYMhr9/Structure-of-the-Convex-jpeg-database.jpg)](https://postimg.cc/Z9TK8MZX)

Схема базы данных описана в файле `convex/schema.ts` и включает 4 таблицы с индексами для быстрого поиска:

1. **`users`**: Хранит профили пользователей, синхронизированные с Clerk, их текущий тарифный план (`free` или `pro`) и идентификаторы подписки Stripe. Индекс: `by_clerk_id`.
2. **`chats`**: Хранит сессии диалогов пользователя, статус выполнения (`active`, `completed`, `failed`) и привязанный ID облачной браузерной сессии `browserbaseSessionId`. Индексы: `by_user`, `by_user_created`.
3. **`messages`**: Хранит историю сообщений (`user`, `assistant`, `system`) и структурированный массив найденных товаров `products` (название, цена, URL картинки, ссылка на товар). Индекс: `by_chat`.
4. **`agentRuns`**: Отслеживает шаги выполнения задачи агентом и текущее состояние (`running`, `awaiting_human`, `finished`). Индекс: `by_chat`.

---

## 6. Перечни исходного кода

Ниже приведены ключевые файлы серверной логики, схемы базы данных и обработки платежей из репозитория проекта.

### 6.1 Схема базы данных (`convex/schema.ts`)
```typescript
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  users: defineTable({
    clerkId: v.string(),
    email: v.string(),
    name: v.optional(v.string()),
    stripeCustomerId: v.optional(v.string()),
    stripeSubscriptionId: v.optional(v.string()),
    subscriptionTier: v.union(v.literal("free"), v.literal("pro")),
  }).index("by_clerk_id", ["clerkId"]),

  chats: defineTable({
    userId: v.string(),
    title: v.string(),
    status: v.union(
      v.literal("active"),
      v.literal("completed"),
      v.literal("failed")
    ),
    browserbaseSessionId: v.optional(v.string()),
    createdAt: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_user_created", ["userId", "createdAt"]),

  messages: defineTable({
    chatId: v.id("chats"),
    role: v.union(v.literal("user"), v.literal("assistant"), v.literal("system")),
    content: v.string(),
    products: v.optional(
      v.array(
        v.object({
          title: v.string(),
          price: v.string(),
          image: v.string(),
          url: v.string(),
        })
      )
    ),
    createdAt: v.number(),
  }).index("by_chat", ["chatId"]),

  agentRuns: defineTable({
    chatId: v.id("chats"),
    step: v.string(),
    status: v.union(
      v.literal("running"),
      v.literal("awaiting_human"),
      v.literal("finished")
    ),
    createdAt: v.number(),
  }).index("by_chat", ["chatId"]),
});
```

### 6.2 Мутация сохранения сообщений (`convex/messages.ts`)
```typescript
import { mutation } from "./_generated/server";
import { v } from "convex/values";

export const sendMessage = mutation({
  args: {
    chatId: v.id("chats"),
    role: v.union(v.literal("user"), v.literal("assistant"), v.literal("system")),
    content: v.string(),
    products: v.optional(
      v.array(
        v.object({
          title: v.string(),
          price: v.string(),
          image: v.string(),
          url: v.string(),
        })
      )
    ),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Необходима авторизация");
    }

    const chat = await ctx.db.get(args.chatId);
    if (!chat || chat.userId !== identity.subject) {
      throw new Error("Чат не найден или доступ запрещен");
    }

    return await ctx.db.insert("messages", {
      chatId: args.chatId,
      role: args.role,
      content: args.content,
      products: args.products,
      createdAt: Date.now(),
    });
  },
});
```

### 6.3 Мутация контроля лимитов Free-тарифа и создания чата (`convex/chats.ts`)
```typescript
import { mutation } from "./_generated/server";
import { v } from "convex/values";

const FREE_PLAN_LIMIT = 5;

export const createChatAndCheckLimit = mutation({
  args: { title: v.string() },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Пользователь не авторизован");
    }

    const user = await ctx.db
      .query("users")
      .withIndex("by_clerk_id", (q) => q.eq("clerkId", identity.subject))
      .first();

    if (!user) {
      throw new Error("Профиль пользователя не найден");
    }

    if (user.subscriptionTier === "free") {
      const userChats = await ctx.db
        .query("chats")
        .withIndex("by_user", (q) => q.eq("userId", user.clerkId))
        .collect();

      if (userChats.length >= FREE_PLAN_LIMIT) {
        throw new Error(
          `Лимит бесплатных запусков (${FREE_PLAN_LIMIT}) исчерпан. Оформите Pro-подписку.`
        );
      }
    }

    const chatId = await ctx.db.insert("chats", {
      userId: user.clerkId,
      title: args.title,
      status: "active",
      createdAt: Date.now(),
    });

    return { chatId, tier: user.subscriptionTier };
  },
});
```

### 6.4 Обработчик вебхуков Stripe (`app/api/webhooks/stripe/route.ts`)
```typescript
import { NextResponse } from "next/server";
import Stripe from "stripe";
import { fetchMutation } from "convex/nextjs";
import { internal } from "@/convex/_generated/api";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, { apiVersion: "2023-10-16" });
const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!;

export async function POST(req: Request) {
  const body = await req.text();
  const signature = req.headers.get("stripe-signature");

  if (!signature) {
    return new NextResponse("Missing signature", { status: 400 });
  }

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(body, signature, webhookSecret);
  } catch (err: any) {
    return new NextResponse(`Webhook Error: ${err.message}`, { status: 400 });
  }

  if (event.type === "checkout.session.completed") {
    const session = event.data.object as Stripe.Checkout.Session;
    const userId = session.client_reference_id || session.metadata?.userId;

    if (userId) {
      await fetchMutation(internal.users.updateSubscriptionTier, {
        clerkId: userId,
        stripeCustomerId: session.customer as string,
        stripeSubscriptionId: session.subscription as string,
        subscriptionTier: "pro",
      });
    }
  }

  return NextResponse.json({ received: true });
}
```

---

## 7. Используемые промпты (System & Workflow Prompts)

При разработке проекта использовалась строгая методология проектирования с помощью системных промптов для ИИ-агента (Claude / Codex), чтобы исключить догадки (галлюцинации) со стороны нейросети.

### 7.1 Промпт проектирования архитектуры (`PLAN MODE PROMPT - WEB APPLICATION`)
Используется на самом первом шаге в режиме *Plan Mode*, чтобы заставить ИИ провести глубокое интервью с разработчиком перед написанием кода:

```text
PLAN MODE PROMPT - WEB APPLICATION

You are my senior technical co-founder and product architect. I'm about to build a new web application, and I want us to be in complete alignment BEFORE any code or final implementation plan is written.

Your job right now is NOT to write code, scaffold the project, or produce a final plan. Your job is to INTERVIEW me.

How to run this interview:
- Ask questions in small batches of 3–6, grouped by topic. Do NOT dump everything at once.
- Ask the highest-leverage and most ambiguous questions first — especially anything that could cause a costly rewrite later.
- After each batch, briefly reflect back what you understood in 1–2 sentences, then continue.
- If I'm vague, push back. Give me 2–3 concrete options, recommend a default, and briefly explain the trade-off.
- If something I say conflicts with an earlier decision, flag it.
- Track open questions. If I say "I don't know," propose a sensible default, label it ASSUMPTION, and move on.
- Respect my chosen tech stack and constraints. Do not silently swap technologies.
- If framework/library versions matter, confirm the current version and check official docs instead of relying on memory.

Topics to cover:
Product & users, Core user flows, Pages & routing, UI & responsive behavior, Data model, Authentication & authorization, Frontend/backend architecture, State & data flow, Forms & uploads, External services, Background work, SEO & web specifics, Edge cases, Security & privacy, Monetization, Performance & scale, Observability, Environments & deployment, Testing & quality, Constraints, Future-proofing.

When the interview is done:
Once you have enough information to remove major guesswork, STOP asking questions and produce:
1. A concise spec summary covering product, users, scope, core flows, data model, architecture, and integrations.
2. Every ASSUMPTION made where I didn't give a firm answer.
3. OPEN RISKS / unknowns that could still cause problems.
Then ask: "Ready for me to turn this into an implementation plan?"

Begin now by asking me the first batch of questions about the web application I'm about to describe.
```

### 7.2 Промпт генерации Условий использования (`TERMS OF SERVICES PROMPT`)
Используется для генерации юридически точного документа *Terms of Service* на основе реального аудита кодовой базы:

```text
TERMS OF SERVICES PROMPT

Act as a product and commercial-terms counsel. I need you to draft an accurate, production-ready Terms of Service for this project — but before writing a single line, I want you to thoroughly analyze the codebase so the terms reflect what the application actually offers and how it actually behaves, not generic boilerplate.

Work in three stages:

1. Investigate. Audit the repository end to end and build an evidence-backed inventory of every term-relevant detail: what the service actually does and who can use it; how accounts and authentication work; any paid plans, billing, subscriptions, or in-app purchases; user-generated content and who owns or licenses it; AI or automated features and the nature/limits of their output; third-party services whose own terms flow through to users; usage limits, rate limits, or acceptable-use boundaries enforced in code; and any mechanisms for suspension, termination, or data deletion. Cite the specific files and lines that support each finding so the terms are defensible.

2. Confirm the gaps. List anything that materially affects the terms but isn't determinable from code alone — legal entity name, governing law and venue, age/eligibility requirements, pricing and refund policy, warranty and liability posture, dispute-resolution preferences, and contact details. Ask me about these, or state a clearly-labeled assumption I can correct.

3. Draft. Write a complete, well-structured Terms of Service that includes only the sections that genuinely apply to this project — typically: acceptance of terms, eligibility, account responsibilities, acceptable use, user content and licensing, paid terms (if any), intellectual property, third-party services, AI/automated-output disclaimers (if applicable), disclaimers of warranty, limitation of liability, indemnification, suspension and termination, changes to the terms, governing law, and contact information. Never assert a right, restriction, fee, or obligation the product doesn't actually support, and never omit one it does. Use bracketed placeholders for anything still unconfirmed, and close with reviewer notes flagging assumptions and a reminder that the draft should be reviewed by a qualified attorney before publication.

Prioritize accuracy and verifiability over completeness — a shorter set of terms that's true to the product is better than a thorough one that isn't.
```

### 7.3 Промпт генерации Политики конфиденциальности (`PRIVACY POLICY PROMPT`)
Используется для аудита потоков персональных данных (Clerk, Convex, Browserbase, Sentry, Stripe) и генерации *Privacy Policy*:

```text
PRIVACY POLICY PROMPT

Act as a privacy and compliance engineer. I need you to draft an accurate, production-ready privacy policy for this project — but before writing a single line, I want you to thoroughly analyze the codebase so the policy reflects what the application actually does, not generic boilerplate.

Work in three stages:

1. Investigate. Audit the repository end to end and build an evidence-backed inventory of every privacy-relevant detail: what personal data is collected, where it's stored, how it's secured, which third-party services and SDKs receive it, what tracking or telemetry exists, and which user-facing controls (deletion, export, consent) are actually implemented. Cite the specific files and lines that support each finding so the policy is defensible.

2. Confirm the gaps. List anything that materially affects the policy but isn't determinable from code alone — legal entity name, governing jurisdiction, contact details, retention periods, target audience. Ask me about these, or state a clearly-labeled assumption I can correct.

3. Draft. Write a complete, well-structured privacy policy that includes only the sections that genuinely apply to this project. Never claim a data practice, safeguard, or user right that the code doesn't support, and never omit one that it does. Use bracketed placeholders for anything still unconfirmed, and close with reviewer notes flagging assumptions and a reminder that the draft should be reviewed by a qualified attorney before publication.

Prioritize accuracy and verifiability over completeness — a shorter policy that's true to the code is better than a thorough one that isn't.
```

### 7.4 Вспомогательные рабочие промпты (Workflow Prompts)
* **Генерация UI по референсу**: *«На основе `PLAN.md` создай длинный, современный лендинг с hero-секцией, вдохновленной `design/design-inspo2.png`. Для генерации ИИ-изображений используй Higgsfield MCP (качество 1K, модель ChatGPT Image 2.5, анимация через Kling 3.0). Используй минималистичные шрифты Montserrat/Inter».*
* **Запрос недостающих данных от сервисов**: *«Настрой интеграцию Convex / Browserbase / Sentry. Если тебе нужны какие-то действия с моей стороны в дашбордах сервисов или переменные окружения — явно напиши мне об этом».*
* **Пользовательские промпты для самого AI Shopping Agent**:
  * *«Find me the best wireless headphones under $150.»*
  * *«Just go ahead and add this one to my cart.»*

---

## 8. Тестирование, отладка и деплой в продакшен

[![Процесс разработки с ИИ: планирование, Git-воркфлоу и тестирование](https://i.postimg.cc/66fZqNpT/The-AI-development-process-and-planning.jpg)](https://postimg.cc/Dmm0pHsK)

### 8.1 Матрица автоматизированного тестирования
В проекте сконфигурирован **Vitest** (`vitest.config.mts`). Стратегия тестирования охватывает 4 уровня:

| Уровень тестирования | Инструменты | Объекты и сценарии проверки |
| :--- | :--- | :--- |
| **Unit Tests** | Vitest / Jest | Валидаторы схем Convex (`convex/schema.ts`), вспомогательные функции парсинга товаров, верификация криптографических подписей вебхуков Stripe. |
| **Integration Tests** | Convex Test Helpers | Проверка авторизации `ctx.auth.getUserIdentity()`, срабатывание блокировки при попытке создать 6-й чат на тарифе `free`, обновление статуса до `pro` после вебхука Stripe. |
| **Agent Logic Mocks** | Stagehand Mocks | Валидация структуры массива `products` (`title`, `price`, `image`, `url`), корректный переход статуса в `awaiting_human` перед оплатой, отправка алертов при сбоях. |
| **E2E Tests** | Playwright | Сквозной сценарий: регистрация через Clerk, создание чата, рендеринг окна Live View от Browserbase, прохождение тестовой оплаты Stripe Checkout. |

### 8.2 Ручное тестирование и симуляция сбоев
1. **Тестирование мониторинга (`/sentry-example-page` и страница логов)**:
   * В проекте предусмотрена тестовая страница `/sentry-example-page` с кнопками генерации клиентских ошибок, серверных исключений, трассировок и всплесков логов (`info`, `warning`, `error`, `traffic burst`).
   * Это позволяет проверить запись **Session Replay**, поиск по тегам в **Sentry Logs** и работу ИИ-отладчика **Seer** для автоматического создания Pull Request.
2. **Тестирование платежей в E-commerce**:
   * Для проверки полного цикла покупки без списания реальных средств рекомендуется использовать тестовый стенд `automationexercise.com` и тестовую карту Stripe (`4242 4242 4242 4242`, любая будущая дата и любой 3-значный CVC).

### 8.3 Чек-лист сборки и деплоя на Vercel
Перед публикацией в продакшен выполните следующие шаги:

1. **Проверка типов, линтер и запуск тестов**:
   ```bash
   npx tsc --noEmit
   npm run lint
   npm run test
   ```
2. **Деплой схемы и функций Convex в продакшен**:
   ```bash
   npx convex deploy
   ```
   *(Важно: данные локальной среды разработки и продакшен-окружения Convex полностью изолированы).*
3. **Настройка переменных и деплой на Vercel**:
   * Импортируйте репозиторий в Vercel (или выполните деплой через Vercel CLI).
   * Перенесите все переменные из `.env.local` в настройки **Environment Variables** проекта на Vercel (указав продакшен-ключи для Clerk, Convex, Stripe и Sentry).
   * Обновите URL вебхука в Stripe Dashboard на продакшен-адрес (`https://your-domain.vercel.app/api/webhooks/stripe`).
   * Запушьте финальные изменения (`git push origin main`) и убедитесь, что сборка получила статус **Ready**.