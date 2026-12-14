> [!IMPORTANT]
> This guide covers Simple QrCode 4, which is retired and will receive no further releases. The package is now [defectivecode/qrcode](https://github.com/DefectiveCode/qrcode), and its documentation is at [defectivecode.com](https://www.defectivecode.com/packages/qrcode/en). The [upgrade guide](https://github.com/DefectiveCode/qrcode/blob/main/UPGRADE.md) covers the move.

[![Latest Stable Version](https://poser.pugx.org/simplesoftwareio/simple-qrcode/v/stable.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![License](https://poser.pugx.org/simplesoftwareio/simple-qrcode/license.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![Total Downloads](https://poser.pugx.org/simplesoftwareio/simple-qrcode/downloads.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode)


#### [English](../en/README.md) | [Deutsch](../de/README.md) | [Español](../es/README.md) | [Français](../fr/README.md) | [Italiano](README.md) | [Português](../pt-br/README.md) | [Русский](../ru/README.md) | [日本語](../ja/README.md) | [한국어](../kr/README.md) | [हिंदी](../hi/README.md) | [简体中文](../zh-cn/README.md) | [العربية](../ar/README.md)

- [Introduzione](#docs-introduction)
- [Configurazione](#docs-configuration)
- [Semplici Utilizzi](#docs-ideas)
- [Utilizzo](#docs-usage)
- [Helpers](#docs-helpers)
- [Uso generico dei QrCode](#docs-common-usage)
- [Uso al di fuori di Laravel](#docs-outside-laravel)

<a id="docs-introduction"></a>
## Introduzione
Simple QrCode è un semplice wrapper per il popolare framework Laravel basato sul bellissimo lavoro [Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode). Abbiamo creato un'interfaccia familiare e semplice da installare per gli utenti Laravel.

![Esempio 1](../imgs/example-1.png) ![Esempio 2](../imgs/example-2.png)

<a id="docs-configuration"></a>
## Configurazione

#### Composer

Installate il pacchetto con `composer require simplesoftwareio/simple-qrcode "~4"`. Nelle applicazioni Laravel con la discovery dei pacchetti abilitata, il service provider e l'alias della facade vengono registrati automaticamente.

<a id="docs-ideas"></a>
## Semplici Utilizzi

#### Print View

Uno degli usi principali di questo pacchetto è la possibilità di avere codici Qr in tutte le nostre print views. Questo permette all'utente di tornare alla pagina originale semplicemente facendo lo scan del codice. Tutto ciò è possibile aggiungendo le seguenti linee nel nostro footer.blade.php.

	<div class="visible-print text-center">
		{!! QrCode::size(100)->generate(Request::url()); !!}
		<p>Scansionami per tornare alla pagina principale.</p>
	</div>

#### Incorporare un QrCode

Potreste incorporare un codice Qr in una e-mail per permettere agli utenti uno scan immediato. Il seguente è un esempio di come potresti fare tutto ciò con Laravel.

	//Inside of a blade template.
	<img src="{!!$message->embedData(QrCode::format('png')->generate('Incorporami in una e-mail!'), 'QrCode.png', 'image/png')!!}">

<a id="docs-usage"></a>
## Utilizzo

Gli esempi seguenti importano la facade `QrCode`:

```
use SimpleSoftwareIO\QrCode\Facades\QrCode;
```

#### Utilizzo Base

Usare il generatori di codici Qr è molto semplice. La sintassi più semplice è:

	QrCode::generate('Trasformami in un QrCode!');

Questo comando produrrà un codice Qr che dice "Trasformami in un QrCode!"

![Esempio QrCode](../imgs/make-me-into-a-qrcode.png)

#### Generate `(string $text, string $filename = null)`

`Generate` è usato per creare codici Qr:

	QrCode::generate('Trasformami in un QrCode!');

>Attenzione! Questo metodo deve essere chiamato per ultimo se lo si usa all'interno di una catena (chain).

`generate` produce per impostazione predefinita un'immagine SVG. Se `$filename` non è vuoto, scrive l'immagine nel percorso indicato e non restituisce alcun valore. Altrimenti restituisce un `Illuminate\Support\HtmlString` quando la classe esiste, anche fuori da Laravel, o una stringa quando non esiste. Puoi mostrarla in Blade con il seguente codice:

	{!! QrCode::generate('Make me into a QrCode!'); !!}

Il metodo `generate` accetta un secondo parametro che indica la directory nella quale verrà salvato il codice Qr.

	QrCode::generate('Make me into a QrCode!', '../public/qrcodes/qrcode.svg');

#### Format `(string $format)`

>QrCode Generator genera immagini SVG per impostazione predefinita.

Momentaneamente, sono supportati tre formati: PNG, EPS e SVG. Per cambiare il formato usare uno dei seguenti comandi:

	QrCode::format('png')->generate('Trasformami in un QrCode!');
	QrCode::format('eps')->generate('Trasformami in un QrCode!');
	QrCode::format('svg')->generate('Trasformami in un QrCode!');

>Per generare PNG è necessaria l'estensione PHP `imagick`.

#### Variazione della grandezza

>La dimensione predefinita del QrCode è di 100 pixel.

Puoi cambiare la grandezza del codice Qr usando il metodo `size`. Basta specificare la grandezza desiderata, in pixel, usando la seguente sintassi:

	QrCode::size(100);

![200 pixel](../imgs/200-pixels.png) ![250 pixel](../imgs/250-pixels.png)

#### Variazione del colore

>Fai attenzione quando cambi il colore di un QrCode! Alcuni lettori potrebbero avere dei problemi a leggere dei codici Qr colorati diversamente.

I colori sono espressi in RGB (Rosso Verde Blu) con un parametro alpha facoltativo. Puoi cambiare il colore di un QrCode usando questa sintassi:

	QrCode::color(255, 0, 0);
	QrCode::color(255, 0, 0, 25);

![QrCode rosso](../imgs/red-qrcode.png) ![QrCode rosso trasparente](../imgs/red-25-transparent.png)

#### Colore di sfondo `(int $red, int $green, int $blue, int $alpha = null)`

Puoi anche cambiare il colore di sfondo con la seguente istruzione:

	QrCode::backgroundColor(255, 0, 0);
	QrCode::backgroundColor(255, 0, 0, 25);

![Sfondo rosso](../imgs/red-background.png) ![Sfondo rosso trasparente](../imgs/red-25-transparent-background.png)

#### Gradiente `$startRed, $startGreen, $startBlue, $endRed, $endGreen, $endBlue, string $type`

Applicate un gradiente al codice Qr con il metodo `gradient`:

	QrCode::gradient(255, 0, 0, 0, 0, 255, 'vertical')->generate('QrCode con gradiente');

| Tipo | Esempio |
| --- | --- |
| `vertical` | ![Verticale](../imgs/vertical.png) |
| `horizontal` | ![Orizzontale](../imgs/horizontal.png) |
| `diagonal` | ![Diagonale](../imgs/diagonal.png) |
| `inverse_diagonal` | ![Diagonale inversa](../imgs/inverse_diagonal.png) |
| `radial` | ![Radiale](../imgs/radial.png) |

#### EyeColor `(int $eyeNumber, int $innerRed, int $innerGreen, int $innerBlue, int $outterRed = 0, int $outterGreen = 0, int $outterBlue = 0)`

Il metodo `eyeColor` cambia il colore interno ed esterno dei tre occhi (`0`, `1`, `2`):

	QrCode::eyeColor(0, 255, 255, 255, 0, 0, 0);

| Occhio | Esempio |
| --- | --- |
| `0` | ![Occhio 0](../imgs/eye-0.png) |
| `1` | ![Occhio 1](../imgs/eye-1.png) |
| `2` | ![Occhio 2](../imgs/eye-2.png) |

#### Style `(string $style, float $size = 0.5)`

Scegliete `square`, `dot` o `round` per i moduli del codice Qr. Il secondo parametro regola le dimensioni dei punti o la rotondità.

	QrCode::style('dot')->generate('QrCode stilizzato');

| Stile | Esempio |
| --- | --- |
| `square` | ![Quadrato](../imgs/200-pixels.png) |
| `dot` | ![Punti](../imgs/dot.png) |
| `round` | ![Arrotondato](../imgs/round.png) |

#### Stile degli occhi `(string $style)`

Gli occhi supportano `square` e `circle`. Il metodo si chiama `eye`:

	QrCode::eye('circle')->generate('QrCode con occhi circolari');

| Stile | Esempio |
| --- | --- |
| `square` | ![Quadrato](../imgs/200-pixels.png) |
| `circle` | ![Circolare](../imgs/circle-eye.png) |

#### Variazione del margine

E' anche possibile variare il margine attorno al codice Qr. Basta infatti specificare la grandezza del margine nella seguente sintassi:

	QrCode::margin(100);

#### Correzione dell'errore

Cambiare il livello di correzione dell'errore è facile. Per farlo, usare questa sintassi:

	QrCode::errorCorrection('H');

Seguono le opzioni supportate dal metodo `errorCorrection`.

| Error Correction | Assurance Provided |
| --- | --- |
| L | 7% of codewords can be restored. |
| M | 15% of codewords can be restored. |
| Q | 25% of codewords can be restored. |
| H | 30% of codewords can be restored. |

>Più error correction viene usata, più sarà grande il QrCode e meno dati sarà in grando di contenere. Leggi di più a riguardo [error correction](http://en.wikipedia.org/wiki/QR_code#Error_correction).

#### Encoding

Puoi cambiare l'encoding dei caratteri utilizzato per creare il codice Qr. Di default è selezionato `ISO-8859-1`. Leggi di più a riguardo [character encoding](http://en.wikipedia.org/wiki/Character_encoding)
Puoi cambiare l'encoding utilizzando:

	QrCode::encoding('UTF-8')->generate('Trasformami in un QrCode con simboli speciali ??!!');

| Encoder dei caratteri |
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

>L'errore `Could not encode content to ISO-8859-1` significa che si sta usando l'encoding erraro. E' raccomandato usare `UTF-8` se non si è sicuri.

#### Merge

Il metodo `merge` unisce un immagine con un QrCode. Il merge è molto usato per inserire loghi in un codice Qr.

	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Trasformami in un QrCode!');
	QrCode::format('png')->merge('/public/path-to-image.png', .3)->generate('Trasformami in un QrCode!');
	QrCode::format('png')->merge(public_path('path-to-image.png'), .3, true)->generate('Trasformami in un QrCode!');

>Il metodo `merge` supporta solamente il formato PNG.
>Se `base_path()` esiste e `$absolute` è `false`, `merge` legge da `base_path().$filepath`: iniziate il percorso con `/` (ad esempio `'/public/logo.png'`) per indicare un percorso relativo alla base dell'app Laravel. Negli altri casi il percorso viene utilizzato senza modifiche.

>Dovresti usare un alto livello di error correction quando usi il metodo `merge` per assicurarti che il Qr sia ancora leggibile. Raccomandiamo di usare `errorCorrection('H')`.

![Logo incorporato](../imgs/merged-qrcode.png)

#### Merge Binary String

Il metodo `mergeString` può essere usato per ottenere quasi lo stesso risultato di `merge`, con la differenza che permette di inserire una rappresentazione testuale del file al posto del percorso. Questo è utile quando si lavora con la facade `Storage`. La sua interfaccia è molto simile a quella di `merge`. 

	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'))->generate('Trasformami in un QrCode!');
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'), .3)->generate('Trasformami in un QrCode!');

>Come la chiamata a `merge`, anche questa volta è supportato solamente il formato PNG. Lo stesso vale per gli error correction, H è il valore raccomandato.

#### Utilizzo Avanzato

Tutti i metodi supportano il chaining. Il metodo `generate` deve essere chiamato per ultimo. Per esempio sono validi i seguenti:

	QrCode::size(250)->color(150,90,10)->backgroundColor(10,14,244)->generate('Make me a QrCode!');
	QrCode::format('png')->size(399)->color(40,40,40)->generate('Trasformami in un QrCode!');

Puoi mostrare un'immagine PNG senza salvare il file relativo impostando una stringa e scegliendo l'encoding `base64_encode`.

	<img src="data:image/png;base64, {!! base64_encode(QrCode::format('png')->size(100)->generate('Trasformami in un QrCode!')) !!} ">

<a id="docs-helpers"></a>
## Helpers

#### Cosa sono gli helpers?

Gli Helpers sono un metodo molto semplice per creare codici Qr che permettono al lettore di eseguire una certa azione quando scansionati.

#### Bitcoin (BTC)

Questo helper crea un QrCode per inviare pagamenti in bitcoin. [Maggiori informazioni](https://bitco.in/en/developer-guide#plain-text)

	QrCode::BTC($address, $amount);
	QrCode::BTC('bitcoin address', 0.334);
	QrCode::size(500)->BTC('address', 0.0034, [
		'label' => 'my label',
		'message' => 'my message',
		'returnAddress' => 'https://example.com/return'
	]);

#### E-Mail

Questo helper genera un QrCode in grado di riempire i campi di una e-mail quali indirizzo, oggetto e corpo.

	QrCode::email($to, $subject, $body);
	
	//Fills in the to address
	QrCode::email('user@example.com');
	
	//Fills in the to address, subject, and body of an e-mail.
	QrCode::email('user@example.com', 'Questo è l\'oggetto.', 'Questo è il corpo del messaggio.');
	
	//Fills in just the subject and body of an e-mail.
	QrCode::email(null, 'Questo è l\'oggetto.', 'Questo è il corpo del messaggio.');
	
#### Geo

Questo helper genera una latitudine e una longitudine che un telefono può leggere ed aprire con Google Maps o applicazioni simili.

	QrCode::geo($latitude, $longitude);
	
	QrCode::geo(37.822214, -122.481769);
	
#### Numeri di Telefono

Questo helper genera un QrCode che, una volta scansionato, digita un numero di telefono.

	QrCode::phoneNumber($phoneNumber);
	
	QrCode::phoneNumber('555-555-5555');
	QrCode::phoneNumber('1-800-Laravel');
	
#### SMS (Messaggi)

Questo helper crea messaggi SMS che possono essere precompilati con il destinatario e il corpo del messaggio.

	QrCode::SMS($phoneNumber, $message);
	
	//Creates a text message with the number filled in.
	QrCode::SMS('555-555-5555');
	
	//Creates a text message with the number and message filled in.
	QrCode::SMS('555-555-5555', 'Corpo del messaggio.');

#### WiFi

Questo helper crea codici Qr scansionabili che permettono la connessione del telefono ad una determinata rete WiFi.

	QrCode::wiFi([
		'encryption' => 'WPA/WEP',
		'ssid' => 'SSID della rete',
		'password' => 'Password della rete',
		'hidden' => 'Whether the network is a hidden SSID or not.'
	]);
	
	//Connects to an open WiFi network.
	QrCode::wiFi([
		'ssid' => 'Nome Rete',
	]);
	
	//Connects to an open, hidden WiFi network.
	QrCode::wiFi([
		'ssid' => 'Nome Rete',
		'hidden' => 'true'
	]);
	
	//Connects to an secured, WiFi network.
	QrCode::wiFi([
		'ssid' => 'Nome Rete',
		'encryption' => 'WPA',
		'password' => 'miaPassword'
	]);
	
>La scansione WiFi non è al momento supportata sui dispositivi Apple.

<a id="docs-common-usage"></a>
## Uso generico dei QrCode

Puoi utilizzare un prefisso della tabella sottostante per generare dei codici Qr in grado di contenere maggiori informazioni:

	QrCode::generate('https://example.com');


| Usage | Prefix | Example |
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
## Uso al di fuori di Laravel

Puoi usare questo package al di fuori di Laravel istanziando una nuova classe `Generator`.

	use SimpleSoftwareIO\QrCode\Generator;

	$qrcode = new Generator;
	$qrcode->size(500)->generate('Crea un QrCode senza Laravel!');
