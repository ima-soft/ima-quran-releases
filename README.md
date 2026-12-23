<div dir="rtl">

# المصحف الشريف — IMA Quran

مصحف إلكتروني مجاني للحاسوب، يُوزَّع ابتغاء وجه الله، ويعمل دون اتصال بالإنترنت.

*A free offline Quran reader for Windows and Linux.*

</div>

![المصحف](screenshots/01-mushaf.png)

<table>
<tr>
<td width="50%"><img src="screenshots/02-ornate.png" alt="الفاتحة وأول البقرة"></td>
<td width="50%"><img src="screenshots/03-tafsir.png" alt="التفسير"></td>
</tr>
<tr>
<td><img src="screenshots/10-ashr.png" alt="القراءات العشر"></td>
<td><img src="screenshots/09-warsh.png" alt="رواية ورش"></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="screenshots/06-asbab.png" alt="أسباب النزول" width="50%"></td>
</tr>
</table>

<details>
<summary><b>صور أخرى / More screenshots</b></summary>
<br>
<table>
<tr><td width="50%"><img src="screenshots/04-surahs.png" alt="فهرس السور"></td><td width="50%"><img src="screenshots/05-big.png" alt="الخط الكبير"></td></tr>
<tr><td><img src="screenshots/07-nasikh.png" alt="الناسخ والمنسوخ"></td><td><img src="screenshots/08-search.png" alt="البحث"></td></tr>
<tr><td><img src="screenshots/11-info.png" alt="معلومات المصحف"></td><td><img src="screenshots/12-surah-names.png" alt="أسماء السور"></td></tr>
<tr><td><img src="screenshots/13-tajweed.png" alt="متون التجويد"></td><td></td></tr>
</table>
</details>

<div dir="rtl">

## المميزات

- المصحف برواية **حفص عن عاصم** و**ورش عن نافع**، بخطوط مجمع الملك فهد لطباعة المصحف الشريف، دون أي تعديل.
- **مصحف القراءات العشر**: إعداد الشيخ أبو العلا محمد أبو العلا، يُعرض بإذنه كما أعدّه دون تعديل.
- تفاسير، وأسباب النزول، والناسخ والمنسوخ.
- بحث، وعلامات، ونسخ الآيات.
- متون التجويد، وأسانيد القراء العشرة.
- واجهة بالعربية والإنجليزية والتركية.
- الخطوط مضمّنة، فلا يحتاج إلى خطوط عربية في النظام.

## التنزيل

| نظامك | الملف |
|---|---|
| ويندوز 10 و11 (مثبّت) | [IMA-Quran-Setup-1.0.0.exe](https://github.com/ima-soft/ima-quran-releases/releases/latest/download/IMA-Quran-Setup-1.0.0.exe) |
| ويندوز (محمولة بلا تثبيت) | [IMA-Quran-Portable-1.0.0.zip](https://github.com/ima-soft/ima-quran-releases/releases/latest/download/IMA-Quran-Portable-1.0.0.zip) |
| ديبيان، أوبونتو، مينت | [ima-quran_1.0.0_amd64.deb](https://github.com/ima-soft/ima-quran-releases/releases/latest/download/ima-quran_1.0.0_amd64.deb) |
| فيدورا، ريد هات، أوبن سوزي | [ima-quran-1.0.0-1.x86_64.rpm](https://github.com/ima-soft/ima-quran-releases/releases/latest/download/ima-quran-1.0.0-1.x86_64.rpm) |
| أي توزيعة لينكس | [IMA-Quran-1.0.0-x86_64.AppImage](https://github.com/ima-soft/ima-quran-releases/releases/latest/download/IMA-Quran-1.0.0-x86_64.AppImage) |

## المتطلبات

- جهاز 64 بت: ويندوز 10 أو 11، أو لينكس بسطح مكتب (GTK 3).
- الحجم نحو 550 ميغابايت للملف.
- لا يحتاج تثبيت جافا، فهي مضمّنة.

جُرّب على: ويندوز 11، وأوبونتو 24، وفيدورا 45.

## التثبيت

- **ويندوز (المثبّت):** شغّله واتبع المعالج. إن ظهرت «ويندوز حمى جهازك» فاختر «مزيد من المعلومات» ثم «تشغيل على أي حال»، لأن المثبّت غير موقّع رقمياً.
- **ويندوز (المحمولة):** فُكّ الضغط وشغّل `IMA-Quran.vbs`.
- **لينكس:** نفّذ الأمر المناسب من المجلد الذي فيه الملف:

</div>

```bash
sudo apt install ./ima-quran_1.0.0_amd64.deb
```

```bash
sudo dnf install ./ima-quran-1.0.0-1.x86_64.rpm
```

```bash
chmod +x IMA-Quran-1.0.0-x86_64.AppImage && ./IMA-Quran-1.0.0-x86_64.AppImage
```

<div dir="rtl">

إن ظهر خطأ FUSE مع AppImage فشغّله هكذا:

</div>

```bash
./IMA-Quran-1.0.0-x86_64.AppImage --appimage-extract-and-run
```

<div dir="rtl">

**التحقق من سلامة الملف:** بصمات SHA256 في ملف `SHA256SUMS.txt` المرفق مع الإصدار.

**للاقتراحات وتصحيح الأخطاء:** نافذة «مساعدة ← حول» داخل البرنامج.

</div>
