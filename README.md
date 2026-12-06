# Arabic Receipt Lab | مختبر الإيصال العربي

Print a synthetic Arabic receipt and share what actually came out of your thermal printer. This first fixture tests the browser → OS driver → paper path. Raw ESC/POS and code-page commands use a different rendering path.

## اطبع وشارك النتيجة

1. نزّل المشروع وافتح ملف 58mm.html أو 80mm.html من مجلد receipts في المتصفح. الملف يعمل محليًا.
2. اختر طابعة الإيصالات ومقاس الورق المطابق واضبط المقياس على 100٪. عطّل الهوامش ورأس وتذييل المتصفح إن أمكن.
3. راجع اتصال الحروف واتجاه كود الصنف SKU-A12 والتفاف اسم القهوة وقيمة الإجمالي ١٢٥٫٥٠ ج.م. صوّر الإيصال التجريبي فقط.
4. انسخ reports/TEMPLATE.md باسم يصف الموديل والنظام داخل نفس المجلد. أضف نتيجتك والصورة وقدّم Pull Request. لو صعب عليك استخدام GitHub شارك النتيجة في نقاش المجتمع.

## Run the fixture

Download the repository ZIP, extract it and open [58 mm](receipts/58mm.html) or [80 mm](receipts/80mm.html) in a browser. Print at 100% on the matching roll with browser headers, footers and margins disabled. Record overrides forced by your driver. The nominal page length is 140 mm. No installation or Internet access is required after download.

## What to check on paper

| Check | Expected |
|---|---|
| Arabic shaping | Letters in محمصة join naturally. |
| Mixed direction | SKU-A12 reads left to right, with its hyphen in place. |
| Long item | The coffee description stays visible without colliding with its price. |
| Amount | Total reads ١٢٥٫٥٠ ج.م with digits and decimal separator in order. |

[Browse hardware reports](reports/). Each report covers its exact driver and print settings. The project launches with zero hardware reports. A PDF preview alone cannot establish hardware compatibility.

## Contribute a result

Copy [the report form](reports/TEMPLATE.md) to reports/model-os-width.md, attach a cropped photo of the **sample** printout and submit a pull request. Partial or failed output is welcome. For a completely blank roll or no output, describe the symptom and attach a photo if possible. A repeat run is useful when a driver, setting or result differs. Please include only your own observations and remove identifying labels or real transaction details.

## License

The fixtures, documentation and submitted reports are available under [CC0 1.0](LICENSE). Only submit material you can share under those terms.
