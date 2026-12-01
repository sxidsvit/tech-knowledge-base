# Спецификация и план архитектуры: AI Shopping Agent ("Shops for Me")

В данном публикационном документе представлена полная техническая спецификация и архитектурный план веб-приложения **AI Shopping Agent** (рабочее название — *Isle* / *ai-shopping-agent*). Документ обобщает архитектурные решения, схему базы данных, логику автономии ИИ-агента, модель монетизации, стратегию мониторинга, а также регламенты тестирования и деплоя в продакшен.

Документ подготовлен на основе материалов репозитория `ai-shopping-agent` на GitHub, обучающего курса каналов *Codesistency*, документации платформы мониторинга *Sentry*, а также структурного фреймворка проектирования веб-приложений *Plan Mode*.

---

## 1. Концепция продукта и сценарии использования

### 1.1 Назначение и ключевая ценность
Приложение представляет собой полнофункциональный SaaS-сервис, предоставляющий пользователю персонального автономного ИИ-агента для совершения покупок в интернет-магазинах (например, Target.com). В отличие от традиционных текстовых диалоговых ботов, агент физически управляет облачной сессией браузера: самостоятельно переходит на сайты e-commerce, выполняет поиск товаров по критериям пользователя, сравнивает цены, анализирует варианты и формирует структурированную подборку результатов с изображениями, ценами и прямыми ссылками.

### 1.2 Паттерн взаимодействия Human-in-the-Loop
Для обеспечения безопасности и конфиденциальности данных в системе реализован паттерн «человек в контуре» (Human-in-the-Loop). Когда агент доходит до этапов, требующих ввода персональной информации (авторизация в магазине, указание адреса доставки, ввод платежных реквизитов), сессия приостанавливается. Пользователь может взять интерактивное управление браузером на себя через потоковый интерфейс и завершить транзакцию вручную.

---

## 2. Архитектура системы и стек технологий

Архитектура системы объединяет современный full-stack веб-фреймворк, реактивный бэкенд, облачную инфраструктуру управления браузерами и сервисы мониторинга.

### 2.1 Обзор стека технологий

* **Фронтенд и веб-фреймворк**: Next.js (App Router), TypeScript, Tailwind CSS, компоненты Shadcn/ui.
* **Аутентификация и управление пользователями**: Clerk (поддержка Google OAuth и Email Magic Links).
* **База данных и реактивный бэкенд**: Convex (реальное время, индексы, типизированные мутации и запросы).
* **Облачный браузер и ИИ-автоматизация**: Browserbase Infrastructure и открытый SDK Stagehand (Natural Language Browser Automation).
* **Биллинг и подписки**: Stripe (Stripe Checkout, Webhooks, разделение на Free и Pro тарифы).
* **Мониторинг, логирование и отладка**: Sentry (Sentry Logs, Session Replays, Tracing, AI-отладчик Seer).

---

## 3. Схема базы данных Convex и бэкенд-логика

Хранение данных, обработка историй чата и управление состоянием агента реализованы в Convex. Схема описывается в файле `convex/schema.ts` с использованием строгих валидаторов типов `v`.

### 3.1 Описание таблиц базы данных

Система использует четыре основные таблицы:

1. **`users`**: Связывает записи пользователей Clerk с идентификаторами подписок Stripe и определяет текущий тарифный план.
2. **`chats`**: Хранит сессии диалогов пользователя и идентифицирует привязанную сессию облачного браузера Browserbase.
3. **`messages`**: Содержит историю сообщений диалога, а также структурированный массив найденных товаров (`products`).
4. **`agentRuns`**: Фиксирует текущий статус и шаги выполнения задачи агентом.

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

### 3.2 Ключевые серверные мутации

#### Мутация сохранения сообщений (`convex/messages.ts`)
Выполняет авторизацию через `ctx.auth`, проверяет принадлежность чата пользователю и записывает сообщение в базу данных:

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

#### Мутация контроля лимитов и создания сессии (`convex/chats.ts`)
Ограничивает количество запусков для пользователей на бесплатном тарифе до 5 сессий:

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

---

## 4. Интеграция ИИ-агента: Browserbase и Stagehand SDK

### 4.1 Естественный язык вместо CSS-селекторов
Для управления браузером используется SDK Stagehand от команды Browserbase. В отличие от Playwright или Selenium, требующих жесткой привязки к селекторам, Stagehand интерпретирует команды на естественном языке. Согласно данным разработчиков Browserbase, Stagehand работает в 2 раза быстрее и на 80% эффективнее по расходу токенов по сравнению с традиционными фреймворками.

### 4.2 Особенности инфраструктуры
* **Live View API**: Транслирует действия браузера в UI Next.js в реальном времени.
* **Session Persistence**: Сохраняет сессионные куки и состояния входа пользователя, избавляя от повторных авторизаций при новых запусках.
* **Точка остановки**: Агент завершает работу на этапе корзины (`awaiting_human`), передавая интерактивный контроль пользователю.

---

## 5. Монетизация и обработка платежей Stripe

### 5.1 Архитектура биллинга
Модель монетизации разделена на **Free Plan** (5 бесплатных сессий с жестким ограничением) и **Pro Plan** (безлимитные запуски агента). 

### 5.2 Обработчик вебхуков Stripe (`app/api/webhooks/stripe/route.ts`)
Связывает транзакции Stripe с аккаунтами пользователей в Convex:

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

## 6. Мониторинг, логирование и отладка через Sentry

### 6.1 Три столпа наблюдаемости Sentry
1. **Sentry Logs**: Структурированные облачные логи (`info`, `warning`, `error`, `fatal`) с возможностью фильтрации по ID пользователей и регионам.
2. **Session Replays**: Визуальные видеозаписи действий пользователя в момент возникновения ошибки.
3. **Tracing**: Мониторинг времени отклика сетевых запросов и выполнения вызовов Stagehand.

### 6.2 Автоматическое исправление ошибок с Seer AI
При возникновении ошибки Sentry передает данные трассировки и стектрейс AI-агенту **Seer**. Сопоставляя сбой с исходным кодом в GitHub-репозитории, Seer определяет первопричину и может автоматически сгенерировать Pull Request с исправлением.

---

## 7. Стратегия тестирования и чек-лист деплоя

### 7.1 Матрица автоматического тестирования

Следующая таблица содержит структуру автоматизированного тестирования компонентов системы:

| Уровень тестов | Инструменты | Объект тестирования |
| :--- | :--- | :--- |
| **Unit Tests** | Vitest / Jest | Валидаторы схем Convex, вспомогательные функции парсинга, проверка подписей Stripe. |
| **Integration Tests** | Convex Test Helpers | Проверка `ctx.auth`, блокировка на 6-м бесплатном запросе, обновления тарифов Stripe. |
| **Agent Logic Mocks** | Stagehand Mocks | Валидация структуры `products`, переходы в состояние `awaiting_human`, алерты Sentry. |
| **E2E Tests** | Playwright | Авторизация Clerk, создание чата, отображение Live View, Stripe Checkout. |

### 7.2 Структура конфигурации окружения (.env.example)

Переменные окружения сгруппированы по функциональным модулям системы:

* `NEXT_PUBLIC_APP_URL` — базовый URL приложения.
* `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `CLERK_FRONTEND_API_URL` — ключи аутентификации Clerk.
* `CONVEX_DEPLOYMENT`, `NEXT_PUBLIC_CONVEX_URL` — параметры подключения к Convex.
* `BROWSERBASE_API_KEY`, `BROWSERBASE_PROJECT_ID`, `OPENAI_API_KEY` — учетные данные браузера и LLM.
* `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRO_MONTHLY_PRICE_ID` — конфигурация биллинга Stripe.
* `NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, `SENTRY_PROJECT` — параметры отслеживания Sentry.

### 7.3 Пошаговый гайд сборки и выхода в продакшен

1. **Компиляция и линтинг**:
   ```bash
   npx tsc --noEmit
   npm run lint
   npm run test
   ```
2. **Публикация схемы Convex**:
   ```bash
   npx convex deploy
   ```
3. **Настройка Vercel и Stripe**:
   * Перенесите все ключи в настройки окружения Vercel.
   * Зарегистрируйте вебхук в Stripe Dashboard и укажите полученный secret в `STRIPE_WEBHOOK_SECRET`.
4. **Финишация деплоя**:
   * Выполните `git push origin main` и убедитесь, что сборка на Vercel завершилась со статусом **Ready**.
