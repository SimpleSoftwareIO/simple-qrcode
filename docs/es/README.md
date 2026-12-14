> [!IMPORTANT]
> This guide covers Simple QrCode 4, which is retired and will receive no further releases. The package is now [defectivecode/qrcode](https://github.com/DefectiveCode/qrcode), and its documentation is at [defectivecode.com](https://www.defectivecode.com/packages/qrcode/en). The [upgrade guide](https://github.com/DefectiveCode/qrcode/blob/main/UPGRADE.md) covers the move.

[![Latest Stable Version](https://poser.pugx.org/simplesoftwareio/simple-qrcode/v/stable.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![License](https://poser.pugx.org/simplesoftwareio/simple-qrcode/license.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![Total Downloads](https://poser.pugx.org/simplesoftwareio/simple-qrcode/downloads.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode)

#### [English](../en/README.md) | [Deutsch](../de/README.md) | [Español](README.md) | [Français](../fr/README.md) | [Italiano](../it/README.md) | [Português](../pt-br/README.md) | [Русский](../ru/README.md) | [日本語](../ja/README.md) | [한국어](../kr/README.md) | [हिंदी](../hi/README.md) | [简体中文](../zh-cn/README.md) | [العربية](../ar/README.md)


- [Introducción](#docs-introduction)
- [Configuración](#docs-configuration)
- [Ideas Simples](#docs-ideas)
- [Uso](#docs-usage)
- [Helpers](#docs-helpers)
- [Uso Común de QrCode](#docs-common-usage)
- [Uso fuera de Laravel](#docs-outside-laravel)

<a id="docs-introduction"></a>
## Introducción
Simple QrCode es un empaquetador de fácil uso para el popular framework Laravel basado en el gran trabajo proporcionado por [Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode).  Hemos creado una interfaz que es familiar y fácil de usar para los usuarios de Laravel.

![Ejemplo 1](../imgs/example-1.png) ![Ejemplo 2](../imgs/example-2.png)

<a id="docs-configuration"></a>
## Configuración

#### Composer

Ejecuta `composer require simplesoftwareio/simple-qrcode "~4"` para instalar el paquete.

En aplicaciones Laravel con el descubrimiento de paquetes activado, el proveedor de servicios y el alias de la fachada se registran automáticamente.

<a id="docs-ideas"></a>
## Ideas Simples

#### Vista de impresión

Uno de los principales usos de este paquete es la posibilidad de disponer QrCodes en todas nuestras print views.  Esto permite a nuestros usuarios volver a la página original después de imprimir simplemente escaneando el código.  Todo esto es posible añadiendo lo siguiente en nuestro archivo `footer.blade.php`.

	<div class="visible-print text-center">
		{!! QrCode::size(100)->generate(Request::url()); !!}
		<p>Escanéame para volver a la página principal.</p>
	</div>

#### Incorporar un QrCode

Puedes incorporar un código Qr en un e-mail para permitir a los usuarios un ágil escaneo.  El ejemplo siguiente muestra como hacer esto con Laravel.

	//Inside of a blade template.
	<img src="{!!$message->embedData(QrCode::format('png')->generate('Incorpórame en un e-mail!'), 'QrCode.png', 'image/png')!!}">

<a id="docs-usage"></a>
## Uso

#### Uso Básico

Importa la fachada antes de usar los ejemplos:

```php
use SimpleSoftwareIO\QrCode\Facades\QrCode;
```

Usar el QrCode Generator es muy simple.  La sintaxis más básica es:

	QrCode::generate('Transfórmame en un QrCode!');

Esto creara un código que diga "Transfórmame en un QrCode!"

![Ejemplo de QrCode](../imgs/make-me-into-a-qrcode.png)

#### Generar

`Generate` se usa para crear el QrCode.

	QrCode::generate('Transfórmame en un QrCode!');

>Atención! Este método debe de ser usado el último si se usa dentro de una cadena de comandos (chain).

`generate` produce por defecto una imagen SVG. Si recibe un `$filename` no vacío, escribe la imagen en esa ruta y no devuelve ningún valor. En caso contrario, devuelve un `Illuminate\Support\HtmlString` siempre que esa clase exista, incluso fuera de Laravel; si no existe, devuelve una cadena. Puedes imprimir el resultado directamente en Blade:

	{!! QrCode::generate('Transfórmame en un QrCode!'); !!}

El método `generate` tiene un segundo parámetro que aceptará un nombre de archivo y un directorio para guardar el QrCode.

	QrCode::generate('Transfórmame en un QrCode!', '../public/qrcodes/qrcode.svg');

#### Cambio de Formato

>QrCode Generator por defecto devolverá una imagen SVG.

Actualmente hay tres formatos compatibles: PNG, EPS y SVG. Para cambiar el formato usa el siguiente código:

	QrCode::format('png')->generate('Contenido del QR');
	QrCode::format('eps')->generate('Contenido del QR');
	QrCode::format('svg')->generate('Contenido del QR');

> Para generar PNG es necesaria la extensión PHP `imagick`.

#### Cambio de Tamaño

>El tamaño predeterminado es de 100 píxeles.

Puedes cambiar el tamaño de un QrCode usando el método `size`. Simplemente especifica el tamaño deseado en píxels usando el siguiente código:

	QrCode::size(100);

![200 píxeles](../imgs/200-pixels.png) ![250 píxeles](../imgs/250-pixels.png)

#### Cambio de Color  

>Presta atención al cambiar el color de un QrCode.  Algunos lectores tienen dificultades al leer QrCodes en color.

Los colores se expresan en RGB, con un canal alfa opcional. Puedes cambiar el color del QrCode usando el siguiente código:

	QrCode::color(255, 0, 0);
	QrCode::color(255, 0, 0, 25);

![QR rojo](../imgs/red-qrcode.png) ![QR rojo transparente](../imgs/red-25-transparent.png)

Para cambiar el color del fondo usamos:

	QrCode::backgroundColor(255, 0, 0);
	QrCode::backgroundColor(255, 0, 0, 25);

![Fondo rojo](../imgs/red-background.png) ![Fondo rojo transparente](../imgs/red-25-transparent-background.png)

#### Degradado `(int $startRed, int $startGreen, int $startBlue, int $endRed, int $endGreen, int $endBlue, string $type)`

El método `gradient` aplica un degradado de primer plano. Se admiten los tipos siguientes:

| Tipo | Ejemplo |
| --- | --- |
| `vertical` | ![Vertical](../imgs/vertical.png) |
| `horizontal` | ![Horizontal](../imgs/horizontal.png) |
| `diagonal` | ![Diagonal](../imgs/diagonal.png) |
| `inverse_diagonal` | ![Diagonal inverso](../imgs/inverse_diagonal.png) |
| `radial` | ![Radial](../imgs/radial.png) |

	QrCode::gradient(255, 0, 0, 0, 0, 255, 'vertical')->generate('Contenido del QR');

#### Color de los ojos

`eyeColor` permite ajustar por separado el color interior y exterior de cada ojo (`0`, `1` o `2`):

	QrCode::eyeColor(0, 255, 255, 255, 0, 0, 0)->generate('Contenido del QR');

| Ojo | Ejemplo |
| --- | --- |
| `0` | ![Ojo 0](../imgs/eye-0.png) |
| `1` | ![Ojo 1](../imgs/eye-1.png) |
| `2` | ![Ojo 2](../imgs/eye-2.png) |

#### Estilo de los módulos `(string $style, float $size = 0.5)`

`style` acepta `square`, `dot` y `round`; el segundo parámetro ajusta el tamaño de los puntos o el redondeo.

	QrCode::style('dot')->generate('Contenido del QR');

| Estilo | Ejemplo |
| --- | --- |
| `square` | ![Cuadrado](../imgs/200-pixels.png) |
| `dot` | ![Puntos](../imgs/dot.png) |
| `round` | ![Redondeado](../imgs/round.png) |

#### Estilo de los ojos `(string $style)`

Para los ojos se admiten `square` y `circle`, mediante el método `eye`:

	QrCode::eye('circle')->generate('Contenido del QR');

| Estilo | Ejemplo |
| --- | --- |
| `square` | ![Cuadrado](../imgs/200-pixels.png) |
| `circle` | ![Circular](../imgs/circle-eye.png) |

#### Cambio de Márgenes

Es posible cambiar el márgen alrededor del QrCode.  Simplemente especificamos el márgen deseado usando el siguiente código:

	QrCode::margin(100);

#### Corrección de Errores

Cambiar el nivel de corrección de errores es fácil.  Unicamente usa el siguiente código:

	QrCode::errorCorrection('H');

Las siguientes opciónes son compatibles con el método de `errorCorrection`.

| Error Correction | Assurance Provided |
| --- | --- |
| L | 7% of codewords can be restored. |
| M | 15% of codewords can be restored. |
| Q | 25% of codewords can be restored. |
| H | 30% of codewords can be restored. |

>Cuanto más corrección de error se usa; el QrCode aumenta y puede almacenar menos datos. Para saber más sobre [corrección de error](http://en.wikipedia.org/wiki/QR_code#Error_correction).

#### Codificación

La codificación predeterminada de caracteres es `ISO-8859-1`. Para saber más, consulta [codificación de caracteres](http://en.wikipedia.org/wiki/Character_encoding). Puedes cambiarla así:

	QrCode::encoding('UTF-8')->generate('Transfórmame en un QrCode con símbolos especiales ♠♥!!');

| Codificador de carácteres |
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

>Un error de `Could not encode content to ISO-8859-1` significa que se esta usando una codificación de carácteres incorrecta.  Recomendamos `UTF-8` si no está seguro.

#### Integrar una imagen

El método `merge` une una imagen con un QrCode.  Normalmente se usa para añadir logos en un QrCode.

	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Contenido del QR');
	
	//Genera un QrCode con una imagen en el centro.
	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Contenido del QR');
	
	//Genera un QrCode con una imagen en el centro.  La imagen ocupa un 30% del QrCode.
	QrCode::format('png')->merge('/public/path-to-image.png', .3)->generate('Contenido del QR');
	
	//Genera un QrCode con una imagen en el centro.  La imagen ocupa un 30% del QrCode.
	QrCode::format('png')->merge(public_path('path-to-image.png'), .3, true)->generate('Contenido del QR');

>El método `merge` sólo es compatible con PNG de momento.
>Si existe `base_path()` y `$absolute` es `false`, `merge` lee el archivo desde `base_path().$filepath`; comienza la ruta con una barra (por ejemplo, `'/public/logo.png'`) para que sea relativa a la raíz de la aplicación Laravel. En los demás casos, se usa la ruta tal como se proporcionó.

>Se debería usar un nivel alto de corrección de error al usar `merge` para asegurarse que el QrCode se sigue podiendo leer.  Recomendamos usar `errorCorrection('H')`.

![Logo integrado](../imgs/merged-qrcode.png)

#### Integrar una cadena binaria

El método `mergeString` se puede usar para conseguir el mismo resultado que con `merge`, con la diferencia que permite proveer una representación en string del archivo en vez de el filepath. Ésto es útil al trabajar con el `Storage` facade. Su interfaz es muy similar a la de `merge`. 

	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'))->generate('Contenido del QR');
	
	//Genera un QrCode con una imagen en el centro.
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'))->generate('Contenido del QR');
	
	//Genera un QrCode con una imagen en el centro.  La imagen ocupa un 30% del QrCode.
	QrCode::format('png')->mergeString(Storage::get('path/to/image.png'), .3)->generate('Contenido del QR');

>Igual que con `merge`, sólo PNG de momento. Lo mismo que con el nivel de corrección de error, alto nivel está recomendado.

#### Uso Avanzado

Todos los métodos soportan llamadas encadenadas. El método `generate` debe ser el último. Por ejemplo:

	QrCode::size(250)->color(150,90,10)->backgroundColor(10,14,244)->generate('Transfórmame en un QrCode!');
	QrCode::format('png')->size(399)->color(40,40,40)->generate('Transfórmame en un QrCode!');

Puedes mostrar una imagen PNG sin guardar el archivo usando una string y eligiendo la codificación `base64_encode`.

	<img src="data:image/png;base64, {!! base64_encode(QrCode::format('png')->size(100)->generate('Transfórmame en un QrCode!')) !!} ">

<a id="docs-helpers"></a>
## Helpers

#### Qué son los helpers?

Los helpers facilitan la creación de QrCodes que desencadenan una acción al escanearlos.

#### Bitcoin

El helper `BTC` crea un código para solicitar un pago en bitcoin; admite una dirección, una cantidad y opciones adicionales:

	QrCode::BTC('bitcoin address', 0.334);
	QrCode::size(500)->BTC('address', 0.0034, [
		'label' => 'mi etiqueta',
		'message' => 'mi mensaje',
		'returnAddress' => 'https://example.com/return'
	]);

#### Correo electrónico

Este helper genera un QrCode de e-mail que es capaz de rellenar dirección e-mail, asunto, y el cuerpo del e-mail.

	QrCode::email($to, $subject, $body);
	
	//Rellena la dirección
	QrCode::email('user@example.com');
	
	//Rellena la dirección, el asunto y el cuerpo.
	QrCode::email('user@example.com', 'Asunto del mensaje.', 'Cuerpo del mensaje.');
	
	//Solo rellena el asunto y el cuerpo del e-mail.
	QrCode::email(null, 'This is the subject.', 'This is the message body.');
	
#### Geo

Este helper genera una latitude y una longitude que un teléfono puede leer y abrir la localización en Google Maps o alguna app similar.

	QrCode::geo($latitude, $longitude);
	
	QrCode::geo(37.822214, -122.481769);
	
#### Número de teléfono

Este helper genera un QrCode que puede ser escaneado y llama a un número de teléfono.

	QrCode::phoneNumber($phoneNumber);
	
	QrCode::phoneNumber('555-555-5555');
	QrCode::phoneNumber('1-800-Laravel');
	
#### SMS (Mensajes de texto)

Este helper crea SMS que pueden ser previamente rellenados con la dirección y el mensaje.

	QrCode::SMS($phoneNumber, $message);
	
	//Crea un mensaje de texto con el número rellenado.
	QrCode::SMS('555-555-5555');
	
	//Crea un mensaje de texto con el número y el mensaje rellenados.
	QrCode::SMS('555-555-5555', 'Mensaje');

#### WiFi

Este helpers crea QrCodes que conectan un teléfono a una red WiFI.

	QrCode::wiFi([
		'encryption' => 'WPA/WEP',
		'ssid' => 'SSID de la red',
		'password' => 'Password de la red',
		'hidden' => 'Si la red tiene SSID oculta o no.'
	]);
	
	//Conecta a una red abierta.
	QrCode::wiFi([
		'ssid' => 'Network Name',
	]);
	
	//Conecta a una red abierta y oculta.
	QrCode::wiFi([
		'ssid' => 'Network Name',
		'hidden' => 'true'
	]);
	
	//Conecta a una red segura.
	QrCode::wiFi([
		'ssid' => 'Network Name',
		'encryption' => 'WPA',
		'password' => 'myPassword'
	]);
	
>WiFi scanning no es compatible con productos Apple.

<a id="docs-common-usage"></a>
## Uso común de QrCode

Puedes usar un prefijo de la tabla dentro de la sección `generate` para crear un QrCode que almacene informacion avanzada:

	QrCode::generate('https://example.com');


| Uso | Prefijo | Ejemplo |
| --- | --- | --- |
| URL de sitio web | http:// | http://example.com |
| URL segura | https:// | https://example.com |
| Correo electrónico | mailto: | mailto:user@example.com |
| Número de teléfono | tel: | tel:555-555-5555 |
| Mensaje de texto (SMS) | sms: | sms:555-555-5555 |
| SMS con mensaje predefinido | sms: | sms::Mensaje predefinido |
| SMS con mensaje y número | sms: | sms:555-555-5555:Mensaje predefinido |
| Coordenadas geográficas | geo: | geo:-78.400364,-85.916993 |
| MeCard | mecard: | MECARD:Example, User;Some Address, Somewhere, 20430;TEL:555-555-5555;EMAIL:user@example.com; |
| VCard | BEGIN:VCARD | [Ver ejemplos](https://en.wikipedia.org/wiki/VCard) |
| Wifi | wifi: | wifi:WEP/WPA;SSID;PSK;Hidden(True/False) |

<a id="docs-outside-laravel"></a>
## Uso fuera de Laravel

Puedes usar este paquete fuera de Laravel instanciando la clase `Generator`.

	use SimpleSoftwareIO\QrCode\Generator;

	$qrcode = new Generator;
	$qrcode->size(500)->generate('Crea un QrCode sin Laravel!');
