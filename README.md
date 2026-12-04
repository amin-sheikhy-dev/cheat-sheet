# 📚 مجموعه یادداشت‌ های فنی مهندسی نرم افزار

> این فایل‌ها در اصل برای **مرور و یادآوری شخصی** من نوشته شده‌اند، اما از آنجا که ممکن است برای دیگران هم مفید باشند، این مخزن را عمومی کرده‌ام.  
> لطفاً در نظر داشته باشید که برخی یادداشت‌ها صرفاً خلاصه‌ی کدها و مفاهیم هستند و توضیحات گسترده ندارند.

---

session storage - local storage

credentials: 'include' - fetch api

```tsx
export type DateRange = {
  checkIn: string | null;
  checkOut: string | null;
};

type CalendarProps = {
  dateRange: DateRange;
  setDateRange: Dispatch<SetStateAction<DateRange>>;
};
```

```ts
async function cookieHeader() {
  const store = await cookies();
  return store.get('access_token')?.value;
}

export async function getReservations() {
  const token = await cookieHeader();

  const res = await fetch(`${URL}/reservations`, {
    headers: {
      Cookie: `access_token=${token}`,
    },
    cache: 'no-store',
  });

  const data = await res.json();

  if (!res.ok) {
    throw new Error(`HTTP Error: ${res.status} - ${data.message}`);
  }

  return data;
}
```

```ts
import { ForgotPassword, ResetPassword, Signin, Signup, VerifyEmail } from '@/types/auth';
import { URL } from './rooms';

export async function signup({ email, password }: Signup) {
  const res = await fetch(`${URL}/auth/signup`, {
    method: 'POST',
    body: JSON.stringify({ email, password }),
    headers: { 'Content-Type': 'application/json' },
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function verifyEmail({ email, code }: VerifyEmail) {
  const res = await fetch(`${URL}/auth/verify-email`, {
    method: 'POST',
    credentials: 'include', // برای ست شدن کوکی
    body: JSON.stringify({ email, code }),
    headers: { 'Content-Type': 'application/json' },
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function signin({ email, password }: Signin) {
  const res = await fetch(`${URL}/auth/signin`, {
    method: 'POST',
    credentials: 'include',
    body: JSON.stringify({ email, password }),
    headers: { 'Content-Type': 'application/json' },
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function refresh() {
  const res = await fetch(`${URL}/auth/refresh`, {
    method: 'POST',
    credentials: 'include',
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function signout() {
  const res = await fetch(`${URL}/auth/signout`, {
    method: 'POST',
    credentials: 'include',
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function forgotPassword({ email }: ForgotPassword) {
  const res = await fetch(`${URL}/auth/forgot-password`, {
    method: 'POST',
    body: JSON.stringify({ email }),
    headers: { 'Content-Type': 'application/json' },
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function resetPassword({ password, token }: ResetPassword) {
  const res = await fetch(`${URL}/auth/reset-password`, {
    method: 'POST',
    body: JSON.stringify({ password, token }),
    headers: { 'Content-Type': 'application/json' },
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}
```

```ts
import { Reservation } from '@/types/reservation';
import { URL } from './rooms';

export async function getReservations() {
  const res = await fetch(`${URL}/reservations`, {
    credentials: 'include',
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function createReservation(reservationData: Reservation) {
  const res = await fetch(`${URL}/reservations`, {
    method: 'POST',
    credentials: 'include',
    body: JSON.stringify(reservationData),
    headers: { 'Content-Type': 'application/json' },
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function getReservation(id: string) {
  const res = await fetch(`${URL}/reservations/${id}`, {
    credentials: 'include',
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function updateReservation({ checkIn, checkOut, guests, roomId: id }: Reservation) {
  const res = await fetch(`${URL}/reservations${id}`, {
    method: 'PATCH',
    credentials: 'include',
    body: JSON.stringify({ checkIn, checkOut, guests }),
    headers: { 'Content-Type': 'application/json' },
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}

export async function deleteReservation(id: string) {
  const res = await fetch(`${URL}/reservations${id}`, {
    method: 'DELETE',
    credentials: 'include',
  });

  const data = await res.json();

  if (!res.ok) throw new Error(`HTTP Error: ${res.status} - ${data.message}`);

  return data;
}
```

```ts
import { cookies } from 'next/headers';

async function getCookie(name: string): Promise<{ name: string; value: string } | undefined> {
  const store = await cookies();
  return store.get(name);
}

//

const token = await getCookie('access_token');

if (token) return;
```

```ts
export const instant = false;

('use-cache');
```
