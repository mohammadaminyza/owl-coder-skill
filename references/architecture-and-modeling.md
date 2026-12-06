# معماری، نام‌گذاری و مدل‌سازی Owl

## ساختار و مالکیت

| محل | مسئولیت |
| --- | --- |
| `src/Host` | Composition root، پیکربندی، کشف endpoint و اجرای ClientApp |
| `src/<Module>/Core/Domain/<Feature>` | Aggregate، Entity، Typed ID، Value Object، enum و Domain Event |
| `src/<Module>/Core/Contract/<Feature>` | Command، Query، read model و رابط‌هایی که مصرف‌کننده دارند |
| `src/<Module>/Core/Contract/IntegrationEvents/<Feature>` | قرارداد رویداد عمومی ماژول مالک |
| `src/<Module>/Core/Application/<Feature>` | هماهنگی use case و handlerهای رفتار و نوشتن |
| `src/<Module>/Infrastructure/SqlServer` | SQL projection، DbContext، نگاشت، persistence و migrationهای متعلق به ماژول |
| `src/<Module>/Presentation/Http/<Feature>` | گروه Minimal API، مدل HTTP و نگاشت نتیجه‌ها |
| `framework` | Building blockهای واقعاً مشترک دامنه، SQL، HTTP و ذخیره‌سازی |

ماژول از مسئولیت تجاری، چرخهٔ عمر و مالکیت داده می‌آید. `Core` در schema مبدأ یک نام دیتابیس است و در ساختار کد محل لایه‌های مرکزی ماژول. Organization مالک دادهٔ سازمان و Identity مالک قواعد ورود، مجوز و نشست است. Catalog برای Query وابسته به سازمان، قرارداد شناسهٔ مالک را مصرف می‌کند. API و قرارداد ماژول مالک مرز ارتباط بین ماژول‌هاست. DbContext و جزئیات EF در ماژول خودش باقی می‌ماند.

- **KISS و YAGNI.** فقط لایه یا abstraction دارای مسئولیت واقعی را بساز. اگر Query فقط خواندن و projection SQL است، یک handler در Infrastructure ماژول داده کافی است. `GetProductsQueryHandler` نمونهٔ موجود است.
- **DRY و SOLID.** یک قاعده یک مالک دارد. هر نوع مسئولیت روشن و هر رابط سطح مورد نیاز مصرف‌کننده را دارد. پیاده‌سازی‌های جایگزین رفتار قرارداد را حفظ می‌کنند. توسعهٔ رفتار در نقطهٔ طبیعی مدل یا قرارداد رخ می‌دهد. وابستگی فنی به سمت قرارداد مناسب جهت دارد.
- `Entity<TId>`، `AggregateRoot<TId>`، Domain Event، Repository و Unit of Work را جایی به کار ببر که هویت، invariant، تغییر وضعیت یا تراکنش نیازش را روشن می‌کند.

## نام فایل و نوع

هر نوع اصلی C# فایل هم‌نام خودش را دارد. `Commands`، `Queries`، `Events` و `Models` را در feature مربوط قرار بده. مثال‌های Identity، Organization و Catalog مبنای کد جاری‌اند.

| نقش | نام نمونه |
| --- | --- |
| عمل نوشتن و هندلر | `SignInCommand.cs` و `SignInCommandHandler.cs`. در Blog آموزشی `UpdatePostCommand.cs` و `UpdatePostCommandHandler.cs` |
| عملیات خواندن | `GetOrganizationQuery.cs` و `GetOrganizationQueryHandler.cs` برای مفرد، `GetOrganizationsQuery.cs` و `GetOrganizationsQueryHandler.cs` برای فهرست |
| جست‌وجو و صفحه‌بندی | `GetProductsQuery.cs` و `GetProductsQueryHandler.cs` |
| مدل HTTP | `SignInRequest.cs` و `OrganizationOptionResponse.cs`. در Blog، `CreatePostRequest.cs`، `UpdatePostRequest.cs` و `PostItemResponse.cs` |
| مدل یا مقدار دامنه | `Organization`، `OrganizationId`، `OrganizationCode`، `ProductStatus` و `PriceType` |
| رویداد و هندلر | `PostCreated`، `PostCreatedIntegrationEvent` و `StagePostCreatedHandler` در نمونهٔ Blog |

Entity از مفهوم دامنه نام می‌گیرد، مثل `Organization` یا `Product`. از نقش داخلی SQL در نام مدل دامنه استفاده نکن. پروژه‌ها نام لایه دارند، مثل `Domain`، `Contract`، `Application`، `Http`، `SqlServer`، و اسمبلی مالکیت ماژول را نشان می‌دهد. نام فایل‌های feature و UI با `kebab-case` و نام کامپوننت با `PascalCase` است. برای نوع‌هایی مثل enum، exception و Value Object هم همان قاعدهٔ فایل هم‌نام را اعمال کن.

## Typed ID و Value Object

- برای هر هویت دامنه نوع مستقل بساز، مثل `OrganizationId`، `ProductId` یا `UserId`. همان نوع را در Entity، Command، Query، Handler، رابط Store و رویداد داخلی حمل کن. نوعِ شناسهٔ ماژول دیگر را از قرارداد مالک بگیر.
- نمایش سادهٔ شناسه را در مرز مسیر HTTP، JSON، JWT و ستون SQL parse یا serialize کن. نوع پایه را طبق قرارداد موجود انتخاب کن. حواست به `default`، مقدار تهی و GUID خالی در ورودی باشد. این تغییر نباید قالب عمومی شناسه یا نوع ستون موجود را خودبه‌خود عوض کند.
- Value Object مفهومی معتبر، تغییرناپذیر و با برابری بر اساس مقدار است. نوع مقدار را با `IValueObject<TValue>` بیان کن، مانند `IValueObject<Guid>` برای `ProductId` و `IValueObject<string>` برای `ProductCode`. ساخت آن قواعد تجاری را اجرا می‌کند. کد تجاری مستقل از شناسه است. `OrganizationCode` و `ProductCode` نمونه‌های واقعی‌اند.
- وقتی قیمت قواعد خودش را دارد، `Price` را با مبلغ `decimal` و در صورت نیاز با ارز مدل کن. قاعدهٔ صفر، مقدار منفی، گردکردن و دقت را از رفتار تجاری استخراج کن. یک رکورد قیمت با شناسه، وضعیت و بازهٔ اعتبار می‌تواند Entity باشد و مبلغ آن Value Object باشد.
- در EF نوع و دقت ستون، nullable بودن، کلید و schema واقعی را نگه دار. round trip مقدار و دادهٔ موجود را با SQL آزمایشی بررسی کن.

### خطای نوع‌دار هنگام ساخت

برای invariantهای ساخت Value Object از الگوی Octopus در `framework/Core/Domain/Exceptions` استفاده کن. `InvalidArgumentToCreateValueObjectException<ProductId, Guid>` نوع شناسه و نوع ورودی نامعتبر را مشخص می‌کند. `ValueObjectLengthExceededException<ProductCode>` طول دریافت‌شده و حد مجاز را به‌شکل property تایپ‌شده دارد. exception دامنه زیر `OwlDomainException` کد ثابت دارد و دادهٔ داخلی فقط به لایهٔ لازم داده می‌شود. رفتار HTTP در [مرجع HTTP](http-and-client.md) آمده است.

## enum و انتقال وضعیت

برای `Status` و `Type` با مجموعهٔ بسته enum دامنه بساز. اعضا `PascalCase` و معنادار باشند. `ProductStatus`، `ProductType`، `PriceType` و `ProductPriceStatus.NeedsReview` نمونه‌اند. نام و مجموعهٔ مقادیر را با SQL و داده‌های فعلی تطبیق بده. نمایش ذخیره‌شده یا wire را در mapper نگه دار، مانند `needs_review` برای `NeedsReview` در `SqlEnumConverter<TEnum>`. برای قیدهای بسته و دادهٔ باز مثل MIME، نوع متناسب با قرارداد را انتخاب کن.

فرایند روی enum تصمیم می‌گیرد و Aggregate انتقال‌های معتبر را با عملیات نام‌دار اعمال می‌کند. در مثال سفارش، `Order.Approve()` انتقال `Submitted → Approved` را انجام می‌دهد و سفارش `Draft` با نتیجهٔ مشخص رد می‌شود. هر حالت تعریف‌شده، انتقال مجاز و رد معنادار به ماتریس تست برسد.

## رویداد و ذخیره‌سازی

Domain Event داخلی از تغییر معتبر Aggregate می‌آید. Integration Event برای مصرف‌کنندهٔ ماژول جداگانه نام‌گذاری می‌شود. اگر تحویل قابل‌تکرار لازم است، تغییر داده و ثبت پیام Outbox را در یک commit انجام بده. Worker بعد از commit تحویل می‌دهد. پایداری `EventId`، کنترل مصرف دوباره، rollback و retry قابل بررسی باشند. نام رویداد از نسخهٔ مسیر HTTP تأثیر نمی‌گیرد. تغییر نام پیام ذخیره‌شده، شناسه و داده و وضعیت تحویل را حفظ کند.

منابع Owl در checkout فعال شامل `docs/architecture.md`، `src/Organization/Core`، `src/Catalog/Infrastructure/SqlServer/Products/Queries` و `framework/Infrastructure/SqlServer` هستند.
