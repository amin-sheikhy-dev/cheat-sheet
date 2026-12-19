## تغییر Registry

```bash
npm set registry https://mirror-npm.runflare.com
```

```bash
npm set registry https://mirror2.chabokan.net/npm/
```

```bash
npm set registry https://package-mirror.liara.ir/repository/npm/
```

بازگرداندن Registry پیش‌ فرض

```bash
npm set registry https://registry.npmjs.org/
```

مشاهده Registry فعلی

```bash
npm get registry
```

تست اتصال npm

```bash
npm ping
```

بررسی نصب بودن یک پکیج

```bash
npm list packageName
```

مشاهده نسخه npm

```bash
npm --version
```

مشاهده نسخه Node.js

```bash
node --version
```

توقف اجرای دستور

```bash
Ctrl + C
```

## کش کردن پکیج ها

```bash
pnpm add -g verdaccio
```

```bash
npm set registry http://localhost:4873/
```

```bash
npm config delete registry
```

زدن این دستور در ترمینال و بازکردن ادرس http://localhost:4873 مرورگر

```bash
verdaccio
```

## ساخت پروژه با Vite

```bash
npm create vite@latest
```

```bash
npm run dev
```

---

## ساخت پروژه با Next.js

```bash
npx create-next-app@latest
```

```bash
npm run dev
```

### برای Build گرفتن

```bash
npm run build
```

```bash
npm start
```

---

## نصب Tailwind CSS 3

```bash
pnpm add -D tailwindcss@3 postcss autoprefixer
```

```bash
npx tailwind init -p
```

فایل‌های زیر باید ساخته شوند:

- tailwind.config.js
- postcss.config.js

## تنظیم tailwind.config.js

```js
/** @type {import('tailwindcss').Config} */
export default {
  darkMode: 'class', // برای دارک مود ضروریه
  content: ['./src/**/*.{html,js,jsx,ts,tsx}', './public/index.html'],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

## تنظیم global.css یا index.css

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Dark Mode

```css
@layer base {
  body {
    @apply bg-white dark:bg-gray-900;
  }
}
```

## مرتب‌ سازی کلاس‌ های Tailwind

```bash
pnpm add -D prettier prettier-plugin-tailwindcss
```

ابتدا ساخت یک فایل
`.prettierrc`
و قرار دادن متن زیر داخلش

```
.prettierrc
```

```json
{
  "plugins": ["prettier-plugin-tailwindcss"],
  "printWidth": 150,
  "singleQuote": true,
  "jsxSingleQuote": true,
  "tsxSingleQuote": true,
  "semi": true,
  "trailingComma": "es5",
  "bracketSpacing": true,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always",
  "htmlWhitespaceSensitivity": "ignore"
}
```

---

# کتابخانه‌ها

## React Router

```bash
pnpm add react-router-dom
```

## Redux Toolkit

```bash
pnpm add @reduxjs/toolkit
```

```bash
pnpm add react-redux
```

## Zustand

```bash
pnpm add zustand
```

## React Query

```bash
pnpm add @tanstack/react-query
```

## React Icons

```bash
pnpm add react-icons
```

## Framer Motion

```bash
pnpm add framer-motion
```

## Swiper

```bash
pnpm add swiper
```

## Supabase

```bash
pnpm add @supabase/supabase-js
```

## SQLite

```bash
pnpm add better-sqlite3
```

```bash
pnpm add sqlite3
```

## Next Themes

```bash
pnpm add next-themes
```

## Next Client Cookies

```bash
pnpm add next-client-cookies
```

## Next Intl

```bash
pnpm add next-intl
```

## Date Library

```bash
pnpm add date-fns-jalali
```

```bash
pnpm add date-fns
```

```bash
pnpm add jalaali-js
```

## TypeScript (Global)

```bash
pnpm add -g typescript
```

---

- sudo systemctl disable mongod نمی‌خوای دفعه بعد که سیستم روشن شد خودش بالا بیاد
- sudo systemctl enable mongod دفعه بعد که سیستم روشن شد خودش بالا بیاد
- sudo systemctl stop mongod خاموش
- sudo systemctl start mongod روشن

- sudo systemctl enable mysql
- sudo systemctl disable mysql
- sudo systemctl stop mysql
- sudo systemctl start mysql

- sudo systemctl enable postgresql
- sudo systemctl disable postgresql
- sudo systemctl stop postgresql
- sudo systemctl start postgresql

- systemctl is-active mongod mysql postgresql تست همشون که ببینی فعالن یا نه

---

- pnpm add express
- pnpm start
- pnpm add express-session

---

- pnpm add mysql2

- pnpm add sequelize

- pnpm add mongodb
- pnpm add mongoose
- pnpm add connect-mongodb-session

---

- pnpm add bcryptjs
- pnpm add bcrypt @types/bcrypt
- pnpm add argon2

- pnpm add dotenv

- pnpm add zod

- pnpm add multer

- pnpm add jsonwebtoken

---

- pnpm add class-validator class-transformer

- pnpm add typeorm | pnpm add typeorm@^0.3.20
- pnpm add @nestjs/typeorm

- pnpm add pg
- pnpm add sqlite3

- pnpm add cookie-session @types/cookie-session

---

- pnpm add @nestjs/jwt @nestjs/passport passport passport-jwt argon2
- pnpm add -D @types/passport-jwt

---

- pnpm add ejs
- pnpm add -D @types/ejs

---

---

- pnpm add multer
- pnpm add -D @types/multer

---

- pnpm add @nestjs/serve-static
- pnpm add @nestjs/swagger
- pnpm add @nestjs/throttler
- pnpm add @nestjs/schedule
- pnpm add @nestjs/config
- pnpm add @nestjs-modules/mailer nodemailer
- pnpm add -D @types/nodemailer

---

- pnpm add @nestjs/mongoose mongoose

---

- pnpm add @imagekit/nodejs

---

- pnpm add @nestjs/platform-express cookie-parser @types/cookie-parser
- pnpm add @nestjs/platform-fastify @fastify/cookie
- pnpm add @nestjs/platform-node

---

- pnpm add -D prisma
- pnpm add @prisma/client @prisma/adapter-pg pg
- npx prisma init

---

- pnpm add -D prisma@7
- pnpm add @prisma/client@7 @prisma/adapter-pg@7 pg
- npx prisma init --datasource-provider postgresql

---

- pnpm add @nestjs/drizzle drizzle-orm pg
- pnpm add -D drizzle-kit @types/pg

---

- pnpm add fastify-multer
- pnpm add @nest-lab/fastify-multer

---

- pnpm add tailwindcss @tailwindcss/vite

```ts
// vite.config.ts
import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

```css
/* index.css */
@import 'tailwindcss';

/* import => main.tsx */
```

- pnpm add -D tailwindcss @tailwindcss/postcss postcss

```
postcss.config.mjs
```

اگه نکست از دیفالتش نصب کنی به این نیازی نیست

```ts
// postcss.config.mjs
const config = {
  plugins: {
    '@tailwindcss/postcss': {},
  },
};

export default config;
```

```css
/* global.css */
@import 'tailwindcss';

/* import => layout.tsx */
```
