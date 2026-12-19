# select

```ts
const result = await db
  .select({
    id: users.id,
    name: users.name,
  })
  .from(users);

const result = await db //
  .select()
  .from(users)
  .where(eq(users.email, 'amin@example.com'));
```

```ts
import { or, eq } from 'drizzle-orm';

const result = await db
  .select()
  .from(users)
  .where(or(eq(users.name, 'Amin'), eq(users.name, 'Ali')));
```

# orderBy (asc - desc)

```ts
import { asc, desc } from 'drizzle-orm';

const result = await db // asc صعودی
  .select()
  .from(users)
  .orderBy(asc(users.name));

const result = await db // desc نزولی
  .select()
  .from(users)
  .orderBy(desc(users.age));

const result = await db // asc desc
  .select()
  .from(users)
  .orderBy(asc(users.name), desc(users.age));
```

# limit - offset

```ts
const result = await db // limit تعداد نتایج دریافتی رو محدود می‌کنه
  .select()
  .from(users)
  .limit(10);

const result = await db // offset برای رد کردن تعدادی از نتایج استفاده می‌شه
  .select()
  .from(users)
  .offset(10);

// مثال
async function getUsers(page: number, pageSize: number) {
  const result = await db
    .select()
    .from(users)
    .orderBy(desc(users.createdAt))
    .limit(pageSize)
    .offset((page - 1) * pageSize);

  return result;
}
```

# ilike - eq - gt - gte - lt - lte - and - or - ne - between - isNotNull - isNull - notInArray - inArray

علامت % یعنی قبل یا بعد از عبارت هر تعداد کاراکتر می‌تواند وجود داشته باشد

```ts
import { ilike } from 'drizzle-orm';

const result = await db //
  .select()
  .from(users)
  .where(ilike(users.name, '%amin%'));
```

```ts
import { and, ilike, gt } from 'drizzle-orm';

const result = await db
  .select()
  .from(users)
  .where(and(ilike(users.name, '%amin%'), gt(users.age, 18)));
```

```ts
import { ne } from 'drizzle-orm';

const result = await db //
  .select()
  .from(users)
  .where(ne(users.name, 'Amin')); // برای پیدا کردن مقادیری که با مقدار مشخص‌شده برابر نیستند
```

```ts
import { between } from 'drizzle-orm';

const result = await db
  .select()
  .from(rooms)
  .where(between(rooms.pricePerNight, 100, 500)); // برای انتخاب مقادیری که در یک بازه قرار دارند
```

برای بررسی NULL نباید از eq(column, null) استفاده کنی

```ts
import { isNull, isNotNull } from 'drizzle-orm';

const result = await db // کاربران بدون شماره تلفن
  .select()
  .from(users)
  .where(isNull(users.phone));

const result = await db // کاربران دارای شماره تلفن
  .select()
  .from(users)
  .where(isNotNull(users.phone));
```

```ts
import { inArray, notInArray } from 'drizzle-orm';

const result = await db
  .select()
  .from(rooms)
  .where(inArray(rooms.roomNumber, [101, 102, 103])); // برای بررسی اینکه مقدار یک ستون داخل یک آرایه وجود دارد یا خیر
```

# INSERT - Batch INSERT - returning()

یکی از قابلیت‌های مهم PostgreSQL برگرداندن رکورد ایجادشده است

```ts
const result = await db // .returning()
  .insert(users)
  .values({
    name: 'Amin',
    email: 'amin@example.com',
    age: 24,
  });

// لازم نیست همیشه تمام ستون‌ها را برگردانیم
const result = await db //
  .insert(users)
  .values({
    name: 'Amin',
    email: 'amin@example.com',
    age: 24,
  })
  .returning({
    id: users.id,
    name: users.name,
  });
```

درج چند رکورد هم‌زمان

```ts
const result = await db
  .insert(users)
  .values([
    {
      name: 'Amin',
      email: 'amin@example.com',
      age: 24,
    },
    {
      name: 'Ali',
      email: 'ali@example.com',
      age: 26,
    },
    {
      name: 'Sara',
      email: 'sara@example.com',
      age: 22,
    },
  ])
  .returning();
```

چرا خروجی آرایه است؟ چون ممکن است چند رکورد هم زمان درج کنیم

```json
[
  {
    "id": "...",
    "name": "Amin",
    "email": "amin@example.com",
    "age": 24
  }
]
```

```ts
await db //
  .insert(rooms)
  .values([
    {
      roomNumber: 101,
      description: 'Luxury room',
      maxGuest: 2,
      pricePerNight: '150',
    },
    {
      roomNumber: 102,
      description: 'Standard room',
      maxGuest: 3,
      pricePerNight: '100',
    },
    {
      roomNumber: 103,
      description: 'Deluxe room',
      maxGuest: 4,
      pricePerNight: '200',
    },
  ])
  .returning();
```

# UPDATE - Batch UPDATE

```ts
import { eq } from 'drizzle-orm';
import { lt, sql } from 'drizzle-orm';

const result = await db //
  .update(users)
  .set({ name: 'Amin Sheikhy' })
  .where(eq(users.id, userId));

const result = await db //
  .update(rooms)
  .set({ pricePerNight: sql`${rooms.pricePerNight} * 1.1` })
  .where(lt(rooms.pricePerNight, 1000))
  .returning();
```

```ts
import { sql } from 'drizzle-orm';

await db
  .update(rooms)
  .set({
    pricePerNight: sql`
      CASE
        WHEN ${rooms.roomNumber} = 101 THEN 200
        WHEN ${rooms.roomNumber} = 102 THEN 250
        WHEN ${rooms.roomNumber} = 103 THEN 300
        ELSE ${rooms.pricePerNight}
      END
    `,
  })
  .where(inArray(rooms.roomNumber, [101, 102, 103]));
```

# DELETE - Batch DELETE

```ts
const result = await db //
  .delete(users)
  .where(eq(users.id, userId))
  .returning({
    id: users.id,
    email: users.email,
  });

import { lt } from 'drizzle-orm';

const result = await db //
  .delete(users)
  .where(lt(users.age, 18));
```

```ts
await db //
  .delete(rooms)
  .where(inArray(rooms.id, roomIds));
```

# onDelete

```ts
.references(() => users.id, {
  onDelete: 'restrict', // حذف کاربر دارای رزرو را محدود می‌کند
})

.references(() => users.id, {
  onDelete: 'cascade', // با حذف کاربر تمام رزروهای وابسته نیز حذف می‌شوند
})

.references(() => users.id, {
  onDelete: 'set null', // می‌شود NULL رزروها user_id با حذف کاربر مقدار
}) // را حذف کنیم .notNull() باشد و nullable برای این حالت باید ستون

.references(() => users.id, {
  onDelete: 'set default',
}) // معتبر باشد Foreign Key مقدار ستون به مقدار پیش‌فرضش تغییر می‌کند البته مقدار پیش‌فرض باید یک
```

# Create Table - Foreign Key - index

```ts
import { pgTable, uuid, varchar, integer, text, boolean, timestamp, numeric, date } from 'drizzle-orm/pg-core';
import { relations } from 'drizzle-orm';

export const users = pgTable(
  'users',
  {
    id: uuid('id').primaryKey().defaultRandom(), // uuid خودکار
    name: varchar('name', { length: 100 }).notNull(),
    email: varchar('email', { length: 255 }).notNull().unique(), // منحصر‌به‌فرد
    age: integer('age'), // nullable به‌صورت پیش‌فرض
    bio: text('bio').notNull(),
    isActive: boolean('is_active').notNull().default(true),
    createdAt: timestamp('created_at').notNull().defaultNow(),
    // در Drizzle برای آپدیت خودکار از $onUpdate استفاده می‌شود
    updatedAt: timestamp('updated_at')
      .notNull()
      .defaultNow()
      .$onUpdate(() => new Date()),
  },
  (table) => [
    // فقط اگر query «کاربران فعال» زیاد داری
    index('users_is_active_partial_idx')
      .on(table.isActive)
      .where(sql`${table.isActive} = true`),
  ]
);

export const rooms = pgTable(
  'rooms',
  {
    id: uuid('id').primaryKey().defaultRandom(),
    // numeric در pg به‌صورت string برمی‌گردد با $type و mapWith به number تبدیل می‌کنیم
    pricePerNight: numeric('price_per_night', { precision: 10, scale: 2 }).notNull().$type<number>().$mapWith(Number),
    description: text('description').notNull(),
    amenities: text('amenities').array().notNull(),
  },
  (table) => [
    uniqueIndex('room_number_unique_idx').on(table.roomNumber),

    // برای فیلتر/سورت قیمت
    index('rooms_price_per_night_idx').on(table.pricePerNight),
    // برای جستجوی amenities مثل @> ARRAY['wifi']
    index('rooms_amenities_gin_idx').using('gin', table.amenities),
  ]
);

export const reservations = pgTable(
  'reservations',
  {
    id: uuid('id').primaryKey().defaultRandom(),
    checkIn: date('check_in').notNull(), // string برمی‌گرداند (مثل 2026-12-16)
    checkOut: date('check_out').notNull(),
    guests: integer('guests').notNull(),

    // اگه یوزر حذف شد رزروهاش هم حذف شن
    userId: uuid('user_id')
      .notNull()
      .references(() => users.id, { onDelete: 'cascade' }),

    // اگه اتاق حذف شد room_id در رزروها null بشه (پس باید nullable باشد)
    roomId: uuid('room_id').references(() => rooms.id, { onDelete: 'set null' }),
  },
  (table) => [
    // FK indexes
    index('reservations_user_id_idx').on(table.userId),
    index('reservations_room_id_idx').on(table.roomId),

    // مهم‌ترین index برای بررسی availability اتاق در بازه تاریخ
    index('reservations_room_dates_idx').on(table.roomId, table.checkIn, table.checkOut),

    // برای query رزروهای یک کاربر در بازه تاریخ
    index('reservations_user_checkin_idx').on(table.userId, table.checkIn),

    // فقط اگر گزارش‌گیری بر اساس تاریخ ورود/خروج داری
    // index('reservations_check_in_idx').on(table.checkIn),
    // index('reservations_check_out_idx').on(table.checkOut),
  ]
);
```

```ts
export type User = typeof users.$inferSelect; // نماینده ساختار رکوردی است که از دیتابیس دریافت می‌کنی
export type NewUser = typeof users.$inferInsert; // نماینده ساختار داده‌ای است که برای ایجاد رکورد جدید می‌فرستی

export type Room = typeof rooms.$inferSelect;
export type NewRoom = typeof rooms.$inferInsert;

export type Reservation = typeof reservations.$inferSelect;
export type NewReservation = typeof reservations.$inferInsert;
```

# Relations

```ts
// relation.ts
import { defineRelations } from 'drizzle-orm';
import { users } from './schema/users.schema.js';
import { rooms } from './schema/rooms.schema.js';
import { reservations } from './schema/reservations.schema.js';

export const relations = defineRelations({ users, rooms, reservations }, (r) => ({
  users: {
    reservations: r.many.reservations(),
  },

  rooms: {
    reservations: r.many.reservations(),
  },

  reservations: {
    user: r.one.users({
      from: r.reservations.userId,
      to: r.users.id,
    }),

    room: r.one.rooms({
      from: r.reservations.roomId,
      to: r.rooms.id,
    }),
  },
}));
```

# Relations Query API

- گرفتن User همراه با Reservation هایش

```ts
const user = await db.query.users.findFirst({
  where: {
    email: 'ali@gmail.com',
  },

  columns: { password: false },

  with: {
    reservations: true,
  },
});
```

```json
{
  "id": "...",
  "name": "Ali",
  "email": "ali@gmail.com",
  "createdAt": "2026-12-17T10:00:00.000Z",
  "updatedAt": "2026-12-17T10:00:00.000Z",

  "reservations": [
    {
      "id": "...",
      "checkIn": "2026-10-10",
      "checkOut": "2026-10-15",
      "guests": 2,
      "userId": "...",
      "roomId": "..."
    },

    {
      // ...
    }
  ]
}
```

- گرفتن `User` همراه با اتاق‌ هایی که رزرو کرده

اینجا به‌صورت مستقیم رابطه `User` و `Room` نداریم باید از طریق `Reservation` به `Room` برسیم

```ts
const user = await db.query.users.findFirst({
  where: {
    email: 'ali@gmail.com',
  },

  columns: { password: false },

  with: {
    reservations: {
      with: {
        room: true,
      },
    },
  },
});
```

```json
{
  "id": "...",
  "name": "Ali",
  "email": "ali@gmail.com",
  "reservations": [
    {
      "id": "...",
      "checkIn": "2026-10-10",
      "checkOut": "2026-10-15",
      "guests": 2,
      "roomId": "...",
      "userId": "...",

      "room": {
        "id": "...",
        "pricePerNight": 150,
        "description": "Luxury room",
        "amenities": ["WiFi", "TV"]
      }
    },

    {
      // ...
    }
  ]
}
```

- گرفتن `Room` ها همراه با روزهای رزرو شده

ولی میخام فقط بازه های رزرو رو داشته باشم نه تمام اطلاعات رزور

> بستگی داره که توی دریافت از `columns` استفاده کنیم که برای ستون های مشخصه یا از `with` استفاده کنیم که برای کل ستونه

```ts
const rooms = await db.query.rooms.findMany({
  with: {
    reservations: {
      columns: {
        checkIn: true,
        checkOut: true,
      },
    },
  },
});
```

```json
[
  {
    "id": "...",
    "pricePerNight": 150,
    "description": "Luxury room",
    "amenities": ["WiFi", "TV"],

    "reservations": [
      {
        "checkIn": "2026-10-10",
        "checkOut": "2026-10-15"
      },
      {
        "checkIn": "2026-11-01",
        "checkOut": "2026-11-05"
      }
    ]
  },

  {
    // ...
  }
]
```

- گرفتن `Reservation` ها همراه با `User` و `Room`

```ts
const reservations = await db.query.reservations.findMany({
  with: {
    user: true,
    room: true,
  },
});
```

```json
[
  {
    "id": "...",
    "checkIn": "2026-10-10",
    "checkOut": "2026-10-15",
    "guests": 2,
    "userId": "...",
    "roomId": "...",

    "user": {
      "id": "...",
      "name": "Ali",
      "email": "ali@gmail.com",
      "age": 27
    },

    "room": {
      "id": "...",
      "pricePerNight": 150,
      "description": "Luxury room",
      "amenities": ["WiFi", "TV"]
    }
  },

  {
    // ...
  }
]
```

```json
[
  {
    "id": "...",
    "pricePerNight": 150,
    "description": "Luxury room",
    "amenities": ["WiFi", "TV"],
    "reservations": [
      {
        "checkIn": "2026-10-10",
        "checkOut": "2026-10-15"
      },
      {
        "checkIn": "2026-11-01",
        "checkOut": "2026-11-05"
      }
    ]
  },
  {
    "id": "...",
    "pricePerNight": 200,
    "description": "Deluxe room",
    "amenities": ["WiFi", "TV", "Pool"],
    "reservations": [
      {
        "checkIn": "2026-12-20",
        "checkOut": "2026-12-25"
      }
    ]
  }
]
```

---

### Relations Query API - where

```ts
const users = await db.query.users.findMany({
  where: {
    id: {
      gte: 10,
      lte: 100,
    },
  },
});
```

```ts
const users = await db.query.users.findMany({
  where: {
    AND: [{ isActive: true }, { role: 'admin' }, { id: { gt: 10 } }],
  },
});
```

```ts

```

# INNER JOIN

```ts
const result = await db //
  .select()
  .from(reservations)
  .innerJoin(users, eq(reservations.userId, users.id));
```

```json
[
  {
    "reservations": {
      "id": "...",
      "userId": "..."
    },

    "users": {
      "id": "...",
      "name": "Amin"
    }
  }
]
```

# LEFT JOIN

```ts
const result = await db //
  .select()
  .from(users)
  .leftJoin(reservations, eq(users.id, reservations.userId));
```

```json
[
  {
    "users": {
      "id": "...",
      "name": "Amin"
    },

    "reservations": null
  }
]
```

# FULL JOIN

```ts
const result = await db //
  .select()
  .from(users)
  .fullJoin(reservations, eq(users.id, reservations.userId));
```

![SQL joins img](../assets/sql-joins.png)

مثال

```ts
const result = await db
  .select({
    reservationId: reservations.id,
    checkIn: reservations.checkIn,
    checkOut: reservations.checkOut,

    userName: users.name,
    userEmail: users.email,

    roomNumber: rooms.roomNumber,
    pricePerNight: rooms.pricePerNight,
  })
  .from(reservations)
  .innerJoin(users, eq(reservations.userId, users.id))
  .innerJoin(rooms, eq(reservations.roomId, rooms.id));
```

```json
[
  {
    "reservationId": "...",
    "checkIn": "2026-12-20",
    "checkOut": "2026-12-25",
    "userName": "Amin",
    "userEmail": "amin@example.com",
    "roomNumber": 101,
    "pricePerNight": "250"
  }
]
```

---

رزور های یک کاربر مشخص

```ts
const result = await db
  .select({
    reservationId: reservations.id,
    userName: users.name,
  })
  .from(reservations)
  .innerJoin(users, eq(reservations.userId, users.id))
  .where(eq(users.id, userId));
```

# Transactions

- اگر همه عملیات موفق باشند تغییرات ثبت می‌شوند (COMMIT).
- اگر یکی از عملیات شکست بخورد تغییرات برگردانده می‌شوند (ROLLBACK).

```ts
try {
  return await this.db.transaction(async (tx) => {
    const [reservation] = await tx //
      .insert(reservations)
      .values(data)
      .returning();

    await tx //
      .update(rooms)
      .set({ maxGuest: sql`${rooms.maxGuest} - 1` })
      .where(eq(rooms.id, data.roomId));

    return reservation;
  });
} catch (error) {
  throw error;
}
```

```ts
await db.transaction(async (tx) => {
  const [room] = await tx //
    .select()
    .from(rooms)
    .where(eq(rooms.id, roomId));

  if (!room) {
    tx.rollback(); // اگه اتاقی وجود نداشته باشه عملیات لغو میشه
  }

  await tx //
    .update(rooms)
    .set({ maxGuest: 2 })
    .where(eq(rooms.id, roomId));
});
```

# Subqueries

```ts
const reservedRooms = db //
  .select({ roomId: reservations.roomId })
  .from(reservations);

const result = await db //
  .select()
  .from(rooms)
  .where(inArray(rooms.id, reservedRooms));
```

اتاق‌هایی را پیدا کنیم که حداقل یک رزرو دارند

```ts
const result = await db //
  .select()
  .from(rooms)
  .where(
    exists(
      db //
        .select()
        .from(reservations)
        .where(eq(reservations.roomId, rooms.id))
    )
  );
```

# Aggregate Functions

تعداد کل رزروها

### count

```ts
import { count } from 'drizzle-orm';

const [result] = await db //
  .select({ totalReservations: count() })
  .from(reservations);
```

```json
{
  "totalReservations": 120
}
```

### sum

```ts
import { sum } from 'drizzle-orm';

const [result] = await db //
  .select({ totalRevenue: sum(reservations.totalPrice) })
  .from(reservations);
```

### avg

```ts
import { avg } from 'drizzle-orm';

const [result] = await db //
  .select({ averagePrice: avg(rooms.pricePerNight) })
  .from(rooms);
```

### min - max

```ts
import { min, max } from 'drizzle-orm';

const [result] = await db
  .select({
    cheapestRoom: min(rooms.pricePerNight),
    mostExpensiveRoom: max(rooms.pricePerNight),
  })
  .from(rooms);
```

# GROUP BY - HAVING

- WHERE: فیلتر کردن رکوردها قبل از گروه‌بندی.
- HAVING: فیلتر کردن گروه‌ها بعد از گروه‌بندی.

```ts
const result = await db
  .select({
    roomId: reservations.roomId,
    total: count(),
  })
  .from(reservations)
  .where(eq(reservations.status, 'CONFIRMED'))
  .groupBy(reservations.roomId)
  .having(gt(count(), 5));
```

# Upsert

- onConflictDoNothing اگر رکورد تکراری بود هیچ کاری انجام نده
- onConflictDoUpdate اگه رکورد از قبل بود اپدیتش کن

```ts
await db
  .insert(rooms)
  .values({
    roomNumber: 101,
    description: 'Luxury room',
    maxGuest: 2,
  })
  .onConflictDoNothing({
    target: rooms.roomNumber, // می‌توانیم مشخص کنیم تعارض مربوط به کدام ستون باشد
  });
```

```ts
await db
  .insert(rooms)
  .values({
    roomNumber: 101,
    description: 'Luxury room',
    maxGuest: 3,
  })
  .onConflictDoUpdate({
    target: rooms.roomNumber,
    set: {
      description: 'Luxury room',
      maxGuest: 3,
    },
  });
```

# Locking

1. اتاق قفل می‌شود.
2. ظرفیت بررسی می‌شود.
3. رزرو ثبت می‌شود.
4. ظرفیت کاهش پیدا می‌کند.
5. و Transaction تمام می‌شود و قفل آزاد می‌شود.

```ts
// data = CreateReservationDto

return this.db.transaction(async (tx) => {
  const [room] = await tx //
    .select()
    .from(rooms)
    .where(eq(rooms.id, data.roomId))
    .for('update');

  if (!room || room.maxGuest < data.guestCount) {
    throw new BadRequestException('Room capacity is insufficient');
  }

  const [reservation] = await tx //
    .insert(reservations)
    .values(data)
    .returning();

  await tx //
    .update(rooms)
    .set({ maxGuest: room.maxGuest - data.guestCount })
    .where(eq(rooms.id, data.roomId));

  return reservation;
});
```

انواع Lock در Drizzle

```ts
// زمانی کاربرد دارد که قرار است رکورد تغییر کند اما کلیدهای آن تغییر نمی‌کنند
.for('no key update');

// برای زمانی که می‌خواهیم رکورد توسط ترنساکشن های دیگر به شکل ناسازگار تغییر نکند اما خواندن هم‌زمان امکان‌پذیر باشد
.for('share');

// این قفل عمدتاً از حذف رکورد یا تغییر کلیدهای آن جلوگیری می‌کند
.for('key share');

// حالت عادی این است که اگر رکورد قفل باشد ترنساکشن منتظر بماند
// اما با نو ویت می‌توانیم بگوییم اگر رکورد قفل بود فوراً خطا بده
.for('update', {
    noWait: true,
  });

// اگر رکوردی قفل باشد به‌جای انتظار آن را نادیده می‌گیرد
.for('update', {
    skipLocked: true,
  })
```

# Raw SQL

```ts
import { sql } from 'drizzle-orm';

const result = await db //
  .select({ total: sql<number>`COUNT(*)` })
  .from(rooms);
```

```ts
const result = await db.execute(sql`SELECT * FROM rooms`);
```

```ts
const roomNumber = 101;

const result = await db.execute(
  sql`
    SELECT *
    FROM rooms
    WHERE room_number = ${roomNumber}
  `
);
```
