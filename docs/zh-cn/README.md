> [!IMPORTANT]
> This guide covers Simple QrCode 4, which is retired and will receive no further releases. The package is now [defectivecode/qrcode](https://github.com/DefectiveCode/qrcode), and its documentation is at [defectivecode.com](https://www.defectivecode.com/packages/qrcode/en). The [upgrade guide](https://github.com/DefectiveCode/qrcode/blob/main/UPGRADE.md) covers the move.

[![最新稳定版本](https://poser.pugx.org/simplesoftwareio/simple-qrcode/v/stable.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![许可](https://poser.pugx.org/simplesoftwareio/simple-qrcode/license.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![下载量](https://poser.pugx.org/simplesoftwareio/simple-qrcode/downloads.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode)

#### [English](../en/README.md) | [Deutsch](../de/README.md) | [Español](../es/README.md) | [Français](../fr/README.md) | [Italiano](../it/README.md) | [Português](../pt-br/README.md) | [Русский](../ru/README.md) | [日本語](../ja/README.md) | [한국어](../kr/README.md) | [हिंदी](../hi/README.md) | [简体中文](README.md) | [العربية](../ar/README.md)

<a id="docs-introduction"></a>
## 介绍
Simple QrCode 是基于[Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode) 开发，适用于Laravel框架的软件包. 我们的目的是让二维码能更加便捷的使用在Laravel框架的项目里.

![Example 1](../imgs/example-1.png) ![Example 2](../imgs/example-2.png)

<a id="docs-configuration"></a>
## 配置

#### Composer安装

使用 `composer require simplesoftwareio/simple-qrcode "~4"` 安装软件包。

在启用包自动发现的 Laravel 应用中，服务提供者和 Facade 别名会自动注册。

<a id="docs-ideas"></a>
## 简例

#### 显示视图

一个重要的应用是在页面中添加来源二维码.这样我们的用户就可以通过扫码返回初始页.我们只需要在 footer.blade.php 文件里添加如下代码即可!

	<div class="visible-print text-center">
		{!! QrCode::size(100)->generate(Request::url()); !!}
		<p>扫我返回初始页</p>
	</div>

#### 嵌入二维码

你也可以嵌入二维码在你的邮件中，让收信的用户可以快速扫描.以下是在Laravel中实现的例子:

	//Inside of a blade template.
	<img src="{!!$message->embedData(QrCode::format('png')->generate('Embed me into an e-mail!'), 'QrCode.png', 'image/png')!!}">

<a id="docs-usage"></a>
## 使用说明

#### 基本使用
以下示例在使用 Facade 时请先引入 `use SimpleSoftwareIO\QrCode\Facades\QrCode;`。

使用QrCode的Generator非常方便. 多数情况下只要这样:

	QrCode::generate('Make me into a QrCode!');

这就能创建一个内容是:"Make me into a QrCode!" 的二维码了.

![二维码示例](../imgs/make-me-into-a-qrcode.png)

#### 生成 `generate(string $text, string $filename = null)`

`Generate` 是用来创建二维码的方法.

	QrCode::generate('Make me into a QrCode!');

>注意:要创建二维码必须使用此方法

`generate(string $text, string $filename = null)` 默认生成 SVG。传入非空文件名时，它会将图片写入该路径且不返回任何值。否则，只要 `Illuminate\Support\HtmlString` 类存在（即使不在 Laravel 应用中），就返回其实例；该类不存在时返回字符串。可以直接在 Blade 页面中使用：

	{!! QrCode::generate('Make me into a QrCode!'); !!}

`generate` 方法的第二个参数是指定要存储图片数据的文件地址及命名.

	QrCode::generate('Make me into a QrCode!', '../public/qrcodes/qrcode.svg');

#### 格式  `format(string $format)`

现支持 PNG，EPS，SVG 三种格式,设置方式如下:

	QrCode::format('png')->generate('Make me into a QrCode!');  //放回PNG图片
	QrCode::format('eps')->generate('Make me into a QrCode!');  //放回EPS图片
	QrCode::format('svg')->generate('Make me into a QrCode!');  //放回SVG图片

> 必须 `imagick` PHP扩展才能生成 `png` 图片.

#### 尺寸 `size(int $size)`

>QrCode 的 Generator 默认生成 100 像素的二维码。

你可以使用 `size` 方法来设置二维码尺寸.下方是设置像素尺寸的方法:

	QrCode::size(100);

![200 像素](../imgs/200-pixels.png) ![250 像素](../imgs/250-pixels.png)

#### 颜色  `color(int $red, int $green, int $blue, int $alpha = null)`

>注意改变颜色后,可能会导致某些设备难以识别.

颜色设置的格式必须是RGBA格式. 设置方式如下:

    QrCode::color(255, 0, 0);
    QrCode::color(255, 0, 0, 25);

![红色二维码](../imgs/red-qrcode.png) ![红色透明二维码](../imgs/red-25-transparent.png)


#### 背景颜色 `backgroundColor(int $red, int $green, int $blue, int $alpha = null)`

你可以使用`backgroundColor` 方法来设置背景颜色.

	QrCode::backgroundColor(255, 0, 0); // 红色背景二维码
	QrCode::backgroundColor(255, 0, 0, 25); // 红色25%透明背景二维码

![红色背景二维码](../imgs/red-background.png) ![红色透明背景二维码](../imgs/red-25-transparent-background.png)

#### 渐变 `gradient($startRed, $startGreen, $startBlue, $endRed, $endGreen, $endBlue, string $type)`

你可以使用 `gradient` 方法设置渐变：

    QrCode::gradient(255, 0, 0, 0, 0, 255, 'vertical')->generate('Make me into a QrCode!');

支持以下渐变类型:

| 类型 | 范例 |
| --- | --- |
| `vertical`垂直 | ![垂直](../imgs/vertical.png) |
| `horizontal`水平 | ![水平](../imgs/horizontal.png) |
| `diagonal`对角 | ![对角](../imgs/diagonal.png) |
| `inverse_diagonal`反对角 | ![反对角](../imgs/inverse_diagonal.png) |
| `radial`迳向 | ![迳向](../imgs/radial.png) |

#### 定位颜色 `eyeColor(int $eyeNumber, int $innerRed, int $innerGreen, int $innerBlue, int $outterRed = 0, int $outterGreen = 0, int $outterBlue = 0)`

你可以使用 `eyeColor` 方法设置定位眼颜色.

    QrCode::eyeColor(0, 255, 255, 255, 0, 0, 0)->generate('Make me into a QrCode!');

| 数量 | 范例 |
| --- | --- |
| `0` | ![Eye 0](../imgs/eye-0.png) |
| `1` | ![Eye 1](../imgs/eye-1.png)|
| `2` | ![Eye 2](../imgs/eye-2.png) |

#### 风格 `style(string $style, float $size = 0.5)`

二维码风格可以轻易的使用 `square`, `dot` 或 `round`来调换. 这将改变二维码中的信息块风格. 第二个参数是设置dot'点'的大小和round的圆度.

    QrCode::style('dot')->generate('Make me into a QrCode!');

| 风格 | 范例 |
| --- | --- |
| `square`方 | ![方](../imgs/200-pixels.png) |
| `dot`点 | ![点](../imgs/dot.png)|
| `round`圆 | ![圆](../imgs/round.png) |

#### 定位眼风格 `eye(string $style)`

二维码定位眼支持两种形状：`square` 方形和 `circle` 圆形。

    QrCode::eye('circle')->generate('Make me into a QrCode!');

| 风格 | 范例 |
| --- | --- |
| `square`方 | ![方](../imgs/200-pixels.png) |
| `circle`圆 | ![圆](../imgs/circle-eye.png)|

#### 边距 `margin(int $margin)`

也支持设置边距. 设置方式如下:

	QrCode::margin(100);

#### 容错级别

改变二维码的容错级别也很方便.  只要这么设置:

	QrCode::errorCorrection('H');

下方是 `errorCorrection` 方法支持的容错级别设置.

| 容错级别 | 说明 |
| --- | --- |
| L | 7% 的字节码恢复率. |
| M | 15% 的字节码恢复率. |
| Q | 25% 的字节码恢复率. |
| H | 30% 的字节码恢复率. |

>容错级别越高,二维码越大且能存储的数据越少. 详情见: [error correction](http://en.wikipedia.org/wiki/QR_code#Error_correction).

#### 编码

QrCode 创建二维码时可以使用不同的编码.  默认使用 `ISO-8859-1`.  详情见 [character encoding](http://en.wikipedia.org/wiki/Character_encoding) 你可以使用以下的任一种编码:

	QrCode::encoding('UTF-8')->generate('Make me a QrCode with special symbols ♠♥!!');

| 编码 |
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

> 若抛出 `Could not encode content to ISO-8859-1` 意味着使用了错误的编码.  我们建议你使用 `UTF-8`.

#### 合并  `(string $filepath, float $percentage = .2, bool $absolute = false)`

 `merge` 方法可以让QrCode为生成结果加上图片.  常见的用法是在二维码上加Logo.

	//生成中间有图片的二维码
	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Make me into a QrCode!');

	//生成中间有图片的二维码,且图片占整个二维码图片的30%.
	QrCode::format('png')->merge('/public/path-to-image.png', .3)->generate('Make me into a QrCode!');

	//生成中间有图片的二维码,且图片占整个二维码图片的30%.
	QrCode::format('png')->merge(public_path('path-to-image.png'), .3, true)->generate('Make me into a QrCode!');

> `merge` 方法当前只支持PNG格式的图片
> 只有 `base_path()` 函数存在且 `$absolute` 为 `false` 时，才会按 `base_path().$filepath` 读取文件。若希望路径相对于 Laravel 应用根目录，请以 `/` 开头，例如 `'/public/logo.png'`。其他情况下原样使用传入的路径；传入 `true` 可使用绝对路径。

> 为了让二维码保持高可识别度,建议在使用 `merge` 方法时把二维码的容错级别提高. 我们推荐使用: `errorCorrection('H')`.

![合并Logo](../imgs/merged-qrcode.png)

#### 二进制合并 `(string $content, float $percentage = .2)`

 `mergeString` 方法与 `merge` 方法类似, 不同的是它允许你使用一个二进制的String代替图片文件. 这在使用 `Storage` 存储时,会显得很方便. 它的参数与 `merge` 类似.

	//生成中间有图片的二维码
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'))->generate('Make me into a QrCode!');

	//生成中间有图片的二维码,且图片占整个二维码图片的30%.
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'), .3)->generate('Make me into a QrCode!');

> 和 `merge` 方法一样,当前只支持PNG格式. 同样建议将二维码的容错级别提高.

#### 高级用法

所有的方法都支持链式调用.  `generate` 方法必须在最后.  例如:

	QrCode::size(250)->color(150,90,10)->backgroundColor(10,14,244)->generate('Make me a QrCode!');
	QrCode::format('png')->size(399)->color(40,40,40)->generate('Make me a QrCode!');

你还能不存储图片,而使用 `base64_encode` 来将二进制数据直接显示成二维码图片.

	<img src="data:image/png;base64, {!! base64_encode(QrCode::format('png')->size(100)->generate('Make me into an QrCode!')) !!} ">

<a id="docs-helpers"></a>
## 助手模板

#### 什么是助手模板?

助手模板生成一些简易二维码, 扫描二维码时会进行某些操作.

#### BitCoin比特币

这个模板生成可扫描的比特币付款二维码。[详情](https://bitco.in/en/developer-guide#plain-text)

	QrCode::BTC($address, $amount);

	//发送0.334BTC到该地址
	QrCode::BTC('bitcoin address', 0.334);

	//发送0.334BTC到该地址和一些可选设置
	QrCode::size(500)->BTC('address', 0.0034, [
        'label' => 'my label',
        'message' => 'my message',
        'returnAddress' => 'https://example.com/return'
    ]);

#### E-Mail

这个模板可以生成一个直接发E-mail的二维码.包含了发邮件的地址,标题,和内容

	QrCode::email($to, $subject, $body);

	//加入一个邮件地址
	QrCode::email('foo@bar.com');

	//加一个邮件地址、标题、内容至二维码.
	QrCode::email('foo@bar.com', 'This is the subject.', 'This is the message body.');

	//只加标题和内容.
	QrCode::email(null, 'This is the subject.', 'This is the message body.');

#### 位置

这个模板能创建一个包含一个经纬度的位置二维码, 并在谷歌地图或类似应用中打开.

	QrCode::geo($latitude, $longitude);

	QrCode::geo(37.822214, -122.481769);

#### 手机号

这个模板能创建一个包含手机号的二维码, 并拨号.

	QrCode::phoneNumber($phoneNumber);

	QrCode::phoneNumber('555-555-5555');
	QrCode::phoneNumber('1-800-Laravel');

#### 短信

这个模板能创建能创建一个包含发送短信目标手机号和内容的二维码.

	QrCode::SMS($phoneNumber, $message);

	//创建一个只有手机号的短信二维码.
	QrCode::SMS('555-555-5555');

	//创建一个包含手机号和文字内容的短信二维码.
	QrCode::SMS('555-555-5555', 'Body of the message');

#### WiFi

这个模板能创建扫一下能连接WIFI的二维码.

	QrCode::wiFi([
		'encryption' => 'WPA/WEP',
		'ssid' => '网络的SSID',
		'password' => '网络的密码',
		'hidden' => '是否是一个隐藏SSID的网络'
	]);

	//连接一个开放的网络
	QrCode::wiFi([
		'ssid' => '网络名称',
	]);

	//连接一个开放并隐藏的网络.
	QrCode::wiFi([
		'ssid' => '网络名称',
		'hidden' => 'true'
	]);

	//连接一个加密的WIFI网络.
	QrCode::wiFi([
		'ssid' => '网络名称',
		'encryption' => 'WPA',
		'password' => '密码'
	]);

> WIFI扫描目前苹果产品不支持.

<a id="docs-common-usage"></a>
## QrCode 常规用法

你还能通过下面表中的前缀信息创建适合更多场合的二维码

	QrCode::generate('https://example.com');


| 使用场景 | 前缀 | 例子 |
| --- | --- | --- |
| 网址 | http:// | http://example.com |
| 加密网址 | https:// | https://example.com |
| E-mail 地址 | mailto: | mailto:user@example.com |
| 电话号码 | tel: | tel:555-555-5555 |
| 文字短信 | sms: | sms:555-555-5555 |
| 文字短信内容 | sms: | sms::I am a pretyped message |
| 文字短信同时附带手机号和短信内容 | sms: | sms:555-555-5555:I am a pretyped message |
| 坐标 | geo: | geo:-78.400364,-85.916993 |
| MeCard名片 | mecard: | MECARD:Example, User;Some Address, Somewhere, 20430;TEL:555-555-5555;EMAIL:user@example.com; |
| VCard名片 | BEGIN:VCARD | [更多范例](https://en.wikipedia.org/wiki/VCard) |
| Wifi | wifi: | wifi:WEP/WPA;SSID;PSK;Hidden(True/False) |

<a id="docs-outside-laravel"></a>
## 在 Laravel 外的调用方式

在 Laravel 框架之外使用时，实例化 `Generator` 类即可。

	use SimpleSoftwareIO\QrCode\Generator;

	$qrcode = new Generator;
	$qrcode->size(500)->generate('Make a qrcode without Laravel!');
