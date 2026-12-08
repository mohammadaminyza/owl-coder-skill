---
name: owl-development
description: Develop, debug, review, test, or document features in the Owl .NET modular monolith and its Saapp ClientApp, including Owl worktrees and checkouts. Use for Owl module ownership, naming, typed IDs, value objects, enums, versioned APIs, SQL mappings, and scenario-driven verification.
---

# توسعهٔ Owl

این Skill برای Owl و checkout یا worktree آن است. ریشه را با `Owl.slnx` و `src/Host` تشخیص بده. مسیرها، قرارداد جاری و فرمان‌ها را از checkout فعال بخوان. Blog نمونهٔ آموزشی این Skill است. مثال‌های موجود در مخزن را در Identity، Organization، Catalog و ClientApp ساپ پیدا کن.

## گردش کار

1. **مالک و رفتار را مشخص کن.** درخواست کاربر، راهنمای مخزن و مسیر فعلی اجرا را بخوان. مالک داده و قاعده، نتیجهٔ قابل مشاهده و قرارداد بیرونی متاثر را مشخص کن.
2. **در همان feature تغییر بده.** نام نوع و فایل را از زبان دامنه بگیر و پوشه را با الگوی قابلیت، سپس نقش، انتخاب کن. Typed IDها یک تعریف در Framework دارند و enumهای اختصاصی در دامنهٔ همان قابلیت قرار می‌گیرند. قواعد و انتقال روی مدل دامنه، هماهنگی در Application، نگاشت در Infrastructure و شکل HTTP در Presentation باشند. یک projection مستقیم SQL می‌تواند در Query Handler ماژول داده اجرا شود.
3. **مسیر عادی را کامل کن.** تغییر را از ورودی عادی قابلیت تا نتیجهٔ ذخیره‌شده یا قابل مشاهده دنبال کن. برای API، مسیر نسخه‌دار، OpenAPI، کلاینت و نمونهٔ HTTP متاثر را هماهنگ کن. برای UI از اجزای مشترک و design tokenها استفاده کن.
4. **رفتار را هدفمند بسنج.** مسیر موفق، حالت مرزی، رد شدن، بازیابی و رقابت را به اندازهٔ تعهد قابلیت پوشش بده. هر assertion نتیجه‌ای را بسنجد که از طریق دامنه، API، داده یا رابط قابل مشاهده است. E2E را برای رفتارهای وابسته به اتصال مرورگر، Host، نشست یا داده انتخاب کن.
5. **مستند مربوط را هم‌زمان اصلاح کن.** مرزبندی در `docs/architecture.md`، اجرا در `docs/development/running.md`، UI در `docs/design/README.md`، تست در `tests/README.md` و استقرار در `docs/deployment/azure-devops.md` قرار می‌گیرند. نتیجهٔ واقعی بررسی‌ها و موارد Skip یا اجرا‌نشدهٔ مؤثر را گزارش کن.

## مرجع مرتبط را بخوان

| کار | مرجع |
| --- | --- |
| نام و جای فایل، پوشه‌های Domain/Application/Contract، Typed ID، enum، EF و Outbox | [معماری و مدل‌سازی](references/architecture-and-modeling.md) |
| نام Request/Response، PagedData، endpoint، Identity یا چیدمان Saapp | [HTTP و ClientApp](references/http-and-client.md) |
| ماتریس سناریو، Unit، Integration، Postman، E2E و کارایی | [تست و اعتبارسنجی](references/verification.md) |
| اجرای محلی، کانفیگ، OwlDb، فرمت، Git hooks یا استقرار | [توسعه و تحویل](references/development-and-delivery.md) |
| نمونهٔ کامل از نام فایل تا API، Outbox و تست | [نمونهٔ آموزشی Blog](references/blog-example.md) |

اگر قرارداد بیرونی، قاعدهٔ مستند و پیاده‌سازی فعلی تفاوت دارند، رفتار مورد نظر و دلیل تغییر را مشخص کن و مستند یا تست همان قرارداد را به‌روز کن.
