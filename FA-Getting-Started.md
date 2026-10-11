<div dir="rtl" align="right">

# شروع سریع

**زبان:** [English](Getting-Started) · فارسی

## نصب
بسته در PyPI با نام **`pulsecheckcli`** است؛ دستوری که نصب می‌کند **`pulsecheck`** است.
```bash
uv tool install pulsecheckcli     # یا: pipx install pulsecheckcli   (بعد از اولین انتشار در PyPI)
pulsecheck init                   # تنظیمات + .env + shoutrrr + cron job
pulsecheck env                    # توکن‌ها را در فایل .env بنویسید
pulsecheck validate && pulsecheck test-notify
```
کار هر دستور در صفحه [دستورها](FA-Commands) و همه کلیدهای تنظیم در [مرجع YAML](FA-YAML-Reference) آمده است.

### یک دستور (لینوکس)
```bash
curl -fsSL https://raw.githubusercontent.com/arian24b/pulsecheck/main/install.sh | bash
```
در صورت نبودن `uv` آن را نصب می‌کند، `uv tool install --upgrade pulsecheckcli` را اجرا می‌کند (تا اولین انتشار در PyPI به‌جایش از مخزن گیت‌هاب نصب می‌کند) و بعد `pulsecheck init` را اجرا می‌کند. اگر ترمینال در دسترس باشد `init` قبل از دانلود shoutrrr و افزودن cron job می‌پرسد؛ بدون ترمینال با `--yes` اجرا می‌شود. آرگومان‌های اضافه به `init` می‌رسند: `... | bash -s -- --no-cron`. برای نصب چیز دیگری `PULSECHECK_SOURCE` را بگذارید، مثلاً `PULSECHECK_SOURCE=git+https://github.com/arian24b/pulsecheck@main`. برای ارتقا دوباره اجرایش کنید (یا `pulsecheck update`).

## نصب دستی
### پیش‌نیازها
- [uv](https://docs.astral.sh/uv/) (پایتون مناسب را خودش نصب می‌کند؛ پایتون ۳٫۱۲ تا ۳٫۱۵ پشتیبانی می‌شود و ۳٫۱۵ ترجیح داده می‌شود)
- Docker، **یا** فایل اجرایی `shoutrrr` در `PATH` (بخش [اعلان‌ها](FA-Notifications))
- دستور `ping` فقط اگر از `type: ping` استفاده می‌کنید (در لینوکس بسته `iputils-ping`)

### گرفتن کد
```bash
git clone https://github.com/arian24b/pulsecheck && cd pulsecheck
# یا در گیت‌هاب روی «Use this template» بزنید تا کپی مخصوص خودتان ساخته شود
uv sync
cp pulsecheck.example.yml pulsecheck.yml
```

## بررسی تنظیمات و هشدار
```bash
export TG_TOKEN=... TG_CHAT=@mychannel API_TOKEN=...   # هر ${متغیری} که در فایل دارید
uv run pulsecheck validate        # فایل را می‌خواند و خطاها را نشان می‌دهد
uv run pulsecheck test-notify     # پیام آزمایشی به آدرس‌های notify سراسری می‌فرستد
```

## اجرا
```bash
uv run pulsecheck run             # همه سایت‌هایی که نوبتشان است را بررسی می‌کند
uv run pulsecheck run --force     # interval هر سایت را نادیده می‌گیرد
uv run pulsecheck run --fail-on-down   # اگر سایتی down باشد کد خروج ۱ می‌دهد (در CI قرمز می‌شود)
uv run pulsecheck status          # وضعیت فعلی همه سایت‌ها (--json و --md)
uv run pulsecheck run --tag prod  # فقط سایت‌های با برچسب prod (برای status و report هم هست)
uv run pulsecheck report          # درصد آپتایم و زمان پاسخ
uv run pulsecheck report --json
uv run pulsecheck -c other.yml run     # فایل تنظیم دیگر (گزینه -c را قبل از دستور بنویسید)
```
خروجی برای هر سایت یک خط است، مثلاً `web: up 131ms`.

قدم بعد: [زمان‌بندی](FA-Scheduling).

</div>
