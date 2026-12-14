> [!IMPORTANT]
> This guide covers Simple QrCode 4, which is retired and will receive no further releases. The package is now [defectivecode/qrcode](https://github.com/DefectiveCode/qrcode), and its documentation is at [defectivecode.com](https://www.defectivecode.com/packages/qrcode/en). The [upgrade guide](https://github.com/DefectiveCode/qrcode/blob/main/UPGRADE.md) covers the move.

[![Latest Stable Version](https://poser.pugx.org/simplesoftwareio/simple-qrcode/v/stable.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![License](https://poser.pugx.org/simplesoftwareio/simple-qrcode/license.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![Total Downloads](https://poser.pugx.org/simplesoftwareio/simple-qrcode/downloads.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode)

#### [English](../en/README.md) | [Deutsch](../de/README.md) | [Español](../es/README.md) | [Français](../fr/README.md) | [Italiano](../it/README.md) | [Português](../pt-br/README.md) | [Русский](../ru/README.md) | [日本語](../ja/README.md) | [한국어](../kr/README.md) | [हिंदी](../hi/README.md) | [简体中文](../zh-cn/README.md) | [العربية](../ar/README.md)

- [Einführung](#docs-introduction)
- [Installation](#docs-configuration)
- [Einfache Anwendungsideen](#docs-ideas)
- [Nutzungsbeispiele](#docs-usage)
- [Helfer](#docs-helpers)
- [Häufig verwendete QrCodes](#docs-common-usage)
- [Verwendung außerhalb von Laravel](#docs-outside-laravel)

<a id="docs-introduction"></a>
## Einführung
Simple QrCode stellt eine komfortable Schnittstelle zum Generieren von QrCodes für das beliebte Laravel Framework dar und basiert auf der großartigen Arbeit von [Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode). Das Paket ist einfach zu installieren und bietet ein Laravel-Nutzern vertrautes Nutzererlebnis.   

![Example 1](../imgs/example-1.png) ![Example 2](../imgs/example-2.png)

<a id="docs-configuration"></a>
## Installation

#### Composer

Das Paket kann durch Ausführung von `composer require simplesoftwareio/simple-qrcode "~4"` installiert werden. 

In Laravel-Anwendungen mit aktivierter Paket-Erkennung werden der Service Provider und der Facade-Alias automatisch registriert.

<a id="docs-ideas"></a>
## Einfache Anwendungsideen

#### Druckansicht

Wir verwenden das Package hauptsächlich dazu, QrCodes auf all unseren Druckansichten zu platzieren.  So können unsere Kunden durch einfaches Scannen des QrCodes auf der ausgedruckten Seite zur Ursprungsseite zurückfinden.  Erreicht haben wir das durch ein Hinzufügen der folgenden Zeilen in unserer footer.blade.php Datei:   

	<div class="visible-print text-center">
		{!! QrCode::size(100)->generate(Request::url()); !!}
		<p>Scan mich, um zur Original-Seite zurückzukehren.</p>
	</div>

#### Einbetten eines QrCodes

Ein QrCode kann in eine E-Mail eingebettet werden, um den Nutzern ein schnelles Scannen zu ermöglichen.  Das folgende Beispiel zeigt, wie man dies mit Laravel umsetzt:

	// Innerhalb eines Blade Templates.
	<img src="{!!$message->embedData(QrCode::format('png')->generate('Bette mich in eine E-Mail ein!'), 'QrCode.png', 'image/png')!!}">

<a id="docs-usage"></a>
## Nutzungsbeispiele

#### Grundfunktionen

```
// Alle Beispiele gehen davon aus, dass die QrCode Facade über die untenstehende Code-Zeile eingebunden wird.

use SimpleSoftwareIO\QrCode\Facades\QrCode;
```

Die Verwendung des QrCode Generators ist sehr einfach. Die einfachste Art der Nutzung ist:

	use SimpleSoftwareIO\QrCode\Facades\QrCode;

	QrCode::generate('Wandel mich in einen QrCode!');

Dies wird einen QrCode mit dem Inhalt "Wandel mich in einen QrCode!" generieren.

#### Generate `(string $text, string $filename = null)`

`Generate` wird genutzt, um den QrCode zu generieren.

	QrCode::generate('Wandel mich in einen QrCode!');

Standardmäßig erzeugt `generate` SVG-Daten. Mit einem nicht leeren `$filename` schreibt die Methode die Bilddaten in diese Datei und gibt keinen Wert zurück. Andernfalls gibt sie eine `Illuminate\Support\HtmlString` Instanz zurück, sobald diese Klasse existiert, auch außerhalb von Laravel; ist die Klasse nicht vorhanden, gibt sie einen String zurück. Über Laravels Blade Template System kann das Ergebnis direkt in modernen Browsern angezeigt werden:

	{!! QrCode::generate('Wandel mich in einen QrCode!'); !!}

Die `generate` Methode akzeptiert als zweiten Parameter einen Dateipfad zum Speichern des QrCodes in einer Zieldatei:

	QrCode::generate('Wandel mich in einen QrCode!', '../public/qrcodes/qrcode.svg');

#### Format `(string $format)`

Es werden derzeit drei Bildformate unterstützt: `png`, `eps` und `svg`.  Das gewünschte Format kann wie folgt gewählt werden:

	QrCode::format('png')->generate('Wandel mich in einen QrCode!');
	QrCode::format('eps')->generate('Wandel mich in einen QrCode!');
	QrCode::format('svg')->generate('Wandel mich in einen QrCode!');

> `imagick` wird benötigt, um ein `png` zu generieren.

#### Size `(int $size)`

Die gewünschte Größe des QrCodes kann über die `size` Methode festgelegt werden.  Dazu wird einfach die gewünschte Größe in Pixel übergeben:

	QrCode::size(100);

![200 Pixels](../imgs/200-pixels.png) ![250 Pixels](../imgs/250-pixels.png)

#### Color `(int $red, int $green, int $blue, int $alpha = null)`

>Vorsicht beim Ändern der Farbe eines QrCodes: einige QrCode-Leser haben große Schwierigkeiten, farbige QrCodes zu lesen.

Alle Farben werden im RGBA (Rot, Grün, Blau, Alpha) Format angegeben. Die Farbe eines QrCodes kann wie folgt geändert werden:

	QrCode::color(255, 0, 0); // Roter QrCode
	QrCode::color(255, 0, 0, 25);

![Red QrCode](../imgs/red-qrcode.png) ![Red Transparent QrCode](../imgs/red-25-transparent.png)

#### Background Color `(int $red, int $green, int $blue, int $alpha = null)`

Die Hintergrundfarbe eines QrCodes kann über die `backgroundColor` Methode geändert werden.

	QrCode::backgroundColor(255, 0, 0); // QrCode mit rotem Hintergrund
	QrCode::backgroundColor(255, 0, 0, 25);

![Red Background QrCode](../imgs/red-background.png) ![Red Transparent Background QrCode](../imgs/red-25-transparent-background.png)

#### Gradient `$startRed, $startGreen, $startBlue, $endRed, $endGreen, $endBlue, string $type)`

Einem QrCode kann über die `gradient` Methode ein Farbverlauf zugewiesen werden.

Die folgenden Typen von Gradienten werden unterstützt:

| Typ | Beispiel |
| --- | --- |
| `vertical` | ![Veritcal](../imgs/vertical.png) |
| `horizontal` | ![Horizontal](../imgs/horizontal.png) |
| `diagonal` | ![Diagonal](../imgs/diagonal.png) |
| `inverse_diagonal` | ![Invrse Diagonal](../imgs/inverse_diagonal.png) |
| `radial` | ![Radial](../imgs/radial.png) |

#### EyeColor `(int $eyeNumber, int $innerRed, int $innerGreen, int $innerBlue, int $outterRed = 0, int $outterGreen = 0, int $outterBlue = 0)`

Die Farben der Positionsmarker können über die `eyeColor` Methode angepasst werden.

    QrCode::eyeColor(0, 255, 255, 255, 0, 0, 0); // Ändert die Farbe des Positionsmarkers `0`

| Auge Nr. | Beispiel |
| --- | --- |
| `0` | ![Eye 0](../imgs/eye-0.png) |
| `1` | ![Eye 1](../imgs/eye-1.png)|
| `2` | ![Eye  2](../imgs/eye-2.png) |


#### Style `(string $style, float $size = 0.5)`

Über `square` (quadratisch), `dot` (punktförmig), oder `round` (rund) kann der Stil einfach ausgetauscht werden.  Dies ändert die Datenblöcke innerhalb des QrCodes.  Der zweite Parameter bestimmt die Größe der einzelnen Punkte oder deren Abrundung. 

    QrCode::style('dot'); // Ändert den Stil auf `dot`.

| Stil | Beispiel |
| --- | --- |
| `square` | ![Square](../imgs/200-pixels.png) |
| `dot` | ![Dot](../imgs/dot.png)|
| `round` | ![Round](../imgs/round.png) |

#### Eye Style `(string $style)`

Es werden zwei verschiedene Stile von Positionsmarkern unterstützt: `square` (quadratisch) und `circle` (rund).

    QrCode::eye('circle'); // Verwendet den runden `circle` Stil.

| Style | Example |
| --- | --- |
| `square` | ![Square](../imgs/200-pixels.png) |
| `circle` | ![Circle](../imgs/circle-eye.png)|

#### Margin `(int $margin)`

Der Seitenrand des QrCodes kann über die folgende Syntax festgelegt werden:

	QrCode::margin(100);

#### Error Correction `(string $errorCorrection)`

Über die `errorCorrection` Methode kann der anzuwendende Grad der Fehlerkorrektur einfach geändert werden:

	QrCode::errorCorrection('H');

Die folgenden Optionen werden von der Methode unterstützt:

| Fehlerkorrekturstufe | Gewährleistete Sicherheit |
| --- | --- |
| L | 7% der Daten können wiederhergestellt werden. |
| M | 15% der Daten können wiederhergestellt werden. |
| Q | 25% der Daten können wiederhergestellt werden. |
| H | 30% of der Daten können wiederhergestellt werden. |

>Je hoher die Fehlerkorrekturstufe, desto größer wird der resultierende QrCode und desto weniger Daten können in ihm gespeichert werden. Mehr Informationen zur [Fehlerkorrektur](http://de.wikipedia.org/wiki/QR_code#Error_correction) finden sich in der Wikipedia.

#### Encoding `(string $encoding)`

Über die `encoding` Methode kann die für den QrCode verwendete Zeichenkodierung bestimmt werden.  Standardmäßig wird `ISO-8859-1` verwendet. Mehr zur [Zeichenkodierung](https://de.wikipedia.org/wiki/Zeichenkodierung) findet sich in der Wikipedia.

Die folgenden Kodierungen werden unterstützt:

	QrCode::encoding('UTF-8')->generate('Generier mir einen QrCode mit Symbolen ♠♥!!');

| Zeichenkodierung |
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

Die `merge` Methode passt ein Bild in einen QrCode ein.  Üblicherweise wird dies verwendet, um ein Logo in einem QrCode anzuzeigen.

	// Generiert einen QrCode mit einem mittig zentrierten Bild.
	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Wandel mich in einen QrCode!');
	
	// Generiert einen QrCode mit einem mittig zentrierten Bild.  Das Bild nimmt dabei 30% des QrCodes ein.
	QrCode::format('png')->merge('/public/path-to-image.png', .3)->generate('Wandel mich in einen QrCode!');
	
	// Generiert einen QrCode mit einem mittig zentrierten Bild.  Das Bild nimmt dabei 30% des QrCodes ein.
	QrCode::format('png')->merge(public_path('path-to-image.png'), .3, true)->generate('Wandel mich in einen QrCode!');

>Die `merge` Methode unterstützt derzeit ausschließlich Bilder im PNG Format.
>Wenn `base_path()` verfügbar und `$absolute` auf `false` gesetzt ist, liest `merge` aus `base_path().$filepath`; der Pfad beginnt dann wie im Beispiel mit einem Schrägstrich (etwa `'/public/logo.png'`) und ist relativ zum Laravel-Basispfad. Andernfalls wird der übergebene Pfad unverändert verwendet.

>Bei Verwendung der `merge` Methode sollte eine hohe Fehlerkorrekturstufe gewählt werden, um sicherzustellen, dass der QrCode lesbar bleibt.  Wir empfehlen eine Nutzung von `errorCorrection('H')`.

![Merged Logo](../imgs/merged-qrcode.png)

#### Merge Binary String `(string $content, float $percentage = .2)`

Die `mergeString` Methode entspricht der `merge` Methode, erlaubt aber abweichend den Inhalt einer Bilddatei als String zu übergeben. Dies ist besonders hilfreich, wenn mit der `Storage` Facade gearbeitet wird.   

	// Generiert einen QrCode mit einem mittig zentrierten Bild.
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'))->generate('Wandel mich in einen QrCode!');
	
	// Generiert einen QrCode mit einem mittig zentrierten Bild.  Das Bild nimmt dabei 30% des QrCodes ein.
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'), .3)->generate('Wandel mich in einen QrCode!');

>Wie auch bei `merge` werden derzeit nur Daten im PNG Format unterstützt. Ebenso wird auch hier die Verwendung einer hohen Fehlerkorrekturstufe empfohlen. 

#### Fortgeschrittene Nutzung

Alle Methoden können verkettet werden.  Dabei muss die `generate` Methode jeweils als letztes aufgerufen werden.  So sind beispielsweise die folgenden Aufrufe möglich: 

	QrCode::size(250)->color(150,90,10)->backgroundColor(10,14,244)->generate('Generier einen QrCode!');
	QrCode::format('png')->size(399)->color(40,40,40)->generate('Generier einen QrCode!');

Durch Kodierung der erzeugten binären Bilddaten mit `base64_encode` kann der QrCode als PNG Bild angezeigt werden, ohne dieses vorher in einer Datei speichern zu müssen:

	<img src="data:image/png;base64, {!! base64_encode(QrCode::format('png')->size(100)->generate('Generier einen QrCode!')) !!} ">

<a id="docs-helpers"></a>
## Helfer

#### Was sind Helfer?

Helfer stellen einen einfachen Weg war, QrCodes zu generieren, die einen QrCode-Leser anweisen, nach dem Scannen eine bestimmte Aktion auszuführen.

#### BitCoin

Dieser Helfer generiert einen QrCode, um BitCoin-Zahlungen anzuweisen. [Weitere Informationen](https://bitco.in/en/developer-guide#plain-text) dazu (in Englisch).

	QrCode::BTC($adresse, $betrag);
	
	// Weist eine Zahlung über 0.334BTC an die angegebene Adresse an.
	QrCode::BTC('bitcoin adresse', 0.334);
	
	// Sendet eine Zahlung über 0.334BTC an die Adresse mit zusätzlichen optionalen Parametern.
	QrCode::size(500)->BTC('adresse', 0.0034, [
        'label' => 'Meine Kennzeichnung',
        'message' => 'Meine Nachricht',
        'returnAddress' => 'https://example.com/return'
    ]);

#### E-Mail

Dieser Helfer generiert einen E-Mail QrCode, der automatisch die Zieladresse, Betreff und einen Text im E-Mail-Programm befüllt:

	QrCode::email($an, $betreff, $nachricht);
	
	// Füllt die Zieladresse aus.
	QrCode::email('user@example.com');
	
	// Füllt die Zieladresse, das Betreff und die Nachricht einer E-Mail aus.
	QrCode::email('user@example.com', 'Dies ist das Betreff.', 'Dies ist die Nachricht.');
	
	// Füllt nur Betreff und Nachricht aus.
	QrCode::email(null, 'Dies ist das Betreff.', 'Dies ist die Nachricht.');
	
#### Geo

Dieser Helfer generiert einen QrCode mit Positionsinformationen über Angabe eines Breiten- und Längengrads, die ein Smartphone lesen und in Google Maps oder einer ähnlichen App darstellen kann.

	QrCode::geo($breitengrad, $laengengrad);
	
	QrCode::geo(37.822214, -122.481769);
	
#### Telefonnummer

Dieser Helfer generiert einen QrCode, der den QrCode-Leser anweist, eine Telefonnummer anzuwählen.

	QrCode::phoneNumber($telefonNummer);
	
	QrCode::phoneNumber('555-555-5555');
	QrCode::phoneNumber('1-800-Laravel');
	
#### SMS Nachrichten

Über diesen Helfer können Nachrichten in der SMS App vorab mit der Nummer und dem Text ausgefüllt werden:

	QrCode::SMS($telefonNummer, $nachricht);
	
	// Generiert eine leere SMS mit vorbefüllter Telefonnummer.
	QrCode::SMS('555-555-5555');
	
	// Generiert eine SMS mit vorbefüllter Telefonnummer und Nachricht.
	QrCode::SMS('555-555-5555', 'Nachricht');

#### WiFi

Dieser Helper generiert QrCodes, die gescannt werden können um ein Mobilgerät mit einem Drahtlosnetzwerk zu verbinden:

	QrCode::wiFi([
		'encryption' => 'WPA/WEP',
		'ssid' => 'SSID des Netzwerks',
		'password' => 'Passwort des Netzwerks',
		'hidden' => 'Bestimmt ob die SSID des Netzwerks versteckt ist oder nicht.'
	]);
	
	// Verbindet zu einem offenen Drahtlosnetzwerk.
	QrCode::wiFi([
		'ssid' => 'Netzwerkname',
	]);
	
	// Verbindet zu einem offenen Drahtlosnetzwerk mit geheimer SSID.
	QrCode::wiFi([
		'ssid' => 'Netzwerkname',
		'hidden' => 'true'
	]);
	
	// Verbindet zu einem gesicherten Drahtlosnetzwerk mit WPA Verschlüsselung.
	QrCode::wiFi([
		'ssid' => 'Nerzwerkname',
		'encryption' => 'WPA',
		'password' => 'Netzwerkpasswort'
	]);
	
>WiFi QrCodes werden aktuell nicht von Apple-Produkten unterstützt.

<a id="docs-common-usage"></a>
## Häufig verwendete QrCodes

Dem Inhaltsparameter der `generate` Methode kann ein Präfix vorangestellt werden, um auf schnelle Weise einen QrCode mit komplexeren Informationen zu generieren:

	QrCode::generate('http://example.com');


| Verwendung | Präfix | Beispiel |
| --- | --- | --- |
| Webseiten URL | http:// | http://example.com |
| Sichere URL | https:// | https://example.com |
| E-mail Adresse | mailto: | mailto:user@example.com |
| Telefonnummer | tel: | tel:555-555-5555 |
| SMS | sms: | sms:555-555-5555 |
| SMS mit vorbefüllter Nachricht | sms: | sms::Ich bin eine vorbefüllte Nachricht |
| SMS mit vorbefüllter Nachricht und Nummer | sms: | sms:555-555-5555:Ich bin eine vorbefüllte Nachricht |
| Geo-Position | geo: | geo:-78.400364,-85.916993 |
| MeCard | mecard: | MECARD:Example, User;Eine Adresse, Irgendwo, 20430;TEL:555-555-5555;EMAIL:user@example.com; |
| VCard | BEGIN:VCARD | [Beispiele auf Wikipedia](https://de.wikipedia.org/wiki/VCard) |
| Wifi | wifi: | wifi:WEP/WPA;SSID;PSK;Versteckt(True/False) |

<a id="docs-outside-laravel"></a>
## Verwendung außerhalb von Laravel

Dieses Paket kann auch ohne Laravel verwendet werden, indem man eine neue Instanz der `Generator` Klasse erzeugt.

	use SimpleSoftwareIO\QrCode\Generator;

	$qrcode = new Generator;
	$qrcode->size(500)->generate('Generiere einen QrCode ohne Laravel!');
