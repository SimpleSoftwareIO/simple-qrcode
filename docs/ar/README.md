> [!IMPORTANT]
> This guide covers Simple QrCode 4, which is retired and will receive no further releases. The package is now [defectivecode/qrcode](https://github.com/DefectiveCode/qrcode), and its documentation is at [defectivecode.com](https://www.defectivecode.com/packages/qrcode/en). The [upgrade guide](https://github.com/DefectiveCode/qrcode/blob/main/UPGRADE.md) covers the move.

[![Latest Stable Version](https://poser.pugx.org/simplesoftwareio/simple-qrcode/v/stable.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![License](https://poser.pugx.org/simplesoftwareio/simple-qrcode/license.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![Total Downloads](https://poser.pugx.org/simplesoftwareio/simple-qrcode/downloads.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode)

#### [English](../en/README.md) | [Deutsch](../de/README.md) | [Español](../es/README.md) | [Français](../fr/README.md) | [Italiano](../it/README.md) | [Português](../pt-br/README.md) | [Русский](../ru/README.md) | [日本語](../ja/README.md) | [한국어](../kr/README.md) | [हिंदी](../hi/README.md) | [简体中文](../zh-cn/README.md) | [العربية](../ar/README.md)

<div dir="rtl">

<a id="docs-introduction"></a>
## المقدمة
Simple QrCode هو غلاف سهل الاستخدام لإطار عمل Laravel الشهير استنادًا إلى العمل الرائع الذي يقدمه [Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode).  أنشأنا واجهة مألوفة و سهلة التثبيت لمستخدمي لارافل

![المثال 1](../imgs/example-1.png) ![المثال 2](../imgs/example-2.png)

</div>

<a id="docs-configuration"></a>

<div dir="rtl">

## الإعدادات

#### Composer

قم بتشغيل `composer require simplesoftwareio/simple-qrcode "~4"` لإضافة الحزمة. 

في تطبيقات Laravel التي فُعّل فيها اكتشاف الحزم، يُسجَّل مزوّد الخدمة والاسم المستعار للواجهة تلقائيًا.

<a id="docs-ideas"></a>
## أفكار بسيطة

#### عرض الطباعة

واحدة من العناصر التي تستخدم هذه الحزمة لأجل الحصول على QrCodes في كل عروض الطباعة. هذه الخاصية تسمح للمستخدم للرجوع إلى الصفحة الأصلية بعد أن تمت طباعة الكود. 
حصلنا على هذه النتيجة عن طريق إضافة التالي لتذييل الصفحة footer.blade.php 
<div dir="ltr">

	<div class="visible-print text-center">
		{!! QrCode::size(100)->generate(Request::url()); !!}
		<p>Scan me to return to the original page.</p>
	</div>

</div>

#### تضمين QrCode

ممكن ان تضمن الqrcode داخل بريد إلكتروني للسماح لمستخدميك بعمل مسح سريع على qrcode.
التالي هو مثال لكيفية عمل هذا بإستخدام إطار العمل لارافل.

<div dir="ltr">

	//Inside of a blade template.
	<img src="{!!$message->embedData(QrCode::format('png')->generate('Embed me into an e-mail!'), 'QrCode.png', 'image/png')!!}">

</div>

<a id="docs-usage"></a>
## الإستخدامات

#### الإستخدامات البسيطة

<div dir="ltr">

```
// جميع الأمثلة التالية تفترض أن واجهة Qrcode تم إستدعائها.

use SimpleSoftwareIO\QrCode\Facades\QrCode;
```
</div>

يعد استخدام QrCode Generator أمرًا سهلاً للغاية. أبسط شكل للكود هو:

<div dir="ltr">

	use SimpleSoftwareIO\QrCode\Facades\QrCode;

	QrCode::generate('Make me into a QrCode!');

</div>

هذا سيحول الكود إلى QrCode يحمل العبارة التالية:  "Make me into a QrCode!"

![Example QrCode](../imgs/make-me-into-a-qrcode.png)

#### Generate `(string $text, string $filename = null)`

`Generate` تستخدم لإنشاء QrCode

<div dir="ltr">

	QrCode::generate('Make me into a QrCode!');

</div>

`generate` ينشئ صورة SVG افتراضيًا. إذا مُرّر اسم ملف غير فارغ، يكتب الصورة في ذلك المسار ولا يعيد قيمة. وإلا فإنه يعيد كائن `Illuminate\Support\HtmlString` متى كانت هذه الفئة موجودة، حتى خارج Laravel، أو سلسلة نصية إذا لم تكن موجودة. يمكنك عرضه مباشرة في متصفح حديث داخل نظام Laravel's Blade باستخدام ما يلي:

<div dir="ltr">

	{!! QrCode::generate('Make me into a QrCode!'); !!}

</div>

طريقة "generate" لها معلمة ثانية ستقبل اسم ملف ومسار لحفظ رمز الاستجابة السريعة.

<div dir="ltr">

	QrCode::generate('Make me into a QrCode!', '../public/qrcodes/qrcode.svg');

</div>

#### شكل `(string $format)`

ثلاثة تنسيقات مدعومة حاليا ؛ `png`, `eps`, و `svg` . لتغيير التنسيق استخدم الكود التالي:

<div dir="ltr">

	QrCode::format('png')->generate('Make me into a QrCode!');
	QrCode::format('eps')->generate('Make me into a QrCode!');
	QrCode::format('svg')->generate('Make me into a QrCode!');

</div>

> `imagick` مطلوبة لإنشاء إمتداد `png`

#### Size `(int $size)`

يمكنك تغيير حجم رمز الاستجابة السريعة باستخدام طريقة`size`. ما عليك سوى تحديد الحجم المطلوب بالبكسل باستخدام الصيغة التالية:

<div dir="ltr">

	QrCode::size(100);

</div>

![200 Pixels](../imgs/200-pixels.png) ![250 Pixels](../imgs/250-pixels.png)

#### Color `(int $red, int $green, int $blue, int $alpha = null)`

>كن حذرًا عند تغيير لون رمز QrCode ، حيث يواجه بعض القراء صعوبة بالغة في قراءة رموز QrCode بالألوان.

يجب التعبير عن كل الألوان في RGBA (أحمر أخضر أزرق ألفا). يمكنك تغيير لون رمز الاستجابة السريعة باستخدام ما يلي:

<div dir="ltr">

	QrCode::color(255, 0, 0); // Red QrCode
	QrCode::color(255, 0, 0, 25);

</div>

![Red QrCode](../imgs/red-qrcode.png) ![Red Transparent QrCode](../imgs/red-25-transparent.png)

#### Background Color `(int $red, int $green, int $blue, int $alpha = null)`

يمكنك تغيير لون خلفية رمز QrCode عن طريق استدعاء دالة `backgroundColor`.

<div dir="ltr">

	QrCode::backgroundColor(255, 0, 0); // Red background QrCode
	QrCode::backgroundColor(255, 0, 0, 25);

</div>

![Red Background QrCode](../imgs/red-background.png) ![Red Transparent Background QrCode](../imgs/red-25-transparent-background.png)

#### Gradient `$startRed, $startGreen, $startBlue, $endRed, $endGreen, $endBlue, string $type)`

يمكنك تطبيق التدرج اللوني في الQrcode عن طريق إستدعاء الدالة `gradient`

يتم دعم أنواع التدرجات اللونية التالية:

| النوع | مثال |
| --- | --- |
| `vertical` | ![Veritcal](../imgs/vertical.png) |
| `horizontal` | ![Horizontal](../imgs/horizontal.png) |
| `diagonal` | ![Diagonal](../imgs/diagonal.png) |
| `inverse_diagonal` | ![Invrse Diagonal](../imgs/inverse_diagonal.png) |
| `radial` | ![Radial](../imgs/radial.png) |

#### EyeColor `(int $eyeNumber, int $innerRed, int $innerGreen, int $innerBlue, int $outterRed = 0, int $outterGreen = 0, int $outterBlue = 0)`

ربما تريد تغيير لون العين بإستخدم دالة `eyeColor`.

<div dir="ltr">

	QrCode::eyeColor(0, 255, 255, 255, 0, 0, 0); // Changes the eye color of eye `0`

</div>

| رقم العين | مثال |
| --- | --- |
| `0` | ![Eye 0](../imgs/eye-0.png) |
| `1` | ![Eye 1](../imgs/eye-1.png)|
| `2` | ![Eye  2](../imgs/eye-2.png) |


#### Style `(string $style, float $size = 0.5)`


يمكن تبديل النمط بسهولة بـ`square` أو  `dot` أو`round`. سيؤدي هذا إلى تغيير الكتل داخل 
سيأثر المعامل الثاني للدالة على الحجم الخاص بالنقاط و الإستدارة


التنسيق 

<div dir="ltr">

	QrCode::style('dot'); // Uses the `dot` style.

</div>

| التنسيق | مثال |
| --- | --- |
| `square` | ![Square](../imgs/200-pixels.png) |
| `dot` | ![Dot](../imgs/dot.png)|
| `round` | ![Round](../imgs/round.png) |

#### Eye Style `(string $style)`

العين التي بداخل الQrcode تدعم طريقتين مختلفيتين  في التنسيق `square` و `circle`

	QrCode::eye('circle'); // Uses the `circle` style eye.

| Style | Example |
| --- | --- |
| `square` | ![Square](../imgs/200-pixels.png) |
| `circle` | ![Circle](../imgs/circle-eye.png)|

#### Margin `(int $margin)`

القدرة على تغيير الهامش حول QrCode مدعومة أيضًا. ما عليك سوى تحديد الهامش المطلوب باستخدام الصيغة التالية:

<div dir="ltr">

	QrCode::margin(100);

</div>

#### Error Correction `(string $errorCorrection)`

من السهل تغيير مستوى تصحيح الخطأ. فقط استخدم الصيغة التالية:

<div dir="ltr">

	QrCode::errorCorrection('H');

</div>

الخيارات التالية تم دعمها في دالة `errorCorrection`:

| تصحيح الخطأ | الضمان المتوفر |
| --- | --- |
| L | 7% يمكن استعادة الكلمات المشفرة. |
| M | 15% يمكن استعادة الكلمات المشفرة. |
| Q | 25% يمكن استعادة الكلمات المشفرة. |
| H | 30% يمكن استعادة الكلمات المشفرة. |

> كلما زادت نسبة تصحيح الخطأ، أصبح رمز QrCode أكبر وقلت كمية البيانات التي يمكنه تخزينها.
> إطلع أكثر حول [تصحيح الخطأ](https://ar.wikipedia.org/wiki/%D8%B1%D9%85%D8%B2_%D8%A7%D8%B3%D8%AA%D8%AC%D8%A7%D8%A8%D8%A9_%D8%B3%D8%B1%D9%8A%D8%B9%D8%A9#Error_correction).


#### Encoding `(string $encoding)`

قم بتغيير ترميز الأحرف المستخدم لبناء QrCode. افتراضيًا ، يتم تحديد "ISO-8859-1" باعتباره المشفر. اقرأ المزيد عن [ترميز الحروف](http://en.wikipedia.org/wiki/Character_encoding).

يمكنك تغيير هذا إلى أي مما يلي:

<div dir="ltr">

	QrCode::encoding('UTF-8')->generate('Make me a QrCode with special symbols ♠♥!!');

</div>

| تشفير الأحرف |
| --- |
| ISO-8859-1 |
| ISO-8859-2 |
| ISO-8859-3 |
| ISO-8859-4 |
| ISO-8859-5 |
| ISO-8859-6 |
| ISO-8859-7 |
| ISO-8859-8 |
| ISO-8859-9 |
| ISO-8859-10 |
| ISO-8859-11 |
| ISO-8859-12 |
| ISO-8859-13 |
| ISO-8859-14 |
| ISO-8859-15 |
| ISO-8859-16 |
| SHIFT-JIS |
| WINDOWS-1250 |
| WINDOWS-1251 |
| WINDOWS-1252 |
| WINDOWS-1256 |
| UTF-16BE |
| UTF-8 |
| ASCII |
| GBK |
| EUC-KR |

#### Merge `(string $filepath, float $percentage = .2, bool $absolute = false)`

تدمج دالة `merge`  صورة عبر QrCode. يستخدم هذا بشكل شائع لوضع الشعارات داخل QrCode.

<div dir="ltr">

	//Generates a QrCode with an image centered in the middle.
	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Make me into a QrCode!');
	
	//Generates a QrCode with an image centered in the middle.  The inserted image takes up 30% of the QrCode.
	QrCode::format('png')->merge('/public/path-to-image.png', .3)->generate('Make me into a QrCode!');
	
	//Generates a QrCode with an image centered in the middle.  The inserted image takes up 30% of the QrCode.
	QrCode::format('png')->merge(public_path('path-to-image.png'), .3, true)->generate('Make me into a QrCode!');

</div>

> دالة "merge" تدعم PNG فقط في الوقت الحالي.
> إذا كانت الدالة `base_path()` متاحة وكانت قيمة `$absolute` هي `false`، يقرأ `merge` الملف من `base_path().$filepath`؛ ابدأ المسار بشرطة مائلة مثل `'/public/logo.png'` ليكون نسبيًا إلى مسار تطبيق Laravel الأساسي. في غير ذلك، يُستخدم المسار المُمرّر دون تغيير.

> يجب عليك استعمال نسبة الإرتفاع ل تصحيح الخطأ عندما تستعمل دالة `merge` للتأكد أن ال Qrcode باقي سهل القراءة. نوصي باستخدام `errorCorrection('H')`.

![Merged Logo](../imgs/merged-qrcode.png)

#### Merge Binary String `(string $content, float $percentage = .2)`

دالة `mergeString`  يمكن إستخدامها للوصول لنفس النتيجة عندما تستدعي دالة `merge`, باستثناء أنه يسمح لك بتوفير تمثيل سلسلة للملف بدلاً من مسار الملف. هذا مفيد عند العمل مع واجهة `Storage`. واجهته مشابهة تمامًا لدالة `merge`

<div dir="ltr">

	//Generates a QrCode with an image centered in the middle.
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'))->generate('Make me into a QrCode!');
	
	//Generates a QrCode with an image centered in the middle.  The inserted image takes up 30% of the QrCode.
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'), .3)->generate('Make me into a QrCode!');

</div>
>كما هو الحال مع استدعاء `merge` العادي ، يتم دعم PNG فقط في الوقت الحالي. الأمر نفسه ينطبق على تصحيح الخطأ ، ويوصى بالمستويات العالية.

#### إستعمالات متقدمة

جميع الدوال تدعم التسلسل. يجب إستدعاء دالة `generate` في الأخير. على سبيل المثال: 

<div dir="ltr">

	QrCode::size(250)->color(150,90,10)->backgroundColor(10,14,244)->generate('Make me a QrCode!');
	QrCode::format('png')->size(399)->color(40,40,40)->generate('Make me a QrCode!');

</div>

تستطيع عرض صورة بإمتداد PNG بدون حفظ الملف من خلال توفير سلسلة raw string  و encoding بواسطة `base64_encode`.

<div dir="ltr">

	<img src="data:image/png;base64, {!! base64_encode(QrCode::format('png')->size(100)->generate('Make me into an QrCode!')) !!} ">

</div>

<a id="docs-helpers"></a>
## الدوال المساعدة

#### ماهي الدوال المساعدة

تعد الدوال المساعدة طريقة سهلة لإنشاء QrCodes التي تجعل القارئ يقوم بعمل معين عند مسحه ضوئيا

#### بيتكوين

هاته الدالة المساعدة تقوم  بعمل إنشاء عملة بيتكوين قابلة للمسح لإرسال مدفوعات.  [لمزيد من المعلومات أضغط على الرابط](https://bitco.in/en/developer-guide#plain-text)

<div dir="ltr">

	QrCode::BTC($address, $amount);
	
	//Sends a 0.334BTC payment to the address
	QrCode::BTC('bitcoin address', 0.334);
	
	//Sends a 0.334BTC payment to the address with some optional arguments
	QrCode::size(500)->BTC('address', 0.0034, [
        'label' => 'my label',
        'message' => 'my message',
        'returnAddress' => 'https://example.com/return'
    ]);

</div>

#### البريد الإلكتروني

هاته الدالة المساعدة تمكنك من إنشاء QrCode للبريد الإلكتروني عنوان بريد إلكتروني مع الموضوع و المحتوى

<div dir="ltr">

	QrCode::email($to, $subject, $body);
	
	//Fills in the to address
	QrCode::email('user@example.com');
	
	//Fills in the to address, subject, and body of an e-mail.
	QrCode::email('user@example.com', 'This is the subject.', 'This is the message body.');
	
	//Fills in just the subject and body of an e-mail.
	QrCode::email(null, 'This is the subject.', 'This is the message body.');
	
</div>

#### الموقع الجغرافي

هاته الدالة المساعة تنشأ لك خطوط طول و عرض لتتم القرائة عن طريق الهاتف و فتح الموقع على خرائط Google أو تطبيق مشابه

<div dir="ltr">

	QrCode::geo($latitude, $longitude);
	
	QrCode::geo(37.822214, -122.481769);

</div>

#### رقم الهاتف

هاته الدالة تمكنك من إنشاء QrCode يستطيع الهاتف مسحه و الإتصال بالرقم.

<div dir="ltr">

	QrCode::phoneNumber($phoneNumber);
	
	QrCode::phoneNumber('555-555-5555');
	QrCode::phoneNumber('1-800-Laravel');

</div>

#### الرسائل القصيرة (الرسائل النصية)

هاته الدالة المساعدة تمكنك من إنشاء رسالة نصية و التي يمكن تعبئتها مسبقًا بالإرسال إلى العنوان ونص الرسالة:

<div dir="ltr">

	QrCode::SMS($phoneNumber, $message);
	
	//Creates a text message with the number filled in.
	QrCode::SMS('555-555-5555');
	
	//Creates a text message with the number and message filled in.
	QrCode::SMS('555-555-5555', 'Body of the message');

</div>

#### الوايفاي

هاته الدالة المساعدة تمكنك من مسح ال QrCodes التي بدورها تعمل إتصال من الهاتف لشبكة الوايفاي:

<div dir="ltr">

	QrCode::wiFi([
		'encryption' => 'WPA/WEP',
		'ssid' => 'SSID of the network',
		'password' => 'Password of the network',
		'hidden' => 'Whether the network is a hidden SSID or not.'
	]);
	
	//Connects to an open WiFi network.
	QrCode::wiFi([
		'ssid' => 'Network Name',
	]);
	
	//Connects to an open, hidden WiFi network.
	QrCode::wiFi([
		'ssid' => 'Network Name',
		'hidden' => 'true'
	]);
	
	//Connects to a secured WiFi network.
	QrCode::wiFi([
		'ssid' => 'Network Name',
		'encryption' => 'WPA',
		'password' => 'myPassword'
	]);

</div>

> منتجات أبل في الوقت الحالي لا تدعم مسح الوايفاي عن طريق ال QrCode

<a id="docs-common-usage"></a>
## الإستعمالات الشائعة لل QrCode


يمكنك استخدام بادئة موجودة في الجدول أدناه داخل قسم  `generate` لإنشاء رمز QrCode لتخزين المزيد من المعلومات المتقدمة:

<div dir="ltr">

	QrCode::generate('http://example.com');

</div>

| الإستعمال | الإختصار | مثال |
| --- | --- | --- |
| رابط موقع إلكتروني | http:// | http://example.com |
| عنوان URL آخمن | https:// | https://example.com |
| بريد إلكتروني | mailto: | mailto:user@example.com |
| رقم هاتف | tel: | tel:555-555-5555 |
| رسالة نصية (SMS) | sms: | sms:555-555-5555 |
| رسالة نصية (SMS) مع رسالة مكتوبة مسبقًا | sms: | sms::I am a pretyped message |
| رسالة نصية (SMS) مع رسالة ورقم مكتوب مسبقًا | sms: | sms:555-555-5555:I am a pretyped message |
| العنوان الجغرافي | geo: | geo:-78.400364,-85.916993 |
| MeCard | mecard: | MECARD:Example, User;Some Address, Somewhere, 20430;TEL:555-555-5555;EMAIL:user@example.com; |
| VCard | BEGIN:VCARD | [See Examples](https://en.wikipedia.org/wiki/VCard) |
| الوايفاي | wifi: | wifi:WEP/WPA;SSID;PSK;Hidden(True/False) |

<a id="docs-outside-laravel"></a>
## إستخدام خارج لارافل

يمكنك إستخدام هاته الحزمة خارج إطار لارافل عبر إنشاء `Generator` كلاس Class جديد:

<div dir="ltr">

	use SimpleSoftwareIO\QrCode\Generator;

	$qrcode = new Generator;
	$qrcode->size(500)->generate('Make a qrcode without Laravel!');

</div>
