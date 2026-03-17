# Auth Server with Passport.js and Sessions

Цей проект реалізує сервер авторизації на базі **Node.js**, **Express.js** та **Passport.js** з використанням:

- локальної стратегії (email + пароль)
- OAuth-стратегії Google (через `passport-google-oauth20`)

## Встановлення

1. Перейдіть у директорію проекту:

```bash
cd auth-server
```

2. Встановіть залежності (якщо ще не встановлені):

```bash
npm install
```

3. Створіть `.env` файл у корені `auth-server` і додайте Google OAuth налаштування:

```env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
PORT=3000
```

4. Запуск сервера:

```bash
npm start
```

Сервер за замовчуванням запускається на `http://localhost:3000`.

## Використані технології

- Node.js
- Express.js
- Passport.js
- Passport Local Strategy
- Passport Google OAuth 2.0
- express-session
- bcryptjs

## Зберігання користувачів

Для спрощення домашнього завдання користувачі зберігаються **в памʼяті процесу** (масив у `index.js`). У реальному проєкті потрібно замінити це на базу даних.

## Сесії

Сесії налаштовані через `express-session`:

- Ідентифікатор сесії зберігається у cookie `connect.sid`
- `httpOnly: true` – cookie недоступні з JavaScript у браузері
- `secure: false` – для локальної розробки (у продакшні потрібно `true` з HTTPS)
- `maxAge` – тривалість життя сесії (1 година)

## Маршрути

Усі маршрути працюють з JSON-запитами/відповідями.

### `POST /register`

**Призначення:** реєстрація нового користувача.

**Body (JSON):**

```json
{
  "email": "user@example.com",
  "password": "secret123"
}
```

**Відповідь (успіх 201):**

```json
{
  "message": "User registered",
  "userId": 1
}
```

### `POST /login`

**Призначення:** вхід користувача в систему з використанням Passport Local Strategy.

**Body (JSON):**

```json
{
  "email": "user@example.com",
  "password": "secret123"
}
```

**Відповідь (успіх 200):**

```json
{
  "message": "Logged in successfully",
  "user": {
    "id": 1,
    "email": "user@example.com"
  }
}
```

Після успішного логіну створюється сесія, і ідентифікатор сесії зберігається в cookie.

### `POST /logout`

**Призначення:** вихід користувача із системи, завершення сесії.

**Відповідь (успіх 200):**

```json
{
  "message": "Logged out successfully"
}
```

Сесія знищується, cookie видаляється.

### `GET /protected`

**Призначення:** приклад захищеного маршруту.

Доступ дозволений **тільки авторизованим користувачам** (тим, у кого є валідна сесія Passport).

**Відповідь (успіх 200):**

```json
{
  "message": "This is protected content",
  "user": {
    "id": 1,
    "email": "user@example.com"
  }
}
```

Якщо користувач не авторизований, повертається:

```json
{
  "message": "Unauthorized"
}
```

### `GET /auth/google`

**Призначення:** ініціює авторизацію через Google (OAuth 2.0).

При переході на цей маршрут користувач перенаправляється на сторінку входу Google.

### `GET /auth/google/callback`

**Призначення:** callback-URL, на який Google повертає користувача після авторизації.

При успіху повертається JSON:

```json
{
  "message": "Logged in with Google",
  "user": {
    "id": 1,
    "email": "user@gmail.com",
    "displayName": "User Name"
  }
}
```

При цьому створюється сесія Passport, ідентифікатор сесії зберігається в cookie так само, як і при локальній авторизації.

## Перевірка роботи

Можна використовувати будь-який HTTP-клієнт (Postman, Insomnia, Thunder Client, curl).

1. **Реєстрація:**
   - `POST http://localhost:3000/register`
2. **Вхід:**
   - `POST http://localhost:3000/login`
3. **Доступ до захищеного маршруту:**
   - `GET http://localhost:3000/protected` (після логіну, з тими ж cookies)
4. **Вхід через Google:**
   - В браузері: `http://localhost:3000/auth/google`
   - Після успішної авторизації Google повертає на `/auth/google/callback` і сервер створює сесію
5. **Вихід:**
   - `POST http://localhost:3000/logout`

## Можливі розширення

- Додаткові OAuth-стратегії (Facebook, GitHub тощо) через Passport.
- Відновлення забутого пароля через email.

