# LocalClicker

A Windows auto clicker and input-macro recorder — clicks at a precise interval, records
your real mouse and keyboard input and replays it, and updates itself.

**[⬇ Download the latest version](https://github.com/ix98/LocalClicker/releases/latest)**

Windows 10/11, 64-bit. No .NET runtime needed — everything is bundled.

---

## Features

- **Timer** — interval from milliseconds to hours, with optional random jitter. Live CPS
  readout. Left, middle or right button, single/double/triple click, or hold mode.
- **A key instead of a click** — bind any keyboard key to fire on the interval.
- **Click locations** — walk the cursor through a list of points, clicking each in turn.
- **Macro recorder** — records real mouse and keyboard input and replays it at 0.25×–4×
  speed, with repeat counts and time limits. Saves as `.lcmacro` files.
- **Global hotkeys** — work while any other app has focus. Rebindable.
- **Arabic and English** interface, right-to-left aware.
- **Automatic updates** — checks on startup and installs with one click.

## Default hotkeys

| Action | Key |
| --- | --- |
| Start / stop clicking | `F6` |
| Start / stop recording | `F8` |
| Start / stop playback | `F9` |

All three are rebindable in Settings. Numpad keys work too, but Windows only reports
them while Num Lock is on — a keypad binding goes quiet the moment you switch it off.

## Updates

The app checks this page for a newer release two seconds after it opens, and asks before
downloading anything. You can turn the check off in **Settings → Check for updates on
startup**, and run it manually from **About → Check for updates**.

## Settings

Stored in `%APPDATA%\LocalClicker\settings.json`, outside the install folder. Upgrades
leave the file alone. Uninstalling asks whether to delete it as well — the default is
**No**, so your hotkeys and preferences survive unless you say otherwise.

---

<div dir="rtl">

# LocalClicker — بالعربية

برنامج نقر تلقائي ومسجّل ماكرو لويندوز: ينقر بفاصل زمني دقيق، ويسجّل حركة الفأرة
والكيبورد الحقيقية ثم يعيد تشغيلها، ويحدّث نفسه تلقائياً.

**[⬇ تحميل آخر إصدار](https://github.com/ix98/LocalClicker/releases/latest)**

ويندوز 10/11 بنواة 64 بت. لا يحتاج تثبيت .NET — كل شيء مضمّن.

## المزايا

- **المؤقّت** — فاصل زمني من الأجزاء من الثانية إلى الساعات، مع عشوائية اختيارية،
  وعدّاد نقرات في الثانية. زر أيسر أو أوسط أو أيمن، نقرة مفردة أو مزدوجة أو ثلاثية،
  أو وضع الضغط المستمر.
- **مفتاح بدل النقر** — اربط أي مفتاح من الكيبورد ليُضغط بدل زر الفأرة.
- **مواقع النقر** — يتنقّل المؤشّر بين نقاط محدّدة وينقر عند كل واحدة.
- **مسجّل الماكرو** — يسجّل الإدخال الحقيقي ويعيده بسرعة من 0.25× إلى 4×، مع تحديد
  عدد التكرارات أو مدة زمنية. يُحفظ بصيغة `.lcmacro`.
- **اختصارات عامة** — تعمل حتى وأنت داخل برنامج آخر، وقابلة لإعادة التعيين.
- **واجهة عربية وإنجليزية** مع دعم كامل للاتجاه من اليمين لليسار.
- **تحديث تلقائي** — يفحص عند التشغيل ويثبّت بضغطة واحدة.

## الاختصارات الافتراضية

| الإجراء | المفتاح |
| --- | --- |
| بدء / إيقاف النقر | `F6` |
| بدء / إيقاف التسجيل | `F8` |
| بدء / إيقاف التشغيل | `F9` |

جميعها قابلة للتغيير من الإعدادات. ويمكنك ربطها بمفاتيح لوحة الأرقام الجانبية أيضًا،
لكن ويندوز لا يتعرّف عليها إلا و Num Lock مُفعّل — فيتوقّف الاختصار متى أطفأته.

## التحديثات

يفحص البرنامج هذه الصفحة بعد ثانيتين من فتحه، ولا ينزّل شيئاً دون سؤالك. يمكنك إيقاف
الفحص من **الإعدادات ← البحث عن تحديثات عند التشغيل**، أو تشغيله يدوياً من
**حول ← البحث عن تحديثات**.

## الإعدادات

تُحفظ في `%APPDATA%\LocalClicker\settings.json`، خارج مجلّد التثبيت. الترقيات لا تمسّها،
وعند إزالة البرنامج يسألك المُزيل إن كنت تريد حذفها أيضًا — والخيار الافتراضي **لا**،
فتبقى اختصاراتك وتفضيلاتك ما لم تختر خلاف ذلك.

</div>

---

© SUL6AN. All rights reserved.
