<div align="center">

# BloodMC

**A Persian Minecraft server: a roleplay city, four more game modes and a website wired into the game**

![Minecraft server](https://img.shields.io/badge/Minecraft%20server-e0142f?style=flat-square) ![2026](https://img.shields.io/badge/2026-2a2b31?style=flat-square) ![Paper](https://img.shields.io/badge/Paper-18181c?style=flat-square) ![Java 21](https://img.shields.io/badge/Java%2021-18181c?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-18181c?style=flat-square) ![React](https://img.shields.io/badge/React-18181c?style=flat-square) ![Vite](https://img.shields.io/badge/Vite-18181c?style=flat-square)

</div>

> [!NOTE]
> This is a **showcase repository**. The source code is private; this page describes what the project does and how it is built, with real screenshots.

![Home page of the BloodMC website](screenshots/site-home.webp)

## About

The server is a roleplay city. Players take a job (police, medic, mechanic, army, news, taxi…), earn degrees at the in-game university, buy or rent houses, drive cars that need fuel and run on nitro, and join gangs that fight over territory. Each of these is its own plugin — BloodJob, BloodDegree, BloodHouse, BloodVehicles, BloodGangWar — and they share data through small public APIs.

The website is a React and TypeScript app with about forty pages: store and checkout, account linking with phone sign-in, a roleplay dashboard (jail time, warnings, house expiry), gang and job pages, the university, a live city map with territories and wars, racing boards, player profiles with badges, punishments, news and support tickets — plus a fourteen-page admin panel. Behind it is an Express backend on SQLite with twenty versioned migrations.

The bridge between them is BloodWebLink, a Paper plugin. It sends the server's stats every minute, keeps city, roleplay, racing and punishment data up to date on the site, and picks up store orders to deliver them in game — retrying until they land.

**Live:** https://bloodmc.top

## Highlights

- Prices come only from the database, and each order is claimed exactly once — a payment can never be applied twice.
- If the player is offline or a delivery gets stuck, the order waits in a queue, is retried, and is finally handed to staff.
- Phone sign-in codes are never stored in plain form — only HMAC hashes — with expiry, cooldowns and per-phone and per-IP limits.
- Admin sign-in is separate from player sign-in, re-checked on every request, and every admin action is written to an audit log.
- The server refuses to start if its signing secrets are missing, left at their defaults or reused.
- The plugin API is protected by a long shared key, rate limiting and validation of every payload.

## How it is built

- Game server: Paper with the roleplay plugins (jobs, degrees, houses, vehicles, gang wars) linked through small public APIs.
- Website: a React single-page app that loads each page only when it is needed, plus a fourteen-page admin area.
- Backend: fourteen route modules over twenty-one services, Zod validation and twenty SQL migrations covering store, orders, phone sign-in, roleplay, racing, city, tickets and degrees.
- Bridge: BloodWebLink sends a heartbeat every minute, checks for new orders every fifteen seconds and pushes game events to the site.
- Discord: server presence, the team list and ticket bridging from the backend.

## By the numbers

| | |
|---|---|
| **5** | game modes |
| **~40** | website pages |
| **102** | backend tests |

## Stack

`Paper` · `Java 21` · `TypeScript` · `React` · `Vite` · `TanStack Query` · `Tailwind CSS` · `Node.js` · `Express 5` · `SQLite` · `Zod` · `discord.js` · `LuckPerms` · `LiteBans`

## Gallery

**The BloodMC logo**

![The BloodMC logo](screenshots/logo.webp)

<details>
<summary><b>فارسی</b></summary>

<div dir="rtl">

### BloodMC

**سرور ماینکرفت فارسی‌زبان؛ یک شهر رول‌پلی، چهار مود دیگر و سایتی که مستقیم به بازی وصل است**

خود سرور یک شهر رول‌پلی است. بازیکن در آن شغل می‌گیرد (پلیس، امدادگر، مکانیک، ارتش، خبرنگار، راننده تاکسی و...)، در دانشگاهِ داخل بازی امتحان می‌دهد و مدرک می‌گیرد، خانه می‌خرد یا اجاره می‌کند، با ماشینی که بنزین و نیترو دارد رانندگی می‌کند و همراه گنگش برای گرفتن قلمرو می‌جنگد. هرکدام از این‌ها یک پلاگین جداست (BloodJob، BloodDegree، BloodHouse، BloodVehicles و BloodGangWar) و از طریق API‌های کوچک اطلاعاتشان را با هم به اشتراک می‌گذارند.

سایت یک اپ React و TypeScript با حدود چهل صفحه است: فروشگاه و پرداخت، اتصال حساب بازی با ورود از طریق شمارهٔ موبایل، داشبورد رول‌پلی (مدت زندان، اخطارها، زمان تمام شدن اجارهٔ خانه)، صفحهٔ گنگ‌ها و شغل‌ها، دانشگاه، نقشهٔ زندهٔ شهر با قلمروها و جنگ‌ها، جدول مسابقه‌ها، پروفایل بازیکن با نشان‌هایش، لیست مجازات‌ها، اخبار و تیکت پشتیبانی. یک پنل مدیریت چهارده‌صفحه‌ای هم دارد. پشت سایت یک بک‌اند Express با دیتابیس SQLite و بیست مایگریشن قرار دارد.

پل بین بازی و سایت، پلاگینی به اسم BloodWebLink است. هر دقیقه آمار سرور را به سایت می‌فرستد، اطلاعات شهر، رول‌پلی، مسابقه‌ها و مجازات‌ها را روی سایت به‌روز نگه می‌دارد و سفارش‌های فروشگاه را می‌گیرد و داخل بازی تحویل می‌دهد؛ اگر تحویل موفق نشود، دوباره تلاش می‌کند.

- قیمت هر محصول فقط از دیتابیس خوانده می‌شود و هر سفارش دقیقاً یک بار ثبت می‌شود؛ یعنی هیچ پرداختی دو بار حساب نمی‌شود.
- اگر بازیکن موقع خرید آفلاین باشد یا تحویل گیر کند، سفارش در صف می‌ماند، دوباره امتحان می‌شود و در نهایت به تیم پشتیبانی سپرده می‌شود.
- کد ورود با موبایل هیچ‌وقت خام ذخیره نمی‌شود؛ فقط هشش نگه داشته می‌شود و برای هر شماره و هر IP محدودیت تلاش وجود دارد.
- ورود ادمین‌ها از ورود بازیکن‌ها جداست، در هر درخواست دوباره بررسی می‌شود و هر کاری که ادمین انجام دهد در لاگ ثبت می‌شود.
- اگر کلیدهای امنیتی سرور تنظیم نشده یا پیش‌فرض مانده باشند، سرور اصلاً بالا نمی‌آید.
- ارتباط پلاگین‌ها با سایت با یک کلید طولانی محافظت می‌شود و هر داده‌ای که می‌رسد قبل از ذخیره بررسی می‌شود.

</div>
</details>

---

Made by [Amirabbas Mehdipour (Decoblood)](https://github.com/Decoblood) · Telegram [@decoblood](https://t.me/decoblood)
