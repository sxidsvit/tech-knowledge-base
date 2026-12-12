# Техническая документация проекта AdMuse

## 1. Назначение приложения

**AdMuse** — это AI-студия для создания профессиональных рекламных креативов из обычных фотографий товаров. Приложение превращает «сырой» снимок продукта (например, флакон духов, кроссовки или наушники) в готовый маркетинговый материал, адаптированный под разные площадки.

### Ключевые возможности продукта:

* **Генерация рекламных концептов:** Пользователь загружает фото товара, описывает желаемую сцену (или оставляет промпт пустым/указывает только площадку) и получает от 2 до 4 вариантов готовой рекламы с сохранением геометрии и логотипа исходного товара.

* **Итеративное редактирование с историей версий:** Возможность в формате чата изменять детали изображения (перекрасить этикетку), заменять фон (`Background`), удалять лишние объекты (`Remove`) или расширять границы кадра (`Generative Fill`). Каждое изменение создает новую версию (`v1`, `v2`, `v3`...), не перезаписывая оригинал.

* **Финализация и ресайз:** Наложение рекламного заголовка (`Headline`) поверх изображения, умное кадрирование под форматы соцсетей (`1:1`, `4:5`, `16:9`) и скачивание файлов в высоком разрешении.

* **Командная работа (Multi-tenancy):** Поддержка личных пространств (`Personal`) и команд (`Organizations`), где несколько участников могут совместно работать над одними рекламными кампаниями.

* **Биллинг и система кредитов:** Тарифные планы (`Free`, `Pro`, `Team`) с ежемесячными лимитами генераций и защитой от двойного списания при сетевых сбоях или двойных кликах.

## 2. Архитектура и структура проекта

[![Project_architecture_and_structure.jpeg](https://i.postimg.cc/brNTG5cm/Project-architecture-and-structure.jpg)](https://postimg.cc/JDvJvPhX)

Приложение построено на базе **Next.js 16 (App Router)** с использованием подхода **Agentic Engineering** (управление разработкой через строго типизированные контракты, файл памяти `AGENTS.md` и пошаговые планы в папке `prompts/`).

### Принцип разделения ответственности (Who Owns What):

Архитектура строится на строгом разделении зон ответственности между тремя ключевыми сервисами:

1. **Clerk** владеет идентификацией пользователей, сессиями, организациями (командами) и подписками (биллингом).

2. **Cloudinary** отвечает за хранение приватных исходников, AI-генерацию, редактирование, ресайз и быструю доставку через CDN.

3. **PostgreSQL (Prisma ORM)** хранит все остальные данные: чаты, сообщения, историю версий ассетов, состояния фоновых задач и учет потраченных кредитов.

### Файловая структура приложения:

```
admuse/
├── app/                          # Маршрутизация Next.js App Router
│   ├── (auth)/                   # Страницы входа (sign-in) и регистрации (sign-up)
│   ├── chats/[chatId]/           # Динамический маршрут конкретного рекламного чата
│   ├── pricing/                  # Публичная страница тарифов (Free, Pro, Team)
│   ├── profile/                  # Профиль пользователя, статистика лимитов и удаление аккаунта
│   ├── design-system/            # Dev-страница со всеми UI-токенами и компонентами
│   ├── api/                      # Эндпоинты (например, для поллинга статусов генерации)
│   ├── globals.css               # Единый источник истины для дизайн-токенов (цвета, шрифты, радиусы)
│   └── page.tsx                  # Главный экран студии (пустое состояние / новый чат)
├── components/                   # Переиспользуемые UI-компоненты дизайн-системы
├── docs/
│   └── data-model.md             # Архитектурная спецификация БД, связей и индексов
├── lib/
│   ├── data/                     # Слой доступа к данным (контракт между UI и БД)
│   ├── cloudinary/               # Логика генерации подписей, загрузки и AI-трансформаций
│   └── auth/                     # Хелперы проверки сессии (getSessionContext, requireUserId)
├── prisma/
│   ├── schema.prisma             # Контракт базы данных (модели, индексы, связи)
│   ├── migrations/               # История SQL-миграций (включая начальную init)
│   ├── db.ts                     # Синглтон-инстанс Prisma Client
│   └── seed.ts                   # Скрипт наполнения БД демонстрационными чатами
├── prompts/                      # Планы фич (01-design-system.md ... 14-profile.md) и template.md
├── proxy.ts                      # Edge-перехватчик запросов (аналог middleware.ts в Next.js 16)
├── AGENTS.md                     # Файл памяти и инвариантов системы для AI-агентов
└── prisma.config.ts              # Конфигурация Prisma ORM 8

```

## 3. Используемые сервисы и библиотеки

| Категория | Технология / Сервис | Назначение в проекте | 
| ----- | ----- | ----- | 
| **Фреймворк** | **Next.js 16** (App Router, Turbopack) | Full-stack основа: рендеринг UI, Server Actions, функция `after()` для фоновых задач. | 
| **Язык и стили** | **TypeScript, Tailwind CSS, Lucide React** | Строгая типизация, атомарная стилизация на основе CSS-токенов, векторные иконки. | 
| **Аутентификация и Биллинг** | **Clerk** (`@clerk/nextjs`) | Регистрация, OAuth (Google), управление командами (`Organizations`) и прием платежей через Stripe (`Clerk Billing`). | 
| **Медиа и AI-генерация** | **Cloudinary** (`cloudinary`, `next-cloudinary`) | Приватное хранилище, модели генерации (`GPT Image 2.5`), генеративное редактирование (`Background Replace`, `Object Remove`, `Generative Fill`), `AI Vision` для анализа фото. | 
| **База данных и ORM** | **PostgreSQL & Prisma ORM 8** | Реляционное хранилище с жесткими ограничениями целостности, транзакциями и автогенерацией типов. | 
| **Инструменты AI-разработки** | **Claude Code, Skills, MCP** | Среда разработки с подключенными официальными документациями и MCP-серверами для Clerk, Cloudinary и Prisma. | 

## 4. Механизм сессий, контекст и работа с транзакциями

[![Session_mechanism.jpeg](https://i.postimg.cc/Y0q34PKW/Session-mechanism.jpg)](https://postimg.cc/BLkDkMvS)

### 4.1. Как создается и передается сессия (Clerk + Cookies)

В AdMuse собственная таблица сессий в PostgreSQL **не создается** — управление жизненным циклом сессии полностью делегировано сервису **Clerk**.

1. **Создание сессии:** Когда пользователь входит по email/паролю или через Google OAuth, Clerk проверяет учетные данные на своей стороне и выпускает короткоживущий криптографически подписанный токен сессии (JWT).

2. **Хранение в браузере (Cookies):** Clerk SDK устанавливает в браузер пользователя защищенную `HttpOnly` куку `__session` (а также клиентскую куку состояния). Использование `HttpOnly` защищает токен от кражи через XSS-атаки (JavaScript на странице не может прочитать эту куку).

3. **Передача при каждом запросе:** При любом переходе по страницам, вызове Server Action или API-запросе (например, при поллинге статусов каждые 2 секунды) браузер автоматически прикрепляет куку `__session` к HTTP-заголовкам.

4. **Переключение контекста команды:** Когда пользователь в меню выбирает команду (Clerk Organization), Clerk обновляет активный `org_id` внутри токена сессии. Никакие ID пользователя или команды никогда не передаются в теле запроса (`body`) или параметрах URL — сервер извлекает их исключительно из проверенной куки.

5. **Верификация на сервере:** На уровне Edge (`proxy.ts`) и внутри серверных функций (`auth()` из `@clerk/nextjs/server`) сервер валидирует криптографическую подпись JWT-токена из куки с помощью публичного ключа Clerk. Это происходит локально в памяти за доли миллисекунды без сетевого запроса к серверам Clerk.

### 4.2. Как и где используется `getSessionContext()`

Функция `getSessionContext()` (и ее строгий вариант `requireUserId()`) — это единая точка входа для проверки прав доступа на сервере. Она используется **в самом начале (первой строкой) каждого Server Action, API Route и Server Component**, который читает или изменяет пользовательские данные.

**Зачем она нужна:**

* Гарантирует, что даже если злоумышленник обойдет проверку маршрутов в `proxy.ts`, серверное действие не выполнится без валидной сессии.

* Автоматически вычисляет текущее рабочее пространство (`workspaceId`), избавляя бизнес-логику от необходимости вручную проверять, работает ли пользователь сейчас в личном профиле или от имени команды.

**Реализация `lib/auth/session.ts`:**

```typescript
import { auth } from '@clerk/nextjs/server';

export async function getSessionContext() {
  // Извлекаем данные из криптографически проверенной куки __session
  const { userId, orgId } = await auth();
  
  if (!userId) {
    throw new Error('Unauthorized: требуется авторизация');
  }

  // Если в сессии выбрана организация, владельцем данных выступает orgId.
  // Иначе используется личный ID пользователя (userId).
  const workspaceId = orgId ?? userId;

  return { 
    userId,                // Кто совершает действие (автор)
    workspaceId,           // Кому принадлежат данные (личный аккаунт или команда)
    isTeam: Boolean(orgId) // Флаг командного режима
  };
}
```

**Пример использования в слое доступа к данным (`lib/data/chats.ts`):**

```typescript
import { db } from '@/prisma/db';
import { getSessionContext } from '@/lib/auth/session';

export async function getChatById(chatId: string) {
  // 1. Получаем контекст из сессии (никогда из аргументов клиента!)
  const { workspaceId } = await getSessionContext();

  // 2. Фильтруем строго по workspaceId
  const chat = await db.chat.findFirst({
    where: {
      id: chatId,
      workspaceId, // Если чат принадлежит другому workspace, вернется null (404 Not Found)
      deletedAt: null,
    },
    include: { messages: true, assets: true },
  });

  return chat;
}
```

### 4.3. Что содержится в объекте транзакции `tx` в Prisma

При вызове `await db.$transaction(async (tx) => { ... })` Prisma передает в коллбэк объект **`tx` (Transactional Prisma Client)**.

**Что это такое и что в нем содержится:**

* **Изолированное соединение:** Под капотом Prisma берет одно конкретное физическое соединение из пула PostgreSQL, отправляет в него SQL-команду `BEGIN` и привязывает это соединение к объекту `tx`.

* **Полный API моделей:** По своей структуре и методам `tx` полностью идентичен обычному клиенту `db` (`tx.user`, `tx.chat`, `tx.message`, `tx.generation`, `tx.usage`), за исключением методов управления самими транзакциями (`$transaction`, `$connect`, `$disconnect`).

* **Контекст атомарности и блокировок:** Все запросы, выполненные через `tx`, выполняются последовательно в рамках одной неделимой транзакции БД. Если на 3-м шаге внутри коллбэка произойдет ошибка или сработает проверка `if (updatedUsage.count === 0) throw new Error(...)`, PostgreSQL выполнит `ROLLBACK` и отменит изменения, сделанные на 1-м и 2-м шагах. Если функция завершится успешно, выполнится `COMMIT`.

* **Важное правило:** Если внутри `$transaction` случайно обратиться к глобальному `db` вместо `tx`, запрос пойдет по другому соединению вне транзакции, что может привести к взаимной блокировке (Deadlock) или нарушению целостности данных.

### 4.4. Подключение БД и защита маршрутов (Примеры кода)

**Файл `prisma/db.ts` (синглтон для предотвращения утечки соединений при Hot Reload):**

```typescript
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
  });

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = db;
}
```

**Файл `proxy.ts` (Edge-перехватчик запросов в Next.js 16):**

```typescript
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server';

const isPublicRoute = createRouteMatcher([
  '/pricing(.*)',
  '/sign-in(.*)',
  '/sign-up(.*)',
]);

export default clerkMiddleware(async (auth, req) => {
  if (!isPublicRoute(req)) {
    await auth.protect();
  }
});

export const config = {
  matcher: ['/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)'],
};
```

**Пример атомарной транзакции генерации с защитой от двойного списания (`app/actions/generate.ts`):**

```typescript
'use server';

import { after } from 'next/server';
import { db } from '@/prisma/db';
import { getSessionContext } from '@/lib/auth/session';
import { runCloudinaryGenerationJob } from '@/lib/cloudinary/jobs';

export async function createAdGeneration(params: {
  chatId: string;
  prompt: string;
  requestId: string; // Уникальный UUID, генерируемый клиентом при клике
  variationsCount: number;
}) {
  const { userId, workspaceId } = await getSessionContext();

  // 1. КОРОТКАЯ ТРАНЗАКЦИЯ (длится миллисекунды, без сетевых запросов!)
  const result = await db.$transaction(async (tx) => {
    // Проверка идемпотентности через объект tx
    const existingJobs = await tx.generation.findMany({
      where: { requestId: { startsWith: params.requestId } },
    });
    if (existingJobs.length > 0) {
      return { jobs: existingJobs, alreadyExisted: true };
    }

    // Атомарное списание кредитов с проверкой лимита в одном SQL-запросе
    const updatedUsage = await tx.usage.updateMany({
      where: {
        workspaceId,
        generationsUsed: { lte: 200 - params.variationsCount },
      },
      data: {
        generationsUsed: { increment: params.variationsCount },
      },
    });

    if (updatedUsage.count === 0) {
      throw new Error('Лимит генераций исчерпан');
    }

    // Создаем сообщение пользователя
    const message = await tx.message.create({
      data: {
        chatId: params.chatId,
        workspaceId,
        userId,
        promptText: params.prompt,
      },
    });

    // Создаем задачи со статусом 'queued'
    const jobs = await Promise.all(
      Array.from({ length: params.variationsCount }).map((_, slotIndex) =>
        tx.generation.create({
          data: {
            chatId: params.chatId,
            messageId: message.id,
            slot: slotIndex,
            status: 'queued',
            requestId: `${params.requestId}_${slotIndex}`,
          },
        })
      )
    );

    return { jobs, alreadyExisted: false };
  });

  // 2. ФОНОВАЯ РАБОТА ПОСЛЕ ОТПРАВКИ ОТВЕТА КЛИЕНТУ
  if (!result.alreadyExisted) {
    after(async () => {
      await Promise.all(
        result.jobs.map((job) => runCloudinaryGenerationJob(job.id))
      );
    });
  }

  return result.jobs;
}
```

## 5. Настройка и структура базы данных

[![database_schema.jpeg](https://i.postimg.cc/BbQg8z9C/database-schema.jpg)](https://postimg.cc/ygt9tvNJ)

Проектирование базы данных проводилось до написания кода (`docs/data-model.md`), так как изменение структуры таблиц на живом проекте требует сложных миграций.

### Как настраивается БД:

1. Создается облачный инстанс PostgreSQL через команду `npx create-db@latest`, строка подключения записывается в `.env` как `DATABASE_URL`.

2. В файле `prisma/schema.prisma` описываются модели, связи, каскадные удаления и составные ключи.

3. Запускается первая миграция `npx prisma migrate dev --name init`, которая генерирует чистый SQL-код и применяет его к базе.

4. Запускается `npx prisma db seed` для наполнения БД стартовыми демонстрационными данными.

### Структура таблиц (6 ключевых сущностей):

1. **`User`**

   * `clerk_id` (String, PK) — идентификатор пользователя из Clerk.

   * *Назначение:* Синхронизация аккаунта для привязки авторства сообщений и владения личными данными.

2. **`Chat`**

   * `id` (UUID, PK), `workspace_id` (String), `user_id` (String, FK), `title` (String), `created_at`, `updated_at`, `deleted_at` (Nullable).

   * *Назначение:* Контейнер рекламной кампании.

3. **`Message`**

   * `id` (UUID, PK), `chat_id` (UUID, FK), `workspace_id` (String), `user_id` (String, FK), `prompt_text` (String), `created_at`.

   * *Назначение:* История запросов в чате с фиксацией конкретного автора.

4. **`Asset`**

   * `id` (UUID, PK), `chat_id` (UUID, FK), `message_id` (UUID, FK), `parent_asset_id` (UUID, Nullable FK), `cloudinary_public_id` (String), `kind` (Enum: `upload`, `generated`, `edited`), `version` (Int), `headline` (String, Nullable), `vision_metadata` (JSON, Nullable).

   * *Назначение:* Хранит ссылки на изображения в Cloudinary и связи между версиями при редактировании.

5. **`Generation`**

   * `id` (UUID, PK), `chat_id` (UUID, FK), `message_id` (UUID, FK), `slot` (Int), `status` (Enum: `queued`, `running`, `succeeded`, `failed`), `request_id` (String, Unique), `cloudinary_task_id` (String, Nullable).

   * *Назначение:* Отслеживание фоновых задач генерации и защита от двойного списания.

6. **`Usage`**

   * `workspace_id` (String), `period_start` (DateTime), `generations_used` (Int).

   * *Назначение:* Бухгалтерская книга учета потраченных кредитов в рамках текущего расчетного периода подписки.

## 6. Глубокий разбор архитектурных решений в БД

### 6.1. Как `workspace_id` определяет владельца (личный чат или командный)?

В системе Clerk идентификаторы пользователей и организаций имеют **разные уникальные префиксы**:

* Идентификатор личного аккаунта пользователя всегда начинается с **`user_`** (например, `user_2x9K8P7mN...`).

* Идентификатор команды (Organization) всегда начинается с **`org_`** (например, `org_2y4L1Q9zR...`).

**Как это работает в таблице `Chat`:**

* Когда пользователь создает чат в личном пространстве (`Personal`), сервер записывает в `workspace_id` его личный ID: `workspace_id = "user_2x9K8P7mN..."`.

* Когда пользователь переключается в команду и создает чат там, сервер записывает в `workspace_id` ID организации: `workspace_id = "org_2y4L1Q9zR..."`.

* При этом колонка `user_id` в обоих случаях хранит `user_2x9K8P7mN...` — то есть фиксирует, **кто именно создал** этот чат или сообщение.

* Таким образом, по самому значению `workspace_id` (префиксу `user_` или `org_`) и по совпадению с текущим `workspaceId` из сессии система однозначно определяет, кому принадлежит чат, без необходимости создавать отдельные таблицы для личных и командных чатов.

### 6.2. Как поле `parent_asset_id` строит дерево версий в таблице `Asset`?

[![Creative_Version_Tree.jpeg](https://i.postimg.cc/3RZ1xT6G/Creative-Version-Tree.jpg)](https://postimg.cc/TLpgtZT2)

В таблице `Asset` реализована **самоссылка (Self-Relation)**: колонка `parent_asset_id` является внешним ключом, который ссылается на колонку `id` **этой же таблицы `Asset`**. Это позволяет строить не просто линейный список, а полноценное ветвящееся дерево версий (как ветки в Git).

**Пошаговый сценарий работы дерева версий:**

1. **Загрузка исходника:** Пользователь загружает фото флакона духов. Создается запись `Asset #1` (`kind: 'upload'`, `parent_asset_id: null`, `version: 0`).

2. **Первая генерация (`v1`):** Пользователь просит поставить флакон на воду. Создаются две записи: `Asset #2` и `Asset #3` (`kind: 'generated'`, `parent_asset_id: Asset #1`, `version: 1`). Обе ссылаются на исходник.

3. **Редактирование (`v2`):** Пользователь выбирает `Asset #2` и просит сделать этикетку золотой (`Edit`). Создается `Asset #4` (`kind: 'edited'`, `parent_asset_id: Asset #2`, `version: 2`). Оригинал `Asset #2` при этом не перезаписывается.

4. **Откат назад и ветвление (`v3`):** Пользователю не понравился результат с золотой этикеткой. Он кликает в интерфейсе на более раннюю версию `Asset #2` (где этикетка еще обычная) и нажимает `Background` («мраморный стол»). В базе создается `Asset #5` (`kind: 'edited'`, **`parent_asset_id: Asset #2`**, `version: 3`).

В результате от узла `Asset #2` отходят две независимые ветки (`Asset #4` и `Asset #5`). Пользователь может в любой момент переключаться между ними, а цепочка `parent_asset_id` всегда позволяет восстановить точную историю происхождения любого изображения вплоть до исходного фото товара.

### 6.3. Конечный автомат (State Machine) в таблице `Generation`

[![Transaction_Generation_and_Separation_Terminal.jpeg](https://i.postimg.cc/zBk7GrMn/Transaction-Generation-and-Separation-Terminal.jpg)](https://postimg.cc/bDskmKqJ)

**Почему это называется конечным автоматом?**
В информатике конечный автомат (Finite State Machine) — это модель, которая может находиться ровно в одном из заранее заданного конечного списка состояний, а переходы между этими состояниями строго регламентированы и могут происходить только в разрешенном направлении.

В таблице `Generation` колонка `status` имеет строго 4 состояния, и **движение разрешено только вперед**:
`queued` (в очереди) $\rightarrow$ `running` (выполняется в AI) $\rightarrow$ `succeeded` (готово) **ИЛИ** `failed` (ошибка).

**Как это работает на практике и зачем нужно (Пример использования):**
Представим, что два параллельных фоновых процесса (или повторный запрос после сбоя сети) пытаются одновременно запустить одну и ту же задачу генерации. Чтобы не отправить два платных запроса в Cloudinary, воркер перед началом работы пытается «захватить» задачу с помощью атомарного условного обновления:

```typescript
// Воркер пытается перевести задачу из 'queued' в 'running'
const claimed = await db.generation.updateMany({
  where: {
    id: jobId,
    status: 'queued', // КРИТИЧНО: переход разрешен ТОЛЬКО из состояния 'queued'
  },
  data: {
    status: 'running',
  },
});

// Если count === 0, значит другой процесс уже захватил эту задачу (она уже 'running' или 'succeeded')
if (claimed.count === 0) {
  return; // Выходим, не тратя деньги на повторный вызов AI!
}
```

Если же генерация завершилась ошибкой, статус переходит в финальное состояние `failed` (которое нельзя перезапустить в той же строке — кнопка `Retry` создает новую строку `Generation` в том же `slot`), а списанный кредит в рамках той же транзакции возвращается на баланс `Usage`.

### 6.4. Идемпотентность API и защита от повторных списаний

[![Idempotentnost'-API-i-zasita-spisanij.png](https://i.postimg.cc/8CmMhbbn/Idempotentnost'-API-i-zasita-spisanij.png)](https://postimg.cc/f3kVsmpx)

Одной из главных инженерных проблем при работе с платными AI-моделями является риск повторных вызовов. Если пользователь дважды кликнет по кнопке «Сгенерировать» (double-click), отправит запрос из двух вкладок одновременно или браузер повторит запрос при нестабильном интернете, простая блокировка кнопки на фронтенде (`disabled={isLoading}`) не спасет. Без защиты на стороне сервера оба запроса дойдут до Cloudinary, и система дважды оплатит работу AI-модели и дважды спишет кредиты с баланса пользователя.

В AdMuse эта проблема решается на архитектурном уровне с помощью **идемпотентности API** и **разделения транзакций**:

1. **Клиентский ключ идемпотентности (`request_id`):** При нажатии на кнопку отправки запроса браузер генерирует уникальный UUID (например, `a1b2c3d4-e5f6...`) и передает его на сервер вместе с промптом.
2. **Уникальное ограничение в PostgreSQL:** В таблице `Generation` поле `request_id` имеет жесткий индекс `UNIQUE` (для нескольких слотов в одном запросе используются ключи вида `{requestId}_0`, `{requestId}_1`).
3. **Атомарная проверка и списание в короткой транзакции:**
   * **Первичный запрос:** Сервер открывает быструю транзакцию (длительностью несколько миллисекунд), убеждается, что задач с таким `request_id` еще нет, в одном SQL-запросе проверяет остаток лимита и списывает кредиты в таблице `Usage`, а затем создает записи со статусом `queued`. Сразу после коммита транзакции начинается асинхронный вызов AI API.
   * **Повторный запрос (дубль):** Если второй запрос с тем же `request_id` приходит в ту же миллисекунду или позже, база данных мгновенно обнаруживает существующую запись по уникальному индексу (или отсекает дубль по ошибке уникальности `P2002`). Сервер **не запускает** новый вызов AI API и **списывает 0 кредитов**, возвращая клиенту ID уже созданных задач.
4. **Автоматический возврат средств при сбое:** Поскольку списание кредита происходит авансом до долгого сетевого вызова, в случае ошибки генерации со стороны Cloudinary задача переводится в статус `failed`, а транзакция закрытия задачи автоматически возвращает списанный кредит обратно на баланс `Usage`.

### 6.5. Foreign Keys, составные ключи и составные индексы (с примером поиска)

1. **Внешние ключи (`Foreign Keys`) и `ON DELETE CASCADE`:**

   * Гарантируют ссылочную целостность (невозможно создать сообщение для несуществующего чата).

   * Автоматизируют удаление аккаунта: при удалении личного пространства пользователя PostgreSQL каскадно удаляет все его личные чаты, сообщения и ассеты, оставляя нетронутыми чаты внутри командных `workspace`.

2. **Составные внешние ключи (`Composite Foreign Keys`) для защиты Multi-tenancy:**

   * В таблице `Message` составной внешний ключ `(chat_id, workspace_id)` ссылается на уникальный ключ `(id, workspace_id)` в таблице `Chat`.

   * *Зачем это нужно:* Даже если программист допустит ошибку в коде и забудет проверить права доступа при отправке сообщения, PostgreSQL отклонит вставку строки, если `workspace_id` сообщения не совпадает с `workspace_id` целевого чата.

3. **Как составной индекс ускоряет поиск нужных чатов (Пример):**

   * На экране студии слева находится боковая панель со списком 50 последних чатов текущего рабочего пространства.

   * Без индекса при наличии 24 миллионов чатов в таблице PostgreSQL пришлось бы выполнить полное сканирование таблицы (`Seq Scan`), отфильтровать строки по `workspace_id`, отбросить удаленные (`deleted_at IS NULL`) и отсортировать оставшиеся по дате обновления (`updated_at DESC`). Это заняло бы секунды и нагрузило бы CPU.

   * В схеме задан **составной частичный индекс**:
     `@@index([workspaceId, updatedAt(sort: Desc)], where: { deletedAt: null })`

   * **Как работает поиск:** Индекс представляет собой заранее отсортированное B-Tree дерево, где записи сгруппированы сначала по `workspaceId`, а внутри каждого `workspaceId` уже выстроены по убыванию `updatedAt` (причем удаленные чаты вообще не занимают место в индексе).

   * Когда выполняется запрос:

     ```typescript
     const recentChats = await db.chat.findMany({
       where: { workspaceId: 'org_2y4L1Q9zR', deletedAt: null },
       orderBy: { updatedAt: 'desc' },
       take: 50,
     });
     ```

     PostgreSQL мгновенно находит ветку `org_2y4L1Q9zR` в индексе и просто считывает первые 50 элементов подряд (`Index Only Scan`). Время выполнения остается стабильным (около 1–2 миллисекунд), независимо от того, 100 записей в базе или 100 миллионов.

## 7. Работа с медиафайлами: Signed Upload и Signed URL (Cloudinary)

[![Secure_loading_and_signing_URL_generation.jpeg](https://i.postimg.cc/ZnKc9Qt8/Secure-loading-and-signing-URL-generation.jpg)](https://postimg.cc/Fd8c8DKz)

> **Важное уточнение по стеку:** В архитектуре AdMuse для работы с изображениями, AI-генерации и CDN используется сервис **Cloudinary** (а не Cloudflare). Механика криптографических подписей реализуется через **Signed Uploads** (подписанная загрузка) и **Signed Delivery URLs** (подписанные ссылки с типом доступа `authenticated` и режимом `Strict Transformations`).

### Почему используются криптографические подписи (Signed ID / Signed URL)?

1. **Защита от финансового разорения (Strict Transformations):** В Cloudinary параметры редактирования и AI-эффекты передаются прямо в URL (например, `e_gen_background_replace`). Включение режима `Strict Transformations` заставляет Cloudinary отклонять любые URL без валидной криптографической подписи, сгенерированной с помощью приватного `CLOUDINARY_API_SECRET`.

2. **Приватность исходников и защита Multi-tenancy (`type: 'authenticated'`):** Тип доставки `authenticated` закрывает прямой публичный доступ к оригиналу и всем его производным. Чтобы увидеть картинку, браузер должен получить от нашего сервера временную подписанную ссылку (`Signed URL`) после проверки `workspaceId`.

3. **Прямая загрузка в обход лимитов сервера (Signed Upload):** Сервер выдает браузеру подписанный «пропуск», разрешающий загрузить тяжелый файл (до 10 МБ) напрямую в Cloudinary строго в изолированную папку `uploads/{workspaceId}/{randomId}`.

### Примеры кода с объяснением

#### Шаг 1: Генерация подписи на сервере для прямой загрузки из браузера (`app/actions/upload.ts`)

```typescript
'use server';

import { v2 as cloudinary } from 'cloudinary';
import { getSessionContext } from '@/lib/auth/session';
import crypto from 'crypto';

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});

export async function getSignedUploadParams() {
  const { workspaceId } = await getSessionContext();
  
  const timestamp = Math.round(new Date().getTime() / 1000);
  // Изолируем файл в папке текущего workspace
  const publicId = `uploads/${workspaceId}/${crypto.randomUUID()}`;

  const paramsToSign = {
    timestamp,
    public_id: publicId,
    type: 'authenticated', // Делаем файл строго приватным
    overwrite: false,
  };

  // Генерируем криптографическую подпись на основе API_SECRET
  const signature = cloudinary.utils.api_sign_request(
    paramsToSign,
    process.env.CLOUDINARY_API_SECRET!
  );

  return {
    signature,
    timestamp,
    publicId,
    cloudName: process.env.CLOUDINARY_CLOUD_NAME!,
    apiKey: process.env.CLOUDINARY_API_KEY!,
  };
}
```

#### Шаг 2: Верификация загруженного файла перед сохранением в БД (`lib/cloudinary/verify.ts`)

```typescript
import { v2 as cloudinary } from 'cloudinary';

export async function verifyUploadedAsset(publicId: string, expectedWorkspaceId: string) {
  // 1. Быстрая проверка изоляции папок (защита от подмены ID чужого файла)
  const expectedPrefix = `uploads/${expectedWorkspaceId}/`;
  if (!publicId.startsWith(expectedPrefix)) {
    throw new Error('Access Denied: попытка использовать чужой файл');
  }

  // 2. Прямой запрос к Cloudinary для проверки существования, типа и размера файла
  const resource = await cloudinary.api.resource(publicId, {
    type: 'authenticated',
  });

  if (resource.resource_type !== 'image' || resource.bytes > 10 * 1024 * 1024) {
    throw new Error('Некорректный формат или превышен размер файла (макс. 10 МБ)');
  }

  return resource;
}
```

#### Шаг 3: Генерация Signed URL для отображения и ресайза на фронтенде (`lib/cloudinary/urls.ts`)

```typescript
import { v2 as cloudinary } from 'cloudinary';

export function getSignedAdUrl(options: {
  publicId: string;
  aspectRatio?: '1:1' | '4:5' | '16:9';
  headline?: string;
}) {
  const transformations: any[] = [];

  if (options.aspectRatio === '4:5') {
    transformations.push({ aspect_ratio: '4:5', crop: 'fill', gravity: 'auto' });
  } else if (options.aspectRatio === '16:9') {
    // Генеративное расширение фона (выполняется 1 раз и кэшируется в CDN)
    transformations.push({ aspect_ratio: '16:9', crop: 'pad', background: 'gen_fill' });
  }

  if (options.headline) {
    transformations.push({
      overlay: {
        font_family: 'Montserrat',
        font_size: 48,
        font_weight: 'bold',
        text: options.headline,
      },
      color: '#1A1A1A',
      background: '#FAF8F5',
      gravity: 'south',
      y: 40,
    });
  }

  // Генерация подписанного URL (s--...--)
  return cloudinary.url(options.publicId, {
    type: 'authenticated',
    sign_url: true, // Включает криптографическую подпись URL
    secure: true,
    transformation: transformations,
  });
}
```

## 8. Полный каталог промптов разработки

Ниже приведены все промпты, использованные для оркестрации AI-агента (Claude Code) на каждом этапе создания AdMuse — от инициализации проекта до настройки биллинга и рефакторинга памяти.

### Этап 01. Изучение структуры проекта

> **Контекст:** Запускается сразу после `npx create-next-app@latest`.

```
Explain every file and folder in this project, and what each one is for.
```

### Этап 02. Создание файла памяти проекта (`AGENTS.md`)

> **Контекст:** Превращение черновых заметок о правилах и архитектуре в структурированный файл инструкций для агента.

```
Here are my notes for a new project. <paste your notes>
Turn them into an AGENTS.md.
Keep it short and only include things you cannot work out by reading the code.
If anything is unclear, ask me first.
```

### Этап 03. Разработка дизайн-системы (Single Source of Truth)

> **Контекст:** Прикрепляется референс-изображение `design-system.png`.

```
Build the design system exactly as shown in the attached image. Turn every color, font, size, radius and glow into theme tokens, and every element into a reusable component with its states.
Then add a page that shows them all, in development only, so we can compare it with the image on desktop and phone.
```

*Опциональный демо-промпт для проверки отката изменений (`/rewind`):*

```
make every panel corner square
```

### Этап 04. Верстка интерфейса студии с контрактным слоем данных

> **Контекст:** Прикрепляется `studio.png`. Создается UI до подключения реальных бэкенд-сервисов.

```
Build the studio from the attached design using only our design system components. Include the chat sidebar with New chat, a conversation with variations, the preview, resize and download, and how an ad looks while waiting, generating, done or failed.
The design shows one page, so build the empty state with product upload and prompt box from the same components and show me what you chose.
Use sample data through a small data layer for now so we can swap in the real database later without touching the components, and make it work on phones.
```

### Этап 05. Аутентификация и защита маршрутов (Clerk)

> **Контекст:** Прикрепляются `auth-sign-in.png` и `auth-sign-up.png`.

```
Add sign in and sign up with Clerk using the clerk skills. Build both pages from the attached designs with Clerk's own components styled with our tokens, with email and password and Continue with Google.
Send signed out visitors to sign in on every page except pricing, check the user again inside every server action, and add an account menu at the bottom of the sidebar.
```

*Аудит безопасности после внедрения:*

```
Show me every place a signed out request gets stopped, and prove what still protects the data if the first check is switched off.
```

### Этап 06. Архитектурная сессия проектирования БД (без написания кода)

> **Контекст:** Режим планирования (`Plan Mode`). Агент задает вопросы по одной таблице за раз и формирует `docs/data-model.md`.

```
Help me plan the database for AdMuse before we write any database code, and start from zero.
First list everything the app needs to remember and suggest the tables, then go through them one at a time with their columns, how they connect and the rules they follow, asking me one or two simple questions at a time with your recommended answer.
Leave the harder questions about versions, credits and deleting accounts until the basics are clear, then write it all up with a diagram but don't create any tables yet.
```

*Стресс-тест спроектированной модели БД (поиск уязвимостей на масштабе):*

```
Tell me the weakest decision in this model, and what would make us regret it a year from now.
```

### Этап 07. Создание базы данных и миграция (Prisma ORM 8)

> **Контекст:** Выполняется после создания БД (`npx create-db@latest`) и добавления `DATABASE_URL` в `.env`.

```
Create the database we planned using the prisma skills, exactly as written in our data model document, in one first migration.
Then move the sample chats into it as development data for my account and read them from the database instead of the sample file, so each user only ever sees their own. If anything we planned doesn't fit Prisma, ask me before changing it.
```

### Этап 08. Приватная загрузка фото и Signed URLs (Cloudinary)

> **Контекст:** Выполняется после настройки ключей Cloudinary и включения `Strict Transformations`.

```
Connect Cloudinary using the cloudinary skills and make the product photo upload work. Upload straight from the browser to a private place in the user's folder that our server picks and signs, and when they press Generate, check with Cloudinary that the file really is this user's image before saving the chat with it. Show photos only through signed URLs, and add a script that proves unsigned and other users' requests are refused.
```

### Этап 09. Асинхронная генерация рекламы (GPT Image 2.5)

> **Контекст:** Реализация фоновых задач (`queued -> running -> succeeded/failed`) и поллинга статусов.

```
Generate real ads with Cloudinary's image generation using the cloudinary skills and the GPT Image 2.5 model.
Whenever the user sends a prompt, in a new chat or in one they already have, make 2 variations from that chat's product photo, save each one as its own private image in Cloudinary, and show each one in the chat as it goes from waiting to generating to done or failed, with a way to retry the failed ones.
```

*Разбор кода и проверка устойчивости к таймаутам:*

```
Walk me through one ad from Send to the image appearing, and show me what happens if the start request times out.
```

### Этап 09-04 (Опционально). Умный арт-дирекшн через Cloudinary AI Vision

> **Контекст:** Анализ загруженного товара для автоматического составления креативного брифа даже при пустом промпте.

```
Make every ad a real, art directed ad even when the user types nothing or only names a platform. Right after a product photo is uploaded, use Cloudinary AI Vision to read it once and store what the product is, what kind of product it is, and its colors and material, checked against a schema before we keep it. Build each prompt on the server as a creative brief for GPT Image 2.5 that asks it to find the strongest truth about this product, turn it into one simple and unexpected idea, and execute it as a finished ad with a designed headline, while keeping the product exactly as photographed including its own label and logo. Whatever the user typed always leads, platform names like Instagram only set where the ad runs, and words in quotes become the headline exactly. Give each variation its own creative territory and copy voice, never invent prices, claims or brand names, keep the headline and product inside the area every size keeps, and save the exact prompt and the template version with each image. If the read fails or isn't ready, ads still generate without it.
```

### Этап 10. Итеративное редактирование как дерево версий

> **Контекст:** Реализация кнопок `Edit`, `Background` и `Remove` без перезаписи предыдущих результатов.

```
Make the Edit, Background and Remove pills work on the selected ad using the cloudinary skills. Every edit saves a new version linked to the one it came from, so the user can go back to any version and keep editing from there.
```

*Проверка структуры дерева версий в БД:*

```
Show me the version tree for this chat, and what changes in the database when I go back to an older version and edit it.
```

### Этап 11. Командная работа и Multi-tenancy (Clerk Organizations)

> **Контекст:** Переключение между личным аккаунтом и командой, изоляция данных по `workspaceId`.

```
Add teams with Clerk Organizations using the clerk skills. From the account menu a user can create a team, invite people, accept invitations and switch between Personal and their teams.
Everything they make belongs to whichever one is open in their session, teammates see and continue the team's chats with each prompt showing who sent it, and chats from anywhere else are not found. Keep everyone's existing chats as their Personal ones.
```

### Этап 12. Заголовки, умный ресайз и скачивание

> **Контекст:** Генерация трансформаций через URL без создания лишних копий файлов.

```
Add a headline, resize and download to the preview using the cloudinary skills. Draw the headline on the image with a text overlay instead of saving a new file, make 4 by 5 a smart crop, and make 16 by 9 a generative fill that runs once and is reused after that. Give downloads a readable file name.
```

### Этап 13. Страница тарифов и интеграция биллинга (Clerk Billing)

> **Шаг 1 (UI страницы тарифов, прикрепляется `pricing.png`):**

```
Build the pricing page from the attached design using our design system components. Show the Free plan with 10 generations a month and 2 variations, Pro at $19 a month with 200 generations, 4 variations, HD downloads and full chat history, and Team at $49 a month for up to 5 people sharing 600 generations with everything in Pro.
Keep the plan details in one place so billing can use them later, make it work on phones, and don't connect payments yet.
```

> **Шаг 2 (Подключение реальных платежей, лимитов и атомарных списаний):**

```
Now connect real billing with Clerk Billing using the clerk billing skill, where a person buys Pro and a team admin buys Team.
The Upgrade button opens Clerk's checkout, and limits and features come from the plan of whatever is open, Personal or a team, checked on the server every time. An unpaid team can invite people but not generate.
Every paid action spends those monthly generations, gives them back when a job fails, and can never charge twice or go over the limit, even with a double click, a retry or five requests at once.
Show the plan and generations left in the studio.
```

### Этап 14. Страница профиля и безопасное каскадное удаление аккаунта

> **Контекст:** Прикрепляется `profile.png`. Удаление данных организовано идемпотентно (аккаунт Clerk удаляется в последнюю очередь).

```
Build the profile page from the attached design with the user's details from Clerk, their plan, this month's usage and when it resets, plus links to Clerk's account and subscription screens. Add delete chat and delete account.
Deleting an account removes the user's Personal images, data and Clerk account in an order where a failed step can simply be tried again, with Clerk last.
Chats they wrote in a team stay with the team, and a team's only admin can't delete their account.
```

### Этап 15. Финальная очистка файла памяти (`AGENTS.md`)

> **Контекст:** Удаление устаревших инструкций и удержание файла в пределах 170 строк.

```
Prune AGENTS.md to what's still true, under 170 lines, and show me the diff first.
```