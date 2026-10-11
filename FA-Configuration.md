<div dir="rtl" align="right">

# تنظیمات

**زبان:** [English](Configuration) · فارسی

هر کلید با نوع و مقدار پیش‌فرضش در [مرجع YAML](FA-YAML-Reference) است. نام پیش‌فرض فایل `pulsecheck.yml` است (با `-c` عوض می‌شود). هر `${NAME}` داخل یک مقدار با متغیر محیطی `NAME` جایگزین می‌شود. نبودن متغیر خطا است، پس رمزها و توکن‌ها را داخل فایل ننویسید.

> داخل mappingهای درون‌خطی `{ ... }` مقدارهایی که `${VAR}` دارند را در کوتیشن بگذارید: `{name: api, url: "https://x.example.com/${TOKEN}"}`.

```yaml
state_file: pulsecheck.db
shoutrrr_bin: shoutrrr
notify:
  urls: ["telegram://${TG_TOKEN}@telegram?chats=${TG_CHAT}"]
  events: [down, up, degraded]
defaults: {timeout: 10, down_after: 2, interval: 5, slow_ms: 3000}
maintenance:
  - {name: weekly, start: "SUN 02:00", duration: 60, sites: [api]}
sites:
  - {name: web, url: https://example.com}
```

## سطح اول
| کلید | پیش‌فرض | توضیح |
|---|---|---|
| `state_file` | `pulsecheck.db` | فایل SQLite برای وضعیت فعلی و تاریخچه بررسی‌ها (۴۰۰ روز نگهداری می‌شود) |
| `shoutrrr_bin` | `auto` | `auto` (image داکر اگر Docker کار کند، وگرنه فایل اجرایی `shoutrrr`)، `docker` یا مسیر یک فایل اجرایی |
| `shoutrrr_image` | `nickfedor/shoutrrr:0.21.2` | image داکر برای حالت `auto` و `docker` |
| `notify` | ندارد | مقصدهای سراسری هشدار (پایین‌تر توضیح داده شده) |
| `defaults` | `{}` | هر کلید سایت؛ به همه سایت‌ها اضافه می‌شود (مقدار خود سایت اولویت دارد) |
| `messages` | پیش‌فرض داخلی | متن هشدارها بر اساس کلید، بخش «پیام‌ها» پایین همین صفحه |
| `otel` | ندارد | ارسال نتایج به‌صورت OpenTelemetry، بخش «OpenTelemetry» پایین |
| `maintenance` | `[]` | بازه‌هایی که هشدارها ارسال نمی‌شوند |
| `sites` | الزامی | فهرست بررسی‌ها؛ `name` باید یکتا باشد |

## کلیدهای هر سایت
| کلید | پیش‌فرض | مناسب برای | توضیح |
|---|---|---|---|
| `name` | الزامی | همه | نام یکتا برای هشدارها و گزارش |
| `type` | `http` | همه | `http` یا `tcp` یا `ping` |
| `url` | – | http | آدرس کامل (الزامی) |
| `host` | – | tcp، ping | نام میزبان یا IP (الزامی) |
| `port` | – | tcp | پورت (الزامی) |
| `method` | `GET` | http | متد HTTP |
| `headers` | `{}` | http | هدرهای درخواست |
| `body` | – | http | بدنه درخواست (رشته) |
| `expected_status` | هر 2xx | http | فهرستی مثل `[200, 301]` |
| `max_redirects` | `5` | http | حداکثر تعداد ریدایرکت قابل دنبال‌کردن |
| `max_response_ms` | خاموش | همه | کندتر از این مقدار یعنی **شکست** |
| `slow_ms` | خاموش | همه | کندتر از این (ولی موفق) یعنی **degraded** |
| `timeout` | `10` | همه | ثانیه |
| `down_after` | `2` | همه | تعداد شکست پشت‌سرهم قبل از down شدن |
| `interval` | `5` | همه | فاصله بررسی‌ها به دقیقه (پایین‌تر ببینید) |
| `tags` | `[]` | همه | برچسب آزاد، مثلاً `[prod, db]`. برای `--tag` و به‌صورت `{tags}` در پیام‌ها |
| `ssl_warn_days` | خاموش | http | وقتی گواهی https کمتر از این تعداد روز اعتبار دارد هشدار بده؛ گواهی منقضی‌شده شکست حساب می‌شود. روی Cloudflare در دسترس نیست |
| `remind_every` | `0` (خاموش) | همه | دقیقه‌های بین هشدارهای تکراری «هنوز down است» (فاصله هشدارهای تکراری گواهی را هم تعیین می‌کند) |
| `notify` | سراسری | همه | جایگزین `notify` سراسری برای همین سایت |
| `messages` | سراسری | همه | جایگزین متن پیام‌ها فقط برای همین سایت |

## وضعیت و هشدار
- بررسی موفق یعنی `up`؛ اگر حداقل `slow_ms` طول کشیده باشد `degraded`.
- بررسی ناموفق فقط بعد از `down_after` شکست پشت‌سرهم سایت را `down` می‌کند. قطعی‌های کوتاه هشدار نمی‌سازند.
- هشدار **فقط هنگام تغییر وضعیت** ارسال می‌شود: `down`، `degraded` یا `up` (بازگشت؛ پیام می‌گوید چند دقیقه مشکل بوده است).
- `events` مشخص می‌کند کدام‌یک از `down`، `up`، `degraded`، `ssl_warn` ارسال شود (یادآوری تکراری «هنوز down است» در حکم `down` است). `notify` سطح سایت، `notify` سراسری را کامل جایگزین می‌کند (با `events` آن).
- خطای ارسال هشدار (نبودن برنامه، آدرس اشتباه) در stderr چاپ می‌شود و اجرا را متوقف نمی‌کند.

## یادآوری و گواهی
- `remind_every: 60` تا وقتی سایت down است هر ۶۰ دقیقه پیام `reminder` می‌فرستد. مقدار `0` (پیش‌فرض) فقط اولین هشدار `down` را می‌فرستد.
- `ssl_warn_days: 14` در هر بررسی گواهی https را می‌خواند. وقتی کمتر از ۱۴ روز مانده باشد هشدار `ssl_warn` می‌آید، حداکثر روزی یک‌بار (یا هر `remind_every` دقیقه اگر تنظیم شده باشد). اگر گواهی منقضی شده باشد بررسی با پیام `TLS certificate has expired` شکست می‌خورد و مثل `down` معمولی است.
- کلید ناشناخته در هر جای فایل خطا است، پس اشتباه تایپی در `validate` پیدا می‌شود.

## برچسب و وضعیت
به سایت‌ها `tags: [prod]` بدهید و دستورها را با `--tag prod` محدود کنید (`run`، `status`، `report`).
دستور `pulsecheck status` وضعیت فعلی همه سایت‌ها را چاپ می‌کند (`--json` برای اسکریپت، `--md` برای جدول مارک‌دان، مثلاً برای افزودن به `$GITHUB_STEP_SUMMARY`). داشبوردی در کار نیست؛ این همان نمای وضعیت است. روی Vercel آدرس `GET /api/status` و روی Cloudflare آدرس `GET /status` است (هر دو توکن می‌خواهند، بخش [سرورلس](FA-Serverless)).

## بازه بررسی (interval)
اینکه pulsecheck هر چند دقیقه اجرا شود را زمان‌بند شما تعیین می‌کند؛ `interval` فقط سایت‌هایی را که تازه بررسی شده‌اند رد می‌کند. مثلاً اجرای هر ۵ دقیقه، و برای یک بررسی سنگین `interval: 60` تا ساعتی یک‌بار اجرا شود. یک دقیقه تلورانس برای تأخیر زمان‌بند در نظر گرفته می‌شود، پس `interval: 5` با زمان‌بندی ۵ دقیقه‌ای در هر اجرا بررسی می‌کند.

## بازه نگهداری (maintenance)
زمان‌ها **UTC** هستند. `start` به شکل `"HH:MM"` (هر روز) یا `"DAY HH:MM"` با `MON TUE WED THU FRI SAT SUN` است. `duration` به دقیقه است و می‌تواند از نیمه‌شب عبور کند. خالی‌بودن `sites` یعنی همه سایت‌ها. بررسی‌ها انجام و ثبت می‌شوند، اما هشدارهای این بازه حذف می‌شوند و بعداً ارسال نمی‌شوند.

## پیام‌ها
هر متن هشدار یک کلید دارد. کد فقط از همین کلیدها استفاده می‌کند و هر کدام را می‌توانید زیر `messages:` تغییر دهید (سراسری یا داخل یک سایت). کلیدهایی که ننویسید متن داخلی خود را نگه می‌دارند.

| کلید | زمان ارسال | متن داخلی |
|---|---|---|
| `down` | سایت down شد | `🔴 {site} is DOWN: {error}` |
| `degraded` | سایت بالاست ولی کند است | `🟡 {site} is slow ({ms}ms)` |
| `up` | سایت برگشت | `🟢 {site} is UP ({ms}ms) after {minutes}m` |
| `reminder` | سایت بعد از `remind_every` هنوز down است | `🔴 {site} is still DOWN after {minutes}m: {error}` |
| `ssl_warn` | گواهی به‌زودی منقضی می‌شود | `🔒 {site}: TLS certificate expires in {days} days` |
| `test` | `pulsecheck test-notify` | `pulsecheck test notification` |

جانگهدارها: `{site}` نام سایت، `{event}` (`down`/`degraded`/`up`)، `{error}` دلیل شکست (در حالت موفق خالی)، `{ms}` زمان پاسخ، `{minutes}` دقیقه‌های گذشته از آخرین تغییر وضعیت، `{status}` کد وضعیت HTTP (برای tcp/ping خالی)، `{tags}` برچسب‌های سایت با کاما، `{days}` روزهای مانده تا انقضای گواهی (فقط در `ssl_warn`). برای آکولاد واقعی `{{` و `}}` بنویسید. کلید یا جانگهدار ناشناخته در `validate` رد می‌شود. اولویت: `messages` سایت، بعد `messages` سراسری، بعد متن داخلی.

```yaml
messages:
  down: "ALERT {site} unreachable ({error})"
  up: "{site} recovered after {minutes} min"
sites:
  - name: payments
    url: https://pay.example.com
    messages: {down: "💳 payments DOWN, page on-call"}
```

## OpenTelemetry
با `otel:` هر اجرا به یک OpenTelemetry collector (یا هر سرویسی که OTLP/HTTP JSON بپذیرد، یعنی مثل وب‌هوک) فرستاده می‌شود. بسته OpenTelemetry لازم نیست و روی همه پلتفرم‌ها کار می‌کند.

```yaml
otel:
  endpoint: https://otel-collector.example.com:4318   # /v1/metrics و /v1/logs به آن اضافه می‌شود
  headers: {Authorization: "Bearer ${OTEL_TOKEN}"}
  resource: {env: prod}        # ویژگی‌های اضافه resource؛ service.name پیش‌فرض "pulsecheck" است
  # service_name: pulsecheck
  # metrics: true              # برای هر بررسی: pulsecheck.up (۱/۰)، .response_time (ms)، .http.status_code، .ssl.days_remaining
  # logs: true                 # یک رکورد لاگ برای هر هشدار (ERROR برای down، WARN برای کند/گواهی، INFO برای بازگشت)
```
ویژگی‌های متریک: `site`، `type`، `state` (`up`/`down`/`degraded`) و `tags`. ارسال ناموفق در stderr چاپ می‌شود و اجرا را خراب نمی‌کند. `pulsecheck test-notify` یک رکورد لاگ آزمایشی به endpoint می‌فرستد.

## گزارش
`pulsecheck report` برای روز / هفته / ماه / سال این موارد را نشان می‌دهد: درصد آپتایم، میانگین و p95 زمان پاسخ بررسی‌های موفق، و تعداد بررسی‌ها. `--json` همین داده را برای اسکریپت‌ها چاپ می‌کند. روی Vercel/Cloudflare ذخیره‌ساز فقط جمع روزانه نگه می‌دارد، پس `report` در آن‌ها p95 ندارد و ۹۰ روز اخیر را پوشش می‌دهد.

</div>
