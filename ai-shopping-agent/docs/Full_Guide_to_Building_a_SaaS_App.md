# Полное руководство по созданию SaaS-приложения: AI Shopping Agent на Next.js, Convex, Stagehand и Stripe

---

## Введение: Автономный ИИ-агент для e-Commerce

Что если бы вам больше не приходилось тратить по 30 минут на сравнение цен в интернет-магазинах, а ваш персональный ИИ-агент запускал облачный браузер, находил лучшие товары на Target.com и останавливался ровно перед вводом банковской карты? В этом интерактивном руководстве мы подробно разберем, как спроектировать, разработать, монетизировать и развернуть полноценный SaaS-продукт **AI Shopping Agent** (рабочее название _Isle_).

После прохождения этого урока вы сможете:

- Спроектировать архитектуру full-stack приложения на стеке **Next.js**, **TypeScript**, **Clerk**, **Convex** и **Stripe**.
- Настроить облачную автоматизацию веб-браузинга на естественном языке с помощью **Browserbase Infrastructure** и **Stagehand SDK**.
- Реализовать схему базы данных Convex, реактивные мутации и механизм жестких лимитов (**hard caps**) для бесплатного тарифа.
- Интегрировать обработчик вебхуков Stripe для автоматического обновления тарифных планов пользователей.
- Внедрить сквозной мониторинг с **Sentry Logs**, **Session Replays** и автономную отладку ошибок с помощью **Seer AI**.

## Планирование и проектирование UX/UI

Успешная разработка с помощью ИИ-ассистентов (Claude, Cursor, Codex) начинается не с мгновенного написания кода, а с этапа **Plan Mode**. Главная цель этого этапа — провести детальное интервью с разработчиком, чтобы устранить любые догадки AI до генерации первой строчки кода.

### Регламент взаимодействия в Plan Mode

1.  **Интервьюирование короткие пачками**: ИИ задает от 3 до 6 вопросов по ключевым доменам (продуктовые сценарии, стек, модель данных, монетизация).
2.  **Фиксация решений в`plan.md`**: Сохранение утвержденной спецификации в файле проекта.
3.  **Правила для ИИ-агентов в`AGENTS.md`**: Создание правил и ограничений архитектуры, которые служат инструкцией для сторонних ИИ-кодеров.

### UX/UI дизайн и visual inspiration

Для создания премиального интерфейса не стоит полагаться на стандартные шаблоны AI. Эффективный подбор дизайна строится следующим образом:

- **Pinterest и референсы**: Поиск реальных веб-интерфейсов (направление AI / Dark theme) и сохранение их в папку `design/` (например, `design-inspo2.png`).
- **Генерация визуальных активов (Hicksfield MCP / ChatGPT)**: Автоматическое создание 3D-аваторов и иллюстраций агента без текста с прозрачным фоном.
- **Стек фронтенда**: Next.js App Router, Tailwind CSS, компоненты **Shadcn/ui** и плавные анимации (GSAP / Framer Motion).
- **Двухпанельный интерфейс**: Левая панель содержит боковое меню диалогов с группировкой по датам (Сегодня, Вчера, Прошлые 7 дней), а правая — чат с агентом и интерактивную трансляцию **Browserbase Live View**.

## Архитектура базы данных и бэкенд-логика Convex

В качестве бэкенда и базы данных реального времени используется **Convex**. В отличие от традиционных SQL/NoSQL баз данных, Convex предоставляет полностью типизированную схему на TypeScript с моментальной синхронизацией реактивных подписок на клиенте.

### Схема базы данных (`convex/schema.ts`)

База данных состоит из четырех основных таблиц:

1.  **`users`**: Профили пользователей, привязанные к Clerk (`clerkId`), с полями подписки Stripe (`stripeCustomerId`, `stripeSubscriptionId`, `subscriptionTier`). Покрыта индексом `by_clerk_id`.
2.  **`chats`**: Сессии диалогов пользователей (`userId`, `title`, `status`, `browserbaseSessionId`). Содержит индексы `by_user` и `by_user_created`.
3.  **`messages`**: История сообщений (`chatId`, `role`, `content`) и структурированный массив найденных товаров `products` (массив объектов с полями `title`, `price`, `image`, `url`). Покрыта индексом `by_chat`.
4.  **`agentRuns`**: Логирование текущих шагов агента (`chatId`, `step`, `status`: `running` | `awaiting_human` | `finished`).

```
// Пример мутации сохранения сообщения (convex/messages.ts)
import { mutation } from "./_generated/server";
import { v } from "convex/values";

export const sendMessage = mutation({
  args: {
    chatId: v.id(\"chats\"),
    role: v.union(v.literal(\"user\"), v.literal(\"assistant\"), v.literal(\"system\")),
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
    if (!identity) throw new Error(\"Необходима авторизация\");

    const chat = await ctx.db.get(args.chatId);
    if (!chat || chat.userId !== identity.subject) {
      throw new Error(\"Чат не найден или доступ запрещен\");
    }

    return await ctx.db.insert(\"messages\", {
      chatId: args.chatId,
      role: args.role,
      content: args.content,
      products: args.products,
      createdAt: Date.now(),
    });
  },
});
```"
        },
        {
          "type": "ARTIFACT",
          "name": "Шпаргалка по схеме и мутациям Convex",
          "artifact_type": "FLASHCARDS",
          "description": "Набор карточек для запоминания ключевых таблиц, индексов и защищенных мутаций в Convex."
        }
      ]
    },
    {
      "heading": "Автоматизация на естественном языке: Browserbase и Stagehand SDK",
      "blocks": [
        {
          "type": "TEXT",
          "content": "Главное отличие **AI Shopping Agent** от обычных текстовых ботов — способность взаимодействовать с реальными веб-сайтами в облаке. Для этого используется комбинация **Browserbase Infrastructure** и **Stagehand SDK**.\n\n### Почему Stagehand, а не Playwright?\n* **Управление на естественном языке**: Вместо жестких и хрупких CSS-селекторов или XPath (`document.querySelector('.btn-buy')`), Stagehand принимают команды на обычном языке: *\"Найди беспроводные наушники до $150 на Target.com\"*.\n* **Эффективность**: Согласно бенчмаркам, Stagehand в **2 раза быстрее** и на **80% эффективнее по расходу токенов** по сравнению с классическим Playwright.\n\n### Ключевые механизмы инфраструктуры Browserbase\n1. **Live View API**: Потоковая трансляция экрана облачного браузера напрямую в UI React-компонента в реальном времени.\n2. **Session Persistence**: Сохранение куки и сессий авторизации. Пользователю не нужно заново входить на Target.com при каждом новом запуске.\n3. **Human-in-the-Loop (Человек в контуре)**: Когда агент находит товар и добавляет его в корзину, его статус меняется на `awaiting_human`. Агент **строго останавливается** перед вводом персональных данных или платежной карты. Пользователь берет интерактивное управление сессией на себя и завершает покупку вручную."
        },
        {
          "type": "ARTIFACT",
          "name": "Архитектура взаимодействия Browserbase и Stagehand",
          "artifact_type": "INFOGRAPHIC",
          "description": "Наглядная схема потока данных между пользователем, Next.js, Stagehand SDK, облаком Browserbase и целевым магазином Target.com."
        }
      ]
    },
    {
      "heading": "Монетизация и биллинг: Ограничение лимитов и вебхуки Stripe",
      "blocks": [
        {
          "type": "TEXT",
          "content": "Для превращения приложения в действующий SaaS бизнес реализована двухуровневая модель подписок:\n* **Free Plan**: До 5 бесплатных запусков агента (с жестким ограничением — **hard caps**).\n* **Pro Plan**: Безлимитное количество сессий с возможностью помесячной ($20/мес) или годовой оплаты.\n\n### Проверка лимитов в Convex (`convex/chats.ts`)\nПеред стартом браузерной сессии выpoint-мутация `createChatAndCheckLimit` подсчитывает количество созданных чатов пользователя. Если `subscriptionTier === \"free\"` и количество сессий `>= 5`, мутация выбрасывает исключение, и фронтенд открывает модальное окно перехода на Pro-тариф.\n\n### Интеграция Stripe Checkout и вебхуков (`app/api/webhooks/stripe/route.ts`)\nДля автоматической смены тарифа при оплате используется обработчик Stripe Webhooks:\n\n```typescript
import { NextResponse } from \"next/server\";
import Stripe from \"stripe\";
import { fetchMutation } from \"convex/nextjs\";
import { internal } from \"@/convex/_generated/api\";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, { apiVersion: \"2023-10-16\" });

export async function POST(req: Request) {
  const body = await req.text();
  const signature = req.headers.get(\"stripe-signature\")!;
  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(body, signature, process.env.STRIPE_WEBHOOK_SECRET!);
  } catch (err: any) {
    return new NextResponse(`Webhook Error: ${err.message}`, { status: 400 });
  }

  if (event.type === \"checkout.session.completed\") {
    const session = event.data.object as Stripe.Checkout.Session;
    // client_reference_id содержит clerkId пользователя
    const userId = session.client_reference_id || session.metadata?.userId;

    if (userId) {
      await fetchMutation(internal.users.updateSubscriptionTier, {
        clerkId: userId,
        stripeCustomerId: session.customer as string,
        stripeSubscriptionId: session.subscription as string,
        subscriptionTier: \"pro\",
      });
    }
  }
  return NextResponse.json({ received: true });
}
```\n\n### Чек-лист отладки через Stripe CLI\n1. Авторизация: `stripe login`.\n2. Перенаправление событий на локальный сервер: `stripe listen --forward-to localhost:3000/api/webhooks/stripe`.\n3. Копирование полученного `whsec_...` в `.env.local` под именем `STRIPE_WEBHOOK_SECRET`.\n4. Тестовая симуляция: `stripe trigger checkout.session.completed`."
        },
        {
          "type": "ARTIFACT",
          "name": "Поток монетизации и обработки платежей Stripe",
          "artifact_type": "SLIDE_DECK",
          "description": "Презентация жизненного цикла подписки: от проверки лимитов в Convex до обработки вебхуков Stripe и смены статуса пользователя."
        }
      ]
    },
    {
      "heading": "Сквозная наблюдаемость: Sentry Logs, Replays и AI-отладчик Seer",
      "blocks": [
        {
          "type": "TEXT",
          "content": "В реальных приложениях веб-серфинг агентов может сбоить из-за изменения структуры страниц или сетевых задержек. Для отслеживания ошибок в продакшене используется **Sentry**.\n\n### Три столпа наблюдаемости Sentry\n1. **Sentry Logs**: Структурированное облачное логирование (`info`, `warning`, `error`, `fatal`). В отличие от `console.log`, логи сохраняются на серверах Sentry, позволяя фильтровать события по ID пользователей, регионам и статусам платежей.\n2. **Session Replays**: Визуальная видеозапись действий пользователя и браузера агента в момент возникновения ошибки. Текст и поля ввода автоматически маскируются для защиты privacy.\n3. **Tracing**: Мониторинг времени выполнения асинхронных вызовов Stagehand и запросов к Convex.\n\n### Автономное исправление ошибок с Seer AI\n**Seer** — это AI-агент от Sentry, интегрированный с GitHub-репозиторием проекта. Когда пользователь сталкивается с ошибкой:\n* Sentry передает стектрейс и логи агенту Seer.\n* Seer анализирует исходный код приложения в GitHub.\n* Определяет первопричину сбоя и автоматически формирует **Pull Request** с готовым исправлением кода.\n\n### Юридические страницы (Terms of Service & Privacy Policy)\nДля подготовки юридических документов используются специализированные промпты (см. артефакты), которые предписывают ИИ сначала полностью проанализировать репозиторий (`Investigate`), затем выявить пробелы (`Confirm the gaps`) и только потом сформировать точно отвечающий коду текст (`Draft`)."
        },
        {
          "type": "ARTIFACT",
          "name": "Принципы работы Sentry Logs и Seer AI",
          "artifact_type": "AUDIO_OVERVIEW",
          "description": "Аудио-обзор механизмов сквозной наблюдаемости, маскирования Session Replays и автоисправления PR через Seer AI."
        }
      ]
    },
    {
      "heading": "Стратегия тестирования и финальный деплой на Vercel",
      "blocks": [
        {
          "type": "TEXT",
          "content": "Перед запуском SaaS-продукта в продакшен необходимо пройти полный цикл тестирования и конфигурации окружения.\n\n### Матрица автоматического тестирования\n* **Unit Tests (Vitest)**: Валидаторы схем Convex, парсеры цен, проверка подписи Stripe (`constructEvent`).\n* **Integration Tests (Convex Test Helpers)**: Проверка блокировки мутации на 6-м бесплатном запросе и работы `ctx.auth`.\n* **Agent Logic Mocks**: Проверка структуры карточек `products` и перехода в статус `awaiting_human`.\n* **E2E Tests (Playwright)**: Сквозной тест от авторизации через Clerk до отображения Live View и оплаты.\n\n### Переменные окружения (`.env.example`)\nФайл конфигурации содержит следующие ключевые секции:\n```env
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_FRONTEND_API_URL=https://...clerk.accounts.dev
CONVEX_DEPLOYMENT=dev:...
NEXT_PUBLIC_CONVEX_URL=https://...convex.cloud
BROWSERBASE_API_KEY=bb_...
BROWSERBASE_PROJECT_ID=...
OPENAI_API_KEY=sk-proj-...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRO_MONTHLY_PRICE_ID=price_...
NEXT_PUBLIC_SENTRY_DSN=https://...@sentry.io/...
SENTRY_AUTH_TOKEN=sntrys_...
```\n\n### Пошаговый чек-лист деплоя на Vercel\n1. **Компиляция**: Выполнить `npx tsc --noEmit` и `npm run lint`.\n2. **База данных**: Развернуть продакшен-схему Convex командой `npx convex deploy`.\n3. **Переменные Vercel**: Перенести все ключи из `.env.local` в панель *Vercel -> Project Settings -> Environment Variables*.\n4. **Продакшен-вебхук Stripe**: Зарегистрировать эндпоинт `https://<domain>/api/webhooks/stripe` в Stripe Dashboard и скопировать `STRIPE_WEBHOOK_SECRET`.\n5. **Публикация**: Выполнить `git push origin main` и убедиться в статусе **Ready** на Vercel."
        },
        {
          "type": "ARTIFACT",
          "name": "Чек-лист готовности к продакшену",
          "artifact_type": "SLIDE_DECK",
          "description": "Пошаговое руководство по финальной проверке типов, тестов, продакшен-деплою Convex и настройке Vercel."
        }
      ]
    },
    {
      "heading": "Заключение и итоговая проверка",
      "blocks": [
        {
          "type": "TEXT",
          "content": "Вы изучили полный цикл создания автономного SaaS-агента для покупок: от проектирования в Plan Mode и верстки UI до построения реактивной базы данных Convex, ИИ-автоматизации через Browserbase/Stagehand, монетизации со Stripe и мониторинга в Sentry.\n\n### Главные выводы уроков:\n* **Plan Mode & AGENTS.md** предотвращают хаотичную генерацию кода и фиксируют архитектуру.\n* **Stagehand SDK** позволяет управлять браузером на естественном языке без хрупких CSS-селекторов.\n* **Human-in-the-Loop** гарантирует безопасность, останавливая ИИ на этапе корзины (`awaiting_human`).\n* **Convex Hard Caps** и **Stripe Webhooks** обеспечивают надежный контроль бесплатных лимитов и автоматический апгрейд подписок.\n* **Sentry + Seer AI** создают замкнутую систему обнаружения и автоисправления ошибок в продакшене."
        },
        {
          "type": "ARTIFACT",
          "name": "Итоговый тест по разработке AI Shopping Agent",
          "artifact_type": "QUIZ",
          "description": "Комплексный тест для проверки знаний по архитектуре Convex, автоматизации Stagehand, монетизации Stripe и отладке в Sentry."
        }
      ]
    }
```