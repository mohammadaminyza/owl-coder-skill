# نمونهٔ آموزشی Blog

این نمونه الگوی طراحی است. برای موارد اجرایی، از Identity، Organization و Catalog در checkout فعال نمونه بگیر. مسیرهای Blog زیر توضیح محل قرارگیری یک قابلیت مشابه‌اند.

## مسیر توسعه

| بخش | نام‌ و محل نمونه |
| --- | --- |
| دامنه | `Core/Domain/Posts/Entities/Post.cs`، `Core/Domain/Posts/ValueObjects/PostContent.cs` و `Core/Domain/Posts/Events/PostCreated.cs`. `PostId.cs` در `framework/Core/Domain/ValueObjects` است. |
| قرارداد عملیات | `Core/Contract/Posts/Commands/CreatePostCommand.cs` و `UpdatePostCommand.cs`، `Queries/GetPostQuery.cs` و `GetPostItemsByFilterQuery.cs` |
| اجرا | `Core/Application/Posts/Commands/UpdatePostCommandHandler.cs` و `Events/StagePostCreatedHandler.cs` |
| قرارداد و مصرف رویداد | `framework/Core/Contract/Events/PostCreatedIntegrationEvent.cs` و `Core/Application/IntegrationEvents/Posts` در ماژول مصرف‌کننده |
| SQL و HTTP | `Infrastructure/SqlServer/BlogDbContext.cs` و `Configurations/PostConfiguration.cs`. `Presentation/Http/Posts/PostEndpoints.cs`، `Posts/Models/UpdatePostRequest.cs` و `PostItemResponse.cs` |
| ClientApp | `app/features/posts/post-editor.tsx`، API client همان feature و `FormDialog`، DataGrid و Toast مشترک |

ثبت پست از `PostContent` معتبر استفاده می‌کند. `Post.Create` رویداد `PostCreated` را ثبت می‌کند و handler رویداد، `PostCreatedIntegrationEvent` با نوع پایدار `owl.blog.post-created` را در Outbox آماده می‌کند. پست و پیام در واحد کار یک commit دارند. پس از commit worker پیام را تحویل می‌دهد و مصرف‌کننده با `EventId` تکرار را مدیریت می‌کند.

برای خواندن فهرست، `GetPostRequest` به `GetPostItemsByFilterQuery` با `PaginationFilter` تبدیل می‌شود. sort به `PostSort` و `PostSortDirection` نگاشت می‌شود. Query روی مجموعهٔ فیلترشده projection و count می‌گیرد. مرز HTTP از `PagedData<PostView>` به `PagedData<PostItemResponse>` می‌رسد و DataGrid حالت صفحه را از URL می‌گیرد.

## ویرایش و نسخهٔ رکورد

```csharp
public sealed record UpdatePostRequest(string? Title, string? Body);

public sealed record UpdatePostCommand(
    PostId Id,
    PostContent Content,
    PostPrecondition Precondition) : ICommand<UpdateResult>;
```

`PUT /api/v1/blog/posts/{id}` یک ورودی HTTP می‌گیرد. endpoint شناسه را به `PostId` تبدیل می‌کند، `PostContent` معتبر می‌سازد و پیش‌شرط `If-Match` را به Command می‌دهد. Handler آخرین رکورد را می‌خواند، شرط نسخه را می‌سنجد، `Post.Update` را اعمال می‌کند و با توکن هم‌زمانی EF، رقابت بین خواندن تا commit را می‌بیند.

در نمونه، پاسخ JSON دارای `version` است و کلاینت آن را به‌شکل هدر `If-Match: "<version>"` ارسال می‌کند. نسخهٔ قدیمی `412`، هدر غایب `428` و قالب نامعتبر `400` می‌گیرند. نسخهٔ رکورد از JSON و نسخهٔ عمومی API از URL می‌آید. نام رویداد قرارداد خودش را دارد.

## سناریوهای تست نمونه

| سناریو | assertion | سطح |
| --- | --- | --- |
| عنوان یا متن مرزی | normalize و پذیرش حد معتبر، رد مقادیر خارج از حد با پیام فیلد | Unit پارامتری و یک HTTP نماینده |
| ایجاد معتبر | پست و پیام Outbox یکجا ثبت شوند، پست پس از بازکردن مجدد در UI دیده شود | Integration و یک E2E مسیر CRUD |
| ویرایش موفق | محتوا و نسخه به‌روز شوند و فیلدهای مربوط به ایجاد حفظ شوند | Unit و HTTP |
| ویرایش کهنه یا هدر ناقص | status و کد درست باشند و دادهٔ معتبر جدید حفظ شود | HTTP و Integration رقابت |
| rollback یا بازپخش | اثر ناقص ثبت نشود و برای یک `EventId` یک اثر مصرف وجود داشته باشد | Integration با SQL واقعی |
| فهرست چندصفحه‌ای | جست‌وجو همهٔ رکوردهای مجاز را ببیند، count مطابق فیلتر باشد و sort پایدار بماند | Integration/HTTP و یک E2E برای DataGrid |

**E2E تعارض.** یک پست را در مرورگر با نشست معتبر باز کن. در درخواست جدا آن را تغییر بده. فرم قدیمی را ارسال کن و پیام تعارض قابل فهم را ببین. پست را دوباره باز کن و محتوای ذخیرهٔ دوم را بررسی کن. این سناریو نشان می‌دهد UI نسخهٔ دیده‌شده را می‌فرستد، API آن را رد می‌کند و دادهٔ درست بعد از recovery نمایش داده می‌شود.
