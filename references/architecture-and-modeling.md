# معماری، نام‌گذاری و مدل‌سازی Owl

## ساختار و مالکیت

| محل | مسئولیت |
| --- | --- |
| `src/Host` | Composition root، پیکربندی، کشف endpoint و اجرای ClientApp |
| `src/<Module>/Core/Domain/<Feature>` | Aggregate و Entity در `Entities`، enum اختصاصی در `Enums` و Value Object اختصاصی در `ValueObjects`. `Events`، `Exceptions`، `Models`، `Rules`، `Specifications` و `Services` را بر اساس نقش واقعی اضافه کن. |
| `src/<Module>/Core/Application/<Feature>` | handler در `Commands`، `Queries` یا `Events` و پیاده‌سازی سرویس در `Services`. تنظیمات سطح لایه در `Application/Configurations` و مصرف رویداد عمومی در `Application/IntegrationEvents/<Feature>` قرار می‌گیرد. |
| `src/<Module>/Core/Contract/<Feature>` | فرمان و Query در `Commands` و `Queries`، DTO در `Models` و رابط سرویس در `Services`. |
| `framework/Core/Domain/ValueObjects` | همهٔ Typed IDها، هرکدام یک فایل و یک تعریف در namespace `Owl.Framework.Core.Domain.ValueObjects`. |
| `framework/Core/Domain/Enums` | enum با معنای مشترک واقعی میان ماژول‌ها. |
| `framework/Core/Contract/Events` | تعریف قراردادهای Integration Event و building block رویداد عمومی. |
| `src/<Module>/Infrastructure/SqlServer` | نگاشت هر Entity در `Configurations`، مدل صرفاً SQL در `Models`، Query مستقیم در `<Feature>/Queries` و migration در context مالک. |
| `src/<Module>/Presentation/Http/<Feature>` | گروه `IHttpEndpoints` مستقیم زیر feature و Request/Response زیر `<Feature>/Models`. تنظیمات HTTP در `Http/Configurations/Options` قرار می‌گیرند. |

ماژول از مسئولیت تجاری، چرخهٔ عمر و مالکیت داده می‌آید. `Core` در schema مبدأ یک نام دیتابیس است و در ساختار کد محل لایه‌های مرکزی ماژول. Organization مالک دادهٔ سازمان و Identity مالک قواعد ورود، مجوز و نشست است. Catalog و Identity برای محدودهٔ سازمان همان `OrganizationId` تعریف‌شده در Framework را مصرف می‌کنند. API و قرارداد ماژول مالک مرز ارتباط بین ماژول‌هاست. DbContext و جزئیات EF در ماژول خودش باقی می‌ماند.

- **KISS و YAGNI.** فقط لایه یا abstraction دارای مسئولیت واقعی را بساز. اگر Query فقط خواندن و projection SQL است، یک handler در Infrastructure ماژول داده کافی است. `GetProductItemsByFilterQueryHandler` در `Infrastructure/SqlServer/Products/Queries` نمونهٔ موجود است.
- **DRY و SOLID.** یک قاعده یک مالک دارد. هر نوع مسئولیت روشن و هر رابط سطح مورد نیاز مصرف‌کننده را دارد. پیاده‌سازی‌های جایگزین رفتار قرارداد را حفظ می‌کنند. توسعهٔ رفتار در نقطهٔ طبیعی مدل یا قرارداد رخ می‌دهد. وابستگی فنی به سمت قرارداد مناسب جهت دارد.
- `Entity<TId>`، `AggregateRoot<TId>`، Domain Event، Repository و Unit of Work را جایی به کار ببر که هویت، invariant، تغییر وضعیت یا تراکنش نیازش را روشن می‌کند.

## نام فایل و نوع

هر نوع اصلی C#، از جمله exception و enum، فایل هم‌نام خودش را دارد. در `Domain`، `Application` و `Contract` ابتدا feature و بعد زیرپوشهٔ نقش را انتخاب کن. نام از عمل یا مفهوم دامنه می‌آید. مثال‌های Identity، Organization و Catalog مبنای کد جاری‌اند.

| نقش | نام نمونه |
| --- | --- |
| عمل نوشتن و هندلر | `SignInCommand.cs` و `SignInCommandHandler.cs`. در Blog آموزشی `UpdatePostCommand.cs` و `UpdatePostCommandHandler.cs` |
| عملیات خواندن | `GetOrganizationQuery.cs` و `GetOrganizationQueryHandler.cs` برای مفرد، `GetOrganizationsQuery.cs` و `GetOrganizationsQueryHandler.cs` برای فهرست |
| جست‌وجو و صفحه‌بندی | `GetProductItemsByFilterQuery.cs` و `GetProductItemsByFilterQueryHandler.cs` |
| مدل HTTP | `<Verb><AggregateSingular>Request` مانند `GetProductRequest`، `CreateProductRequest`، `UpdateProductRequest` و `RemoveProductRequest`. پاسخ شکل داده را بیان می‌کند، مانند `ProductItemResponse`، `ProductSummaryResponse` یا `ProductResponse`. |
| عملیات گروهی | الگوی Octopus `CreateBatchOfProductsCommand` و `CreateBatchOfProductsRequest`. هر عضو batch می‌تواند `CreateProductRequest` باشد. |
| مدل یا مقدار دامنه | `Organization`، `OrganizationId`، `OrganizationCode`، `ProductStatus` و `PriceType` |
| رویداد و هندلر | `PostCreated`، `PostCreatedIntegrationEvent` و `StagePostCreatedHandler` در نمونهٔ Blog |

Entity از مفهوم دامنه نام می‌گیرد، مثل `Organization` یا `Product`. از نقش داخلی SQL در نام مدل دامنه استفاده نکن. پروژه‌ها نام لایه دارند، مثل `Domain`، `Contract`، `Application`، `Http` و `SqlServer`. اسمبلی مالکیت ماژول را نشان می‌دهد. نام فایل‌های feature و UI با `kebab-case` و نام کامپوننت با `PascalCase` است. برای نوع‌هایی مثل enum، exception و Value Object هم همان قاعدهٔ فایل هم‌نام را اعمال کن.

## Typed ID و Value Object

- برای هر هویت دامنه نوع مستقل بساز، مثل `OrganizationId`، `ProductId` یا `UserId`. همان نوع را در Entity، Command، Query، Handler، رابط Store و رویداد داخلی حمل کن. برای هر ID فقط یک تعریف در `framework/Core/Domain/ValueObjects` نگه دار. Value Object اختصاصی مثل `ProductCode` در `Catalog/Core/Domain/Products/ValueObjects` قرار می‌گیرد.
- نمایش سادهٔ شناسه را در مرز مسیر HTTP، JSON، JWT و ستون SQL parse یا serialize کن. نوع پایه را طبق قرارداد موجود انتخاب کن. حواست به `default`، مقدار تهی و GUID خالی در ورودی باشد. این تغییر نباید قالب عمومی شناسه یا نوع ستون موجود را خودبه‌خود عوض کند.
- Value Object مفهومی معتبر، تغییرناپذیر و با برابری بر اساس مقدار است. نوع مقدار را با `IValueObject<TValue>` بیان کن، مانند `IValueObject<Guid>` برای `ProductId` و `IValueObject<string>` برای `ProductCode`. ساخت آن قواعد تجاری را اجرا می‌کند. کد تجاری مستقل از شناسه است. `OrganizationCode` و `ProductCode` نمونه‌های واقعی‌اند.
- وقتی قیمت قواعد خودش را دارد، `Price` را با مبلغ `decimal` و در صورت نیاز با ارز مدل کن. قاعدهٔ صفر، مقدار منفی، گردکردن و دقت را از رفتار تجاری استخراج کن. یک رکورد قیمت با شناسه، وضعیت و بازهٔ اعتبار می‌تواند Entity باشد و مبلغ آن Value Object باشد.
- در EF نوع و دقت ستون، nullable بودن، کلید و schema واقعی را نگه دار. round trip مقدار و دادهٔ موجود را با SQL آزمایشی بررسی کن.

### خطای نوع‌دار هنگام ساخت

برای invariantهای ساخت Value Object از الگوی Octopus در `framework/Core/Domain/Exceptions` استفاده کن. `InvalidArgumentToCreateValueObjectException<ProductId, Guid>` نوع شناسه و نوع ورودی نامعتبر را مشخص می‌کند. `ValueObjectLengthExceededException<ProductCode>` طول دریافت‌شده و حد مجاز را به‌شکل property تایپ‌شده دارد. exception دامنه زیر `OwlDomainException` کد ثابت دارد و دادهٔ داخلی فقط به لایهٔ لازم داده می‌شود. رفتار HTTP در [مرجع HTTP](http-and-client.md) آمده است.

## enum و انتقال وضعیت

برای `Status` و `Type` با مجموعهٔ بسته enum دامنه بساز. اعضا `PascalCase` و معنادار باشند. `ProductStatus`، `ProductType`، `PriceType` و `ProductPriceStatus.NeedsReview` نمونه‌اند. `ProductStatus` و `ProductType` در `Catalog/Core/Domain/Products/Enums` هستند. مصرف این نوع‌ها توسط DTO دلیل انتقالشان به Framework نیست. enum تنها وقتی در Framework تعریف می‌شود که معنا و مقادیرش در چند ماژول واقعاً مشترک باشد. نام و مجموعهٔ مقادیر را با SQL و داده‌های فعلی تطبیق بده. نمایش ذخیره‌شده یا wire را در mapper نگه دار، مانند `needs_review` برای `NeedsReview` در `SqlEnumConverter<TEnum>`. برای قیدهای بسته و دادهٔ باز مثل MIME، نوع متناسب با قرارداد را انتخاب کن.

فرایند روی enum تصمیم می‌گیرد و Aggregate انتقال‌های معتبر را با عملیات نام‌دار اعمال می‌کند. در مثال سفارش، `Order.Approve()` انتقال `Submitted → Approved` را انجام می‌دهد و سفارش `Draft` با نتیجهٔ مشخص رد می‌شود. هر حالت تعریف‌شده، انتقال مجاز و رد معنادار به ماتریس تست برسد.

## نگاشت EF و ثبت لایه‌ها

برای هر Entity، نگاشت Fluent را در فایل `<Entity>Configuration.cs` که `IEntityTypeConfiguration<T>` را پیاده می‌کند، زیر `Infrastructure/SqlServer/Configurations` بنویس. نام و نوع ستون‌ها، nullable، precision، schema، کلید، رابطه و converter را آنجا حفظ کن. DbContext تنظیمات سراسری و اعمال Configurationها را بر عهده دارد. `[Column]` و سایر annotationهای نگاشت EF در مدل جای ندارند.

هر لایهٔ اجرایی ثبت‌های DI را در `ServiceCollectionExtensions.cs` ریشهٔ خودش صادر می‌کند. نمونهٔ Catalog، `AddCatalogHttpServices()`، گروه‌های `IHttpEndpoints` را ثبت می‌کند. Host ثبت‌ها را ترکیب می‌کند و گروه‌های ثبت‌شده را یک بار با `app.MapGroup("/api/v1").MapModuleEndpoints()` وصل می‌کند. برای جابه‌جایی فایل‌ها و تعریف نوع جدید از [تست ساختار](verification.md) برای اثبات مرزها استفاده کن.

## رویداد و ذخیره‌سازی

Domain Event داخلی از تغییر معتبر Aggregate می‌آید. قرارداد Integration Event در `framework/Core/Contract/Events` تعریف می‌شود. هندلر مصرف در `Core/Application/IntegrationEvents/<Feature>` ماژول مصرف‌کننده و Domain Event در `Core/Domain/<Feature>/Events` ماژول مالک قرار می‌گیرند. اگر تحویل قابل‌تکرار لازم است، تغییر داده و ثبت پیام Outbox را در یک commit انجام بده. Worker بعد از commit تحویل می‌دهد. پایداری `EventId`، کنترل مصرف دوباره، rollback و retry قابل بررسی باشند. نام رویداد از نسخهٔ مسیر HTTP تأثیر نمی‌گیرد. تغییر نام پیام ذخیره‌شده، شناسه و داده و وضعیت تحویل را حفظ کند.

منابع Owl در checkout فعال شامل `docs/architecture.md`، `src/Organization/Core`، `src/Catalog/Infrastructure/SqlServer/Products/Queries` و `framework/Infrastructure/SqlServer` هستند.
