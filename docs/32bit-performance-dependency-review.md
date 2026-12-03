# بررسی کتابخانه‌ها و کارایی ۳۲بیتی

## نتیجه

برای Android 10 و پردازنده ARM 32-bit، dependency native جدید بدون بازسازی کامل برای `armeabi-v7a` پذیرفته نشد. چنین dependencyای می‌تواند دوباره `arm64-v8a` را وارد AAR کند یا با NDK/ABI پروژه ناسازگار شود.

زنجیره مرجع `mpv-android` همچنان از اجزای native شناخته‌شده‌ای مانند FFmpeg، libass، libplacebo و dav1d استفاده می‌کند و برای دستگاه‌های قدیمی خروجی `armeabi-v7a` دارد. این پروژه همین مسیر native را در AARهای موجود دارد؛ بنابراین کپی‌کردن کتابخانه دیگری از GitHub بدون بازسازی و آزمون روی دستگاه ۳۲بیتی ارزش ریسک ندارد.

Media3 رسمی نیز در پروژه باقی ماند. نسخه فعلی پروژه از Media3 استفاده می‌کند و ماژول سفارشی arm64-only `media3-decoder-ffmpeg` حذف شد تا build دوباره به native 64-bit وابسته نشود.

## تغییرات عملکردی اعمال‌شده

- `NativeMedia3Cache` از cache ثابت 512 MiB به cache متناسب با memory class دستگاه تغییر کرد؛ سقف عملی آن 64 تا 128 MiB است.
- `DefaultLoadControl` از buffer بسیار بزرگ 30/180 ثانیه و target 128 MiB به buffer سبک‌تر 15/90 ثانیه و target 32 MiB تغییر کرد.
- مسیر helper اجرایی FFmpeg که فقط arm64 بود غیرفعال شد و مسیر MediaMuxer/Android برای build ۳۲بیتی باقی ماند.
- baseline profile موجود پروژه حفظ شد؛ این profile مسیرهای Compose، startup، MPV و رابط کاربری را پوشش می‌دهد.

## منابع

- [1]: https://github.com/mpv-android/mpv-android/releases "mpv-android release notes and 32-bit APK guidance"
- [2]: https://github.com/mpv-android/mpv-android "mpv-android source and native dependency overview"
- [3]: https://developer.android.com/jetpack/androidx/releases/media3 "Official AndroidX Media3 release notes"
- [4]: https://developer.android.com/topic/performance/baselineprofiles/overview "Official Android Baseline Profiles documentation"
