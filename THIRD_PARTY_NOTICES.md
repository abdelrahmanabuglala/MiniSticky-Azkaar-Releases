<p dir="ltr"><a href="README.md">دليل الاستخدام بالعربية</a> | <a href="README.en.md">English user guide</a></p>

<div dir="rtl" lang="ar">

# إشعارات المكوّنات الخارجية

ترافق هذه الإشعارات إصدار MiniSticky Azkaar `1.0.0-rc.4` لنظام ويندوز بمعمارية x64. يخضع كل مكوّن لترخيصه الخاص. تعود حقوق النشر وبيانات الاتصال الواردة في الإشعارات الأصلية إلى أصحابها. تُحفظ نصوص التراخيص الأصلية في [مجلد التراخيص](licenses/).

## مكتبات Qt وواجهاتها للغة بايثون

يستخدم التطبيق مكتبات Qt 6.12.1 المشتركة، إلى جانب PySide6 Essentials 6.12.1 وShiboken6 6.12.1 بموجب رخصة غنو العمومية الصغرى، الإصدار 3. تعود حقوق النشر إلى شركة Qt والمساهمين الآخرين.

- [رخصة LGPL بالإصدار 3](licenses/LGPL-3.0-only.txt) و[رخصة GPL بالإصدار 3](licenses/GPL-3.0-only.txt)
- [نِسب مكوّنات Qt إلى أصحابها](licenses/Qt-attributions.txt) و[فهرس تراخيص المكوّنات الخارجية](https://doc.qt.io/qt-6/licenses-used-in-qt.html)
- المصادر الأصلية لمكتبات [Qt 6.12.1](https://download.qt.io/archive/qt/6.12/6.12.1/single/) و[PySide وShiboken](https://code.qt.io/cgit/pyside/pyside-setup.git/tag/?h=v6.12.1) و[ملفات إصدار Qt للغة بايثون](https://download.qt.io/official_releases/QtForPython/pyside6/)

تُحمَّل المكتبات ديناميكيًا. يجوز للمستخدمين استبدالها بنسخ معدّلة متوافقة وإجراء الهندسة العكسية للتطبيق لتصحيح أخطاء تلك التعديلات. تضم النسخة المحمولة المكتبات في مجلد `_internal`. احتفظ بنسخة احتياطية عند تجربة بدائل متوافقة.

## التشغيل وإعداد حزم التوزيع

| المكوّن | الإشعارات |
|---|---|
| مفسّر CPython 3.15.3 والمكتبات المرفقة | [ترخيص مؤسسة بايثون والإشعارات المرفقة](licenses/Python.txt) |
| مكتبات معالجة النصوص والأعداد وضغط البيانات | [Expat](licenses/Expat.txt) و[libmpdec](licenses/libmpdec.txt) و[zlib](licenses/zlib.txt) و[Zstandard](licenses/Zstandard.txt) |
| مكتبة OpenSSL 3 | حقوق النشر لمؤلّفي مشروع OpenSSL. [ترخيص OpenSSL](licenses/OpenSSL.txt) و[ترخيص Apache 2.0](licenses/Apache-2.0.txt) |
| التصيير البرمجي بمكتبات Mesa | [حقوق النشر وتراخيص المكوّنات](https://docs.mesa3d.org/license.html) |
| بيئة تشغيل Microsoft Visual C++ | حقوق النشر لشركة Microsoft. [شروط الاستخدام](https://visualstudio.microsoft.com/license-terms/) |
| محمّل الإقلاع في PyInstaller 6.22.3 | [الترخيص واستثناء التوزيع](licenses/PyInstaller.txt) |
| أداة التثبيت Inno Setup 6.7.4 | [ترخيص Inno Setup](licenses/Inno-Setup.txt) |

يقدّم هذا المستودع ملفات ويندوز ووثائق الاستخدام. لا تمنح تراخيص المكوّنات الخارجية ترخيصًا للشيفرة المصدرية الخاصة بالتطبيق.

## بيانات المدن والمناطق الزمنية دون اتصال

- بيانات البلدان والمدن من [GeoNames](https://www.geonames.org/export/) بموجب [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) عبر geonamescache 3.0.2. اقتصرنا على معرّفات المدن وأسمائها وإحداثياتها وبلدانها ومناطقها الزمنية، وجمعناها بحسب البلد. لا يعني ذلك تزكية الجهة للتطبيق.
- ملفات TZif من [قاعدة المناطق الزمنية لدى IANA](https://www.iana.org/time-zones) عبر حزمة tzdata 2026.6 لبايثون. تقتصر الملفات على المناطق المستخدمة في بيانات المدن. تراخيص الحزم الأصلية محفوظة مع البيانات في `cities.zip`.
- تعتمد الحسابات على [الإحداثيات الشمسية للمرصد البحري الأمريكي](https://aa.usno.navy.mil/faq/sun_approx) و[طرق الحساب الموثّقة](https://praytimes.org/docs/calculation). تُجرى محليًا دون خدمة أو مكتبة خارجية للجدولة.

</div>

---

<div dir="ltr" lang="en">

# Third-party software notices

These notices accompany MiniSticky Azkaar 1.0.0-rc.4 for Windows x64. Each component remains subject to its own license. Copyright and contact details in upstream notices belong to their respective rights holders.

## Qt and Python bindings

MiniSticky Azkaar uses the shared Qt 6.12.1 libraries, PySide6 Essentials 6.12.1 and Shiboken6 6.12.1 under the GNU Lesser General Public License version 3. Copyright belongs to The Qt Company Ltd. and other contributors.

- [GNU LGPL v3](licenses/LGPL-3.0-only.txt) and [GNU GPL v3](licenses/GPL-3.0-only.txt)
- [Qt module attributions](licenses/Qt-attributions.txt) and [Qt third-party license index](https://doc.qt.io/qt-6/licenses-used-in-qt.html)
- Corresponding upstream source locations for [Qt 6.12.1](https://download.qt.io/archive/qt/6.12/6.12.1/single/), [PySide and Shiboken](https://code.qt.io/cgit/pyside/pyside-setup.git/tag/?h=v6.12.1) and [Qt for Python release files](https://download.qt.io/official_releases/QtForPython/pyside6/).

The libraries are loaded dynamically. Recipients may replace them with compatible modified versions and reverse-engineer the application to debug those modifications. The portable edition keeps the libraries under `_internal`. Retain a backup when testing compatible replacements.

## Runtime and packaging

| Component | Notices |
| --- | --- |
| CPython 3.15.3 and included libraries | [Python Software Foundation license and bundled notices](licenses/Python.txt) |
| Expat, libmpdec, zlib and Zstandard | [Expat](licenses/Expat.txt), [libmpdec](licenses/libmpdec.txt), [zlib](licenses/zlib.txt), [Zstandard](licenses/Zstandard.txt) |
| OpenSSL 3 | Copyright The OpenSSL Project Authors. [OpenSSL license](licenses/OpenSSL.txt) · [Apache License 2.0](licenses/Apache-2.0.txt) |
| Mesa software rendering | [Mesa copyright and component licenses](https://docs.mesa3d.org/license.html) |
| Microsoft Visual C++ runtime | Copyright Microsoft Corporation. [Microsoft runtime terms](https://visualstudio.microsoft.com/license-terms/) |
| PyInstaller 6.22.3 bootloader | [PyInstaller license and distribution exception](licenses/PyInstaller.txt) |
| Inno Setup 6.7.4 | [Inno Setup license](licenses/Inno-Setup.txt) |

This repository provides Windows downloads and user documentation. Third-party licenses do not grant a license to the application's own source code.

## Offline cities and time zones

- [GeoNames](https://www.geonames.org/export/) country and city data, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), via geonamescache 3.0.2. Reduced to city identifiers, names, coordinates, country and time zone, grouped by country. No endorsement implied.
- [IANA time zone database](https://www.iana.org/time-zones) TZif files via Python tzdata 2026.6. Only zones referenced by these cities are included. The wheel license files are retained in cities.zip alongside the data.
- The calculation uses the [US Naval Observatory solar coordinates](https://aa.usno.navy.mil/faq/sun_approx) and [documented conventions](https://praytimes.org/docs/calculation). No external service or scheduling library is used.

</div>
