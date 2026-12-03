# ممیزی اولیه پایداری برای Android 10 و ARM 32-bit

## وضعیت فعلی

این ممیزی روی commit `06b2eea`، تگ `v2.2.6`، انجام شد. مخزن دو موتور پخش دارد: libmpv و AndroidX Media3. مسیرهای GPU، MediaCodec، Vulkan، libplacebo و frame interpolation در هر دو موتور با هم درگیر هستند؛ بنابراین اضافه‌کردن کتابخانه بدون تعیین مرز مالکیت منابع می‌تواند ناپایداری را بیشتر کند.

AAR فعلی `app/libs/mpvlib.aar` برای `armeabi-v7a`، `libmpv.so`، کتابخانه‌های FFmpeg، `libc++_shared.so` و `libudfread.so` را دارد. خود `libmpv.so` در این ABI یک ELF32 از نوع ARM است و به `libvulkan.so` نیز وابستگی دارد. وجود این وابستگی به معنی مناسب‌بودن Vulkan برای همه دستگاه‌های Android 10 نیست.

خروجی پروژه اکنون فقط ۳۲بیتی و محدود به `armeabi-v7a` است. پوشه‌ها و entryهای بسته‌بندی‌شده `arm64-v8a`، `x86` و `x86_64` از AARهای موجود و `jniLibs` حذف شده‌اند. dependencyهای native مربوط به ABIهای دیگر نیز از Gradle حذف شده‌اند.

کد فعلی برای تشخیص Vulkan حداقل Android 13 و Vulkan 1.3 را می‌خواهد، پس روی Android 10 مسیر Vulkan باید غیرفعال بماند. مسئله مهم‌تر این بود که انتخاب `gpu-next` و Native Media3 Flow تا قبل از patch، به ۶۴بیتی‌بودن فرآیند وابسته نبود. این دو مسیر چندین سطح native/GPU و SurfaceTexture را هم‌زمان درگیر می‌کنند و روی فرآیند ۳۲بیتی ریسک فشار آدرس، allocation و lifetime بالاتری دارند.

## تغییر اعمال‌شده

در `RendererBackendPolicy` دو policy جدید اضافه شد:

- فرآیند ۳۲بیتی دیگر `gpu-next` را فعال نمی‌کند و به legacy GPU/OpenGL می‌رود.
- فرآیند ۳۲بیتی Native Media3 frame interpolation را opt-in نمی‌کند.
- در فرآیند ۶۴بیتی رفتار opt-in قبلی حفظ شده است.
- مسیر `mediacodec-copy` حذف یا خاموش نشده است؛ بنابراین hardware decoding هنوز قابل استفاده است، اما از direct-import پرریسک جدا می‌ماند.

برای جلوگیری از regression، تست‌های policy برای هر دو حالت ۳۲ و ۶۴بیتی اضافه شد.

## اعتبارسنجی انجام‌شده

`git diff --check` بدون خطا اجرا شد. تلاش برای اجرای `:app:assembleNoVulkanDebug -PtargetAbi=armeabi-v7a` تا مرحله build شروع شد، اما محیط فعلی Android SDK/NDK ندارد و Gradle با خطای `SDK location not found` متوقف شد. بنابراین تست native و نصب روی دستگاه هنوز انجام نشده است.

## گام بعدی پیشنهادی

1. روی یک دستگاه واقعی Android 10 و ABI `armeabi-v7a`، build فقط با `noVulkan` و `targetAbi=armeabi-v7a` نصب شود.
2. تست طولانی با H.264، HEVC، فایل MKV دارای ASS، seek پیاپی، تغییر orientation، ورود/خروج PiP و بازگشت از background انجام شود.
3. برای هر crash، `logcat -b all` و tombstone همان اجرا نگه‌داری شود؛ بدون native signature نباید FFmpeg یا کتابخانه جدید اضافه کرد.
4. بعد از تثبیت مسیر ۳۲بیتی، بهینه‌سازی allocation و lifecycle موتور MPV جدا از مسیر Media3 انجام شود.
5. فقط در صورت اثبات مشکل مشخص، وابستگی جدید اضافه شود؛ اولویت با patch در lifecycle، decoder policy و buffer ownership است، نه افزایش تعداد کتابخانه‌ها.

در buildهای بعدی، درخواست هر ABI غیر۳۲بیتی توسط Gradle رد می‌شود تا artifact شصت‌وچهاربیتی به‌صورت تصادفی دوباره وارد APK نشود.

این patch عمداً ظاهر رابط کاربری را تغییر نمی‌دهد. پوسته جدید باید بعد از قفل‌شدن pipeline پخش ساخته شود تا انیمیشن‌ها، blur و compositing روی دستگاه ضعیف دوباره عامل افت فریم یا فشار حافظه نشوند.


## حذف مسیر Media3 FFmpeg arm64

ماژول سفارشی `media3-decoder-ffmpeg` و workflow قدیمیِ runtime غیرهدف حذف شدند؛ این ماژول برای build ۳۲بیتی قابل استفاده نبود. پخش Native Media3 اکنون به decoderهای platform متکی است و در صورت خطا باید از مسیر MPV پایدار استفاده شود.
