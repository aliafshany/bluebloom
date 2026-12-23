<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="نماد Blue Bloom">
</p>

<h1 align="center">Blue Bloom</h1>

<p align="center" dir="rtl">صدای بلوتوث باکیفیت برای مک شما</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <b>فارسی</b></p>

<div dir="rtl">

خود macOS صدا را فقط با AAC یا SBC به هدفون بلوتوث می‌فرستد. برنامهٔ Blue Bloom در نوار منو می‌نشیند و از بهترین کدکی که هدفون شما دارد استفاده می‌کند: **LDAC، LHDC V5، aptX HD، aptX، AAC یا SBC**.

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/panel-dark.png">
    <img src="docs/images/panel-light.png" width="348" alt="پنل Blue Bloom در نوار منو">
  </picture>
</p>

<div dir="rtl">

## دربارهٔ این نسخه

این یک نسخهٔ **غیررسمی** از [Blue Bloom](https://github.com/jonathanlu98/bluebloom) است که قطعی‌های کوتاه صدا را در LDAC با نرخ ‎606 kbps کمتر می‌کند:

- وقتی بلوتوث شلوغ می‌شود، کیفیت برای چند ثانیه کمی پایین می‌آید تا صدا کمتر قطع شود، و بعد خودش برمی‌گردد.
- هدفون دیگر بی‌دلیل در حالت تماس گیر نمی‌کند.
- اگر اتصال هدفون هنگام وصل شدن قطع شود، برنامه خودش دوباره وصل می‌شود تا صدا در دقیقه‌های اول خراب نباشد (فقط در نسخهٔ جدید برای مک‌های Apple silicon).
- با بستن برنامه، هدفون دوباره به macOS وصل می‌شود.
- از کدک SSC سامسونگ (Galaxy Buds) به‌صورت آزمایشی پشتیبانی می‌کند. این بخش هنوز روی Galaxy Buds واقعی امتحان نشده است.

این نسخه فقط با Sony WH-1000XM5 روی یک مک‌بوک پرو M2 آزمایش شده است. در آن آزمایش، هنگام شلوغی بلوتوث، وقفه‌های 50 میلی‌ثانیه‌ای یا بیشتر 83 درصد کمتر شد، ولی کاملاً از بین نرفت. جزئیات در [README انگلیسی](README.md#measurements) هست.

## نصب

به macOS 14.2 یا جدیدتر نیاز دارید.

1. فایل `BlueBloom-1.2.0-ali.2-arm64.dmg` را از [صفحهٔ دانلود](https://github.com/aliafshany/bluebloom/releases/tag/v1.2.0-ali.2) بگیرید (برای مک‌های اینتل، [نسخهٔ قبلی](https://github.com/aliafshany/bluebloom/releases/tag/v1.2.0-ali.1))، باز کنید و برنامه را به پوشهٔ Applications بکشید.
2. برنامه را باز کنید. macOS بار اول جلوی آن را می‌گیرد؛ به **System Settings › Privacy & Security** بروید و **Open Anyway** را بزنید.
3. اجازهٔ بلوتوث را بدهید و دستگاه صوتی Blue Bloom را نصب کنید. برای این کار یک بار رمز مدیر مک را می‌خواهد.

## استفاده

روی نماد Blue Bloom در نوار منو کلیک کنید، هدفون را انتخاب کنید و اگر خواستید کدک یا کیفیت را تغییر دهید. محیط برنامه فعلاً فارسی نیست.

- **میکروفون هدفون:** برای تماس با هدفون، گزینهٔ **Use the headphones for calls** را در **Settings › Audio › Playback** روشن کنید.
- **اگر صدا قطع می‌شود:** کیفیت را روی **Adaptive** بگذارید.
- **حذف برنامه:** از **Settings › Advanced › Uninstall Blue Bloom…‎** استفاده کنید.

با به‌روزرسانی macOS ممکن است برنامه از کار بیفتد. در این صورت آن را خاموش کنید یا ببندید.

## ساخت از کد منبع

به Xcode 26 یا جدیدتر و Bazelisk نیاز دارید (`brew install bazelisk`).

</div>

```sh
git clone -b v1.2.0-ali.2 https://github.com/aliafshany/bluebloom.git
cd bluebloom
tools/install-app.sh
```

<div dir="rtl">

## گزارش مشکل

درست بعد از مشکل، از **Settings › Advanced › Export Diagnostics…‎** فایل گزارش را بگیرید و آن را در [بخش Issues](https://github.com/aliafshany/bluebloom/issues/new/choose) بفرستید.

## مجوز

این برنامه با [مجوز MIT](LICENSE) منتشر شده و بدون ضمانت است. مجوز کدهای دیگران در [`third_party/README.md`](third_party/README.md) آمده است.

</div>
