<div dir="rtl" align="right">

# سرورلس: Vercel و Cloudflare Workers

**زبان:** [English](Serverless) · فارسی

pulsecheck روی **Vercel** (cron job و تابع پایتون) و **Cloudflare Workers** (cron trigger و Python Worker) اجرا می‌شود. هر دو محیط محدود (sandbox) هستند و بعضی قابلیت‌ها در آن‌ها نیست. این صفحه فهرست می‌کند چه چیزی کار می‌کند، هر محدودیت مهم (از مستندات پلتفرم‌ها و از deployهای واقعی) و راه‌اندازی.

> **کپی deploy‌شده خودتان را خصوصی نگه دارید.** تنظیماتی که deploy می‌کنید نام میزبان‌هایتان را فهرست می‌کند. از یک مخزن خصوصی یا پوشه محلی deploy کنید، نه از قالب عمومی.

## چه چیزی واقعاً تست شد (۱۱ اکتبر ۲۰۲۶)
- **Cloudflare:** با `cf deploy` deploy شد، از cron trigger خودش هر ۵ دقیقه اجرا شد، سایت‌ها را بررسی کرد، وضعیت را در KV نوشت، یک یادآوری را از طریق وب‌هوک فرستاد (HTTP 200) و در Workers Logs لاگ زد. یک هشدار ناموفق به ntfy.sh کد 429 گرفت و بدون توقف اجرا به شکل `notify failed` لاگ شد.
- **Vercel:** deploy شد، endpoint نبودن secret را رد کرد (401)، secret درست را پذیرفت، تنظیمات را خواند و یک تابع **shoutrrr واقعی را دانلود و اجرا کرد** و پیام فرستاد. ذخیره‌ساز وضعیت (Upstash Redis) **تست نشد**: پذیرفتن شرایط Upstash در مرورگر لازم است که به‌جای شما انجام نمی‌شود.
- handler مربوط به Vercel و Worker در تست‌های خودکار هم با داده‌های ساختگی اجرا می‌شوند.

## چه چیزی کجا کار می‌کند
| قابلیت | CLI / CI / cron | Vercel | Cloudflare Worker |
|---|---|---|---|
| بررسی HTTP | بله | بله | بله |
| انقضای گواهی TLS | بله | بله | **خیر** (برای `fetch` دیده نمی‌شود) |
| بررسی TCP | بله | بله | **خیر** (رد می‌شود) |
| بررسی ping | بله | **خیر** (تابع `ping` ندارد) | **خیر** (رد می‌شود) |
| هشدار | همه سرویس‌های shoutrrr | ارسال‌کننده داخلی برای ۱۲ سرویس، **و shoutrrr واقعی** (در اولین استفاده دانلود می‌شود) برای بقیه | فقط ارسال‌کننده داخلی برای ۱۲ سرویس ([فهرست](FA-Notifications)) |
| وضعیت | فایل SQLite | Upstash Redis (REST) | Workers KV |
| `status` | دستور | `GET /api/status` | `GET /status` |
| خروجی OpenTelemetry، `messages`، برچسب، یادآوری، maintenance | بله | بله | بله |
| گزارش با p95 | بله | خیر (درصد آپتایم و میانگین؛ ۹۰ روز) | خیر (همان) |

سایت‌های ردشده در لاگ اجرا فهرست می‌شوند. `max_redirects` در کلودفلر نادیده گرفته می‌شود (`fetch` با حد خودش ریدایرکت را دنبال می‌کند).

## محدودیت‌های پیداشده
### Vercel
| محدودیت | مقدار | کاری که کرده‌ایم |
|---|---|---|
| تناوب cron | Hobby: روزی یک‌بار، در هر لحظه از آن ساعت. Pro/Enterprise: هر دقیقه | `vercel.json` با زمان‌بندی **روزانه** می‌آید تا روی هر پلن deploy شود. روی Pro مقدار `*/5 * * * *` را بگذارید. روی Hobby از workflow گیت‌هاب `trigger-vercel.yml` (پایین) استفاده کنید. |
| تحویل cron | تلاش بدون ضمانت: ممکن است اجرا از دست برود یا دوبار شود؛ retry ندارد؛ ریدایرکت دنبال نمی‌شود | اجراها تکرارپذیرند. گاهی فاصله ممکن است. |
| پایتون | Vercel نسخه‌های ۳٫۱۲ (پیش‌فرض)، ۳٫۱۳ و ۳٫۱۴ را دارد. `.python-version` ما (۳٫۱۵) **build را خراب کرد** (`No interpreter found for Python 3.15`). خود تابع روی **۳٫۱۲٫۱۴** اجرا شد | `vercel.json` مقدار `build.env.UV_PYTHON=3.14` را می‌گذارد. کد روی ۳٫۱۲ کار می‌کند. |
| مدت اجرا / حافظه / حجم بسته | پیش‌فرض ۳۰۰ ثانیه (Hobby حداکثر ۳۰۰، Pro حداکثر ۸۰۰)؛ ۲ گیگ (Pro تا ۴ گیگ)؛ ۵۰۰ مگابایت برای پایتون | کافی است. |
| File descriptor | ۱۰۲۴ مشترک بین همه اجراهای هم‌زمان | بررسی‌ها ۲۰ تا ۲۰ تا اجرا می‌شوند. |
| دیسک، Docker، `ping` | `/tmp` قابل نوشتن است؛ Docker نیست؛ برنامه `ping` نیست | وضعیت در Redis است؛ shoutrrr فقط وقتی آدرس هشداری لازم داشته باشد در `/tmp` دانلود می‌شود (با SHA-256). |
| حجم deploy | یک فایل ۲۰ مگابایتی در deploy باعث شد `vercel deploy` روی یک اتصال کند بیش از ۲۵ دقیقه گیر کند | چیز بزرگی ارسال نمی‌شود؛ فایل اجرایی هنگام اجرا دانلود می‌شود. |
| IP خروجی | پویا | بدون IP ثابت پولی Vercel نمی‌توانید IP مانیتور را در allow-list بگذارید. |
| `vercel dev` | cron را اجرا نمی‌کند | خودتان endpoint را صدا بزنید. |

پلن رایگان Upstash: ۵۰۰ هزار دستور در ماه و ۲۵۶ مگابایت. هر اجرا ۲ دستور مصرف می‌کند (حدود ۱۷ هزار در ماه با ۵ دقیقه).

### Cloudflare Workers (پایتون)
| محدودیت | مقدار | کاری که کرده‌ایم |
|---|---|---|
| ابزار deploy | CLI جدید `cf` (بتا) **هنوز نمی‌تواند Python Worker بسازد** (بسته dev server پایتونش منتشر نشده). `cf deploy --prebuilt` خروجی ساخته‌شده دستی را می‌پذیرد | فایل `deploy/cloudflare/build.py` خروجی Build Output را می‌نویسد و `cf deploy --prebuilt` آن را آپلود می‌کند. |
| ماژول‌ها | فقط ماژول اصلی Python Worker قابل import است؛ فایل‌ها و بسته‌های اضافه در محیط واقعی import نشدند | `build.py` کل پکیج را در یک `entry.py` می‌گذارد. |
| بسته‌ها | Pyodide (پایتون روی WebAssembly): پایتون ۳٫۱۳. نمایه بسته‌های Pyodide از بعضی شبکه‌ها در دسترس نبود | **هیچ بسته شخص ثالثی در Worker نیست.** YAML هنگام build به JSON تبدیل می‌شود. |
| `scheduled(controller, env, ctx)` | `env` هنگام اجرا `None` است (در لاگ‌ها دیده شد) | Worker از `self.env` استفاده می‌کند. |
| thread، subprocess، socket | قابل استفاده نیست | فقط asyncio و `fetch`؛ بدون بررسی TCP، ping و انقضای TLS. |
| CPU | مستندات: رایگان ۱۰ میلی‌ثانیه برای هر اجرای cron، پولی ۳۰ ثانیه. یک اجرا با ۲ سایت حدود ۲۴ میلی‌ثانیه CPU مصرف کرد و موفق بود | حسابی که برای تست استفاده شد بدون خطا اجرا کرد (پلن بررسی نشد). برای استفاده واقعی روی پلن پولی (۵ دلار در ماه) حساب کنید. |
| راه‌اندازی | هنگام deploy ۰٫۶ تا ۱٫۱ ثانیه گزارش شد | در هر cold start یک‌بار است، نه برای هر سایت. |
| subrequest | رایگان ۵۰، پولی ۱۰٬۰۰۰ در هر اجرا | هر سایت، هشدار، فراخوانی KV و تلمتری حساب می‌شود. در پلن رایگان زیر حدود ۴۰ سایت بمانید. |
| اتصال هم‌زمان | ۶ | بررسی‌ها ۶ تا ۶ تا اجرا می‌شوند. |
| cron trigger | رایگان ۵ تا در هر حساب، پولی ۲۵۰؛ به وقت UTC؛ اعمال تغییرات ممکن است چند دقیقه طول بکشد | – |
| KV | رایگان: ۱۰۰۰ نوشتن در روز (هر اجرا یک نوشتن: cron پنج‌دقیقه‌ای ۲۸۸ تا در روز؛ cron یک‌دقیقه‌ای پلن پولی می‌خواهد) | – |
| workers.dev | از ماشین تست درخواست‌ها به Worker رسید (لاگ زد) ولی پاسخ برنگشت، پس `/status` و `/run` فقط با داده‌های ساختگی تست شدند | از دامنه خودتان استفاده کنید یا از شبکه دیگری بررسی کنید. |

## راه‌اندازی Vercel
1. `pulsecheck.example.yml` را در یک کپی **خصوصی** از قالب به `pulsecheck.yml` کپی و ویرایش کنید (برای رمزها `${VAR}`) و کامیت کنید.
2. `vercel` (یا import مخزن در داشبورد). Vercel فایل `app.py` را پیدا می‌کند.
3. ذخیره‌ساز وضعیت: `vercel integration add upstash/upstash-kv`. بار اول لینکی که چاپ می‌شود را باز کنید و شرایط Upstash را بپذیرید؛ بعد دستور را دوباره اجرا کنید. متغیرهای `KV_REST_API_URL` و `KV_REST_API_TOKEN` تزریق می‌شوند (`UPSTASH_REDIS_REST_URL` و `UPSTASH_REDIS_REST_TOKEN` هم پذیرفته می‌شود).
4. متغیرهای محیطی: `CRON_SECRET` (تصادفی، حداقل ۱۶ کاراکتر؛ Vercel آن را به شکل `Authorization: Bearer …` می‌فرستد و endpointها بقیه را رد می‌کنند) و هر `${VAR}` که در YAML هست.
5. زمان‌بندی: `vercel.json` را ویرایش کنید. Pro: `"schedule": "*/5 * * * *"`. Hobby: روزانه را نگه دارید و از `.github/workflows/trigger-vercel.yml` استفاده کنید (متغیر گیت‌هاب `VERCEL_CRON_URL` برابر `https://<project>.vercel.app/api/cron` و secret با نام `CRON_SECRET`).
6. `vercel --prod` و بعد `curl -H "Authorization: Bearer $CRON_SECRET" https://<project>.vercel.app/api/cron` (با `?force=1` و `?tag=x`). وضعیت: `/api/status?format=md`. اگر Deployment Protection جلوی curl را گرفت از `vercel curl /api/cron` استفاده کنید.

## راه‌اندازی Cloudflare
1. `npm install --global cf` و `cf auth login`. `uv` هم لازم است.
2. `pulsecheck.example.yml` را به `pulsecheck.yml` کپی و ویرایش کنید (سایت‌های HTTP؛ آدرس‌های هشدار از [فهرست داخلی](FA-Notifications)).
3. هر `${VAR}` که YAML استفاده می‌کند را export کنید، و اگر `/status` و `/run` را می‌خواهید `STATUS_TOKEN` را هم.
4. `deploy/cloudflare/deploy.sh pulsecheck.yml` (گزینه‌ها: `--cron "*/5 * * * *"`، `--name pulsecheck`). اولین deploy فضای KV با نام `<name>-state` را می‌سازد؛ deployهای بعدی همان را استفاده می‌کنند. secretها در هر deploy از محیط شما آپلود می‌شوند.
5. لاگ‌ها: `cf o11y telemetry query --query-id q --view events --limit 20 --timeframe-from <ms> --timeframe-to <ms> --parameters-datasets cloudflare-workers --parameters-order-by-value timestamp --parameters-order-by-order desc`.
6. وضعیت: `cf kv keys get pulsecheck --namespace-id <id> --text`. اجرای کرش‌کرده دلیلش را زیر کلید `pulsecheck-error` می‌گذارد.
7. endpointها (نیاز به `Authorization: Bearer $STATUS_TOKEN`): `GET /status?format=text|md|json&tag=x` و `GET /run?force=1&tag=x`.

## نکته YAML
داخل mappingهای درون‌خطی `{ ... }` هر مقداری که `${VAR}` دارد را در کوتیشن بگذارید: `{name: api, url: "https://x.example.com/${TOKEN}"}`.

</div>
