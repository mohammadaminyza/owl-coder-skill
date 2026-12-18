# اجرای توسعه، داده، مستند و تحویل

## Typed options

Use the standard AddOptions<T>().Bind(configuration.GetSection(...)) in the owning ServiceCollectionExtensions. Name each application-owned configuration section after its options type and bind it with GetSection(nameof(TOptions)), following Octopus. Keep standard framework sections such as ConnectionStrings and Serilog. Update deployment variables, ignored development settings, and tests together when a section changes. Put <CHANGE_ME> in required secret samples and use real secrets through User Secrets or the environment. Keep the API CORS allowlist separate from Kestrel listener settings. Keep the wiring simple and reuse the registration already provided by .NET.

## از checkout فعال شروع کن

`Owl.slnx` و فایل‌های `global.json`، `Directory.Build.props`، `Directory.Packages.props` و manifest و lockfile فرانت را بخوان. SDK، زبان، بسته‌های .NET و Node از همین فایل‌ها می‌آیند. هنگام ارتقا فقط وابستگی‌های درگیر را دست بزن و سازگاری و وضعیت نسخهٔ پایدار را بررسی کن. CI و آزمون‌های مرتبط نسخهٔ حل‌شده را می‌سنجند.

| نیاز | مرجع جاری داخل Owl |
| --- | --- |
| اجرای سریع و وضعیت سرویس‌ها | `README.md` |
| Host از سورس، Compose و ورود | `docs/development/running.md` |
| ساختار، مدل SQL و مالکیت | `docs/architecture.md` و migrationهای SQL Server |
| فرانت Saapp و مرجع کامپوننت | `docs/design/README.md` و `src/Host/ClientApp` |
| fixtureها، فرمان تست و Playwright | `tests/README.md` |
| image، SQL و پیکربندی مشتری | `docs/deployment/azure-devops.md`، `pipelines/azure-ci.yml` و `pipelines/azure-deploy.yml` |
| مقایسهٔ گزینه‌های زیرساختی | `docs/research/` |

## تنظیمات و اجرای محلی

- از providerهای استاندارد ASP.NET برای تنظیمات پایه، محیط، environment و args استفاده کن. بخش سفارشی options تایپ‌شده و اعتبارسنجی در نقطهٔ ثبت مناسب داشته باشد. URL، origin، اتصال و timeout از کانفیگ بیایند. اسرار را در User Secrets، محیط، فایل محلی یا secret store مقصد نگه دار.
- کلید runtime اتصال `ConnectionStrings:OwlDb` است و نام دیتابیس از مقصد صریح کاربر می‌آید. وقتی مقصد `SodDb` اصلی است، میزبان و نام دیتابیس مؤثر پردازش Host را از خود SQL و readiness تأیید کن. در پیش‌نمایش محلی، دیتابیس و پورت جدا انتخاب کن. تنظیمات غیرمحرمانهٔ توسعه در `appsettings.Development.json` و اسرار در User Secrets یا provider امن باشند. تقدم environment و User Secrets را پیش از گزارش بررسی کن.
- The owning module defines the schema through its Fluent EF mappings. Apply migrations with the same version of the Host using --migrate. Test fixtures apply the same Host migration and add sample data with EF. Configure the connection at the composition boundary.
- Keep one Host migration history and an EF-generated snapshot. Follow the database migration reference for compatible baselines and forward changes on existing installations. Test installation on an empty database and rerun the same command to verify idempotency. Preserve published migrations and add forward Host migrations after release.

## انتقال شاخه و تحویل

- آخرین refهای واقعی `master` و شاخهٔ مبدأ را بگیر. delta اختصاصی شاخه را از merge base و commitهای مبدأ استخراج کن. اگر مرجع میانی لازم است، فقط از آن برای فهم مالکیت یا بازیابی رفتار لازم استفاده کن. migration منتشرشده و تغییرات ساختاری `master` مبنای ادغام‌اند.
- در worktree جدا و روی شاخهٔ درخواستی rebase کن. در تعارض، پیاده‌سازی جاری را پایه قرار بده و رفتار مورد درخواست را با مدل و UI جاری پیاده کن. کد حذف‌شده، LocalDB hardcode، routeهای منسوخ، فایل‌های آزمایشی و تغییر مشترک بی‌ارتباط را در diff نهایی جا نده. شمار فایل و diff را نسبت به `master` و با درنظرگرفتن فایل تولیدی EF بررسی کن.
- برای پیش‌نمایش چند اجرا، هر Host، Next و پایگاه داده را با نشانی مستقل و sample قابل استفاده بالا بیاور. خود مسیر و ورود را پس از راه‌اندازی بررسی کن. تست و preview را مستقل از سرویس‌های زنده نگه دار. برای دو اجرای هم‌زمان در مرورگر، hostname یا پروفایل مرورگر را هم جدا کن چون کوکی‌ها در محدودهٔ host هستند.

## فرمت بک‌اند و فرانت

در checkoutهایی که `scripts/Format.ps1` دارند، این اسکریپت ورودی مشترک فرمت است. پیش‌نیاز اجرای اول `dotnet restore Owl.slnx` و `npm --prefix src/Host/ClientApp ci` است. در بازبینی یا اعتبارسنجی از حالت `-Check` استفاده کن و `-Scope Backend` یا `-Scope Frontend` را متناسب با تغییر انتخاب کن. اجرای بدون `-Check` فایل‌های محدودهٔ انتخابی را فرمت می‌کند.

```powershell
pwsh -File scripts/Format.ps1 -Check
pwsh -File scripts/Format.ps1 -Scope Backend -Check
pwsh -File scripts/Format.ps1 -Scope Frontend -Check
```

بک‌اند با `dotnet format` روی Solution و قواعد `.editorconfig` بررسی می‌شود، از جمله `IDE0005` برای using اضافی و `IDE0065` برای محل using. فرانت با Prettier قفل‌شده در lockfile بررسی می‌شود. محدودهٔ فرانت شامل سورس ClientApp، پیکربندی و تست مرورگر است. خروجی غیرصفر را بررسی کن تا آماده نبودن محیط از نیاز به فرمت مشخص شود. برای تغییرات کوچک، diff فرمت را به محدودهٔ کار محدود کن.

## Git hooks و انتشار

Hookهای نصب‌شدهٔ clone را در commit و push عادی حفظ کن. `pre-commit` روی staged files فرمت C# و ClientApp، ساختار JSON/YAML/XML، نشانگرهای merge و فایل‌های بزرگ جدید را بررسی می‌کند. `pre-push` تطابق tag انتشار با نسخه را می‌سنجد. برای انتشار نسخه با درخواست کاربر، `git release` نسخه‌های بک‌اند و ClientApp را همگام می‌کند و tag حاشیه‌دار می‌سازد. حالت `--no-push` صرفاً release را محلی آماده می‌کند. برای به‌روزرسانی عادی، commit و push معمولی کافی است. جزئیات نصب و انتشار در `README.md` است.

## CI، CD و اسناد همراه تغییر

CI تصویر آزمایش‌شده و artifactهای همان release را می‌سازد. CD همان digest را با تنظیمات و secretهای مقصد اجرا می‌کند. مرحلهٔ استقرار فرمان `--migrate` را از image همان release و با اتصال DDL اجرا می‌کند. دسترسی اجرا و دسترسی DDL را در تنظیمات محیط مدیریت کن. در Verify تگ انتشار، فایل مرجع بازبینی‌شده را فقط‌خواندنی به container تست بده و ماتریس تطبیق را همراه شواهد انتشار منتشر کن. تمرین انتقال داده را روی پایگاه جدا بسنج و ابزار انتقال SodDb را خارج از سورس Owl در `D:/Git/sod-sync` نگه دار.

با تغییر قرارداد HTTP، OpenAPI، درخواست ذخیره‌شده و تست را هماهنگ کن. با تغییر مرزبندی، علت و مالکیت را در معماری ثبت کن. با تغییر setup، دستور توسعه را قابل اجرای دوباره نگه دار. با تغییر UI مشترک، نمونهٔ `/components` و راهنمای طراحی را به‌روز کن. README نقطهٔ شروع بماند و هر راهنمای تخصصی پیش‌نیاز، فرمان و نتیجهٔ قابل مشاهدهٔ خودش را توضیح دهد.

برای بازبینی نهایی، کد و آزمون را شخصاً با رفتار مورد انتظار تطبیق بده. لایه و شرط و انتزاع بدون کاربرد را حذف کن. در صورت واگذاری مجاز، بخش‌های مستقل را تفکیک و برای اصلاح یافته‌ها بازخورد مشخص بده. مالکیت کیفیت و بررسی خروجی نهایی با عامل اصلی است.
