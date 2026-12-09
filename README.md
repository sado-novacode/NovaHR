# Nova HR — سامانه جامع مدیریت سرمایه انسانی

نسخه ۱.۷ (بازیابی کامل و ادغام بصری) | ASP.NET Core 10 + React 19 + PostgreSQL 18 | رابط کاملاً فارسی و راست‌به‌چپ

> تاریخ نسخه‌ها: ۱.۰ (فاز ۱ — سیستم طراحی) → ۱.۲ (فاز ۲ — پوسته و داشبورد) → ۱.۳/۱.۳.۱ (فاز ۳.۱ — جدول داده و فیلترهای کمکی) → ۱.۴ (فاز ۳.۲ — داده و صفحه‌بندی) → ۱.۵ (فاز ۳.۳ — سیستم فرم و تقویم دوگانه) → **۱.۶ (تلاش بصری — بر پایه اشتباه فاز ۲؛ رگرسیون وسترن؛ گزارش ممیزی AUD-v1.6-01)** → **۱.۷ (بازسازی: پایه v1.5 + لایه بصری v1.6؛ همین نسخه)**.
>
> - گزارش ممیزی v1.6: نسخه ۱.۶ به‌اشتباه روی درخت فاز ۲ (v1.2) ساخته شده بود، نه پایه v1.5؛ همه قابلیت‌های فاز ۳.۱ تا ۳.۳ در آن غایب بود. مستند بازیابی: `NovaHR-v1.7-Definitive-Execution-Plan-Rev3.md`.
> - تغییرات فاز ۳.۳: [docs/phase-3/PHASE-3.3-IMPLEMENTATION-REPORT.md](docs/phase-3/PHASE-3.3-IMPLEMENTATION-REPORT.md)
> - مستند سیستم فرم مشترک و تقویم دوگانه: [docs/10-FORMS-AND-VALIDATION.md](docs/10-FORMS-AND-VALIDATION.md)
> - گزارش بازیابی v1.7 و ماتریس راستی‌آزمایی: [docs/phase-4/](docs/phase-4/)

## شروع سریع (توسعه)

```powershell
# ویندوز — هر دو سرویس (بک‌اند + فرانت‌اند) با پورت مرجع 5000
powershell -ExecutionPolicy Bypass -File "scripts\dev.ps1"
```

```bash
# دیتابیس
createdb novahr

# بک‌اند (مایگریشن + seed داده ۵٬۰۰۰ نفری در نخستین اجرا)
dotnet restore
dotnet run --project src/NovaHR.Api -- --seed

# فرانت‌اند (ترمینال دوم)
cd frontend && bun install && bun run dev
# → http://localhost:5173  (پروکسی به بک‌اند روی 127.0.0.1:5000)
```

حساب‌ها: `admin/Admin@123` · `hr/Hr@12345` · `specialist/Sp@12345` · `attendance/At@12345` · `viewer/Vw@12345`

> **هشدار مهم درباره seed/ریست:** عملیات `--seed` فقط برای دیتابیسِ تازه/خالی است
> (اگر داده موجود باشد رد می‌شود). اما `--seed --force` داده‌های موجود را بازسازی/رونویسی
> می‌کند و برگشت‌پذیر نیست. هرگز seed یا reset را روی دیتابیسِ موجود/درون‌سازمانی بدون
> درک کامل اثرش اجرا نکنید.

## مستندات
همه مستندات فارسی در پوشه [docs/](docs/00-README.md): SRS، معماری، پایگاه‌داده، API، استقرار، نقشه راه، راهنمای توسعه، [طراحی سیستم (نسخه توکنی v1.6/1.7)](docs/08-DESIGN-SYSTEM.md)، [پوسته اپلیکیشن](docs/09-APP-SHELL.md)، [سیستم مشترک جدول داده و قرارداد صفحه‌بندی](docs/08-DATA-TABLE.md) و [فرم و اعتبارسنجی](docs/10-FORMS-AND-VALIDATION.md).

## تست

```bash
# فرانت‌اند — ۸۶ تست (شامل ۴۱ تست تقویم دوگانه)
cd frontend && bun run test

# بک‌اند — ۷۳ متد تست (۱۱۸ مورد اجرایی) شامل صحت کوئری روی PostgreSQL واقعی
dotnet test
```

> **ایزوله‌سازی پایگاه تست (v1.7):** تست‌های کوئری فقط با پایگاه یک‌بارمصرف «novahr_unit_tests»
> کار می‌کنند (ساخت/حذف خودکار)؛ پایگاه «novahr» توسعه/تولید هرگز باز، تغییر یا پاک نمی‌شود.
> از v1.7 متغیر محیطی `NOVAHR_TEST_PG` (رشته اتصال سرور، بدون نام پایگاه) **الزامی** است و
> در نبودش مجموعه تست به‌صورت fail-closed متوقف می‌شود — میزبان فقط 127.0.0.1/::1/localhost
> پذیرفته می‌شود و سرور اشتراکی staging/production ممنوع است.



---

## Version 1.9.0 (dossier V2) — run & migration

```
# backend (SDK 10.x)
dotnet build NovaHR.slnx
dotnet test NovaHR.slnx
dotnet run --project src/NovaHR.Api -- --seed --force   # fresh demo data (5000 Iraqi dossiers)

# frontend
cd frontend && npm install && npm run build   # bundle lands in src/NovaHR.Api/wwwroot

# quality gates
npm run lint:layout                            # layout contract (L1/L2/L4)
node scripts/glossary-gen.mjs                  # regenerate docs/GLOSSARY.md
```

Migrations run automatically on API start (`DossierV2Foundation`,
`DossierV2Part2AuditPhoto`). Pre-migration backup: `database/scripts/backup-before-migration.sh`
(see docs/05-DEPLOYMENT.md). Docs index: 00–08 + **09-DOSSIER-SCHEMA** +
**10-CLIENT-CONFIRMATIONS** + GLOSSARY.
