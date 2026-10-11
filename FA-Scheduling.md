<div dir="rtl" align="right">

# زمان‌بندی

**زبان:** [English](Scheduling) · فارسی

pulsecheck یک‌بار اجرا می‌شود و تمام می‌شود. باید چیز دیگری هر چند دقیقه یک‌بار آن را راه بیندازد. یکی از روش‌های زیر را انتخاب کنید.

## GitHub Actions
1. در مخزن روی **Use this template** بزنید. کپی **خصوصی** بهتر است، چون `pulsecheck.yml` نام سرورهای شما را در خود دارد.
2. `pulsecheck.example.yml` را به `pulsecheck.yml` کپی کنید، ویرایش کنید و commit بزنید. توکن‌ها را به شکل `${VAR}` بنویسید.
3. هر متغیر را در Settings ← Secrets and variables ← Actions به‌عنوان secret اضافه کنید و اسمش را در بخش `env:` مرحله‌ی **Run checks** در `.github/workflows/monitor.yml` بیاورید. قالب `TG_TOKEN`، `TG_CHAT` و `API_TOKEN` را از قبل دارد.
4. یک‌بار از **Actions ← monitor ← Run workflow** اجرایش کنید.

چند نکته:
- workflow داخل خود مخزن قالب اجرا نمی‌شود (شرط `github.repository != 'arian24b/pulsecheck'`). اگر کپی‌تان را تغییر نام بدهید هم درست کار می‌کند.
- shoutrrr از image داکر اجرا می‌شود. Docker روی runnerهای اوبونتوی گیت‌هاب از قبل نصب است و چیزی لازم نیست نصب کنید.
- workflow خروجی `pulsecheck status --md` را در خلاصه‌ی اجرا می‌نویسد، پس هر اجرا بدون داشبورد وضعیت فعلی را نشان می‌دهد.
- وضعیت با `actions/cache` ذخیره می‌شود: جدیدترین مورد بازیابی می‌شود و بعد از هر اجرا دوباره ذخیره می‌شود. هیچ commitی زده نمی‌شود.
- گیت‌هاب ممکن است اجرای زمان‌بندی‌شده را چند دقیقه عقب بیندازد، و اگر ۶۰ روز در مخزن فعالیتی نباشد زمان‌بندی را غیرفعال می‌کند.

## GitLab CI
1. مخزن را در GitLab بگذارید و `pulsecheck.yml` خودتان را commit کنید.
2. در **Build ← Pipeline schedules ← New schedule** یک زمان‌بندی با cron برابر `*/5 * * * *` بسازید.
3. image این job داکر ندارد؛ برای همین `shoutrrr_bin: auto` از فایل اجرایی‌ای استفاده می‌کند که خود job دانلود می‌کند (`SHOUTRRR_VERSION` در `.gitlab-ci.yml`).
4. در **Settings ← CI/CD ← Variables** همه‌ی `${VAR}`‌های فایل را اضافه کنید و رمزها را mask کنید.
5. job فقط برای pipelineهای زمان‌بندی‌شده اجرا می‌شود و `pulsecheck.db` را با یک کلید ثابت cache می‌کند. اگر runnerهای شما cache مشترک ندارند، وضعیت بین اجراها از بین می‌رود (بخش [عیب‌یابی](FA-Troubleshooting)).

## Vercel و Cloudflare Workers
هر دو cron و محدودیت‌های خودشان را دارند؛ مثلاً در Vercel Hobby فقط روزی یک اجرا ممکن است و در Cloudflare رایگان هر اجرای cron ۱۰ میلی‌ثانیه CPU دارد. راه‌اندازی و همه‌ی محدودیت‌ها در [سرورلس](FA-Serverless) آمده است.

## cron لینوکس
ساده‌ترین راه این است که `pulsecheck init` خودش cron job را اضافه کند (بخش [دستورها](FA-Commands)). اگر می‌خواهید دستی بنویسید، در `crontab -e` این خط را بگذارید:
```bash
*/5 * * * * PATH="$HOME/.local/bin:/usr/local/bin:/usr/bin:/bin" flock -n /tmp/pulsecheck.lock pulsecheck run >> $HOME/pulsecheck.log 2>&1
```
pulsecheck فایل `~/.config/pulsecheck/pulsecheck.yml` و `.env` کنار آن را خودش پیدا می‌کند، پس هیچ رمزی در crontab نمی‌رود. وضعیت در `state_file` روی دیسک می‌ماند و `flock -n` جلوی هم‌پوشانی اجراها را می‌گیرد.

</div>
