# fetch function argument

```js
// هست و ورودی دوم ابجکت ویژگی ها URL این تابع 2 تا ورودی میگیره که ورودی اول

// با تمام ورودی ها
fetch(URL, { method, body, headers, signal, credentials, mode, cache });

// method = نوع درخواستی که میزنیم
method: 'GET';
method: 'POST';
method: 'DELETE';
method: 'PUT';
method: 'PATCH';

// body = دیتایی که می‌فرستی به بک‌اند
body: JSON.stringify({ product: 'book', price: 100 });
body: JSON.stringify({ email: 'exmaple@gmail.com', password: '1234' });

// headers = اطلاعات اضافی درباره درخواست

// ارسال جیسون - بیشتر این استفاده میشه
headers: { 'Content-Type': 'application/json' }

// برای احراز هویت
headers: { 'Authorization': 'Bearer TOKEN' }

headers: { Cookie: `${token.name}=${token.value}` }

// credentials = برای دریافت کوکی هست که اجازه میده هم کوکی فرستاده بشه هم کوکی ست بشه
credentials: 'include', // cross-origin = کوکی ها هم ست یشه هم فرستاده بشه یعنی
credentials: 'same-origin', // مقدار پیش فرض - فرانت روی 3000 و بک اند روی 3001 باشه نه کوکی ست میشه نه فرستاده میشه
credentials: 'omit', // هرگز نه فرستاده بشه نه ست بشه


```

### تابع کمکی

```ts
const url = 'http://localhost:3001';

export async function fetchApi(endpoint: string, options?: RequestInit) {
  const res = await fetch(`${url}${endpoint}`, options);

  const data = await res.json();

  if (!res.ok) {
    throw new Error(`HTTP Error: ${res.status} - ${data.message}`);
  }

  return data;
}
```

# GET

```ts
// (پیش‌فرض) گرفتن دیتا

// کوکی خودش ارسال میشه
async function getReservation(id: string) {
  return fetchApi(`/reservations/${id}`, {
    credentials: 'include',
    cache: 'no-store',
  });
}

// سمت سرور - کوکی باید ارسال شود
async function getReservation(id: string, token?: { name: string; value: string } | undefined) {
  if (!token) return;

  return fetchApi(`/reservations/${id}`, {
    headers: { Cookie: `${token.name}=${token.value}` },
    cache: 'no-store',
  });
}
```

# POST

```ts
// ساختن دیتا
export async function verifyEmail({ email, code }: { email: string; code: string }) {
  return fetchApi('/auth/verify-email', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, code }),
    credentials: 'include',
  });
}
```

# DELETE

```ts
// حذف
export async function deleteReservation(id: string) {
  return fetchApi(`/reservations/${id}`, {
    method: 'DELETE',
    credentials: 'include',
  });
}
```

# PUT

```ts
// جایگزینی کامل
async function updateData(id, userData) {
  const res = await fetch(`http://URL/data/${id}`, {
    method: 'PUT',

    body: JSON.stringify(userData),

    headers: { 'Content-Type': 'application/json' },
  });

  if (!res.ok) throw new Error('error occurred !');

  return res.json();
}
```

# PATCH

```ts
// ویرایش جزئی
export async function updateMe({ email, password }: { email: string; password: string }) {
  return fetchApi('/users/me', {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, password }),
    credentials: 'include',
  });
}
```

# signal

```ts
// signal = برای کنسل کردن درخواست
const controller = new AbortController();

async function fetchAPI() {
  const res = await fetch(URL, { signal: controller.signal });

  if (!res.ok) throw new Error('error occurred !');

  const data = await res.json();

  return data;
}
```
