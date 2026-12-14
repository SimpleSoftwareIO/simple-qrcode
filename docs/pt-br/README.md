> [!IMPORTANT]
> This guide covers Simple QrCode 4, which is retired and will receive no further releases. The package is now [defectivecode/qrcode](https://github.com/DefectiveCode/qrcode), and its documentation is at [defectivecode.com](https://www.defectivecode.com/packages/qrcode/en). The [upgrade guide](https://github.com/DefectiveCode/qrcode/blob/main/UPGRADE.md) covers the move.

[![Latest Stable Version](https://poser.pugx.org/simplesoftwareio/simple-qrcode/v/stable.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![License](https://poser.pugx.org/simplesoftwareio/simple-qrcode/license.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![Total Downloads](https://poser.pugx.org/simplesoftwareio/simple-qrcode/downloads.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode)

#### [English](../en/README.md) | [Deutsch](../de/README.md) | [Español](../es/README.md) | [Français](../fr/README.md) | [Italiano](../it/README.md) | [Português](README.md) | [Русский](../ru/README.md) | [日本語](../ja/README.md) | [한국어](../kr/README.md) | [हिंदी](../hi/README.md) | [简体中文](../zh-cn/README.md) | [العربية](../ar/README.md)


- [Introdução](#docs-introduction)
- [Configuração](#docs-configuration)
- [Simples ideias](#docs-ideas)
- [Uso](#docs-usage)
- [Ajuda](#docs-ajudantes)
- [Uso comum do QrCode](#docs-common-usage)
- [Uso sem Laravel](#docs-outside-laravel)

<a id="docs-introduction"></a>
## Introdução
Simple QrCode é um pacote de fácil uso do Framework Laravel, baseado no grande trabalho do [Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode). Criamos uma interface que é fácil e familiar de instalar para usuários Laravel.

![Exemplo 1](../imgs/example-1.png) ![Exemplo 2](../imgs/example-2.png)

<a id="docs-configuration"></a>
## Configuração

#### Composer

Execute `composer require simplesoftwareio/simple-qrcode "~4"` para instalar o pacote.

Em aplicações Laravel com a descoberta de pacotes ativada, o provedor de serviços e o alias da facade são registrados automaticamente.

<a id="docs-ideas"></a>
## Ideias simples

#### Visualização para impressão

Um dos principais pontos pelo qual nós utilizamos este pacote para é ter QRCodes em todos os nossos pontos de vista de impressão. Isto permite que nossos clientes possam retornar para a página original depois da impressão, basta digitalizar o código. Conseguimos isso adicionando o seguinte em nosso arquivo footer.blade.php.

	<div class="visible-print text-center">
		{!! QrCode::size(100)->generate(Request::url()); !!}
		<p>Me escaneie para retornar à página principal</p>
	</div>

#### Embarcando um QrCode

Você pode incorporar um qrcode dentro de um e-mail, que permita que seus usuários escaneiem rapidamente. Abaixo, um exemplo de como fazer isso utilizando o Laravel.

	//Inside of a blade template.
	<img src="{!!$message->embedData(QrCode::format('png')->generate('Anexe-me em um e-mail!'), 'QrCode.png', 'image/png')!!}">

<a id="docs-usage"></a>
## Uso

#### Uso Básico

Importe a facade para usar os exemplos abaixo:

```php
use SimpleSoftwareIO\QrCode\Facades\QrCode;
```

É muito fácil utilizar o gerador de Qrcode. A sintaxe mais básica é:

	QrCode::generate('Me transforme em um QrCode!');

Isso criará um Qr que diz "Me transforme em um QrCode!"

![Exemplo de QrCode](../imgs/make-me-into-a-qrcode.png)

#### Gerar

`Generate` é usado para criar o QrCode.

	QrCode::generate('Me transforme em um QrCode!');

>Atenção! Esse método deve ser chamado por último dentro da cadeia.

`generate` produz uma imagem SVG por padrão. Com um `$filename` não vazio, grava a imagem nesse caminho e não retorna nenhum valor. Caso contrário, retorna um `Illuminate\Support\HtmlString` sempre que essa classe existir, mesmo fora do Laravel; se não existir, retorna uma string. Você pode exibir o resultado em uma view Blade:

	{!! QrCode::generate('Me transforme em um QrCode!'); !!}

O método `generate` tem um segundo parametro que aceita um arquivo e um path para salvar o Qrcode.

	QrCode::generate('Me transforme em um QrCode!', '../public/qrcodes/qrcode.svg');

#### Alteração de Formato

>Por padrão o gerador de QrCode está configurado para retornar uma imagem SVG.

Atualmente são suportados três formatos: PNG, EPS e SVG. Para alterar o formato, use o seguinte código:

	QrCode::format('png')->generate('Conteúdo do QR');
	QrCode::format('eps')->generate('Conteúdo do QR');
	QrCode::format('svg')->generate('Conteúdo do QR');

> Para gerar PNG, é necessária a extensão PHP `imagick`.

#### Alteração de Tamanho

>O tamanho padrão é de 100 pixels.

Você pode alterar o tamanho do QrCode usando o método `size`. Simplesmente especifique o tamanho desejado em pixels usando a seguinte sintaze:

	QrCode::size(100);

![200 pixels](../imgs/200-pixels.png) ![250 pixels](../imgs/250-pixels.png)

#### Alteração de cor

>Cuidado quando estiver alterando a cor de um QRCode. Alguns leitores tem uma grande dificuldade em ler QrCodes coloridos.

As cores são definidas em RGB (vermelho, verde e azul), com canal alfa opcional. Você pode alterar a cor de um QrCode usando o código abaixo:

	QrCode::color(255, 0, 0);
	QrCode::color(255, 0, 0, 25);

![QR vermelho](../imgs/red-qrcode.png) ![QR vermelho transparente](../imgs/red-25-transparent.png)

Alterações do plano de fundo também são suportadas e definidas da mesma maneira.

	QrCode::backgroundColor(255, 0, 0);
	QrCode::backgroundColor(255, 0, 0, 25);

![Fundo vermelho](../imgs/red-background.png) ![Fundo vermelho transparente](../imgs/red-25-transparent-background.png)

#### Gradiente `(int $startRed, int $startGreen, int $startBlue, int $endRed, int $endGreen, int $endBlue, string $type)`

O método `gradient` aplica um gradiente à cor principal. Os tipos disponíveis são:

| Tipo | Exemplo |
| --- | --- |
| `vertical` | ![Vertical](../imgs/vertical.png) |
| `horizontal` | ![Horizontal](../imgs/horizontal.png) |
| `diagonal` | ![Diagonal](../imgs/diagonal.png) |
| `inverse_diagonal` | ![Diagonal inverso](../imgs/inverse_diagonal.png) |
| `radial` | ![Radial](../imgs/radial.png) |

	QrCode::gradient(255, 0, 0, 0, 0, 255, 'vertical')->generate('Conteúdo do QR');

#### Cor dos olhos

`eyeColor` define separadamente as cores interna e externa de cada olho (`0`, `1` ou `2`):

	QrCode::eyeColor(0, 255, 255, 255, 0, 0, 0)->generate('Conteúdo do QR');

| Olho | Exemplo |
| --- | --- |
| `0` | ![Olho 0](../imgs/eye-0.png) |
| `1` | ![Olho 1](../imgs/eye-1.png) |
| `2` | ![Olho 2](../imgs/eye-2.png) |

#### Estilo dos módulos `(string $style, float $size = 0.5)`

`style` aceita `square`, `dot` e `round`; o segundo parâmetro ajusta o tamanho dos pontos ou o arredondamento.

	QrCode::style('dot')->generate('Conteúdo do QR');

| Estilo | Exemplo |
| --- | --- |
| `square` | ![Quadrado](../imgs/200-pixels.png) |
| `dot` | ![Pontos](../imgs/dot.png) |
| `round` | ![Arredondado](../imgs/round.png) |

#### Estilo dos olhos `(string $style)`

O método `eye` aceita `square` ou `circle`:

	QrCode::eye('circle')->generate('Conteúdo do QR');

| Estilo | Exemplo |
| --- | --- |
| `square` | ![Quadrado](../imgs/200-pixels.png) |
| `circle` | ![Circular](../imgs/circle-eye.png) |

#### Alteração de Margem

A capacidade de alterar a margem ao redor do QrCode também é suportada. Simplesmente especifique o tamanho desejado da margem, utilizando a sintaxe abaixo:

	QrCode::margin(100);

#### Correção de erros

Alterar o nível de correção de erros é simples. Utilize a seguinte sintaxe:

	QrCode::errorCorrection('H');

As seguintes opções são suportadas para o método `errorCorrection`.

| Correção de erros | Garantia fornecida |
| --- | --- |
| L | 7% das palavras-código podem ser restauradas. |
| M | 15% das palavras-código podem ser restauradas. |
| Q | 25% das palavras-código podem ser restauradas. |
| H | 30% das palavras-código podem ser restauradas. |

>Quanto maior a correção de erros utilizada, maior o QrCode fica e menos informação ele pode armazenar. Leia mais sobre [correção de erros](http://en.wikipedia.org/wiki/QR_code#Error_correction).

#### Codificação

Alterar a codificação que é usada para criar um QrCode. Por padrão, a encodificação padrão é a `ISO-8859-1`. Leia mais sobre [codificação de caracteres](https://pt.wikipedia.org/wiki/Codifica%C3%A7%C3%A3o_de_caracteres). Você pode alterar a codificação usando o seguinte código:

	QrCode::encoding('UTF-8')->generate('Faça-me um QrCode com símbolos especiais ♠♥!!');

| Codificador de caracteres |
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

>Um erro de `Could not encode content to ISO-8859-1` significa que foi inserido algum caractere inválido. Recomendamos o `UTF-8` se você não tiver certeza.

#### Mesclar

O método `merge` mescla uma imagem sobre um Qrcode. É comumente usado para se colocar logos dentro de um QrCode.

	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Conteúdo do QR');
	
	// Gera um QrCode com uma imagem centralizada.
	QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Conteúdo do QR');
	
	// Gera um QrCode com uma imagem centralizada. A imagem inserida ocupará 30% do QrCode.
	QrCode::format('png')->merge('/public/path-to-image.png', .3)->generate('Conteúdo do QR');
	
	// Gera um QrCode com uma imagem centralizada. A imagem inserida ocupará 30% do QrCode.
	QrCode::format('png')->merge(public_path('path-to-image.png'), .3, true)->generate('Conteúdo do QR');

>O método `merge` suporta somente arquivos do tipo PNG.
>Se `base_path()` existir e `$absolute` for `false`, `merge` lê o arquivo em `base_path().$filepath`; inicie o caminho com uma barra (por exemplo, `'/public/logo.png'`) para torná-lo relativo à raiz da aplicação Laravel. Nos demais casos, o caminho fornecido é usado sem alterações.

>Você deve usar um alto nível de correção de erros quando usado o método `merge`, para garantir que o QrCode será legível. Recomendamos usar `errorCorrection('H')`.

![Logo mesclado](../imgs/merged-qrcode.png)

#### Funda string binária

O método `mergeString` pode ser usado para alcançar a mesma chamada do método `merge`, exceto que ele permite que você represente uma string de um arquivo ao invés do diretório. Isso é útil quando é utilizado o padrão `Storage`. A chamada a essa interface é bastante similar ao método `merge`. 

	QrCode::format('png')->mergeString(Storage::get('diretório/da/imagem.png'))->generate('Conteúdo do QR');
	
	// Gera um QrCode com uma imagem centralizada.
	QrCode::format('png')->mergeString(Storage::get('diretório/da/imagem.png'))->generate('Conteúdo do QR');
	
	// Gera um QrCode com uma imagem centralizada. A imagem inserida ocupará 30% do QrCode.
	QrCode::format('png')->mergeString(Storage::get('diretório/da/imagem.png'), .3)->generate('Conteúdo do QR');

>Assim como o método `merge`, somente arquivos do tipo PNG são suportados. O mesmo aplica-se para correção de erros, altos níveis são recomendados.

#### Uso Avançado

Todos os métodos suportam encadeamento. O método `generate` deve ser chamado por último. Por exemplo, você pode executar o código seguinte:

	QrCode::size(250)->color(150,90,10)->backgroundColor(10,14,244)->generate('Faça-me um QrCode!');
	QrCode::format('png')->size(399)->color(40,40,40)->generate('Faça-me um QrCode!');

Você pode exibir uma imagem PNG, sem salvar o arquivo e prover uma string encodificada pelo método `base64_encode`.

	<img src="data:image/png;base64, {!! base64_encode(QrCode::format('png')->size(100)->generate('Crie-me dentro de um QrCode!')) !!} ">

<a id="docs-ajudantes"></a>
## Ajudantes

#### O que são ajudantes?

Ajudantes são uma maneira fácil de criar QrCodes que executam uma ação quando escaneados.  

#### Bitcoin

O ajudante `BTC` gera um código para solicitar pagamentos em bitcoin, com endereço, valor e opções adicionais:

	QrCode::BTC('bitcoin address', 0.334);
	QrCode::size(500)->BTC('address', 0.0034, [
		'label' => 'minha descrição',
		'message' => 'minha mensagem',
		'returnAddress' => 'https://example.com/return'
	]);

#### E-mail

Esse ajudante, gera um qrcode de e-mail que é capaz de ser preenchido no endereço de e-mail, assunto e corpo.

	QrCode::email($to, $subject, $body);
	
	// Preenche o endereço de email
	QrCode::email('user@example.com');
	
	// Preenche o endereço, título e corpo de um email
	QrCode::email('user@example.com', 'Assunto do e-mail.', 'Corpo do e-mail.');
	
	// Preenche apenas o título e corpo de um email
	QrCode::email(null, 'This is the subject.', 'This is the message body.');
	
#### Geo

Esse ajudante gera uma latitude e longitude que pode ser lido por um aparelho celular e abrir a localização no Google maps ou outro aplicativo similar.

	QrCode::geo($latitude, $longitude);
	
	QrCode::geo(37.822214, -122.481769);
	
#### Número de telefone

Esse ajudante, gera uma QrCode que pode ser escaneado e exibir um número de telefone.

	QrCode::phoneNumber($phoneNumber);
	
	QrCode::phoneNumber('555-555-5555');
	QrCode::phoneNumber('1-800-Laravel');
	
#### SMS (Mensagens de Texto)

Esse ajudante, cria uma mensagem SMS que pode ser preenchida com o número de telefone e o corpo da mensagem.

	QrCode::SMS($phoneNumber, $message);
	
	// Cria uma mensagem de texto com o telefone preenchido.
	QrCode::SMS('555-555-5555');
	
	// Cria uma mensagem de texto com o número telefônico e a mensagem preenchida.
	QrCode::SMS('555-555-5555', 'Body of the message');

#### WiFi

Esse ajudante, faz com que QrCodes escaneáveis permitam o aparelho celular se conectar a uma rede WI-FI.

	QrCode::wiFi([
		'encryption' => 'WPA/WEP',
		'ssid' => 'SSID da rede',
		'password' => 'Senha da rede',
		'hidden' => 'Se a rede é um SSID oculto ou não.'
	]);
	
	// Conectar a uma rede wifi
	QrCode::wiFi([
		'ssid' => 'Nome da rede',
	]);
	
	// Conectar a uma refe wifi oculta
	QrCode::wiFi([
		'ssid' => 'Nome da rede',
		'hidden' => 'true'
	]);
	
	// Conectar a uma rede wifi segura
	QrCode::wiFi([
		'ssid' => 'Nome da rede',
		'encryption' => 'WPA',
		'password' => 'minhaSenha'
	]);
	
>Escaneamento WIFI atualmente não são suportados nos produtos Apple.

<a id="docs-common-usage"></a>
## Uso comum do QRCode

Você pode usar um prefixo listado na tabela abaixo dentro da seção `generate` para criar um QrCode para armazenar informações mais avançadas:

	QrCode::generate('https://example.com');


| Uso | Prefixo | Exemplo |
| --- | --- | --- |
| URL do site | http:// | http://example.com |
| URL segura | https:// | https://example.com |
| Endereço de e-mail | mailto: | mailto:user@example.com |
| Número de telefone | tel: | tel:555-555-5555 |
| Texto (SMS) | sms: | sms:555-555-5555 |
| SMS com mensagem predefinida | sms: | sms::Mensagem predefinida |
| SMS com mensagem e número | sms: | sms:555-555-5555:Mensagem predefinida |
| Coordenadas | geo: | geo:-78.400364,-85.916993 |
| MeCard | mecard: | MECARD:Example, User;Some Address, Somewhere, 20430;TEL:555-555-5555;EMAIL:user@example.com; |
| VCard | BEGIN:VCARD | [Veja Exemplos](https://en.wikipedia.org/wiki/VCard) |
| Wifi | wifi: | wifi:WEP/WPA;SSID;PSK;Hidden(True/False) |

<a id="docs-outside-laravel"></a>
## Uso fora do Laravel

Você pode usar o pacote fora do Laravel instanciando a classe `Generator`.

	use SimpleSoftwareIO\QrCode\Generator;

	$qrcode = new Generator;
	$qrcode->size(500)->generate('Crie um QrCode sem Laravel!');
