<div dir="rtl" align="right">

# دستورها

**زبان:** [English](Commands) · فارسی

```
pulsecheck [-c FILE] <command>
```
بدون `-c` ابتدا `./pulsecheck.yml` و بعد `~/.config/pulsecheck/pulsecheck.yml` استفاده می‌شود. فایل `.env` **کنار فایل تنظیم** خودکار خوانده می‌شود (متغیرهایی که از قبل در محیط تنظیم شده‌اند اولویت دارند؛ خط‌های خالی `KEY=` تنظیم‌نشده حساب می‌شوند).

| دستور | کار |
|---|---|
| `pulsecheck help [command]` | راهنما برای همه چیز یا یک دستور (`-h` هم کار می‌کند) |
| `pulsecheck init` | راه‌اندازی اولیه روی لینوکس (پایین) |
| `pulsecheck env` | فایل `.env` را در ویرایشگر باز می‌کند |
| `pulsecheck validate` | فایل تنظیم و آدرس‌های هشدار را بررسی می‌کند |
| `pulsecheck test-notify` | پیام آزمایشی به **همه** کانال‌های هشدار می‌فرستد |
| `pulsecheck run` | سایت‌هایی که نوبتشان است را بررسی می‌کند (`--force`، `--tag`، `--fail-on-down`) |
| `pulsecheck status` | وضعیت فعلی همه سایت‌ها (`--json`، `--md`، `--tag`) |
| `pulsecheck report` | درصد آپتایم و زمان پاسخ (`--json`، `--tag`) |
| `pulsecheck update` | pulsecheck را به‌روز می‌کند (`--check` فقط نسخه‌ها را مقایسه می‌کند) |
| `pulsecheck --version` | نسخه را چاپ می‌کند |

## init
هر چیزی که کاربر تازه لازم دارد را می‌سازد و قبل از دو تغییر سیستمی می‌پرسد:
1. فایل `~/.config/pulsecheck/pulsecheck.yml` از روی نمونه داخلی (فایل وضعیت زیر `~/.local/state/pulsecheck/`). تنظیم موجود هرگز بدون `--force` بازنویسی نمی‌شود.
2. فایل `~/.config/pulsecheck/.env` (دسترسی ۶۰۰) با یک خط خالی برای هر `${VAR}` که تنظیمات استفاده می‌کند.
3. **shoutrrr**: اگر Docker کار کند پیشنهاد می‌دهد image را بگیرد؛ وگرنه پیشنهاد می‌دهد فایل اجرایی (با بررسی checksum) را در `~/.local/bin` دانلود کند.
4. **یک cron job** (پیش‌فرض `*/5 * * * *`) در crontab کاربر، داخل یک بلوک علامت‌دار، با `flock` تا اجراها هم‌پوشانی نکنند. خروجی در `~/.local/state/pulsecheck/run.log` می‌رود.

گزینه‌ها: `-y/--yes` (بدون سؤال)، `--no-cron`، `--no-download`، `--cron "*/10 * * * *"`، `--force` و `--remove-cron` (فقط بلوکی را که init اضافه کرده حذف می‌کند). اجرای دوباره init بلوک را جایگزین می‌کند و بلوک دوم نمی‌سازد. لینوکس و برنامه `crontab` (بسته `cron`) لازم است.

## env
فایل `~/.config/pulsecheck/.env` را در `$VISUAL`، `$EDITOR` یا `nano`/`vim`/`vi` باز می‌کند و اگر نباشد می‌سازد. بعد از بستن ویرایشگر متغیرهایی را که تنظیمات استفاده می‌کند و هنوز خالی‌اند فهرست می‌کند. `pulsecheck env --path` فقط مسیر را چاپ می‌کند. cron job هم این فایل را می‌خواند، پس لازم نیست رمزها را در crontab بنویسید.

## validate
تنظیمات را می‌خواند (کلید ناشناخته و مقدار نادرست خطا است)، خلاصه چاپ می‌کند، اگر آدرس هشدار نباشد هشدار می‌دهد و از shoutrrr می‌خواهد هر آدرس هشدار را تأیید کند (`--no-verify` این را رد می‌کند). رمزها هرگز چاپ نمی‌شوند: کانال‌ها به شکل `telegram://***` نشان داده می‌شوند.

## test-notify
پیام `test` را به آدرس‌های هشدار سراسری و آدرس‌های `notify` سطح سایت (هر کدام یک‌بار) و در صورت تنظیم به endpoint مربوط به OpenTelemetry می‌فرستد. برای هر کانال `sent` یا `FAILED` همراه دلیل چاپ می‌شود؛ اگر یکی شکست بخورد کد خروج ۱ است.

## update
می‌فهمد pulsecheck چگونه نصب شده و ارتقای مناسب را اجرا می‌کند: `uv tool upgrade pulsecheckcli`، `pipx upgrade pulsecheckcli`، `git pull` برای clone ساخته‌شده با `install.sh` یا `pip install --upgrade pulsecheckcli`. دستور را قبل از اجرا چاپ می‌کند.

## نصب از PyPI
بعد از انتشار اولین نسخه: `uv tool install pulsecheckcli` (یا `pipx install pulsecheckcli`) و بعد `pulsecheck init`. پروژه PyPI با نام `pulsecheckcli` است؛ دستور همچنان `pulsecheck` است. نسخه‌ها از گیت‌هاب با PyPI Trusted Publisher منتشر می‌شوند (هیچ توکنی ذخیره نمی‌شود).

</div>
