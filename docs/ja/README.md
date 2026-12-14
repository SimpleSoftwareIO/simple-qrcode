> [!IMPORTANT]
> This guide covers Simple QrCode 4, which is retired and will receive no further releases. The package is now [defectivecode/qrcode](https://github.com/DefectiveCode/qrcode), and its documentation is at [defectivecode.com](https://www.defectivecode.com/packages/qrcode/en). The [upgrade guide](https://github.com/DefectiveCode/qrcode/blob/main/UPGRADE.md) covers the move.

[![Latest Stable Version](https://poser.pugx.org/simplesoftwareio/simple-qrcode/v/stable.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![License](https://poser.pugx.org/simplesoftwareio/simple-qrcode/license.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![Total Downloads](https://poser.pugx.org/simplesoftwareio/simple-qrcode/downloads.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode)

#### [English](../en/README.md) | [Deutsch](../de/README.md) | [Español](../es/README.md) | [Français](../fr/README.md) | [Italiano](../it/README.md) | [Português](../pt-br/README.md) | [Русский](../ru/README.md) | [日本語](../ja/README.md) | [한국어](../kr/README.md) | [हिंदी](../hi/README.md) | [简体中文](../zh-cn/README.md) | [العربية](../ar/README.md)

- [イントロダクション](#docs-introduction)
- [設定](#docs-configuration)
- [簡単な使い方](#docs-ideas)
- [使い方](#docs-usage)
- [ヘルパー](#docs-helpers)
- [よくあるQRコードの利用方法](#docs-common-usage)
- [Laravel外での使い方](#docs-outside-laravel)

<a id="docs-introduction"></a>
## イントロダクション
Simple QrCode は [Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode) を元に作られた 人気のあるLaravelフレームワークで簡単に使う事のできるラッパーです。Laravelユーザーになじみのある使い方ができるように開発されました。

![Example 1](../imgs/example-1.png) ![Example 2](../imgs/example-2.png)

<a id="docs-configuration"></a>
## 設定

#### Composer

`composer require simplesoftwareio/simple-qrcode "~4"` を実行してパッケージを追加します。

Laravelアプリケーションでパッケージディスカバリーが有効な場合、サービスプロバイダーとファサードのエイリアスは自動的に登録されます。

<a id="docs-ideas"></a>
## 簡単な使い方

#### 画面に表示する

このパッケージの主なアイテムは 画面に表示する機能です。
カスタマーはコードをスキャンするだけで 画面に戻ることが出来ます。以下の内容を footer.blade.php に追加しました。

	<div class="visible-print text-center">
		{!! QrCode::size(100)->generate(Request::url()); !!}
		<p>スキャンして元のページに戻ります</p>
	</div>

#### QRコードを埋め込む

ユーザーがすばやくスキャンできるように、電子メールの中にQRコードを埋め込むことができます。 以下はLaravelでこれを行う方法の例です。

	// Bladeテンプレート内で以下のように書きます
	<img src="{!!$message->embedData(QrCode::format('png')->generate('Embed me into an e-mail!'), 'QrCode.png', 'image/png')!!}">

<a id="docs-usage"></a>
## 使い方

#### 基本的な使い方

Laravelでは以下のファサードを読み込みます。

	use SimpleSoftwareIO\QrCode\Facades\QrCode;

使い方はとても簡単です。 最も基本的な構文は次のとおりです。

	QrCode::generate('Make me into a QrCode!');

これで「Make me into a QrCode!」というQRコードが作成されます。

![QRコード生成例](../imgs/make-me-into-a-qrcode.png)

#### 生成する

`generate`はQRコードを生成するのに使われます。

	QrCode::generate('Make me into a QrCode!');

>要注意： チェーン内で使用する場合は、このメソッドを最後に呼び出す必要があります。

`generate`はデフォルトでSVG画像を生成します。空でない`$filename`を指定すると、そのパスに画像を書き込み、値を返しません。指定しない場合、`Illuminate\Support\HtmlString`クラスが存在すればLaravelの外でもそのインスタンスを返し、存在しなければ文字列を返します。
Laravel Blade に以下の様に書くことで モダンなブラウザに表示することができます。

	{!! QrCode::generate('Make me into a QrCode!'); !!}

`generate`メソッドの第二引数はQrCodeを保存するパスとファイルネームです。

	QrCode::generate('Make me into a QrCode!', '../public/qrcodes/qrcode.svg');

#### フォーマットを変える `(string $format)`

>QrCode Generator のデフォルトフォーマットはSVGイメージです。

現在PNG、EPS、およびSVGの 3つのフォーマットがサポートされています。
フォーマットを変更するには、次のコードを使用します。

	QrCode::format('png')->generate('Make me into a QrCode!');
	QrCode::format('eps')->generate('Make me into a QrCode!');
	QrCode::format('svg')->generate('Make me into a QrCode!');

> PNG画像の生成には`imagick` PHP拡張が必要です。

#### サイズの変更 `(int $size)`

>QrCode GeneratorはデフォルトでQRコードを作成するためにピクセルで可能な最小サイズを返します。

`size`メソッドを使うことでQrCodeのサイズを変えることができます。 次の構文を使用して、必要なサイズをピクセル単位で指定します。

	QrCode::size(100);

#### 色の変更 `(int $red, int $green, int $blue, int $alpha = null)`

>要注意 色を変えるときには注意してください。QrCodeの読み込みが難しくなる 色が有ります。

色はRGBA (赤・緑・青・アルファ)で指定します。次のようにしてQrCodeの色を変更できます:

	QrCode::color(255, 0, 0);
	QrCode::color(255, 0, 0, 25);

![赤のQRコード](../imgs/red-qrcode.png) ![透明な赤のQRコード](../imgs/red-25-transparent.png)

背景色も同じように変更できます。

#### 背景色の変更 `(int $red, int $green, int $blue, int $alpha = null)`

`backgroundColor`メソッドを呼び出すことでQRコードの背景色を変更できます。

	QrCode::backgroundColor(255, 0, 0); // 赤が背景色のQRコード
	QrCode::backgroundColor(255, 0, 0, 25);

![赤が背景色のQRコード](../imgs/red-background.png) ![赤が背景色で透過なQRコード](../imgs/red-25-transparent-background.png)

#### グラデーション `(int $startRed, int $startGreen, int $startBlue, int $endRed, int $endGreen, int $endBlue, string $type)`

`gradient`メソッドを呼び出すことでQRコードにグラデーションを適用することができます。

以下のグラデーションタイプがサポートされています:

| タイプ                | 例                                                                                                                                    |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `vertical`         | ![Vertical](../imgs/vertical.png)                 |
| `horizontal`       | ![Horizontal](../imgs/horizontal.png)             |
| `diagonal`         | ![Diagonal](../imgs/diagonal.png)                 |
| `inverse_diagonal` | ![Inverse Diagonal](../imgs/inverse_diagonal.png) |
| `radial`           | ![Radial](../imgs/radial.png)                     |

#### 切り出しシンボル色 `(int $eyeNumber, int $innerRed, int $innerGreen, int $innerBlue, int $outterRed = 0, int $outterGreen = 0, int $outterBlue = 0)`

`eyeColor`メソッドを呼び出すことで切り出しシンボルの色を変更することもできます。

	QrCode::eyeColor(0, 255, 255, 255, 0, 0, 0); // シンボル番号`0`の色を変更します

| シンボル番号 | 例                                                                                                               |
|--------|-----------------------------------------------------------------------------------------------------------------|
| `0`    | ![Eye 0](../imgs/eye-0.png)  |
| `1`    | ![Eye 1](../imgs/eye-1.png)  |
| `2`    | ![Eye  2](../imgs/eye-2.png) |


#### スタイル `(string $style, float $size = 0.5)`

ブロックのスタイルは`style`メソッドを使用して`square`、`dot`、`round`に変更できます。 
これはQRコードの内部のブロックを変更します。
2つめのパラメーターは`dot`と`round`の大きさを指定します。

	QrCode::style('dot'); // `dot`スタイルに変更

| スタイル     | 例                                                                                                                    |
|----------|----------------------------------------------------------------------------------------------------------------------|
| `square` | ![Square](../imgs/200-pixels.png) |
| `dot`    | ![Dot](../imgs/dot.png)                    |
| `round`  | ![Round](../imgs/round.png)       |

#### 切り出しシンボルのスタイル `(string $style)`

切り出しシンボルのスタイルは`eye`メソッドを使用して`square`、`circle`に変更できます。

	QrCode::eye('circle'); // `circle`スタイルの切り出しシンボルに変更

| スタイル     | 例                                                                                                                    |
|----------|----------------------------------------------------------------------------------------------------------------------|
| `square` | ![Square](../imgs/200-pixels.png) |
| `circle` | ![Circle](../imgs/circle-eye.png) |

#### マージンの変更 `(int $margin)`

QRコード周辺のマージンを変更する機能もサポートされています。 次の構文を使用してマージンを指定します:

	QrCode::margin(100);

#### エラー訂正 `(string $errorCorrection)`

エラー訂正レベルの変更は簡単です。次のようにします：

	QrCode::errorCorrection('H');

`errorCorrection` メソッドによってサポートされているオプション値は以下の通りです：

| エラー訂正レベル | 補償できる誤りの割合       |
|----------|------------------|
| L        | 7% までの誤りが復元できます  |
| M        | 15% までの誤りが復元できます |
| Q        | 25% までの誤りが復元できます |
| H        | 30% までの誤りが復元できます |

> より高いエラー訂正レベルを使用すると、QRコードの大きさはより大きくなり、格納できるデータ量は少なくなります。詳しくは [エラー訂正（リンク先は英語です）](http://en.wikipedia.org/wiki/QR_code#Error_correction) をご覧ください。

#### 文字コード `(string $encoding)`

QRコードの生成に使われる文字コードを変更します。デフォルトでは`ISO-8859-1`が指定されています。
詳細は [文字コード](https://ja.wikipedia.org/wiki/%E6%96%87%E5%AD%97%E3%82%B3%E3%83%BC%E3%83%89) をお読みください。

以下のようにして文字コードを変更できます:

	QrCode::encoding('UTF-8')->generate('日本語や特殊な文字を含むQRコードも作れます♠♥!!');

| 文字コード        |
|--------------|
| ISO-8859-1   |
| ISO-8859-2   |
| ISO-8859-3   |
| ISO-8859-4   |
| ISO-8859-5   |
| ISO-8859-6   |
| ISO-8859-7   |
| ISO-8859-8   |
| ISO-8859-9   |
| ISO-8859-10  |
| ISO-8859-11  |
| ISO-8859-12  |
| ISO-8859-13  |
| ISO-8859-14  |
| ISO-8859-15  |
| ISO-8859-16  |
| SHIFT-JIS    |
| WINDOWS-1250 |
| WINDOWS-1251 |
| WINDOWS-1252 |
| WINDOWS-1256 |
| UTF-16BE     |
| UTF-8        |
| ASCII        |
| GBK          |
| EUC-KR       |

#### 重ね合わせ `(string $filepath, float $percentage = .2, bool $absolute = false)`

`merge`メソッドはQRコードの上に画像を重ね合わせます。この機能は主にQRコードの中にロゴなどを配置する目的で使われます。

    //中央に画像を配置したQRコードを生成します
	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Make me into a QrCode!');
	
    //中央に画像を配置したQRコードを生成します。配置された画像は最大でQRコードの大きさの30%になります。
	QrCode::format('png')->merge('/public/path-to-image.png', .3)->generate('Make me into a QrCode!');
	
    //中央に画像を配置したQRコードを生成します。配置された画像は最大でQRコードの大きさの30%になります。
	QrCode::format('png')->merge(public_path('path-to-image.png'), .3, true)->generate('Make me into a QrCode!');

> `merge`メソッドは現在のところPNGファイルのみをサポートしています。
> `base_path()`が利用でき、`$absolute`が`false`の場合、`merge`は`base_path().$filepath`からファイルを読み込みます。Laravelのアプリのベースパスからの相対指定には、上の例や`'/public/logo.png'`のようにスラッシュから始めてください。それ以外の場合、渡したパスがそのまま使われます。

> `merge`メソッドを使用して画像を重ねているときでもQRコードを読み取れるようにするために、エラー訂正レベルも高くするべきです。`errorCorrection('H')`の使用を推奨します。

![ロゴを重ねた状態のサンプル](../imgs/merged-qrcode.png)

#### バイナリ文字列による重ね合わせ `(string $content, float $percentage = .2)`

`mergeString`メソッドは、ファイルを指定する代わりにバイナリ文字列を受け取る点を除いては`merge`メソッドと同様の挙動になります。

	// 中央に画像を配置したQRコードを生成します
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'))->generate('Make me into a QrCode!');
	
	// 中央に画像を配置したQRコードを生成します。配置された画像は最大でQRコードの大きさの30%になります。
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'), .3)->generate('Make me into a QrCode!');

> `merge`メソッドと同様に、現時点ではPNG形式のみサポートしています。エラー訂正についても同様にHレベルを推奨します。

#### 一歩進んだ使い方

全てのメソッドはチェーン呼び出しをサポートしています。`generate`メソッドは必ず最後に呼び出されなければいけません。例えば以下のようになります:

	QrCode::size(250)->color(150,90,10)->backgroundColor(10,14,244)->generate('Make me a QrCode!');
	QrCode::format('png')->size(399)->color(40,40,40)->generate('Make me a QrCode!');

そのままのバイナリ文字列と`base64_encode`によるエンコーディングを組み合わせて、PNG画像をファイルとして保存することなく直接表示することもできます。

	<img src="data:image/png;base64, {!! base64_encode(QrCode::format('png')->size(100)->generate('Make me into an QrCode!')) !!} ">

<a id="docs-helpers"></a>
## ヘルパー

#### ヘルパーとは

ヘルパーは読み込み時に特定のアクションを実行するQRコードを簡単に生成するための機能です。

#### ビットコイン

このヘルパーはビットコインの支払用QRコードを生成します。[詳細情報（リンク先は英語です）](https://bitco.in/en/developer-guide#plain-text)

	QrCode::BTC($address, $amount);
	
	// 0.334BTCを指定したアドレスに送金
	QrCode::BTC('bitcoin address', 0.334);
	
	// いくつかのオプションを付けて0.334BTCを指定したアドレスに送金
	QrCode::size(500)->BTC('address', 0.0034, [
        'label' => 'my label',
        'message' => 'my message',
        'returnAddress' => 'https://example.com/return'
    ]);

#### Eメール

このヘルパーはEメールアドレス、件名、本文を指定してメールを送信するQRコードを生成します。

	QrCode::email($to, $subject, $body);
	
	// アドレスを指定します
	QrCode::email('user@example.com');
	
	// アドレス、件名、本文を指定します
	QrCode::email('user@example.com', 'This is the subject.', 'This is the message body.');
	
	// メールの件名と本文のみを指定します
	QrCode::email(null, 'This is the subject.', 'This is the message body.');
	
#### 位置情報

このヘルパーは緯度と経度を指定してGoogleマップなどの地図アプリを開くQRコードを生成します。

	QrCode::geo($latitude, $longitude);
	
	QrCode::geo(37.822214, -122.481769);
	
#### 電話番号

このヘルパーは読み取ったときに電話をかけるQRコードを生成します。

	QrCode::phoneNumber($phoneNumber);
	
	QrCode::phoneNumber('555-555-5555');
	QrCode::phoneNumber('1-800-Laravel');
	
#### SMS

このヘルパーは送信先と本文を指定してSMSメッセージを作成するQRコードを生成します。

	QrCode::SMS($phoneNumber, $message);
	
	// 電話番号が入力済みの状態でSMSメッセージを作成します
	QrCode::SMS('555-555-5555');
	
	// 電話番号と本文が入力済みの状態でSMSメッセージを作成します
	QrCode::SMS('555-555-5555', 'Body of the message');

#### Wi-Fi

このヘルパーはWi-Fiの接続情報を自動入力するQRコードを生成します。

	QrCode::wiFi([
		'encryption' => 'WPA/WEP',
		'ssid' => 'SSID of the network',
		'password' => 'Password of the network',
		'hidden' => 'Whether the network is a hidden SSID or not.'
	]);
	
	// Wi-Fiのオープンネットワークに接続します
	QrCode::wiFi([
		'ssid' => 'Network Name',
	]);
	
	// SSIDの公開されていないオープンネットワークに接続します
	QrCode::wiFi([
		'ssid' => 'Network Name',
		'hidden' => 'true'
	]);
	
	// 暗号化されたWi-Fiネットワーク接続します
	QrCode::wiFi([
		'ssid' => 'Network Name',
		'encryption' => 'WPA',
		'password' => 'myPassword'
	]);
	
> Wi-Fi接続情報のQRコードは現在のところApple社の製品ではサポートされていません。

<a id="docs-common-usage"></a>
## よくあるQRコードの利用方法

`generate`メソッドに渡す文字列にプレフィックスを付けることで、様々なQRコードを生成できます。

	QrCode::generate('http://example.com');


| 利用方法            | プレフィックス     | 例                                                                                                        |
|-----------------|-------------|----------------------------------------------------------------------------------------------------------|
| ウェブサイトURL       | http://     | http://example.com                                                                             |
| 暗号化されたウェブサイトURL | https://    | https://example.com                                                                            |
| Eメールアドレス        | mailto:     | mailto:user@example.com                                                                         |
| 電話番号            | tel:        | tel:555-555-5555                                                                                         |
| SMS             | sms:        | sms:555-555-5555                                                                                         |
| 本文入力済みSMS       | sms:        | sms::入力済みメッセージ                                                                                           |
| 本文・宛先入力済みSMS    | sms:        | sms:555-555-5555:入力済みメッセージ                                                                               |
| 位置情報            | geo:        | geo:-78.400364,-85.916993                                                                                |
| MeCard          | mecard:     | MECARD:Example, User;Some Address, Somewhere, 20430;TEL:555-555-5555;EMAIL:user@example.com; |
| VCard           | BEGIN:VCARD | [例（リンク先は英語です）](https://en.wikipedia.org/wiki/VCard)                                                      |
| Wi-Fi           | wifi:       | wifi:WEP/WPA;SSID;PSK;Hidden(True/False)                                                                 |

<a id="docs-outside-laravel"></a>
## Laravel外での使い方

このパッケージは`Generator`クラスをインスタンス化することで、Laravelの外でも使えます。

	use SimpleSoftwareIO\QrCode\Generator;

	$qrcode = new Generator;
	$qrcode->size(500)->generate('Make a qrcode without Laravel!');
