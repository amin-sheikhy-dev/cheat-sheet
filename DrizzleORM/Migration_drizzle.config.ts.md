# Migration

فرض کن در پروژه `Paradise` جدولی به نام `rooms` داری:

حالا تصمیم می‌گیری یک ستون جدید به نام `maxGuest` اضافه کنی:

ساختار `Schema` تغییر کرده اما دیتابیس `PostgreSQL` هنوز از ساختار قبلی استفاده می‌کند.

درواقع `Migration` فایلی است که تغییرات ساختار دیتابیس را به شکل دستورات `SQL` ثبت می‌کند تا بتوانی آن تغییرات را روی دیتابیس اعمال کنی.

و `Drizzle ORM` برای کار با دیتابیس است اما `Drizzle Kit` ابزار مدیریت `Schema` و `Migration` است.

```bash
pnpm add -D drizzle-kit
```

---

1 - تغییرات `Schema` را بررسی می‌کند و فایل `SQL Migration` می‌سازد.

1 - مثال: اضافه کردن `maxGuest` به جدول `rooms`

```bash
pnpm drizzle-kit generate
```

تولید فایل `SQL` - بررسی `Migration` - بررسی `SQL` تولیدشده

---

2 - فایل‌های `Migration` تولیدشده را روی دیتابیس اجرا می‌کند.

2 - مثال: اعمال تغییرات روی `PostgreSQL`

```bash
pnpm drizzle-kit migrate
```

---

این دستور `Schema` فعلی را با ساختار دیتابیس مقایسه می‌کند و تغییرات لازم را مستقیماً اعمال می‌کند.

درواقع راه کوچیکتر واسه ۲ دستور بالاس و دیگه مناسب زمان `development` است نه `production`

```bash
pnpm drizzle-kit push
```

---

برای اجرای `Drizzle Studio` است یک رابط گرافیکی تحت وب برای مشاهده و مدیریت دیتابیس.

```bash
pnpm drizzle-kit studio
```

---

هر فایل `SQL` نماینده یک `Migration` است.

```text
project/
├── src/
│   └── database/
│       └── schema/
│           └── rooms.schema.ts
│
├── drizzle/
│   ├── 0000_initial.sql
│   ├── 0001_add_max_guest.sql
│   └── meta/
│       ├── 0000_snapshot.json
│       ├── 0001_snapshot.json
│       └── _journal.json
│
└── drizzle.config.ts
```

و `meta:` دریزل برای مدیریت وضعیت `Schema` و تشخیص تغییرات اطلاعاتی را داخل پوشه `meta` نگهداری می‌کند.

- و `snapshot.json:` تصویری از وضعیت `Schema` در یک مرحله از `Migration`.
- ـ`journal.json:` فهرست `Migration` ها و ترتیب آن‌ها.

# drizzle.config.ts

```ts
import { defineConfig } from 'drizzle-kit';

export default defineConfig({
  schema: './src/database/schema/*', // مسیر فایل های اسکیما
  out: './drizzle', // مسیر خروجی میگریشن ها
  dialect: 'postgresql', // 	نوع دیتابیس
  dbCredentials: {
    url: process.env.DATABASE_URL!, // 	اطلاعات اتصال دیتابیس
  },
});
```

یا اینجوری

```ts
import 'dotenv/config';
import { defineConfig } from 'drizzle-kit';

const connectionString = [
  'postgresql://',
  encodeURIComponent(process.env.USERNAME_DB!),
  ':',
  encodeURIComponent(process.env.PASSWORD_DB!),
  '@',
  process.env.HOST_DB,
  ':',
  process.env.PORT_DB,
  '/',
  process.env.DATABASE_DB,
].join('');

export default defineConfig({
  schema: './src/**/*.schema.ts',
  out: './drizzle',
  dialect: 'postgresql',

  dbCredentials: {
    url: connectionString,
  },
});
```

# Manage Migration

فرض کن ستون قراره اضافه کنی

```ts
maxGuest: integer('max_guest').notNull(),
```

اگر جدول از قبل رکورد داشته باشه اضافه کردن ستون NOT NULL بدون مقدار پیش‌فرض ممکنه با خطا مواجه بشه چون رکوردهای قبلی مقداری برای این ستون ندارند.

راه حل:

```ts
maxGuest: integer('max_guest')
  .notNull()
  .default(1),
```

یا ابتدا ستون رو Nullable اضافه کنی، داده‌های قبلی رو به‌روزرسانی کنی و بعد NOT NULL اعمال کنی.

---
