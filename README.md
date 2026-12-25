# Orbitals — التعريب العربي / Arabic Translation

**اللعبة:** Orbitals — نسخة PC Recomp (مشروع Liftoff / SwitchRecomp)
**اللغة:** عربية فصحى حديثة — ترجمة كاملة لنصوص اللعبة
**الخط:** Readex Pro Bold (مبني على Lexend المصمم لتحسين طلاقة القراءة)
**الإصدار:** v1.0

> **هذه الحزمة لا تحتوي على أي ملفات من اللعبة.** المثبّت يعدّل نسختك القانونية من اللعبة
> على جهازك (يبني الملفات المعدّلة محليًا من ملفاتك الأصلية) ويحتفظ بنسخة احتياطية منها.

## التحميل

حمّل آخر إصدار من صفحة [Releases](../../releases/latest):
`OrbitalsArabic-Patcher-v1.0.zip` (≈ 6.4 MB)

## العربية

### ماذا يشمل التعريب
- كل نصوص اللعبة: الحوارات (2,093 سطرًا)، القوائم والإعدادات، الأصناف والأدوات،
  المهام والأهداف، الأسماء والأماكن، الألعاب المصغّرة، ونصوص الواجهة — **2,813 نصًا**.
- استبدال خانة اللغة **الكورية** بالعربية (تظهر في قائمة اللغات باسم **«العربية»** في كل اللغات).
- خط **Readex Pro Bold** مدمج في خط الواجهة البديل: حروف متصلة، اتجاه صحيح من اليمين
  لليسار، ووزن عريض أوضح للقراءة.
- النص الإنجليزي الأصلي يبقى سليمًا في خانة English (تبديل من الإعدادات).

### المتطلبات
- تثبيت Orbitals PC Recomp يعمل أصلًا (Liftoff / RecompLauncher).
- **≈ 38 GB** مساحة فارغة على القرص أثناء التثبيت (تُستخدم مؤقتًا وتُحذف تلقائيًا بعد البناء؛
  يبقى نحو 7 GB نسخة احتياطية + 15.6 GB ملفات معدّلة).
- التثبيت يستغرق دقيقة إلى بضع دقائق حسب القرص.

### التثبيت
1. أغلق اللعبة.
2. فكّ ضغط الحزمة، ثم شغّل **`Install.cmd`**.
3. اختر مجلد لعبة Orbitals (الذي يحتوي `Orbitals.exe` و`Orbitals_data`)، أو مرّر المسار:
   `install.ps1 -GameDir "D:\...\games\Orbitals"`
4. انتظر: ينسخ النسخ الاحتياطية ← يعدّل أرشيف النصوص ← يبني حاوية الخط ← يثبّت.
5. شغّل اللعبة (من RecompLauncher أو `Play-Orbitals.ps1`) واضبط **Text Language → العربية**
   إن لم تكن مضبوطة.

### الإزالة
شغّل **`Uninstall.cmd`** — يستعيد الملفات الأصلية من `Paks-ArabicBackup` ويعيد اللغة الإنجليزية.

### كيف يعمل المثبّت (للمهتمين)
- `tools\repak.exe` (Apache/MIT): يفكّ `Orbitals-Switch2.pak`، يستبدل ملفات `Game.locres`
  الـ13 بالنصوص العربية، ويعيد بناء الـ pak.
- `tools\retoc.exe` (MIT): يفكّ حاوية IoStore إلى chunks، يستبدل chunk خط
  `DroidSansFallback` (المعرّف `a9e44eb998f07d0800000001`) بالخط العربي، ويعيد بناء
  `.utoc/.ucas`.
- بعدها تُنسخ الملفات الثلاثة إلى `Orbitals_data\romfs\Orbitals\Content\Paks\`
  وتُضبط `language=7` في `Orbitals.ini`.

### ملاحظات
- اتفاقية الاستخدام (EULA) بقيت بالإنجليزية.
- أي نص محروق داخل صور/فيديو اللعبة لم يُترجم.
- خط Readex Pro يغطي العربية واللاتينية؛ أسماء اللغات اليابانية/الصينية/الكورية في
  قائمة اللغة عند استخدام واجهة غير عربية قد تظهر مربعات (في الواجهة العربية أسماؤها عربية).
- تحديث/إعادة استخراج بيانات اللعبة عبر الريكمب قد يعيد الملفات الأصلية — أعد تشغيل المثبّت.
- المصادر في مجلد `source\` داخل الحزمة (ملفات الترجمة TSV + السكربتات + الخط Readex Pro Bold ورخصته OFL).

---

## English

### What's included
- Full Modern Standard Arabic translation of every in-game string: dialogue (2,093 lines),
  menus, settings, items, objectives, minigames, names and UI strings — **2,813 strings**.
- The **Korean** language slot is replaced by Arabic, labelled **العربية** in the language list.
- **Readex Pro Bold** (a Lexend-based, reading-fluency typeface with Arabic support) embedded
  into the game's fallback UI font — proper joining, RTL and a bold weight for readability.
- English text stays intact in the English slot; switch anytime in Settings.

### Requirements
- A working Orbitals PC Recomp installation (Liftoff / RecompLauncher).
- **≈ 38 GB** free disk space during the patch (temporary work files are removed automatically;
  the backup ≈ 7 GB and the patched files ≈ 15.6 GB stay).
- Takes roughly 1–3 minutes depending on the drive.

### Install
1. Close the game.
2. Unzip and run **`Install.cmd`**.
3. Pick the Orbitals game folder (contains `Orbitals.exe` and `Orbitals_data`), or pass it:
   `install.ps1 -GameDir "D:\...\games\Orbitals"`
4. Wait while the installer backs up originals, patches the text archive, rebuilds the font
   container and deploys the files.
5. Start the game and set **Text Language → العربية** if needed.

### Uninstall
Run **`Uninstall.cmd`** — restores originals from `Paks-ArabicBackup` and sets English back.

### Notes
- This package ships **no game files**; everything is rebuilt locally from your own copy.
- The EULA is intentionally left in English. Burned-in video/image text is not translated.
- Re-extracting or updating the game data may restore the originals — re-run the installer.
- Uses [repak](https://github.com/trumank/repak) (Apache-2.0/MIT) and
  [retoc](https://github.com/trumank/retoc) (MIT); licenses in `tools\`.
- Font: Readex Pro Bold (Google Fonts, SIL OFL 1.1) — font file and license in `source\fonts\`.
- Translation sources (TSV strings, build scripts, font) are in `source\`.

## Credits & License
- Translation, installer and packaging: community fan project.
- repak & retoc by trumank (see `tools\LICENSE-*`).
- Readex Pro font by Thomas Jockin et al. (SIL OFL 1.1, see `source\fonts\ReadexPro-OFL.txt`).

Fan-made translation, not affiliated with the game's developers or publishers.
