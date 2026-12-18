---
name: owl-development
description: Design, develop, debug, review, test, and deliver features in the Owl modular .NET ERP and its Saapp ClientApp, including Owl worktrees. Use for bounded contexts, typed domain models, module HTTP APIs, shared UI and maps, approval workflows, and code-first SodDb and RustFS integration.
---

# توسعه و طراحی Owl

این راهنما برای Owl و checkout یا worktree آن است. ریشه را با `Owl.slnx` و `src/Host` تشخیص بده. مسیرها، نام ماژول‌ها، نسخهٔ ابزار، قرارداد و سطح دسترسی را از checkout فعال و تست‌های معماری آن بخوان.

## گردش کار

1. **مالک و نتیجه را مشخص کن.** سناریوی کاربر، مالک داده و قاعده، سازمان یا قلمرو دسترسی و نتیجهٔ قابل مشاهده را از کد، قرارداد و دادهٔ مرجع استخراج کن. برای نام یا الگوی مورد اختلاف، نمونهٔ جاری Owl و در صورت ارتباط نمونهٔ واقعی Octopus را بخوان. از اسم جدول قدیمی یا ظاهر یک صفحه مرز جدید نساز.
2. **کوچک‌ترین پیاده‌سازی کامل را انتخاب کن.** مدل جاری، قرارداد، Repository، endpoint و کامپوننت مشترک موجود را به کار ببر. در انتقال شاخه، ابتدا با `master` جاری هم‌پایه شو و فقط رفتار جدید مورد درخواست را روی چارچوب جدید بیاور. تصمیم حذف، جابه‌جایی مالکیت و بهبود زیرساخت روی `master` را حفظ کن.
3. **مسیر عادی را کامل و همسان کن.** قواعد در دامنه، هماهنگی در Application، نگاشت در Infrastructure و قرارداد در Presentation ماژول مالک بماند. مسیر نسخه‌دار را تا UI و دادهٔ ذخیره‌شده دنبال کن. در کار Code First نگاشت، migration، snapshot و دیتابیس مقصد را با دامنهٔ تأییدشده تطبیق بده.
4. **رفتار را هدفمند بسنج و نتیجه را ثبت کن.** تست معماری و مسیر موفق را کنار رگرسیون معنادار اجرا کن. نتیجهٔ build، موارد Skip، محدودیت‌ها و مرجع کد یا نسخهٔ آزموده‌شده را دقیق بگو. برای کار چندبخشی وضعیت واقعی هر بخش را با شاهد، مانع و برآورد زمان باقیماندهٔ کار اعلام کن.

## مراجع

| کار | مرجع |
| --- | --- |
| مالکیت، Repository و Unit of Work، Typed ID، قواعد و رویداد دامنه | [معماری و مدل‌سازی](references/architecture-and-modeling.md) |
| مرزبندی ERP، موجودی و قیمت، سازمان و مراکز، مسیر تأیید و مجوز ماژول | [مرزبندی و گردش کار](references/domain-boundaries-and-workflows.md) |
| Route، قرارداد HTTP، هویت و ساخت صفحه از کامپوننت مشترک | [HTTP و ClientApp](references/http-and-client.md) |
| انتخاب‌گر مشترک، مرحله‌بندی فرم، فیلتر جدول، تقویم، نقشه، بوم رسم و درخت تصمیم | [کامپوننت‌های تعاملی](references/interactive-components.md) |
| Code First، تطبیق SodDb و انتقال پیوست به RustFS | [داده و مهاجرت](references/database-and-file-migration.md) |
| اجرای محلی، فرمت، Git و استقرار | [توسعه و تحویل](references/development-and-delivery.md) |
| ماتریس سناریو، Unit، Integration، HTTP، E2E و کارایی | [تست و اعتبارسنجی](references/verification.md) |
| نمونهٔ کامل از نام فایل تا API، Outbox و تست | [نمونهٔ آموزشی Blog](references/blog-example.md) |
