<div dir="rtl" align="right">

# یادداشت‌های طراحی

**زبان:** [English](Design-Notes) · فارسی

pulsecheck چگونه ساخته شده، چرا، و چه چیزهایی هنگام اجرا روی پنج محیط مختلف یاد گرفته شد. برای مشارکت و عیب‌یابی مفید است.

## نقشه کد (`src/pulsecheck/`)
| ماژول | کار | کجا استفاده می‌شود |
|---|---|---|
| `config.py` | dataclass برای هر کلید، جایگزینی `${ENV}`، بررسی نوع، قالب پیام‌ها | همه جا |
| `result.py` | `Result` یک بررسی، و `limit()` برای `max_response_ms` | همه جا |
| `state.py` | ماشین حالت up/down (`step`)، `Store` روی SQLite، `BlobStore` روی یک سند JSON | CLI / سرورلس |
| `engine.py` | یک اجرا: انتخاب سایت‌های موعددار، بررسی موازی، تصمیم هشدار، ذخیره وضعیت، ارسال تلمتری؛ و `status()` | همه جا |
| `otel.py` | بار OTLP/HTTP JSON و ارسالش | همه جا |
| `httpnotify.py` | آدرس‌های به سبک shoutrrr ← درخواست HTTPS ساده برای ۱۲ سرویس | Vercel، Cloudflare |
| `checks.py` | HTTP (httpx)، TCP، ping، انقضای TLS | CLI، Vercel |
| `notify.py` | اجرای shoutrrr (image داکر یا فایل اجرایی)، تأیید آدرس، دانلود فایل اجرایی (با SHA-256) | CLI، Vercel |
| `setup.py`، `cli.py` | دستورها، پیدا کردن تنظیمات، `.env`، `init`، بلوک cron، `update` | CLI |
| `web.py`، `app.py` (ریشه مخزن) | Vercel: برنامه WSGI، وضعیت در Upstash Redis | Vercel |
| `deploy/cloudflare/` | `build.py` (Build Output)، `src/entry.py` (Worker)، `deploy.sh` | Cloudflare |

## یک ایده: ورودی/خروجی تزریق می‌شود
`engine.run(cfg, store, check, send, post=...)` هرگز به شبکه، دیسک یا ساعتی که نشود به آن داد دست نمی‌زند. فراخواننده این‌ها را می‌دهد:
- `check(site)` ← `Result` (CLI: thread با httpx/socket/ping؛ Cloudflare: `fetch`)،
- `send(urls, text)` (CLI: shoutrrr؛ سرورلس: ارسال‌کننده‌های HTTP)،
- `post(url, headers, body)` برای OpenTelemetry،
- یک `store` (فایل SQLite یا یک سند JSON در Redis / Workers KV).

برای همین یک موتور از cron، GitHub Actions، GitLab CI، Vercel و Cloudflare Worker اجرا می‌شود و بیشتر رفتارها بدون شبکه تست می‌شوند.

## وضعیت
- **SQLite** (`Store`): هر بررسی یک ردیف است (۴۰۰ روز نگهداری) به‌اضافه وضعیت فعلی هر سایت. p95 دقیق می‌دهد.
- **سند JSON** (`BlobStore`): وضعیت فعلی به‌اضافه **جمع روزانه** هر سایت (تعداد بررسی، موفق، جمع تأخیر) برای ۹۰ روز، پس در هر اجرا یک سند کوچک خوانده و نوشته می‌شود. p95 ندارد. اجراهای هم‌پوشان ممکن است یک به‌روزرسانی را از دست بدهند (آخرین نوشتن برنده است)؛ فاصله cron این را نادر می‌کند.
- برای هر سایت وضعیت شامل `status`، `fails` پشت‌سرهم، `since`، زمان آخرین بررسی `last` و یک `meta` کوچک است (زمان آخرین هشدار و آخرین هشدار گواهی، برای یادآوری‌ها).

## تصمیم‌های مهم
- **هشدار فقط هنگام تغییر.** `step()` تابع خالص و تست‌شده است؛ یادآوری و هشدار گواهی در موتور روی آن اضافه می‌شوند.
- **dataclass به‌جای pydantic.** Worker کلودفلر باید بدون هیچ بسته شخص ثالثی اجرا شود (نمایه بسته‌های Pyodide از بعضی شبکه‌ها در دسترس نبود و بسته کمتر یعنی cold start سریع‌تر). `config.build()` نوع‌ها را بررسی می‌کند و خطاهایی مثل `config.sites[0].timeout: expected a number` می‌دهد.
- **YAML فقط در لبه‌ها.** Worker هنگام build یک JSON می‌گیرد؛ `ruamel.yaml` به‌صورت تنبل import می‌شود.
- **یک shoutrrr، دو راه.** CLI از shoutrrr واقعی استفاده می‌کند. جایی که نمی‌تواند اجرا شود (Cloudflare) یا شاید نباشد (Vercel) ارسال‌کننده‌های HTTP داخلی سرویس‌های رایج را پوشش می‌دهند و Vercel برای بقیه فایل اجرایی واقعی را (با SHA-256 مطابق `checksums.txt` انتشار) در `/tmp` دانلود می‌کند.
- **رمزها در خروجی نمی‌آیند.** کانال‌ها به شکل `telegram://***` چاپ می‌شوند؛ endpointهای Vercel و Cloudflare توکن را با `hmac.compare_digest` مقایسه می‌کنند؛ فایل `.env` با دسترسی ۶۰۰ ساخته می‌شود؛ endpoint مربوط به cron در Vercel وقتی `CRON_SECRET` تنظیم نباشد همه‌چیز را رد می‌کند.
- **`init` تکرارپذیر است.** تنظیمات موجود را هرگز بازنویسی نمی‌کند و cron job در یک بلوک علامت‌دار است که جایگزین می‌شود، نه تکرار.

## چیزهایی که سخت یاد گرفتیم (deployهای واقعی)
| پلتفرم | یافته | نتیجه |
|---|---|---|
| CLI `cf` کلودفلر | بتا است؛ بسته dev server پایتونش منتشر نشده، پس نمی‌تواند Python Worker بسازد | خودمان Build Output می‌نویسیم و `cf deploy --prebuilt` را اجرا می‌کنیم |
| Python Worker | فقط ماژول اصلی import می‌شود (بقیه و فایل‌های داده mount نمی‌شوند) | `build.py` پکیج را در یک `entry.py` می‌گذارد و ماژول‌های `pulsecheck.*` را هنگام import ثبت می‌کند |
| Python Worker | `scheduled(self, controller, env, ctx)` مقدار `env=None` می‌گیرد | از `self.env` استفاده کنید |
| Python Worker | `CONFIG_TEXT = None` در سطح ماژول بعد از مقدار تعبیه‌شده آن را بی‌سروصدا پاک کرد | entry از `globals().get(...)` استفاده می‌کند؛ یک تست bundle را می‌سازد و اجرا می‌کند |
| ntfy.sh در Cloudflare | به خروجی مشترک Worker کد 429 داد | خطای هشدار لاگ می‌شود و اجرا را متوقف نمی‌کند |
| build در Vercel | `.python-version` برابر 3.15 خطا می‌دهد (`No interpreter found`) | `build.env.UV_PYTHON=3.14` در `vercel.json` |
| اجرا در Vercel | توابع پایتون ۳٫۱۲٫۱۴ را اجرا کردند، بدون `ping`، بدون Docker، `/tmp` قابل نوشتن، HTTPS خروجی و اجرای فایل اجرایی دانلودشده کار می‌کند | shoutrrr در صورت نیاز دانلود می‌شود |
| deploy در Vercel | یک فایل ۲۰ مگابایتی در آپلود باعث گیرکردن deploy شد | هرگز فایل اجرایی ارسال نکنید؛ هنگام اجرا دانلود کنید |
| Upstash در Vercel | پذیرفتن شرایط توسط کاربر در مرورگر لازم است | مستند شد؛ با اسکریپت قابل تست نیست |
| تله‌های تست | `pkill -f` خط فرمان خودش را هم می‌گرفت و شل را می‌کشت؛ `__init__.py` خالی در بعضی آپلودها حذف می‌شود؛ ping به `192.0.2.1` پشت بعضی شبکه‌ها موفق می‌شود | در تست‌ها و اسکریپت‌ها پرهیز شد |

## چه چیزی تست شده و چه چیزی نه
- خودکار (۲۸ تست، CI روی پایتون ۳٫۱۲ تا ۳٫۱۵): ماشین حالت، جریان‌های موتور (down/up/degraded/یادآوری/گواهی/maintenance/برچسب/interval)، قواعد تنظیم، ارسال‌کننده‌های HTTP، بار OpenTelemetry، `.env`، بلوک cron، `init`، انتخاب دستور update، checksum دانلود shoutrrr، handler مربوط به Vercel با Redis ساختگی، Worker و **bundle ساخته‌شده** Worker با ماژول‌های ساختگی محیط اجرا.
- دستی روی سرویس‌های واقعی: یک Worker کلودفلر (deploy، اجرای cron، وضعیت در KV، رسیدن وب‌هوک، لاگ‌ها) و یک تابع Vercel (deploy، احراز هویت، خواندن تنظیمات، اجرای shoutrrr).
- **واقعاً تست نشده:** Upstash Redis از Vercel؛ endpointهای `/status` و `/run` در Worker؛ `crontab` روی سیستم واقعی (از نمونه ساختگی استفاده شد)؛ رسیدن پیام تلگرام/اسلک و … از ارسال‌کننده‌های HTTP داخلی (فقط شکل بار و `shoutrrr verify` آدرس‌ها)؛ انتشار در PyPI (اولین release لازم است).

## فرایند انتشار
پروژه PyPI با نام **`pulsecheckcli`** (دستور همچنان `pulsecheck` است). یک release در گیت‌هاب با تگ `v<version>` فایل `publish.yml` را اجرا می‌کند که build می‌کند، تگ را با `pyproject.toml` مقایسه می‌کند و با Trusted Publisher آپلود می‌کند (environment با نام `pypi`، بدون توکن). فایل `CONTRIBUTING.md` در مخزن را ببینید.

</div>
