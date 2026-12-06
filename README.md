<div align="center">

<img src="assets/logo.png" width="150" alt="FileHound">

# FileHound
### البحث الذكي في ملفات جهازك · Smart Local File Search

**اعثر على أي ملف في جهازك — بالاسم أو بالكلمة أو بالمعنى، حتى داخل الصور والأرشيفات. يعمل دون إنترنت.**<br>
*Find any file on your PC — by name, by word or by meaning, even inside images and archives. Fully offline.*

[![Download](https://img.shields.io/github/v/release/TAWF33Q/FileHound-App?label=%D8%AA%D8%AD%D9%85%D9%8A%D9%84%20%C2%B7%20Download&style=for-the-badge&color=1A73D9)](https://github.com/TAWF33Q/FileHound-App/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-2E9D6A?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-E0892E?style=for-the-badge)

</div>

---

<p align="center"><img src="screenshots/search-ar.png" alt="FileHound — البحث بالعربية" width="900"></p>

## ✨ لماذا FileHound؟ · Why FileHound?

| | |
|---|---|
| 🔎 **يبحث في كل شيء** | أسماء الملفات ومحتوى المستندات: PDF و Word و Excel و PowerPoint (الحديثة والقديمة)، والبريد، وملفات البرمجة. <br>*Names and content of PDF, Word, Excel, PowerPoint (modern & legacy), e-mail and code.* |
| 🖼️ **يقرأ النصوص من الصور** | قراءة النصوص بالعربية والإنجليزية من لقطات الشاشة والمستندات الممسوحة ضوئيًا (OCR). <br>*Arabic & English OCR for screenshots and scanned documents.* |
| 🧠 **يفهم المعنى** | ابحث بجملة عادية مثل «ملف فاتورة شراء لابتوب» فيجد الملف حتى لو كُتب بكلمات أخرى — بين العربية والإنجليزية. <br>*Semantic search that understands meaning, across Arabic and English.* |
| 🗜️ **داخل الأرشيفات** | يبحث داخل ZIP و RAR و 7Z، حتى الأرشيفات المتداخلة، ويستخرج الملف عند الطلب. <br>*Searches inside ZIP, RAR and 7Z archives, even nested ones.* |
| 📍 **يدلّك على المكان بالضبط** | رقم الصفحة، الخلية في Excel، الشريحة، السطر في الكود، والمسار داخل الأرشيف. <br>*Exact location: page, Excel cell, slide, code line, path inside the archive.* |
| 💾 **كل أقراصك** | الأقراص الداخلية والخارجية وفلاشات USB، والملفات المخفية — ويحتفظ بنتائج القرص بعد فصله. <br>*Every internal, external and USB drive, hidden files included.* |
| ⚡ **دائمًا محدَّث** | يتابع إنشاء الملفات وتعديلها ونقلها وحذفها لحظيًا، ولا يعيد تحليل ما لم يتغيّر. <br>*Live updates on create, edit, move and delete.* |
| 🔒 **خصوصيتك أولًا** | يعمل محليًا بالكامل: لا إنترنت، لا سحابة، لا إحصاءات. ملفاتك لا تغادر جهازك. <br>*100% local: no internet, no cloud, no telemetry.* |

## 📸 لقطات · Screenshots

<table>
<tr>
<td width="50%"><img src="screenshots/search-en.png" alt="English search"><br><sub>نتائج بموضع التطابق: الصفحة والفقرة والشريحة · <i>Results with exact location</i></sub></td>
<td width="50%"><img src="screenshots/archive-search.png" alt="Archive search"><br><sub>البحث داخل أرشيف متداخل · <i>Inside a nested archive</i></sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/settings-ar.png" alt="Settings"><br><sub>الإعدادات بالعربية · <i>Settings</i></sub></td>
<td width="50%"><img src="screenshots/index-health-en.png" alt="Index health"><br><sub>حالة الفهرسة · <i>Index health</i></sub></td>
</tr>
</table>

## ⌨️ بحث متقدّم · Power search

اكتب أوامر مع كلامك العادي · *Mix commands with plain words:*

```
فاتورة لابتوب type:pdf date:2026
عقد إيجار size:<5MB path:Documents
"exact phrase" in:content drive:D
```

`type:` · `ext:` · `size:` · `date:` · `created:` · `path:` · `drive:` · `in:name` · `in:content` — والأوامر بالعربية أيضًا: `نوع:صور` · `حجم:>1GB`

## 📥 التحميل والتثبيت · Download & install

1. حمّل **FileHound-Setup** من [صفحة الإصدارات](https://github.com/TAWF33Q/FileHound-App/releases/latest). *Download the installer from Releases.*
2. شغّله ووافق على صلاحيات المسؤول. *Run it and allow administrator rights.*
3. يبدأ FileHound في الخلفية ويظهر رمزه بجوار الساعة. ابدأ البحث فورًا. *It starts in the tray — search right away.*

**المتطلبات · Requirements:** Windows 10 (22H2) أو Windows 11 · 64-bit · ذاكرة 8 جيجابايت أو أكثر.<br>
كل شيء مضمّن في المثبّت (~192 ميجابايت) — لا يُنزَّل أي شيء بعد التثبيت. *Everything is bundled; nothing is downloaded after install.*

## 🧰 بُني بـ · Built with

`.NET 10` · `WPF` · `SQLite FTS5` · `ONNX Runtime + DirectML` · `multilingual-e5` · `Tesseract OCR` · خط Almarai

---

<div align="center">

**تصميم وتنفيذ DesignStore · من الفكرة إلى التطبيق**<br>
*Designed & developed by DesignStore · From idea to app*

© 2026 DesignStore — [LICENSE](LICENSE.txt) · [توفيق · Tawfeeq](https://github.com/TAWF33Q) · [DesignStore](https://tawf33q.github.io/design-store/)

</div>
