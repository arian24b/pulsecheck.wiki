<div dir="rtl" align="right">

# مرجع YAML

**زبان:** [English](YAML-Reference) · فارسی

هر کلید `pulsecheck.yml` با نوع، مقدار پیش‌فرض و قواعدش. توضیح و دستورپخت‌ها در صفحه [تنظیمات](FA-Configuration) است. کلید ناشناخته در هر جا **خطا** است (`pulsecheck validate` نام کلید و جایش را می‌گوید).

## قواعد فایل
| قاعده | توضیح |
|---|---|
| مسیر | `-c FILE`، وگرنه `./pulsecheck.yml`، وگرنه `~/.config/pulsecheck/pulsecheck.yml` |
| قالب | YAML. JSON هم پذیرفته می‌شود (Worker کلودفلر JSON می‌گیرد) |
| `${NAME}` | در هر **مقدار** رشته‌ای (داخل لیست و mapping هم؛ نه در کلیدها) با متغیر محیطی `NAME` جایگزین می‌شود. متغیر تنظیم‌نشده خطا است (خط خالی `KEY=` در `.env` تنظیم‌نشده حساب می‌شود). قالب مقدار پیش‌فرض (`${X:-y}`) وجود ندارد |
| `.env` | ابتدا `<پوشه فایل تنظیم>/.env` خوانده می‌شود (`KEY=value`؛ توضیح با `#`؛ کوتیشن و `export` مجاز). متغیرهای واقعی محیط اولویت دارند. مقدار خالی تنظیم‌نشده است |
| نوع‌ها | `int` هم `5` و هم `"5"` را می‌پذیرد، `true` را نه. `str` متن یا عدد می‌پذیرد. لیست باید لیست و mapping باید mapping باشد |
| mapping درون‌خطی | داخل `{ ... }` مقدارهایی که `${VAR}` دارند را در کوتیشن بگذارید: `{url: "https://x/${T}"}` |

## سطح اول
| کلید | نوع | پیش‌فرض | توضیح |
|---|---|---|---|
| `sites` | لیست [site](#sites) | **الزامی** | بررسی‌ها. `name` باید یکتا باشد |
| `defaults` | mapping | `{}` | هر کلید سایت؛ زیر همه سایت‌ها ادغام می‌شود. مقدار خود سایت جایگزین می‌شود (ادغام عمیق نیست: `headers` سایت، `headers` پیش‌فرض را کامل عوض می‌کند) |
| `notify` | [notify](#notify) | بدون آدرس | مقصدهای سراسری هشدار |
| `messages` | mapping | داخلی | متن هشدارها، [messages](#messages) |
| `maintenance` | لیست [maintenance](#maintenance) | `[]` | بازه‌هایی که هشدار را متوقف می‌کنند |
| `otel` | [otel](#otel) | خاموش | خروجی OpenTelemetry |
| `state_file` | str | `pulsecheck.db` | فایل SQLite (فقط CLI). `~` باز می‌شود؛ مسیر نسبی نسبت به پوشه فایل تنظیم است تا cron همان فایل را پیدا کند. روی Vercel/Cloudflare نادیده گرفته می‌شود |
| `shoutrrr_bin` | str | `auto` | `auto` = image داکر اگر `docker info` کار کند، وگرنه فایل اجرایی `shoutrrr`؛ `docker` = همیشه image؛ هر مقدار دیگر = مسیر فایل اجرایی. روی Cloudflare نادیده گرفته می‌شود |
| `shoutrrr_image` | str | `nickfedor/shoutrrr:0.21.2` | image در حالت `auto`/`docker` |

## notify
| کلید | نوع | پیش‌فرض | توضیح |
|---|---|---|---|
| `urls` | لیست str | `[]` | آدرس‌های shoutrrr (صفحه [اعلان‌ها](FA-Notifications)) |
| `events` | لیست str | هر چهار | کدام هشدارها ارسال شود: `down`، `up`، `degraded`، `ssl_warn`. یادآوری تکراری «هنوز down است» در حکم `down` است |

`notify` سطح سایت، `notify` سراسری را **کامل جایگزین** می‌کند (با `events`).

## sites
کلیدهای مشترک (همه نوع‌ها):
| کلید | نوع | پیش‌فرض | توضیح |
|---|---|---|---|
| `name` | str | **الزامی** | یکتا؛ در هشدار، status و گزارش استفاده می‌شود |
| `type` | `http` \| `tcp` \| `ping` | `http` | چه چیزی بررسی شود |
| `timeout` | int (ثانیه) | `10` | برای هر بررسی (اتصال / درخواست / انتظار ping) |
| `down_after` | int | `2` | تعداد شکست پشت‌سرهم قبل از `down` شدن و ارسال اولین هشدار |
| `interval` | int (دقیقه) | `5` | حداقل فاصله بین بررسی‌های این سایت. اگر آخرین بررسی کمتر از `interval` دقیقه منهای ۱ دقیقه پیش بوده باشد اجرا سایت را رد می‌کند (یک دقیقه برای تأخیر زمان‌بند است) |
| `max_response_ms` | int \| null | خاموش | بررسی موفقی که کندتر از این باشد **شکست** حساب می‌شود |
| `slow_ms` | int \| null | خاموش | بررسی موفقی که حداقل این‌قدر کند باشد `degraded` است (هنگام تغییر هشدار `degraded` می‌رود) |
| `remind_every` | int (دقیقه) | `0` (خاموش) | تا وقتی down است هشدار را (کلید پیام `reminder`) هر N دقیقه تکرار کن. حداقل فاصله هشدارهای گواهی هم هست (پیش‌فرض روزی یک‌بار) |
| `tags` | لیست str | `[]` | برچسب برای `--tag` و `{tags}` در پیام‌ها و متریک‌ها |
| `notify` | [notify](#notify) \| null | سراسری | مقصدهای هشدار مخصوص سایت |
| `messages` | mapping | `{}` | متن هشدار مخصوص سایت (بر `messages` سراسری غلبه دارد) |

### type: http
| کلید | نوع | پیش‌فرض | توضیح |
|---|---|---|---|
| `url` | str | **الزامی** | آدرس `http://` یا `https://` |
| `method` | str | `GET` | متد HTTP |
| `headers` | mapping str←str | `{}` | هدرهای درخواست |
| `body` | str \| null | ندارد | بدنه درخواست (روی Cloudflare برای `GET`/`HEAD` نادیده گرفته می‌شود) |
| `expected_status` | لیست int | `[]` | کدهایی که up حساب می‌شوند. خالی = هر 2xx. ابتدا ریدایرکت‌ها دنبال می‌شوند، پس کد **نهایی** سنجیده می‌شود |
| `max_redirects` | int | `5` | تعداد ریدایرکت قابل دنبال‌کردن (CLI/Vercel؛ روی Cloudflare نادیده گرفته می‌شود) |
| `ssl_warn_days` | int \| null | خاموش | فقط https. وقتی گواهی در **کمتر** از این تعداد روز منقضی می‌شود هشدار بده (حداکثر روزی یک‌بار یا طبق `remind_every`)؛ گواهی منقضی‌شده بررسی را با `TLS certificate has expired` شکست می‌دهد. روی Cloudflare در دسترس نیست |

### type: tcp
| کلید | نوع | پیش‌فرض | توضیح |
|---|---|---|---|
| `host` | str | **الزامی** | نام یا IP |
| `port` | int | **الزامی** | پورت. up = اتصال باز شد. روی Cloudflare در دسترس نیست |

### type: ping
| کلید | نوع | پیش‌فرض | توضیح |
|---|---|---|---|
| `host` | str | **الزامی** | نام یا IP. دستور `ping -c 1 -W <timeout> <host>` (iputils لینوکس) اجرا می‌شود. روی Vercel و Cloudflare در دسترس نیست |

## messages
کلیدهای مجاز (غیر از این‌ها خطا است). کلید تنظیم‌نشده متن داخلی را نگه می‌دارد.
| کلید | زمان ارسال | داخلی |
|---|---|---|
| `down` | سایت down شد | `🔴 {site} is DOWN: {error}` |
| `reminder` | بعد از `remind_every` هنوز down است | `🔴 {site} is still DOWN after {minutes}m: {error}` |
| `degraded` | بالا ولی کند (`slow_ms`) | `🟡 {site} is slow ({ms}ms)` |
| `up` | برگشت | `🟢 {site} is UP ({ms}ms) after {minutes}m` |
| `ssl_warn` | گواهی به‌زودی منقضی می‌شود | `🔒 {site}: TLS certificate expires in {days} days` |
| `test` | `pulsecheck test-notify` | `pulsecheck test notification` |

جانگهدارها (غیر از این‌ها خطا است): `{site}` `{event}` `{error}` `{ms}` `{minutes}` `{status}` `{tags}` `{days}`. برای آکولاد واقعی `{{` و `}}` بنویسید. اولویت: `messages` سایت > `messages` سراسری > داخلی.

## maintenance
| کلید | نوع | پیش‌فرض | توضیح |
|---|---|---|---|
| `start` | str | **الزامی** | `"HH:MM"` (هر روز) یا `"DAY HH:MM"` با `MON TUE WED THU FRI SAT SUN`. به وقت **UTC** |
| `duration` | int (دقیقه) | **الزامی** | می‌تواند از نیمه‌شب عبور کند |
| `name` | str | `maintenance` | فقط برچسب |
| `sites` | لیست str | `[]` (همه) | نام سایت‌هایی که بازه برایشان است |

بررسی‌ها ادامه دارند و ذخیره می‌شوند؛ هشدارها (و رکوردهای لاگ OpenTelemetry) که داخل بازه ساخته شوند حذف می‌شوند و بعداً ارسال نمی‌شوند. متریک‌ها همچنان ارسال می‌شوند.

## otel
| کلید | نوع | پیش‌فرض | توضیح |
|---|---|---|---|
| `endpoint` | str | **الزامی** | آدرس پایه، مثلاً `https://collector:4318`. `/v1/metrics` و `/v1/logs` اضافه می‌شود |
| `headers` | mapping str←str | `{}` | هدرهای اضافه، مثلاً `Authorization` |
| `service_name` | str | `pulsecheck` | ویژگی resource به نام `service.name` |
| `resource` | mapping str←str | `{}` | ویژگی‌های بیشتر resource |
| `metrics` | bool | `true` | `pulsecheck.up`، `.response_time`، `.http.status_code`، `.ssl.days_remaining` |
| `logs` | bool | `true` | یک رکورد برای هر هشدار |

## ترکیب مقدارها
1. نتیجه بررسی **ok** است اگر انتقال کار کرده، کد مورد انتظار باشد و کندتر از `max_response_ms` نباشد.
2. ok و کندتر از `slow_ms` ← `degraded`؛ ok در غیر این صورت ← `up`؛ ok نباشد ← یک شکست حساب می‌شود و بعد از `down_after` شکست پشت‌سرهم سایت `down` می‌شود.
3. هشدار فقط وقتی می‌رود که وضعیت **تغییر** کند (یا یادآوری / هشدار گواهی موعدش رسیده باشد)، داخل بازه maintenance نباشد و رویدادش در `events` باشد.

## نمونه کامل
```yaml
state_file: pulsecheck.db
shoutrrr_bin: auto
shoutrrr_image: nickfedor/shoutrrr:0.21.2

notify:
  urls: ["telegram://${TG_TOKEN}@telegram?chats=${TG_CHAT}", "ntfy://ntfy.sh/${NTFY_TOPIC}"]
  events: [down, up, degraded, ssl_warn]

messages:
  down: "🔴 {site} is DOWN: {error}"
  up: "🟢 {site} recovered after {minutes} min"

otel:
  endpoint: https://otel-collector.example.com:4318
  headers: {Authorization: "Bearer ${OTEL_TOKEN}"}
  resource: {env: prod}

maintenance:
  - {name: weekly, start: "SUN 02:00", duration: 60, sites: [api]}

defaults: {timeout: 10, down_after: 2, interval: 5, slow_ms: 3000, remind_every: 60}

sites:
  - name: web
    url: https://example.com
    expected_status: [200, 301]
    max_response_ms: 10000
    ssl_warn_days: 14
    tags: [prod, web]
  - name: api
    url: https://api.example.com/health
    method: POST
    headers: {Authorization: "Bearer ${API_TOKEN}"}
    body: '{"ping": true}'
    max_redirects: 3
    notify: {urls: ["discord://${DISCORD_TOKEN}@${DISCORD_ID}"], events: [down, up]}
    messages: {down: "💳 api DOWN, page on-call: {error}"}
  - {name: db, type: tcp, host: db.internal, port: 5432, interval: 1}
  - {name: gateway, type: ping, host: 10.0.0.1}
```

## هر پلتفرم چه چیزی را پشتیبانی می‌کند
| کلید / قابلیت | CLI، CI، cron | Vercel | Cloudflare |
|---|---|---|---|
| `type: http` | بله | بله | بله (`max_redirects` نادیده) |
| `type: tcp` | بله | بله | رد می‌شود |
| `type: ping` | بله | رد می‌شود | رد می‌شود |
| `ssl_warn_days` | بله | بله | نادیده |
| `state_file`، `shoutrrr_bin`، `shoutrrr_image` | بله | نادیده | نادیده |
| `notify.urls` | هر آدرس shoutrrr | ۱۲ سرویس داخلی، بقیه با shoutrrr دانلودشده | ۱۲ سرویس داخلی |
| بقیه | بله | بله | بله |

## ورودی‌های دیگر
| نام | کاربرد |
|---|---|
| `XDG_CONFIG_HOME`، `XDG_STATE_HOME` | جایی که `init` تنظیمات / وضعیت و لاگ را می‌گذارد |
| `VISUAL`، `EDITOR` | `pulsecheck env` |
| `CRON_SECRET` | Vercel: توکن bearer برای `/api/cron` و `/api/status` |
| `STATUS_TOKEN` | Cloudflare: توکن bearer برای `/status` و `/run` |
| `KV_REST_API_URL`، `KV_REST_API_TOKEN` (یا `UPSTASH_REDIS_REST_URL`، `UPSTASH_REDIS_REST_TOKEN`) | ذخیره‌ساز وضعیت Vercel |
| `PULSECHECK_SOURCE` | `install.sh`: چیزی که `uv tool install` نصب می‌کند |

## کدهای خروج
| دستور | ۰ | ۱ |
|---|---|---|
| `run` | تمام شد | با `--fail-on-down`: حداقل یک سایت down است |
| `validate` | معتبر | یک آدرس هشدار را shoutrrr رد کرد (خطای تنظیم با پیام متوقف می‌شود) |
| `test-notify` | همه کانال‌ها کار کردند | حداقل یکی شکست خورد یا چیزی تنظیم نشده |
| `update` | انجام شد / به‌روز است | دستور ارتقا شکست خورد |

</div>
