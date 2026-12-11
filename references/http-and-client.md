# HTTP، نسخه‌بندی و ClientApp ساپ

## Request binding

Use typed Request and Response models. Bind simple query parameters by their names and build the Request in the endpoint. Use PagedRequest and PagedResponse<T> for HTTP pagination and PaginationFilter and PagedData<T> for the query. Use RequestValidation at the HTTP boundary, deriving field names from request members. Define each validation rule once. Keep the published parameter and problem names stable.

## مسیر و قرارداد

- Host گروه عمومی را با نسخهٔ مسیر ثبت می‌کند. مسیر جاری Owl `/api/v1` است و ماژول مسیر نسبی مانند `/identity` را map می‌کند. ClientApp، OpenAPI، `Location`، مستند و Postman را روی مسیر عمومی نسخه‌دار هماهنگ کن. نمونه `POST /api/v1/identity/sign-in` است.
- تغییر سازگار قرارداد یا پیاده‌سازی در نسخهٔ جاری می‌ماند. برای تغییر ناسازگار، برنامهٔ انتقال مصرف‌کنندگان فعلی و گروه نسخهٔ جدید مانند `/api/v2` را مشخص کن. health check و سند OpenAPI مسیرهای استقرار خودشان را دارند.
- مدل HTTP در `Presentation/Http/<Feature>/Models` است. نام ورودی را با `<Verb><AggregateSingular>Request` بساز و ترتیب واژه‌های نام Query و Handler را حفظ کن. مسیر نمونهٔ Catalog چنین است: `GetProductRequest` → `GetProductItemsByFilterQuery` → `PagedData<ProductItemModel>` → `PagedResponse<ProductItemResponse>`. `PaginationFilter`، sort و direction را در مرز اعتبارسنجی کن. شمارش، فیلتر، ترتیب پایدار و صفحه باید روی مجموعهٔ مجاز یکسان اعمال شوند. [نام‌گذاری فایل‌ها](architecture-and-modeling.md)
- نسخهٔ رکورد برای قابلیتی که به هم‌زمانی خوش‌بینانه نیاز دارد تعریف می‌شود. در Blog آموزشی، `version` در JSON است و PUT یا DELETE از `If-Match` استفاده می‌کند. نسخهٔ قدیمی `412`، هدر غایب `428` و قالب نامعتبر `400` می‌گیرند. نسخهٔ URL، نسخهٔ رکورد، نام قرارداد رویداد و migration داده مسئولیت‌های مستقل دارند. [نمونهٔ Blog](blog-example.md)
- خطای مورد انتظار نتیجهٔ تایپ‌شده با status درست، `ValidationProblem` یا `ProblemDetails` و کد پایدار دارد. فرانت متن کاربر را تعیین می‌کند. Exceptionهای غیرمنتظره در مرز Host رسیدگی می‌شوند. `CancellationToken` از HTTP تا Query یا SQL عبور کند و لغو واقعی سمت کلاینت از middleware موجود عبور کند.

`OwlDomainExceptionHandler` در مرز ارائه، `OwlDomainException` را به `400 ProblemDetails` با کد پایدار تبدیل می‌کند. دو نمونه `domain.value_object.invalid` و `domain.value_object.too_long` هستند. داده‌های exception و جزئیات فنی در لایهٔ داخلی می‌مانند و نگاشت خطاهای حق دسترسی یا هم‌زمانی طبق قرارداد همان عملیات انجام می‌شود.

## هویت و سازمان

شرکت در فرم همان Organization و `OrganizationId` محدودهٔ tenant است. فرم ورود فقط نام کاربری و رمز می‌گیرد. پس از اعتبارسنجی، سرور از عضویت فعالِ `IsPrimary` استفاده می‌کند. هر حساب حداکثر یک عضویت اصلی دارد. در نبود شرکت اصلیِ فعال، ClientApp نخستین شرکت مجاز را باز می‌کند. انتخاب‌گر شرکت در فضای کاری قرار دارد. `JwtUserTokenGenerator` توکن را برای یک سازمان مجاز صادر می‌کند. API حفاظت‌شده `OrganizationId` را از claim `organization_id` در JWT معتبر با extension مشترک می‌خواند و محدودهٔ داده را از سازمان نشست می‌گیرد. UI فضای کاری به نشست معتبر وابسته است. کوکی نشست `HttpOnly` است و در Production از `Secure` استفاده می‌کند. پس از ورود، فهرست جابه‌جایی سازمان از دسترسی‌های همان حساب می‌آید و وضعیت داده و cache باید با تغییر سازمان هماهنگ شود.

`AccessTokenResult` نمایندهٔ access token و زمان انقضاست. وقتی قرارداد توکن جفت access و refresh می‌دهد، شکل پاسخ فقط اعتبارنامه‌ها و انقضای آن‌ها را دارد. مشخصات کاربر و سازمان فعال از `GET /api/v1/identity/session` خوانده می‌شود. ClientApp، نمونه‌ها و Postman را با همین قرارداد نگه دار.

endpoint حفاظت‌شده از authentication و authorization موجود، `OrganizationSession` یا accessor تایپ‌شدهٔ جاری و claim سازمان استفاده می‌کند. کنترل دستی `Authorization.StartsWith("Bearer ")`، تلاش دوباره برای استخراج هویت و هدرهای تکراری را جایگزین middleware و policy نکن. Cache و دسترسی فایل را در مرز مناسب و طبق قرارداد صاحب قابلیت تنظیم کن.

برای جریان موجود، `src/Identity/Presentation/Http/Users/UserEndpoints.cs`، `src/Identity/Core/Application/Users/Commands/SignInCommandHandler.cs` و `src/Host/ClientApp/app/features/identity/sign-in-form.tsx` را بررسی کن.

## ساخت و تغییر UI

- نام انگلیسی برند **Saapp** است. از مرجع طراحی فعال Owl برای لوگو، تایپوگرافی، رنگ و چیدمان استفاده کن. Mantine اجزای UI، Tailwind ابزار چیدمان و مجموعهٔ آیکن، فونت و design tokenها مشترک‌اند.
- کد اختصاصی در `ClientApp/app/features/<feature>`، اجزای مشترک در `app/ui`، لایهٔ HTTP در `app/api` و ترجمه در `app/i18n` قرار می‌گیرند. پیش از اضافه‌کردن دکمه، ورودی، Modal، Toast، DataGrid یا Chart مشابه، جزء موجود را بررسی کن. نمونه‌های مشترک در `/components` محیط توسعه دیده می‌شوند. نمونهٔ CRUD نمایش، ثبت، ویرایش، تأیید حذف و Toast را پوشش می‌دهد و دادهٔ آزمایشی فقط در حافظهٔ صفحه تا refresh نگه داشته می‌شود.
- برای جای کنترل‌ها، زبان، تم و اعلان را در نوار بالا، تغییر سازمان را در همان نوار و حساب را پایین سایدبار نگه دار. منوی حساب، تنظیمات و خروج را نشان می‌دهد. عمل اصلی مثل افزودن کنار عنوان فهرست باشد. فرم ایجاد یا ویرایش در Dialog وسط viewport با پشتیبانی `Esc` باز شود.
- عنوان، تب، نوار ابزار و جدول یک تراز داشته باشند. اندازهٔ کنترل‌های هم‌ردیف یکسان و منوی زبان هم‌عرض محرک باشد، با فاصلهٔ داخلی ثابت و نشانهٔ انتخاب در انتهای منطقی سطر. آیکن تنها نام قابل دسترس و tooltip داشته باشد. `Ctrl+F` کادر جست‌وجوی سراسری را فعال کند. همین رفتار را در دسکتاپ و موبایل، RTL و LTR بررسی کن.
- حالت اولیهٔ تم پیرو سیستم و تغییر دستی با Toggle قابل حفظ است. روشن و تیره از توکن‌های یک سیستم و پالت متناسب استفاده می‌کنند. نقش‌های موفقیت، هشدار، خطا و اطلاع در هر دو تم حفظ شوند. تراز، جای‌نگهدار و منو در RTL/LTR بررسی شوند. زمان ذخیره‌شده در منطقهٔ زمانی کاربر نمایش داده شود.
- فیلد نامعتبر کادر خطا و یک پیام ترجمه‌شده زیر همان فیلد داشته باشد. هنگام ثبت ناموفق، فوکوس به اولین فیلد نامعتبر برود. خطای عمومی API و نتیجهٔ عملیات از Toast یا بازخورد مشترک متناسب با صفحه استفاده کند، همراه با status در صورت دریافت. موفقیت بعد از پاسخ موفق نمایش داده شود. تغییر انتخاب شرکت در خطای فرم ورود حفظ شود.
- DataGrid نتیجهٔ صفحه، تعداد کل فیلترشده و تعداد صفحات را از سرور بگیرد. جست‌وجو، فیلتر، sort و pagination بر کل مجموعه اعمال شوند و حالت نمایش با URL سازگار باشد. ارتباط HTTP مشترک هدر، timeout، لغو و خواندن خطا را هماهنگ می‌کند. TanStack Query یا الگوی فعلی feature مسئول هماهنگی cache دادهٔ سرور است.

- در هر سازمان، claim مؤثر را مبنای منو، تب، مسیر مستقیم، بارگذاری و عملیات هر ردیف قرار بده. API هم مجوز را مستقل بررسی کند. کاربر بدون مجوز را به صفحهٔ اختصاصی دسترسی هدایت کن و برای صفحهٔ ناموجود و خطای موقت از کامپوننت مشترک استفاده کن. وضعیت ناموفق داده را به‌عنوان فهرست خالی نمایش نده.
- نام و لوگوی Saapp از تنظیمات Host و با دارایی داخلی به‌عنوان پیش‌فرض می‌آیند. ورود، فضای کاری و کتابخانهٔ اجزا هویت و کنترل‌های سربرگ مشترک داشته باشند. در موبایل، منو از ابتدای منطقی صفحه باز شود، به لبه بچسبد و لوگو و عنوان داخل کشو باشند. انتخاب شرکت در نوار موبایل با آیکن و نام دسترس‌پذیر نمایش داده شود. تم شخصی حساب رنگ اصلی و ثانویهٔ روشن و تیره، پیش‌نمایش و بازنشانی داشته باشد.
- فایل‌های زبان آبجکت تو‌در‌تو هستند. به مترجم فقط Resource Key تایپ‌شده بده. برابری کلیدهای دو زبان و پارامترهای ترجمه و مصرف در تست‌های مرورگر را در TypeScript بررسی کن. زبان صریح کاربر بر زبان مرورگر و سپس fallback منطقهٔ زمانی اولویت دارد. زمان offsetدار را در منطقهٔ زمانی کاربر با ساعت و دقیقهٔ دو رقمی نمایش بده.
- جدول‌های عملیاتی از DataGrid و صفحه‌بندی سرور استفاده کنند. جست‌وجو پس از مکث کوتاه و تغییر تعداد ردیف‌ها خودکار انجام شود و هر دو به صفحهٔ اول برگردند. در فوتر دسکتاپ تعداد ردیف در ابتدای منطقی، شماره‌های صفحه در مرکز و شمار نتایج در انتهای منطقی باشد. در فارسی ابتدای منطقی سمت راست است. در عرض کم کنترل صفحه در ردیف بعد وسط بماند. جست‌وجو با یک آیکن داخل همان کنترل نوار ابزار باز شود و روی همان محور گسترش پیدا کند. جزئیات [جدول و فیلدهای مشترک](interactive-components.md) را اجرا کن. در تقویم موبایل عنوان روزها کوتاه و سلول روز مربع باشد. ورود به منوی ماژول اولین تب مجاز را باز می‌کند.

راهنمای جاری رابط و پیش‌نمایش، `docs/design/README.md` است.

For Owl Saapp, implement each page from the components already available in ClientApp app/ui. Follow the matching /components example for composition and behavior, including form dialogs, workspace headers, server-paginated grids, static tables, status feedback, date display, and charts. Add missing reusable behavior at the shared component boundary. Verify the composed feature in desktop and mobile RTL.

قواعد طراحی تقویم، نقشه، بوم رسم و درخت تصمیم در [کامپوننت‌های تعاملی](interactive-components.md) آمده‌اند. هر کنترل را در کاربرد واقعی و نمونهٔ مشترک با همان API کامپوننت بررسی کن.

For Owl, compose the whole modal with the shared shell, body and footer and preserve the footer padding on scroll. Open row-scoped work in that dialog without moving the list. عملیات را با آیکن ثبت‌شده، نام ترجمه‌شده و tooltip روی hover و focus نشان بده. وقتی تنها عمل ردیف پیش‌نمایش است، آیکن چشم را مستقیم بگذار. برای چند عمل در عرض کم از overflow مشترک استفاده کن. When editing from a specific row, render one selector preselected and disabled for that record. قیمت و انتقال عادی از ارز سازمان فعال استفاده می‌کنند. مدیر ارز را هنگام راه‌اندازی یا ویرایش سازمان از میان ارزهای پولی فعال تعیین می‌کند. قرارداد ثبت عادی ارز را از سازمان معتبر سرور می‌خواند و رابط آن را کنار مبلغ نشان می‌دهد. استثناهایی مثل فاکتور صادراتی انتخاب ارز را در قرارداد همان فرایند نگه می‌دارند. تغییر ارز سازمان روی ارز رکوردهای قبلی اثر ندارد. Settings for a business policy should state its active status and the records affected.
