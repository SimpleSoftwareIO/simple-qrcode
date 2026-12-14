> [!IMPORTANT]
> This guide covers Simple QrCode 4, which is retired and will receive no further releases. The package is now [defectivecode/qrcode](https://github.com/DefectiveCode/qrcode), and its documentation is at [defectivecode.com](https://www.defectivecode.com/packages/qrcode/en). The [upgrade guide](https://github.com/DefectiveCode/qrcode/blob/main/UPGRADE.md) covers the move.

[![Latest Stable Version](https://poser.pugx.org/simplesoftwareio/simple-qrcode/v/stable.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![License](https://poser.pugx.org/simplesoftwareio/simple-qrcode/license.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![Total Downloads](https://poser.pugx.org/simplesoftwareio/simple-qrcode/downloads.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode)


#### [English](../en/README.md) | [Deutsch](../de/README.md) | [Español](../es/README.md) | [Français](../fr/README.md) | [Italiano](../it/README.md) | [Português](../pt-br/README.md) | [Русский](../ru/README.md) | [日本語](../ja/README.md) | [한국어](../kr/README.md) | [हिंदी](README.md) | [简体中文](../zh-cn/README.md) | [العربية](../ar/README.md)

- [परिचय](#docs-introduction)
- [विन्यास](#docs-configuration)
- [साधारण विचार](#docs-ideas)
- [उपयोग](#docs-usage)
- [सहायक](#docs-helpers)
- [साधारण QrCode उपयोग](#docs-common-usage)
- [लरावेल(Laravel) के बाहर उपयोग](#docs-outside-laravel)

<a id="docs-introduction"></a>
## परिचय
सरल क्यूआरकोड [Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode) द्वारा प्र्दान किए गये महान कार्य पर आधारित लोकप्रिय Laravel ढ़ाचा के लिए आसानी से प्रयोग करने योग्य आवरण है। हमने लरावेल उपयोगकर्ताओं के लिए परिचित व आसानी से  स्थापित करने योग्य एक अंतरफलक  बनाया है।

![उदाहरण 1](../imgs/example-1.png) ![उदाहरण 2](../imgs/example-2.png)

<a id="docs-configuration"></a>
## विन्यास

#### Composer

पैकेज स्थापित करने के लिए `composer require simplesoftwareio/simple-qrcode "~4"` चलाएँ। package discovery सक्षम हो तो Laravel ऐप में service provider और facade alias अपने आप पंजीकृत होते हैं।

<a id="docs-ideas"></a>
## साधारण विचार

#### Print View (प्रिंट देखें)

इस पैकेज का मुख्य रूप से उपयोग हम सभी print views मे QrCode डालने के लिए करते हैं। यह हमारे ग्राहकों को स्कैन करके के बाद मूल पृष्ठ पर लौटने के लिए अनुमित करता है। हमने अपने footer.blade.php फ़ाइल में निम्न जोड़कर इसे हासिल किया है।

	<div class="visible-print text-center">
		{!! QrCode::size(100)->generate(Request::url()); !!}
		<p>Scan me to return to the original page.</p>
	</div>

#### Embed A QrCode

अपने उपयोगकर्ताओं को जल्दी से स्कैन करने के लिए आप एक ई-मेल के अंदर एक qrcode एम्बेड कर सकते हैं। निम्नलिखित  लरावेल के साथ ऐसा करने का एक उदाहरण है।

	//Inside of a blade template.
	<img src="{!!$message->embedData(QrCode::format('png')->generate('Embed me into an e-mail!'), 'QrCode.png', 'image/png')!!}">

<a id="docs-usage"></a>
## उपयोग

नीचे के उदाहरणों में `QrCode` facade को import करें:

```
use SimpleSoftwareIO\QrCode\Facades\QrCode;
```

#### Basic Usage (साधारण उपयोग)

QrCode Generator का उपयोग बेहद आसान है:

	QrCode::generate('Make me into a QrCode!');

इससे qrcode कहेगा है कि  "मुझे एक qrcode में बनाओ!"

![उदाहरण QrCode](../imgs/make-me-into-a-qrcode.png)

#### Generate `(string $text, string $filename = null)`

Generate QrCode बनाने के काम आता है।

	QrCode::generate('Make me into a QrCode!');

>सचेत! यह विधि श्रृंखला में अंतिम में पुकारी जानी चाहिए।
`generate` डिफ़ॉल्ट रूप से SVG बनाता है। गैर-रिक्त `$filename` दिया जाए तो चित्र उस पथ पर लिखता है और कोई मान नहीं लौटाता। अन्यथा `Illuminate\Support\HtmlString` वर्ग उपलब्ध हो तो उसी का उदाहरण लौटाता है, Laravel के बाहर भी; वर्ग उपलब्ध न हो तो स्ट्रिंग लौटाता है। Laravel के Blade में इसे इस प्रकार दिखाएँ:

	{!! QrCode::generate('Make me into a QrCode!'); !!}

उत्पन्न विधि का एक दूसरे पैरामीटर है जो एक फ़ाइल का नाम और पथ QrCode को बचाने के लिए स्वीकार करता है।

	QrCode::generate('Make me into a QrCode!', '../public/qrcodes/qrcode.svg');

#### Format `(string $format)` (प्रारूप बदलें)

>QrCode Generator डिफ़ॉल्ट रूप से SVG चित्र बनाता है।

निम्न तीन स्वरूप वर्तमान मे समर्थित हैं; PNG, EPS, और SVG.  निम्न कोड का उपयोग करें:

	QrCode::format('png')->generate('Make me into a QrCode!');
	QrCode::format('eps')->generate('Make me into a QrCode!');
	QrCode::format('svg')->generate('Make me into a QrCode!');

>PNG बनाने के लिए PHP `imagick` एक्सटेंशन आवश्यक है।

#### Size Change (आकार बदल)

>QrCode Generator का डिफ़ॉल्ट आकार 100 पिक्सल है।

आप `आकार` विधि का उपयोग कर एक QRCode का आकार बदल सकते हैं। बस निम्न वाक्य-विन्यास का उपयोग करके पिक्सल मे वांछित आकर निर्दिष्ट करें:

	QrCode::size(100);

![200 पिक्सल](../imgs/200-pixels.png) ![250 पिक्सल](../imgs/250-pixels.png)

#### Color Change (रंग का बदलना)

>QrCode का रंग बदलते समय सतर्क रहें। कई उपयोगकर्ताओं को भिन्न रंगों मे QrCode पढ़ने मे कठिनाई होती है।

रंग RGB (लाल हरा नीला) और वैकल्पिक alpha से व्यक्त होते हैं। आप निम्न का उपयोग करके QrCode का रंग बदल सकते हैं:

	QrCode::color(255, 0, 0);
	QrCode::color(255, 0, 0, 25);

![लाल QrCode](../imgs/red-qrcode.png) ![पारदर्शी लाल QrCode](../imgs/red-25-transparent.png)

#### Background Color `(int $red, int $green, int $blue, int $alpha = null)`

पृष्ठभूमि रंग परिवर्तन भी इसी तरीके से व्यक्त किया जा सकता है।

	QrCode::backgroundColor(255, 0, 0);
	QrCode::backgroundColor(255, 0, 0, 25);

![लाल पृष्ठभूमि](../imgs/red-background.png) ![पारदर्शी लाल पृष्ठभूमि](../imgs/red-25-transparent-background.png)

#### Gradient `$startRed, $startGreen, $startBlue, $endRed, $endGreen, $endBlue, string $type`

`gradient` से QrCode में रंगों का ढाल लगाएँ:

	QrCode::gradient(255, 0, 0, 0, 0, 255, 'vertical')->generate('Gradient QrCode');

| प्रकार | उदाहरण |
| --- | --- |
| `vertical` | ![ऊर्ध्वाधर](../imgs/vertical.png) |
| `horizontal` | ![क्षैतिज](../imgs/horizontal.png) |
| `diagonal` | ![विकर्ण](../imgs/diagonal.png) |
| `inverse_diagonal` | ![उल्टा विकर्ण](../imgs/inverse_diagonal.png) |
| `radial` | ![रेडियल](../imgs/radial.png) |

#### EyeColor `(int $eyeNumber, int $innerRed, int $innerGreen, int $innerBlue, int $outterRed = 0, int $outterGreen = 0, int $outterBlue = 0)`

`eyeColor` से तीनों आंखों (`0`, `1`, `2`) के अंदर और बाहर का रंग बदलें:

	QrCode::eyeColor(0, 255, 255, 255, 0, 0, 0);

| आंख | उदाहरण |
| --- | --- |
| `0` | ![आंख 0](../imgs/eye-0.png) |
| `1` | ![आंख 1](../imgs/eye-1.png) |
| `2` | ![आंख 2](../imgs/eye-2.png) |

#### Style `(string $style, float $size = 0.5)`

QrCode के खंडों के लिए `square`, `dot` या `round` शैली चुनें। दूसरा पैरामीटर बिंदुओं का आकार या गोलाई बदलता है।

	QrCode::style('dot')->generate('Styled QrCode');

| शैली | उदाहरण |
| --- | --- |
| `square` | ![वर्ग](../imgs/200-pixels.png) |
| `dot` | ![बिंदु](../imgs/dot.png) |
| `round` | ![गोल](../imgs/round.png) |

#### Eye Style `(string $style)`

आंख के लिए `square` या `circle` चुनें। विधि का नाम `eye` है:

	QrCode::eye('circle')->generate('Circle eye QrCode');

| शैली | उदाहरण |
| --- | --- |
| `square` | ![वर्ग](../imgs/200-pixels.png) |
| `circle` | ![वृत्त](../imgs/circle-eye.png) |

#### Margin `(int $margin)` (हाशिया परिवर्तन)

एक QrCode के आसपास हाशिया बदलने की क्षमता भी प्रदान की गयी है। इच्छित हाशिया निम्न वाक्य-विन्यास के अनुसार व्यक्त करें:

	QrCode::margin(100);

#### Error Correction (त्रुटि सुधार)

त्रुटि सुधार के स्तर को बदलना भी आसान है।  निम्न वाक्य - विन्यास के अनुसार चलें:

	QrCode::errorCorrection('H');

`errorCorrection` की विधि के लिए निम्न विकल्प समर्थित हैं:

| गलतीयों का सुधार | प्रस्तावित आश्वासन |
| --- | --- |
| L | 7%  codewords में से बहाल किए जा सकते हैं। |
| M | 15%  codewords में से बहाल किए जा सकते हैं। |
| Q | 25%  codewords में से बहाल किए जा सकते हैं। |
| H | 30%  codewords में से बहाल किए जा सकते हैं। |

>अधिक त्रुटि सुधार के उपयोग से QrCode बड़ा हो जाता है और कम सूचना जमा कर सकता है। [त्रुटि सुधार](http://en.wikipedia.org/wiki/QR_code#Error_correction) के बारे मे अधिक पढ़ें।

#### Encoding(एन्कोडिंग)

वर्ण एन्कोडिंग को बदलें जिसका प्रयोग QrCode का निर्माण करने के लिए  किया जाता है। डिफ़ॉल्ट रूप से `ISO-8859-1` एनकोडर के रूप में चयनित है।[वर्ण एनकोडिंग](http://en.wikipedia.org/wiki/Character_encoding) के बारे में अधिक पढ़ें। आप निम्न में से किसी के लिए इसे बदल सकते हैं:

	QrCode::encoding('UTF-8')->generate('Make me a QrCode with special symbols ♠♥!!');

| वर्ण एनकोडर |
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

>`Could not encode content to ISO-8859-1` त्रुटि का अर्थ है कि ग़लत वर्ण एनकोड का प्रकार उपयोग किया गया है।  यदि आप अनिश्चित हैं तो हमारा सुझाव है कि `UTF-8` का उपयोग करें।

#### Merge(विलय)

`मर्ज` विधि एक QrCode पर एक छवि विलीन करता है। यह आमतौर पर एक QrCode के भीतर लोगो रखने के लिए प्रयोग किया जाता है।

	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Make me into a QrCode!');
	QrCode::format('png')->merge('/public/path-to-image.png', .3)->generate('Make me into a QrCode!');
	QrCode::format('png')->merge(public_path('path-to-image.png'), .3, true)->generate('Make me into a QrCode!');

>`merge` विधि में अभी केवल PNG ही समर्थित है।
>`base_path()` उपलब्ध हो और `$absolute` का मान `false` हो, तो `merge` फ़ाइल को `base_path().$filepath` से पढ़ता है; Laravel app base path से सापेक्ष पथ के लिए ऊपर की तरह `/` से शुरू करें (जैसे `'/public/logo.png'`)। अन्य स्थितियों में दिया गया पथ बिना बदलाव के उपयोग होता है।

>आपको `merge` विधि का इस्तेमाल करते समय उच्च स्तर के त्रुटि सुधार का उपयोग करना चाहिए।  सुझाव है कि `errorCorrection('H')` का उपयोग करें।

![Merged Logo](../imgs/merged-qrcode.png)

#### Merge Binary String(द्विआधारी स्ट्रिंग का विलय)

`mergeString` विधि `मर्ज कॉल` वाले ही परिणाम पाने के लिए प्रयोग किया जा सकता है, सिवाय इसके कि इसमे आपको फ़ाइल पथ की बजाय फाइल की एक प्रतिनिधित्व स्ट्रिंग प्रदान करनी होती है। यह तब उपयोगी है जब `स्टोरेज` मुखौटे के साथ काम किया जाता है। इसका इंटरफेस मर्ज कॉल की तरह ही है।

	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'))->generate('Make me into a QrCode!');
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'), .3)->generate('Make me into a QrCode!');

>As with the normal `merge` call, only PNG is supported at this time. The same applies for error correction, high levels are recommened.

#### Advance Usage(अग्रिम उपयोग)

सभी तरीके श्रृंखलन का समर्थन करते हैं। `generate` तरीका अंत में कॉल करें। जैसे कि आप निम्न में से कोई भी रन कर सकते हैं:

	QrCode::size(250)->color(150,90,10)->backgroundColor(10,14,244)->generate('Make me a QrCode!');
	QrCode::format('png')->size(399)->color(40,40,40)->generate('Make me a QrCode!');

आप बिना फ़ाइल सुरक्षित करे, कच्चे स्ट्रिंग व `base64_encode` की एन्कोडेंग देकर भी PNG प्रदर्शित कर सकते हैं।

	<img src="data:image/png;base64, {!! base64_encode(QrCode::format('png')->size(100)->generate('Make me into an QrCode!')) !!} ">

<a id="docs-helpers"></a>
## सहायक

#### सहायक क्या है ?

सहायक QrCode का निर्माण करने का साधारण तरीका है जो स्कैन करने पर पाठक से निश्चित कार्रवाई करवाते हैं।

#### बिटकॉइन (BTC)

यह सहायक भुगतान के लिए स्कैन करने योग्य बिटकॉइन QrCode बनाता है। [अधिक जानकारी](https://bitco.in/en/developer-guide#plain-text)

	QrCode::BTC($address, $amount);
	QrCode::BTC('bitcoin address', 0.334);
	QrCode::size(500)->BTC('address', 0.0034, [
		'label' => 'my label',
		'message' => 'my message',
		'returnAddress' => 'https://example.com/return'
	]);

#### E-Mail (ई-मेल)

यह सहायक ई-मेल qrcode का निर्माण करता है जो ई-मेल का पता, विषय तथा शरीर भरने मे सक्षम होता है।

	QrCode::email($to, $subject, $body);
	
	//Fills in the to address
	QrCode::email('user@example.com');
	
	//Fills in the to address, subject, and body of an e-mail.
	QrCode::email('user@example.com', 'This is the subject.', 'This is the message body.');
	
	//Fills in just the subject and body of an e-mail.
	QrCode::email(null, 'This is the subject.', 'This is the message body.');
	
#### Geo (जियो)

यह सहायक अक्षांश व देशान्तर का निर्माण करता है जिसे फोन पढ़ व Google Maps (गूगल मांचित्र) या अन्य app मे खोल सकता है।

	QrCode::geo($latitude, $longitude);
	
	QrCode::geo(37.822214, -122.481769);
	
#### Phone Number (फ़ोन नंबर)

इस सहायक द्वारा उत्तपन्‍न qrCode स्कैन करने पर नंबर डायल किया जा सकता है।

	QrCode::phoneNumber($phoneNumber);
	
	QrCode::phoneNumber('555-555-5555');
	QrCode::phoneNumber('1-800-Laravel');
	
#### SMS (पाठ संदेश)

इस सहायक द्वारा उत्तपन्‍न QrCode स्कैन करने पर SMS संदेश का भेजने का पता तथा संदेश का शरीर पहले से भरा जा सकता है।

	QrCode::SMS($phoneNumber, $message);
	
	//Creates a text message with the number filled in.
	QrCode::SMS('555-555-5555');
	
	//Creates a text message with the number and message filled in.
	QrCode::SMS('555-555-5555', 'Body of the message');

#### Wi-Fi (वाई-फाई)

इस सहायक द्वारा उत्तपन्‍न qrCode स्कैन करने पर वाईफाई नेटवर्क से जुड़ा जा सकता है।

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
	
	//Connects to an secured, WiFi network.
	QrCode::wiFi([
		'ssid' => 'Network Name',
		'encryption' => 'WPA',
		'password' => 'myPassword'
	]);
	
>वाई-फाई स्कैनिंग Apple उत्पादों में अभी समर्थित नही है।

<a id="docs-common-usage"></a>
## साधारण QrCode उपयोग

आप निम्न तालिका मे से `generate` अनुभाग मे पाए गये उपसर्ग का उपयोग करके और अधिक उन्नत जानकारी स्टोर करने के लिए QrCode का निर्माण कर सकते हैं:

	QrCode::generate('https://example.com');


| प्रयोग | उपसर्ग | उदाहरण |
| --- | --- | --- |
| Website URL | http:// | http://example.com |
| Secured URL | https:// | https://example.com |
| E-mail Address | mailto: | mailto:user@example.com |
| Phone Number | tel: | tel:555-555-5555 |
| Text (SMS) | sms: | sms:555-555-5555 |
| Text (SMS) With Pretyped Message | sms: | sms::I am a pretyped message |
| Text (SMS) With Pretyped Message and Number | sms: | sms:555-555-5555:I am a pretyped message |
| Geo Address | geo: | geo:-78.400364,-85.916993 |
| MeCard | mecard: | MECARD:Example, User;Some Address, Somewhere, 20430;TEL:555-555-5555;EMAIL:user@example.com; |
| VCard | BEGIN:VCARD | [See Examples](https://en.wikipedia.org/wiki/VCard) |
| Wifi | wifi: | wifi:WEP/WPA;SSID;PSK;Hidden(True/False) |

<a id="docs-outside-laravel"></a>
## लरावेल(Laravel) के बाहर उपयोग

आप `Generator` नामक नयी कक्षा स्थापित करके इस पैकेज का लरावेल के बाहर भी उपयोग कर सकते हैं।

	use SimpleSoftwareIO\QrCode\Generator;

	$qrcode = new Generator;
	$qrcode->size(500)->generate('Make a qrcode without Laravel!');
