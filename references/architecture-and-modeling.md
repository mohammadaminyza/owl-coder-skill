# معماری، نام‌گذاری و مدل‌سازی Owl

## Repository and Unit of Work

برای Aggregate از `IRepository<TAggregate, TId, TScope>` جاری Owl استفاده کن. این قرارداد از `IUnitOfWork` ارث می‌برد. رابط ماژول در Domain Services همان قرارداد را به کار می‌گیرد و فقط عملیات دامنه‌ای لازم را اضافه می‌کند. قرارداد دوم برای write و تکرار Add/Get سطح API را بی‌دلیل بزرگ می‌کنند.

خواندن و نوشتن سادهٔ Aggregate را با Repository، predicate و projection موجود انجام بده. Data Service زمانی مسئولیت دارد که join، aggregation، projection چندمنبعی یا query تخصصی در قرارداد generic جا نمی‌گیرد. همهٔ هندلرهای Command و Query در Core/Application ماژول قرار می‌گیرند. Use Case و Application Service حتی برای یک projection ساده هرگز DbContext، DbSet، IQueryable، EF یا SQL را مستقیم مصرف نمی‌کنند. قرارداد خواندن تخصصی را در Core/Contract و پیاده‌سازی آن را زیر Infrastructure/SqlServer در همان feature قرار بده. این مرز را برای همهٔ کلاس‌های پیاده‌کنندهٔ رابط‌های هندلر، مستقل از نام فایل، با آزمون معماری کنترل کن. از کلاس‌های Access برای پاس‌دادن فراخوانی، بررسی تکراری دسترسی یا پوشاندن Repository پرهیز کن.

در Owl در مرز ورودی HTTP ابتدا فاصله‌های ابتدا و انتهای مقادیر متنی را با Trim حذف کن و ارقام فارسی و عربی را به ASCII تبدیل کن. Middleware فقط ترتیب اجرا را مدیریت کند. قواعد یکدست‌سازی متن را در یک محل نگه دار و فاصله‌های میانی را حفظ کن. مسیر را پیش از تطبیق قیدهای مسیریابی و مقدارهای Query، فرم و JSON را قبل از binding یکدست کن. نام فیلد، رمز، توکن، امضا، کلید دسترسی و محتوای فایل را عوض نکن. منطق تبدیل را در Value Object، Entity و Use Case تکرار نکن. قواعد اعتبارسنجی کسب‌وکار در دامنه می‌مانند. در Owl برای مفاهیم دامنه مثل نام و نام خانوادگی از Value Object استفاده کن. قاعده و حد طول هر مفهوم را یک بار در همان نوع تعریف کن. برای پیکربندی EF و مرزهای ورودی و آزمون از همان MaxLength بخوان. از عدد ثابت در Aggregate و helper عمومی با طول و نام فیلد به‌عنوان ورودی پرهیز کن. با درخواست دارای ارقام ترکیبی، مقادیر تکراری، JSON تو‌در‌تو و فایل، رفتار واقعی را آزمایش کن.

در Owl مسیر هر Use Case را مستقیم نگه دار. هندلر Aggregate را می‌سازد یا در محدودهٔ مالک می‌خواند، رفتار دامنه را صدا می‌زند، تغییر را با InsertAsync، UpdateAsync یا DeleteAsync روی Repository ثبت می‌کند و سپس CommitAsync را از همان Repository که از IUnitOfWork ارث می‌برد فراخوانی می‌کند. در یک واحد کار مشترک پس از همهٔ تغییرات یک بار commit کن. برای خواندن، رد اعتبارسنجی یا بازگشت بدون تغییر commit نکن. Repository به‌صورت پنهانی ذخیره نمی‌کند و callbackهایی مانند afterSave، validate و change از هندلر نمی‌گیرد. گام بعدی مثل ارسال فایل را به ترتیب روشن در هندلر بنویس. کلاس پایهٔ Repository در EF از SqlUnitOfWork ارث می‌برد. برای عملیات اتمیک و هم‌زمانی، مرز تراکنش را در زیرساخت واحد کار نگه دار. Repository و IUnitOfWork متدی برای اجرای callback تراکنش نمی‌گیرند. Add و Remove موازی با InsertAsync و DeleteAsync تعریف نکن. برای وجود رکورد از ExistsAsync با predicate قابل ترجمه به SQL و برای چند نتیجه از GetAllAsync<TResult> با شرط و projection استفاده کن. دامنهٔ سازمان در شرط حفظ شود. Data Service مخصوص خواندن‌های پیچیده است. نام یک Command، اسمبلی یا کلید متنی نباید تعیین کند کدام واحد کار اجرا می‌شود. برای ماژول فاقد رفتار اختصاصی کلاس واسط UnitOfWork نساز. retry و جزئیات EF در Infrastructure می‌مانند. با خواندن از scope مستقل، ماندگاری بعد از commit و rollback هنگام شکست را بررسی کن. از افزودن لایه و واسطی که فقط فراخوانی را عبور می‌دهد دوری کن.

در Owl برای نقض قاعده، Exception مشخص دامنه را با پیام خوانا و فقط پارامترهای معنادار پرتاب کن. ساختن شرط همیشه نادرست با `validation.Require(false, ...)` و برگرداندن خطای دستی در endpoint را حذف کن. Host پاسخ HTTP را می‌سازد و اطلاعات حساس را بازنمی‌گرداند. در ثبت HTTP نام ماژول را با nameof از فضای نام مالک بگیر و مسیر منتشرشده را ثابت نگه دار.

نام منطقهٔ جغرافیایی را به زبان محلی همان منطقه در دادهٔ مرجع ذخیره کن. زبان رابط کاربر نباید نام ذخیره‌شده را بازنویسی کند. در منطقهٔ چندزبانه، اولویت و رفتار نبود نام معتبر را مستند کن و شناسه و روابط قبلی را حفظ کن.

OwlBaseDbContext is the common runtime base. The Host OwlDatabaseContext is for the consolidated migration. Declare physical schema and collation in the Fluent mappings. Keep reusable stateless domain functions in Utilities and typed domain values in ValueObjects. Define Owl access claims with the shared AccessClaim enum and stable codes. Keep roles and assignments in persistence. Drive UI visibility from effective permissions for the active organization and applicable scope, with authorization enforced at the server.

نام فیلد یا ورودی خطا را از عضو واقعی با `nameof` بگیر، مانند `nameof(command.Actor)`. نام claim و قرارداد منتشرشده معنای مستقل و پایدار دارند.

سقف صرفاً فیزیکی متن مانند طول ستون در Fluent Mapping تعریف می‌شود. وقتی طول یا محتوای دلیل تغییر، یادداشت یا مقصد قاعدهٔ تجاری دارد، مرجع یکتای آن Value Object یا نوع واقعاً مالک متن است. Aggregate الزامی‌بودن متن در حالت مشخص و ارتباط آن با سایر فیلدها را می‌سنجد.

Keep each feature’s endpoint, HTTP request and response types, and workers within its owning module. The Host registers modules at the composition root. Use module contracts for cross-module reads. Reuse the shared pagination default and the SQL client default. Name security time limits after the credential they govern, including the temporary tenant-validation token while signing in. Put business effects in named domain operations or event handlers and keep them out of SQL triggers.

## ساختار و مالکیت

Enterprise مالک Aggregate نشانی، ثبت، ویرایش، جست‌وجو و مجوز مستقل نشانی است. Geography مرجع سلسله‌مراتب کشور، استان، شهرستان و سکونتگاه است. Warehouse نشانی را با `AddressId` ارجاع می‌دهد و قواعد پذیرش نشانی برای انبار را در مرز خودش نگه می‌دارد. نام یا claim انبار در Handler ثبت نشانی Enterprise جایی ندارد. Catalog مالک مشخصات محصول و بسته‌بندی است. مضرب فروش یک سیاست مستقل ماژول فروش است که محصول را با شناسه ارجاع می‌دهد.

| محل | مسئولیت |
| --- | --- |
| `src/Host` | Composition root، پیکربندی، کشف endpoint و اجرای ClientApp |
| `src/<Module>/Core/Domain/<Feature>` | Aggregate و Entity در `Entities`، enum اختصاصی در `Enums` و Value Object اختصاصی در `ValueObjects`. `Events`، `Exceptions`، `Models`، `Rules`، `Specifications` و `Services` را بر اساس نقش واقعی اضافه کن. |
| `src/<Module>/Core/Application/<Feature>` | handler در `Commands`، `Queries` یا `Events` و پیاده‌سازی سرویس در `Services`. تنظیمات سطح لایه در `Application/Configurations` و مصرف رویداد عمومی در `Application/IntegrationEvents/<Feature>` قرار می‌گیرد. |
| `src/<Module>/Core/Contract/<Feature>` | فرمان و Query در `Commands` و `Queries`، مدل قرارداد در `Models` و رابط سرویس در `Services`. |
| `framework/Core/Domain/ValueObjects` | همهٔ Typed IDها، هرکدام یک فایل و یک تعریف در namespace `Owl.Framework.Core.Domain.ValueObjects`. |
| `framework/Core/Domain/Enums` | enum با معنای مشترک واقعی میان ماژول‌ها. |
| `framework/Core/Contract/Events` | تعریف قراردادهای Integration Event و building block رویداد عمومی. |
| `src/<Module>/Infrastructure/SqlServer` | Keep EF mappings, SQL repositories and specialized read implementations in their owning feature. Put SQL projections under <Feature>/Models. The deployment migration lives in Host. |
| `src/<Module>/Presentation/Http/<Feature>` | گروه `IHttpEndpoints` مستقیم زیر feature و Request/Response زیر `<Feature>/Models`. تنظیمات HTTP در `Http/Configurations/Options` قرار می‌گیرند. |

ماژول از مسئولیت تجاری، چرخهٔ عمر و مالکیت داده می‌آید. `Core` در schema مبدأ یک نام دیتابیس است و در ساختار کد محل لایه‌های مرکزی ماژول. Enterprise مالک دادهٔ سازمان و Identity مالک قواعد ورود، مجوز و نشست است. Catalog و Identity برای محدودهٔ سازمان همان `OrganizationId` تعریف‌شده در Framework را مصرف می‌کنند. API و قرارداد ماژول مالک مرز ارتباط بین ماژول‌هاست. DbContext و جزئیات EF در ماژول خودش باقی می‌ماند.

- **KISS و YAGNI.** فقط لایه یا abstraction دارای مسئولیت واقعی را بساز. برای نمونه، `GetProductItemsByFilterQueryHandler` قرارداد `IProductDataService` را مصرف می‌کند. کنترل‌های الزامی وجود و تعلق رکورد را در Rule نام‌دار متناسب با دامنه و با Repository تایپ‌شده اعتبارسنجی کن. مجوز دسترسی را مستقل نگه دار. مورد ناموجود و مورد خارج از سازمان باید پاسخ یکسانی بدهند. سابقهٔ خالی برای رکورد معتبر مجاز است.
- **DRY و SOLID.** یک قاعده یک مالک دارد. هر نوع مسئولیت روشن و هر رابط سطح مورد نیاز مصرف‌کننده را دارد. پیاده‌سازی‌های جایگزین رفتار قرارداد را حفظ می‌کنند. توسعهٔ رفتار در نقطهٔ طبیعی مدل یا قرارداد رخ می‌دهد. وابستگی فنی به سمت قرارداد مناسب جهت دارد.
- `Entity<TId>`، `AggregateRoot<TId>`، Domain Event، Repository و Unit of Work را جایی به کار ببر که هویت، invariant، تغییر وضعیت یا تراکنش نیازش را روشن می‌کند.

## نام فایل و نوع

هر نوع اصلی C#، از جمله exception و enum، فایل هم‌نام خودش را دارد. در `Domain`، `Application` و `Contract` ابتدا feature و بعد زیرپوشهٔ نقش را انتخاب کن. نام از عمل یا مفهوم دامنه می‌آید. مثال‌های Identity، Organization و Catalog مبنای کد جاری‌اند.

| نقش | نام نمونه |
| --- | --- |
| عمل نوشتن و هندلر | `SignInWithPasswordCommand.cs` و `SignInWithPasswordCommandHandler.cs`. در Blog آموزشی `UpdatePostCommand.cs` و `UpdatePostCommandHandler.cs` |
| عملیات خواندن | `GetOrganizationQuery.cs` و `GetOrganizationQueryHandler.cs` برای مفرد، `GetOrganizationsQuery.cs` و `GetOrganizationsQueryHandler.cs` برای فهرست |
| جست‌وجو و صفحه‌بندی | `GetProductItemsByFilterQuery.cs` و `GetProductItemsByFilterQueryHandler.cs` |
| مدل HTTP | `<Verb><AggregateSingular>Request` مانند `GetProductRequest`، `CreateProductRequest`، `UpdateProductRequest` و `RemoveProductRequest`. پاسخ شکل داده را بیان می‌کند، مانند `ProductItemResponse`، `ProductSummaryResponse` یا `ProductResponse`. |
| عملیات گروهی | الگوی Octopus `CreateBatchOfProductsCommand` و `CreateBatchOfProductsRequest`. هر عضو batch می‌تواند `CreateProductRequest` باشد. |
| مدل یا مقدار دامنه | `Organization`، `OrganizationId`، `OrganizationCode`، `ProductStatus` و `PriceType` |
| مدل خواندن در قرارداد | `ProductItemModel.cs` در `Core/Contract/Products/Models`. در Domain و Contract از نام مفهوم یا نقشی مثل `ProductItemModel` استفاده کن و پسوندهای `Dto` و `DTO` را کنار بگذار. `Model` وقتی مناسب است که نقش مدل را روشن‌تر کند. |
| رویداد و هندلر | `PostCreated`، `PostCreatedIntegrationEvent` و `StagePostCreatedHandler` در نمونهٔ Blog |

Entity از مفهوم دامنه نام می‌گیرد، مثل `Organization` یا `Product`. از نقش داخلی SQL در نام مدل دامنه استفاده نکن. پروژه‌ها نام لایه دارند، مثل `Domain`، `Contract`، `Application`، `Http` و `SqlServer`. اسمبلی مالکیت ماژول را نشان می‌دهد. نام فایل‌های feature و UI با `kebab-case` و نام کامپوننت با `PascalCase` است. برای نوع‌هایی مثل enum، exception و Value Object هم همان قاعدهٔ فایل هم‌نام را اعمال کن.

## Typed ID و Value Object

- برای هر هویت دامنه نوع مستقل بساز، مثل `OrganizationId`، `ProductId` یا `UserId`. همان نوع را در Entity، Command، Query، Handler، رابط Store و رویداد داخلی حمل کن. برای هر ID فقط یک تعریف در `framework/Core/Domain/ValueObjects` نگه دار. Value Object اختصاصی مثل `ProductCode` در `Catalog/Core/Domain/Products/ValueObjects` قرار می‌گیرد.
- نمایش سادهٔ شناسه را در مرز مسیر HTTP، JSON، JWT و ستون SQL parse یا serialize کن. نوع پایه را طبق قرارداد موجود انتخاب کن. حواست به `default`، مقدار تهی و GUID خالی در ورودی باشد. این تغییر نباید قالب عمومی شناسه یا نوع ستون موجود را خودبه‌خود عوض کند.
- Value Object مفهومی معتبر، تغییرناپذیر و با برابری بر اساس مقدار است. نوع مقدار را با `IValueObject<TValue>` بیان کن، مانند `IValueObject<Guid>` برای `ProductId` و `IValueObject<string>` برای `ProductCode`. ساخت آن قواعد تجاری را اجرا می‌کند. کد تجاری مستقل از شناسه است. `OrganizationCode` و `ProductCode` نمونه‌های واقعی‌اند.
- وقتی قیمت قواعد خودش را دارد، `Price` را با مبلغ `decimal` و در صورت نیاز با ارز مدل کن. قاعدهٔ صفر، مقدار منفی، گردکردن و دقت را از رفتار تجاری استخراج کن. یک رکورد قیمت با شناسه، وضعیت و بازهٔ اعتبار می‌تواند Entity باشد و مبلغ آن Value Object باشد.
- در EF نوع و دقت ستون، nullable بودن، کلید و schema واقعی را نگه دار. round trip مقدار و دادهٔ موجود را با SQL آزمایشی بررسی کن.

### nullability و مالکیت اعتبارسنجی

- شناسه، مقدار و enum معتبر را یک بار در Value Object یا هنگام ساخت ورودی تایپ‌شده بررسی کن. Aggregate رابطهٔ تاریخ شروع و پایان، تعلق به سازمان، تکراری‌بودن ردیف، وضعیت مجاز و اثر تغییر را بررسی می‌کند. بررسی مجدد تمام فیلدهای VO و زنجیرهٔ guardهای مشابه را جایگزین مدل دامنه نکن. مسیرهای `default` برای Value Type را در مرزی که واقعاً ممکن است وارد شوند پوشش بده.
- برای هر nullable، حالت معتبر خالی‌بودن را نام ببر. اگر ایجاد رکورد همیشه زمان، کاربر یا شمارهٔ ثبت دارد، `CreatedAt`، `CreatedBy` یا شماره را از مسیر عادی مقداردهی و در مدل و SQL اجباری کن. شمارهٔ پیش‌نویس می‌تواند طبق قاعدهٔ دامنه خالی باشد. CreatedAt و CreatedBy در مدل، قرارداد و SQL اجباری‌اند. کاستی دادهٔ قبلی را پیش از مهاجرت با اصلاح دستی و مستند برطرف کن. مقدار ساختگی در برنامه یا migration نگذار.
- Use Case برای تصمیم چندموجودیتی دادهٔ لازم را می‌گیرد و نتیجه یا استثنای دقیق را منتقل می‌کند. قواعد طول، مقدار، enum و تبدیل تاریخ را بین Request، Aggregate و دیتابیس چند بار دست‌نویس نکن.

### خطای نوع‌دار هنگام ساخت

برای خطاهایی مثل کد سازمان تکراری، نام کاربری اشغال‌شده و استفادهٔ دوباره از درخواست، Exception مستقل تعریف کن. تشخیص نوع خطا با خود نوع است. وقتی پیام به دادهٔ زمینه‌ای نیاز ندارد، سازندهٔ concrete پارامتری نمی‌گیرد و فراخواننده دلیل قراردادی مانند request_already_used پاس نمی‌دهد. Currency فیلد نوع‌دار و اجباری سازمان است و در ثبت و تنظیمات سازمان تعیین می‌شود.

برای invariantهای ساخت Value Object از الگوی Octopus در `framework/Core/Domain/Exceptions` استفاده کن. `InvalidArgumentToCreateValueObjectException<ProductId, Guid>` نوع شناسه و نوع ورودی نامعتبر را مشخص می‌کند. `ValueObjectLengthExceededException<ProductCode>` طول دریافت‌شده و حد مجاز را به‌شکل property تایپ‌شده دارد. برای Exception دامنه از قالب ثابت و خوانا، مانند `Customer not found, customerId: '{customerId}'`، و آرگومان تایپ‌شدهٔ جدا استفاده کن. هر placeholder یک نام معنادار دارد و به آرگومان متناظر متصل است. رشتهٔ نقطه‌دار یا پیام ازپیش ترکیب‌شده به کلاس پایه نده. رفتار HTTP در [مرجع HTTP](http-and-client.md) آمده است.

## enum و انتقال وضعیت

برای `Status` و `Type` با مجموعهٔ بسته enum دامنه بساز. اعضا `PascalCase` و معنادار باشند. `ProductStatus`، `ProductType`، `PriceType` و `ProductPriceStatus.NeedsReview` نمونه‌اند. `ProductStatus` و `ProductType` در `Catalog/Core/Domain/Products/Enums` هستند. مصرف این نوع‌ها توسط مدل قرارداد دلیل انتقالشان به Framework نیست. enum تنها وقتی در Framework تعریف می‌شود که معنا و مقادیرش در چند ماژول واقعاً مشترک باشد. نام و مجموعهٔ مقادیر را با SQL و داده‌های فعلی تطبیق بده. نمایش ذخیره‌شده یا wire را در mapper نگه دار، مانند `needs_review` برای `NeedsReview` در `SqlEnumConverter<TEnum>`. برای قیدهای بسته و دادهٔ باز مثل MIME، نوع متناسب با قرارداد را انتخاب کن.

Aggregate انتقال معتبر را با عملیات نام‌دار اعمال می‌کند. مسیر کارتابل و ترتیب تأییدکننده در تنظیمات Workflow هر سازمان تعریف می‌شود. حالت ذاتی Aggregate مانند پیش‌نویس، ثبت قطعی یا عملیات انجام‌شده همچنان قاعدهٔ دامنه دارد. [مرجع گردش کار](domain-boundaries-and-workflows.md)

## نگاشت EF و ثبت لایه‌ها

برای هر Entity، نگاشت Fluent را در فایل `<Entity>Configuration.cs` که `IEntityTypeConfiguration<T>` را پیاده می‌کند، زیر `Infrastructure/SqlServer/<Feature>` بنویس. نام و نوع ستون‌ها، nullable، precision، schema، کلید، رابطه و converter را آنجا حفظ کن. DbContext تنظیمات سراسری و اعمال Configurationها را بر عهده دارد. `[Column]` و سایر annotationهای نگاشت EF در مدل جای ندارند.

هر لایهٔ اجرایی ثبت‌های DI را در `ServiceCollectionExtensions.cs` ریشهٔ خودش صادر می‌کند. نمونهٔ Catalog، `AddCatalogHttpServices()`، گروه‌های `IHttpEndpoints` را ثبت می‌کند. Host ثبت‌ها را ترکیب می‌کند و گروه‌های ثبت‌شده را یک بار با `app.MapGroup("/api/v1").MapModuleEndpoints()` وصل می‌کند. برای جابه‌جایی فایل‌ها و تعریف نوع جدید از [تست ساختار](verification.md) برای اثبات مرزها استفاده کن.

## رویداد و ذخیره‌سازی

For Owl integration events, use the stable concrete event type and persist the event ID and delivery status. Keep event version fields out of the payload and Outbox. Record policy revisions as business data on workflow documents. OrganizationId determines the tenant configuration scope. Preserve the business operations and invariants from the module process reference while making supported policy choices configurable.

Domain Event داخلی از تغییر معتبر Aggregate می‌آید. قرارداد Integration Event در `framework/Core/Contract/Events` تعریف می‌شود. هندلر مصرف در `Core/Application/IntegrationEvents/<Feature>` ماژول مصرف‌کننده و Domain Event در `Core/Domain/<Feature>/Events` ماژول مالک قرار می‌گیرند. اگر تحویل قابل‌تکرار لازم است، تغییر داده و ثبت پیام Outbox را در یک commit انجام بده. Worker بعد از commit تحویل می‌دهد. پایداری `EventId`، کنترل مصرف دوباره، rollback و retry قابل بررسی باشند. نام رویداد از نسخهٔ مسیر HTTP تأثیر نمی‌گیرد. تغییر نام پیام ذخیره‌شده، شناسه و داده و وضعیت تحویل را حفظ کند. رویداد انتقال مأموریت یا سایر تغییرات Aggregate یک Domain Event است. جدول جداگانهٔ رویداد هر قابلیت و `EventNumber` ساختگی را از روی نام رویداد اضافه نکن. تاریخچهٔ کسب‌وکار فقط وقتی مدل ذخیرهٔ مستقل می‌گیرد که کاربر آن را به‌عنوان دادهٔ خواندنی لازم دارد. [مرجع داده](database-and-file-migration.md)

منابع Owl در checkout فعال شامل `docs/architecture.md`، `src/Enterprise/Core`، `src/Catalog/Core/Application/Products/Queries` و `framework/Infrastructure/SqlServer` هستند.

## ERP Code First

شِمای ERP متعلق به Owl از مدل Domain، نگاشت Fluent و migrationهای Host ساخته می‌شود. برای مالکیت مراکز، انبار و عملیات توزیع به [مرزبندی ERP](domain-boundaries-and-workflows.md) و برای baseline، ارتقا و تطبیق داده به [مرجع داده و مهاجرت](database-and-file-migration.md) رجوع کن.

Use explicit Identity account-to-organization membership rows for the Owl ERP company selector and session validation. The account is independent from an organization. The membership key combines UserId and OrganizationId, and the organization is a typed reference into Enterprise. Deleting a membership invalidates access to that organization.

In Owl, use singular module names and plural aggregate feature folders. Register typed options in the owning layer and each typed-ID converter once in EF conventions. Put business invariants in value objects and aggregate methods, and keep SQL constraints for data integrity and owned relationships. Reference other aggregates by typed IDs. Domain exceptions carry a meaningful message and typed context, with any stable HTTP problem code mapped at the presentation boundary. Keep atomic claims, roles containing claims, and direct user grants as the access model.

For Owl ERP, keep customer-data extraction, reconciliation, synchronization scripts, and operational datasets in the separate sod-sync repository. Owl owns domain models, Fluent EF mappings, and code-first schema migrations.

در Owl داده‌های مرجع مانند تقسیمات کشوری را با شناسهٔ پایدار و نام محلی در راه‌اندازی سیستم تأمین کن. داده‌های وابسته به سازمان مانند نقش‌ها را در محدودهٔ همان سازمان با امکان اجرای دوباره، بدون بازنویسی دادهٔ موجود بساز. حساب مدیر اولیه فقط با فعال‌سازی صریح، اطلاعات پیکربندی و رمز دریافتی از مخزن اسرار در نصب خالی ایجاد شود. اجرای دوباره نباید رمز یا دسترسی قبلی را تغییر دهد. نرخ ارز مشترک در Enterprise نگهداری می‌شود و شناسهٔ سازمان ندارد.

در Owl هر Use Case را در هندلر مستقیم ICommandHandler بنویس. Repository را با نام camelCase برگرفته از نوع آن، مانند IAssetRepository assetRepository، در سازنده بگیر. پس از رفتار دامنه، تغییر را با همان مخزن ثبت و CommitAsync را روی آن فراخوانی کن. کلاس پایه برای هندلر، پراپرتی تکراری Repository یا UnitOfWork و انتخاب مخزن بر اساس نام فرمان اضافه نکن. این قاعده در همهٔ ماژول‌های Owl یکسان است. تراکنش مشترک و rollback را در زیرساخت SQL با تست چندمخزنی و تست شکست میان مراحل حفظ کن.

## تاریخچهٔ وضعیت و ترتیب روابط در Owl

برای نمایش تاریخچه، از رویداد واقعی عملیات استفاده کن. هر رویداد مربوط به وضعیت، وضعیت قبلی و بعدی، شناسهٔ مالک، سازمان، زمان و کاربر را در قرارداد مشترک مشخص می‌کند. در Owl قرارداد `IStateEvent<TAggregate>` و ذخیره‌سازی `EventItem<TContext>` برای همین کار است. نگاشت‌ها و ثبت هندلر را در ماژول مالک نگه دار. ثبت رویداد و ذخیرهٔ تغییر باید اتمی باشند. برای ماژول جدید به تایپ مشترک ستون اختصاصی، شاخهٔ شرطی یا وابستگی به انواع آن ماژول اضافه نکن. نام رویداد ذخیره‌شده را برای تفسیر وضعیت تجزیه نکن.

جریان هر رکورد را با سازمان، نوع و شناسهٔ مالک و به ترتیب ثبت بخوان. رکورد اولیه، تکرار عملیات، تراکنش ناموفق، کاربر نامعلوم و دادهٔ قدیمی را پوشش بده. منشأ اطلاعات استنباط‌شده از نسخه‌های قبلی را در نمایش روشن کن. Outbox مسئول تحویل پیام است. `rowversion` به کنترل هم‌زمانی یک ردیف کمک می‌کند. برای حل تعارض ابتدا پیامد تغییر هم‌زمان را بسنج. رفت و برگشت به وضعیت اولیه و نبود رویداد اضافی پس از رد نویسندهٔ قدیمی را تست کن.

سابقهٔ ممیزی هر قابلیت را در زیرساخت SQL همان ماژول از رویدادهای دامنه در تراکنش مشترک ثبت کن. برای ممیزی ساده فهرست StatusChanges در Aggregate نساز. اگر سابقه بخشی از تصمیم تجاری است، مدل تخصصی همان قابلیت را نگه دار. یک جدول سراسری برای همهٔ ماژول‌ها نساز. سابقه را فقط یک بار در ماژول مالک ثبت کن. Event Sourcing فقط برای مدلی است که بتوان آن را از روی رویدادها بازسازی کرد.

## الگوی مدل و اعتبارسنجی ERP در Owl

- پیش از پیاده‌سازی، الزام هر فیلد را برای نوع، مرحلهٔ عملیات و وضعیت رکورد مشخص کن. nullable در SQL به‌تنهایی به معنی اختیاری بودن فیلد در همهٔ سناریوها نیست. قاعدهٔ معلوم را در دامنه و فرم متناظر اعمال کن. دربارهٔ سناریوهای نامشخص از کاربر بپرس. حالت‌های معتبر، نامعتبر، ویرایش و دادهٔ قبلی را تست کن.
- در کاتالوگ Owl، نوع Merchandise (محصول) به برند و دسته‌بندی اصلی نیاز دارد. برای ملزومات، مواد اولیه، مواد بسته‌بندی و اقلام فنی هر دو اختیاری هستند. تصویر برای همه اختیاری است. در صورت ارائهٔ شناسه، خالی نبودن، تعلق به سازمان و مجاز بودن مرجع را کنترل کن. فهرست غیرخالی تصاویر باید دقیقاً یک تصویر اصلی داشته باشد. مقدار پیش‌فرض ساختگی را جایگزین فیلد ضروری نکن.
- Aggregate در مسیر واقعی ساخت یا تغییر، Ruleها را با CheckRule یا CheckRuleAsync اجرا می‌کند. Ruleهای نیازمند استعلام، قرارداد مخزن یا سرویس دامنه و CancellationToken می‌گیرند و محدودهٔ سازمان را رعایت می‌کنند. در Application برای Rule مقدار bool محاسبه نکن و متد عمومی Ensure برای انتقال نتیجه نساز. شرط تجاری رد عملیات را در Rules قرار بده. شاخهٔ سادهٔ جریان اجرا و اعتبار درونی Value Object را جدا نگه دار.
- محدودیت نام، کد، توضیح و متن‌های مشابه را در Value Object مرتبط تعریف و اعمال کن. EF و فرم درخواست باید حد را از همان تعریف بگیرند. مقدار الزامی را در سازنده یا کارخانهٔ معتبر مقداردهی کن. از null!، دادهٔ صوری و تغییر nullable صرفاً برای ساکت‌کردن کامپایلر پرهیز کن.
- در مدل دامنه مثل نمونهٔ Catalog در Octopus از regionهای Properties و رفتارهای مرتبط استفاده کن. نام و توضیح کنار یکدیگر باشند، سپس جزئیات، اطلاعات ثبت و در پایان رابطه‌ها. برای رابطه‌های چندتایی از مدل روشن مانند ProductImageInfo و ProductCategoryInfo، فهرست خصوصی و نمای فقط خواندنی استفاده کن. برای فایل از FileId استفاده کن. مقدار IsPrimary روی ردیف رابطه قرار می‌گیرد. کلید اصلی را روی رکورد والد تکرار نکن. اعتبار انتخاب و یکتایی را در دامنه و SQL رعایت کن و در مایگریشن رفت و برگشت داده‌های موجود را حفظ کن.
- دستهٔ فرزند را با AddChild روی والد بساز. شناسهٔ والد و مجموعهٔ فرزندان کافی‌اند. شیء Parent را در فرزند ذخیره نکن. وجود والد، قابلیت پذیرش فرزند، فعال بودن زنجیره و چرخه را بررسی کن.
- هر رفتار موفق و معنادار Aggregate رویداد دقیق در زمان گذشته مانند ProductCreated، ProductUpdated یا BrandActivated دارد. برای درخواست بی‌اثر یا ردشده رویداد نساز. برای زمان فنی، خود دامنه DateTimeOffset.UtcNow را بخواند.

در کلاس‌های دامنهٔ Owl، رابطه‌ها را در انتهای بخش تعریف پراپرتی‌ها، پس از آخرین پراپرتی عادی و پیش از متدها قرار بده. فیلد پشتیبان هر رابطه و پراپرتی دسترسی همان رابطه را کنار هم نگه دار. این جابه‌جایی نباید ترتیب مقداردهی وابسته، نگاشت یا ساختار دیتابیس را تغییر دهد.

در دامنهٔ Owl هر تغییر وضعیت را با فعل مشخص همان عملیات بیان کن. برای نمونه از `Activate` و `Deactivate`، `Enable` و `Disable` یا `Submit`، `Approve` و `Reject` استفاده کن. متد عمومی یا داخلی مانند `SetActive(bool)`، `ChangeStatus(status)` یا `MoveTo(status)` برای تعیین دلخواه وضعیت نساز. انتخاب رفتار، اعتبار گذار و ثبت تاریخچه بر عهدهٔ دامنه است.

## مرز Application و Domain در Owl

- هندلر مجوز را بررسی می‌کند، داده و رابطه‌های لازم را از مخزن می‌خواند، رفتار دامنه را فراخوانی می‌کند و تغییرات را ذخیره و Commit می‌کند. تعیین دسترسی و هماهنگی بین ماژول‌ها را در همین لایه نگه دار.
- در Application با شرط روی IsActive، Enabled یا Status و معادل‌های آن‌ها رفتار کسب‌وکار را انتخاب نکن. برای عملیات مستقل فرمان‌های مشخص بفرست. اگر API قدیمی فلگ می‌گیرد، در مرز HTTP آن را به فرمان مشخص ترجمه کن. در ویرایش چندفیلدی، مقدار اختیاری را به رفتار ویرایش Aggregate بده تا خود دامنه دربارهٔ تغییر، حفظ مقدار قبلی یا رد درخواست تصمیم بگیرد. حالت خالی با غیرفعال‌کردن متفاوت است.
- پیمایش والد و فرزند، اعمال آبشاری، کنترل سقف‌ها و محاسبات تجاری در Aggregate یا سرویس دامنهٔ همان قابلیت قرار می‌گیرند. مخزن رابطه‌ها را بارگذاری می‌کند. هندلر درخت یا قواعد وضعیت را بازسازی نمی‌کند.
- در ساخت و تغییر Aggregate یا Entity، زمان ثبت یا ساعت را از بیرون نگیر. دامنه هنگام انجام عملیات زمان را یک بار می‌خواند و برای وضعیت، تاریخچه و رویداد همان تغییر به کار می‌برد. تاریخ مؤثر ورودی کسب‌وکار و زمان پرس‌وجوی دسترسی را جدا در نظر بگیر.
- رویداد دامنه یک واقعیت رخ‌داده مثل InvoiceCreated است. آن را به صورت record تغییرناپذیر با قرارداد IDomainEvent در پوشهٔ Events دامنهٔ مالک تعریف کن. تنها Aggregate پس از موفقیت رفتار با Apply آن را ثبت می‌کند. Unit of Work با GetEvents و ClearEvents چرخهٔ ارسال را مدیریت می‌کند. لیست محلی _events، ساخت یا ارسال دستی رویداد دامنه در Application و نگاشت آن به جدول مجاز نیست. دادهٔ تاریخی ماندگار با مدل اختصاصی همان قابلیت و قرارداد یکپارچه‌سازی با پیام مستقل تعریف می‌شوند.
- در بازبینی، درخواست تکراری، ویرایش با فیلد حذف‌شده، رد تغییر بدون اثر جانبی، زمان مشترک، شاخه‌های درخت و ثبت دقیقاً یک رویداد برای هر رخداد را با تست بررسی کن.

- در Owl نام هر رویداد باید نتیجهٔ مشخص عمل را برساند. Updated را برای ویرایش مشخصات نگه دار. تغییر وضعیت، ارتباط، انتخاب تصویر اصلی و تصمیم تأیید یا رد، هرکدام فعل گذشتهٔ جدا دارند. به رویداد دامنه EventId اضافه نکن. ابتدا تغییر را اعمال و خروجی را در متغیر محلی ذخیره کن و سپس رویداد را با مقادیر آماده بساز.
- در Catalog قیمت کالا یا ProductPrice یک Entity در Product است. تغییر قیمت و انتشار رویداد از Product انجام می‌شود. برای شناسه‌ها و قیمت‌ها در همان قابلیت Products پوشه و کد نگه دار. مجوزها را در قابلیت مالک و الگوهای کد کالا و انبار را به‌ترتیب در ProductCodeFormats و WarehouseCodeFormats قرار بده. نام دستور هدف کاربر را بیان کند.
- مقایسهٔ نسخه و یکتایی را در Rule دامنه انجام بده. ناسازگاری نسخه را با استثنای اختصاصی و پاسخ ۴۰۹ گزارش کن. برای متن و طول مجاز از Value Object استفاده کن. پاک‌سازی فاصله‌ها و ارقام در ورودی HTTP انجام می‌شود. سازنده باید مقداردهی معتبر انجام دهد و به MemberNotNull یا مقدار تهی اجباری وابسته نباشد.
- در رابطهٔ فرزند، شناسهٔ سازمان را وقتی از والد قابل استنتاج است تکرار نکن. در پیوند دو موجودیت مستقل، اگر تضمین یکسان بودن سازمان به کلید مرکب نیاز دارد، نگاشت و قید را در SQL تعریف و با آزمون بین‌سازمانی بررسی کن.

## مالکیت و نام‌گذاری

- نام پوشهٔ قابلیت را از جمع نام دقیق ریشه بگیر و در لایه‌های مربوط یکسان نگه دار. مثلاً ProductCategories برای ProductCategory. نقش فنی فایل با پوشهٔ داخلی مانند Entities یا Queries جدا می‌شود. برای ماندهٔ محاسباتی، پاسخ گزارش یا فرزند ریشه، قابلیت مستقل نساز.
- یکسانی موضوع برای ادغام کافی نیست. مالک تضمین، چرخهٔ عمر و مرز همزمانی را بررسی کن. Stock مالک رزرو خودش است. InvoiceSeries به چند فاکتور شماره می‌دهد و توالی مستقل دارد.
- هرجا باید واقعیت زمان ثبت سند حفظ شود، داده‌های مرتبط را در مدل مشخص مثل CustomerInfo، SellerInfo یا ProductInfo با نام خاصیت Customer، Seller یا Product قرار بده. این قاعده در همهٔ ماژول‌هاست. شناسهٔ مرجع و فیلدهای لازم برای جست‌وجو را حفظ کن. برای دادهٔ زنده کپی نساز. اصطلاح Snapshot را برای کاربرد فنی واقعی مانند EF ModelSnapshot نگه دار. نام قدیمی ستون را در نگاشت سازگار نگه دار و ثبات سند بعد از تغییر مرجع را تست کن.
- تغییرات وضعیت را در ریشهٔ مالک با کاربر و زمان ثبت کن. تکرار همان وضعیت نباید تاریخچهٔ جعلی بسازد. نمایش مشترک را برای داده‌های هم‌معنا به کار ببر و قبل از خواندن تاریخچه، دسترسی به همان رکورد و سازمان را کنترل کن.

گزارش‌های موقت پیشرفت و بازبینی را در مستندات پایدار پروژه ثبت نکن. یادداشت‌های تغییرات در صورت درخواست در `docs/changes/` قرار می‌گیرند.
