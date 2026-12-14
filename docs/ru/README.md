> [!IMPORTANT]
> This guide covers Simple QrCode 4, which is retired and will receive no further releases. The package is now [defectivecode/qrcode](https://github.com/DefectiveCode/qrcode), and its documentation is at [defectivecode.com](https://www.defectivecode.com/packages/qrcode/en). The [upgrade guide](https://github.com/DefectiveCode/qrcode/blob/main/UPGRADE.md) covers the move.

[![Latest Stable Version](https://poser.pugx.org/simplesoftwareio/simple-qrcode/v/stable.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![License](https://poser.pugx.org/simplesoftwareio/simple-qrcode/license.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode) [![Total Downloads](https://poser.pugx.org/simplesoftwareio/simple-qrcode/downloads.svg)](https://packagist.org/packages/simplesoftwareio/simple-qrcode)

#### [English](../en/README.md) | [Deutsch](../de/README.md) | [Español](../es/README.md) | [Français](../fr/README.md) | [Italiano](../it/README.md) | [Português](../pt-br/README.md) | [Русский](README.md) | [日本語](../ja/README.md) | [한국어](../kr/README.md) | [हिंदी](../hi/README.md) | [简体中文](../zh-cn/README.md) | [العربية](../ar/README.md)

<a id="docs-introduction"></a>
## Введение

Simple QrCode - простая в использовании обёртка для популярного фреймворка Laravel на основе превосходного проекта [Bacon/BaconQrCode](https://github.com/Bacon/BaconQrCode).
Мы создали интерфейс, который привычен и прост в установке для пользователей Laravel.

![Пример 1](../imgs/example-1.png) ![Пример 2](../imgs/example-2.png)

<a id="docs-configuration"></a>
## Конфигурация

### Composer

Находясь в директории проекта Laravel, выполните:

```bash
composer require simplesoftwareio/simple-qrcode "~4"
```

В приложениях Laravel с включённым автоматическим обнаружением пакетов поставщик услуг и алиас фасада регистрируются автоматически.

<a id="docs-ideas"></a>
## Простые Идеи

### Печать страниц

Мы используем QR-коды на страница для печати.
Это позволяет нашим клиентам открыть исходную страницу на устройстве после печати, просто отсканировав этот код.
Для этого в файл `footer.blade.php` мы добавили следующий код:

```blade
<div class="visible-print text-center">
    {!! QrCode::size(100)->generate(Request::url()); !!}
    <p>Отсканируйте QR-код, чтобы открыть исходную страницу</p>
</div>
```

### Вставка QR-кода в email

Вы можете вставить QR-код в email, чтобы позволить пользователям быстро его отсканировать.
Ниже приведен пример того, как сделать это с помощью Laravel:

```blade
// внутри шаблона blade
<img src="{!!$message->embedData(QrCode::format('png')->generate('Введете меня в сообщение по электронный почте!'), 'QrCode.png', 'image/png')!!}">
```

<a id="docs-usage"></a>
## Использование

### Общий случай использования

Использовать генератор для QR-код очень легко. 
Достаточно вызвать один метод:

```php
QrCode::generate('Lorem ipsum!');
```

Этот код создаст QR-код с текстом "Lorem ipsum!".

Для примеров с фасадом импортируйте `use SimpleSoftwareIO\QrCode\Facades\QrCode;`.

![Пример QR-кода](../imgs/make-me-into-a-qrcode.png)

### Генерация изображений

Используйте метод `generate()`, чтобы создать изображение QR-кода:

```php
QrCode::generate('Lorem ipsum!');
```

> Внимание! При вызове в цепочке методов этот метод должен вызываться в конце.

Метод `generate(string $text, string $filename = null)` по умолчанию создаёт SVG. Если передано непустое имя файла, он записывает изображение по указанному пути и ничего не возвращает. Иначе он возвращает `Illuminate\Support\HtmlString`, когда этот класс доступен (в том числе вне Laravel), или строку, если класс недоступен. В Blade его можно вывести так:

```blade
{!! QrCode::generate('Lorem ipsum!'); !!}
```

Чтобы сохранить изображение QR-кода в файл, передайте методу `generate()` путь к файлу вторым аргументом:

```blade
QrCode::generate('Lorem ipsum!', '../public/qrcodes/qrcode.svg');
```

### Изменение формата

> По умолчанию QR-код создаётся в формате SVG.

На данный момент поддерживаются три формата: PNG, EPS и SVG.
Для изменения формата используйте следующий код:

```php
QrCode::format('png')->generate('Lorem ipsum!');
QrCode::format('eps')->generate('Lorem ipsum!');
QrCode::format('svg')->generate('Lorem ipsum!');
```

> Для создания PNG требуется PHP-расширение `imagick`.

### Изменение размера

> По умолчанию размер QR-кода составляет 100 пикселей.

Вы можете изменить размер QR-код с помощью метода `size()`. 
Просто укажите размер желаемого в пикселях, используя следующий синтаксис:

```php
QrCode::size(100);
```

![200 пикселей](../imgs/200-pixels.png) ![250 пикселей](../imgs/250-pixels.png)

### Изменение цветов

> Будьте осторожны при изменении цветов QR-кода.
> Это может затруднить его сканирование.

Вы можете изменить цвет клеток на изображении.
Для этого следует использовать метод `color()`.
Первые три аргумента метода — компоненты RGB; необязательный четвёртый задаёт прозрачность (alpha).

Например, так можно сделать клетки красными:

```php
QrCode::color(255, 0, 0);
QrCode::color(255, 0, 0, 25);
```

Также поддерживается изменение цвета фона методом `backgroundColor()`.
Например, следующий код сделает фон красным:

```php
QrCode::backgroundColor(255, 0, 0);
QrCode::backgroundColor(255, 0, 0, 25);
```

![Красный QR-код](../imgs/red-qrcode.png) ![QR-код с прозрачностью](../imgs/red-25-transparent.png)

![Красный фон](../imgs/red-background.png) ![Прозрачный красный фон](../imgs/red-25-transparent-background.png)

### Градиент `gradient($startRed, $startGreen, $startBlue, $endRed, $endGreen, $endBlue, string $type)`

Метод `gradient()` применяет градиент к QR-коду:

```php
QrCode::gradient(255, 0, 0, 0, 0, 255, 'vertical')->generate('Lorem ipsum!');
```

| Тип | Пример |
| --- | --- |
| `vertical` | ![Вертикальный](../imgs/vertical.png) |
| `horizontal` | ![Горизонтальный](../imgs/horizontal.png) |
| `diagonal` | ![Диагональный](../imgs/diagonal.png) |
| `inverse_diagonal` | ![Обратный диагональный](../imgs/inverse_diagonal.png) |
| `radial` | ![Радиальный](../imgs/radial.png) |

### Цвет позиционных маркеров `eyeColor(int $eyeNumber, int $innerRed, int $innerGreen, int $innerBlue, int $outterRed = 0, int $outterGreen = 0, int $outterBlue = 0)`

Метод `eyeColor()` задаёт цвета внутренней и внешней частей выбранного маркера (`0`, `1` или `2`):

```php
QrCode::eyeColor(0, 255, 255, 255, 0, 0, 0)->generate('Lorem ipsum!');
```

| Номер маркера | Пример |
| --- | --- |
| `0` | ![Маркер 0](../imgs/eye-0.png) |
| `1` | ![Маркер 1](../imgs/eye-1.png) |
| `2` | ![Маркер 2](../imgs/eye-2.png) |

### Стиль модулей `style(string $style, float $size = 0.5)`

Метод `style()` меняет форму модулей на `square`, `dot` или `round`. Второй аргумент определяет размер точек или степень скругления.

```php
QrCode::style('dot')->generate('Lorem ipsum!');
```

| Стиль | Пример |
| --- | --- |
| `square` | ![Квадраты](../imgs/200-pixels.png) |
| `dot` | ![Точки](../imgs/dot.png) |
| `round` | ![Скруглённые](../imgs/round.png) |

### Форма позиционных маркеров `eye(string $style)`

Маркеры могут иметь форму `square` или `circle`:

```php
QrCode::eye('circle')->generate('Lorem ipsum!');
```

| Стиль | Пример |
| --- | --- |
| `square` | ![Квадрат](../imgs/200-pixels.png) |
| `circle` | ![Круг](../imgs/circle-eye.png) |

### Поля

Вы можете изменить внутренние поля изображения.
Это поможет повысить вероятность успешного сканирования.

Просто укажите количество пикселей между краем изображения и матрицей:

```php
QrCode::margin(100);
```

### Уровень коррекции ошибок

Для изменения уровня коррекции ошибок используйте следующий метод:

```php
QrCode::errorCorrection('H');
```

Метод `errorCorrection()` поддерживает следующие уровни:

| Уровень | Допуск ошибок |
| ------- | ------------- |
|    L    |       7%      |
|    M    |      15%      |
|    Q    |      25%      |
|    H    |      30%      |

> Чем выше уровень коррекции, тем больше становится QR-код и тем меньше данных он может хранить. 
> [Подробнее](https://ru.wikipedia.org/wiki/QR-%D0%BA%D0%BE%D0%B4#.D0.9E.D0.B1.D1.89.D0.B0.D1.8F_.D1.82.D0.B5.D1.85.D0.BD.D0.B8.D1.87.D0.B5.D1.81.D0.BA.D0.B0.D1.8F_.D0.B8.D0.BD.D1.84.D0.BE.D1.80.D0.BC.D0.B0.D1.86.D0.B8.D1.8F).

### Кодировка символов

По умолчанию используется кодировка `ISO-8859-1`.
[Подробнее о кодировках символов](https://ru.wikipedia.org/wiki/%D0%9D%D0%B0%D0%B1%D0%BE%D1%80_%D1%81%D0%B8%D0%BC%D0%B2%D0%BE%D0%BB%D0%BE%D0%B2). 

Вы можете кодировку, используя метод `encoding()`:

```php
QrCode::encoding('UTF-8')->generate('Lorem ipsum со специальными символами ♠♥!!');
```

Полный список поддерживаемых кодировок:

| Кодировка    |
| ------------ |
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

> Ошибка `Could not encode content to ISO-8859-1` означает, что вы передали в метод `generate()` строку, символы которой невозможно перевести в ISO-8859-1.
> Если вы не уверены какую кодировку использовать в вашем случае, то перед вызовом `generate()` установите кодировку `UTF-8`.

### Наложение изображений на QR-код (из файла)

Метод `merge()` накладывает указанное изображение на QR-код.
Это обычно используется для логотипов, размащаемых в пределах QR-кода.

```php
// Создает QR-код с изображением в центре
QrCode::format('png')->errorCorrection('H')->merge('/public/path-to-image.png')->generate('Lorem ipsum!');

// Создает QR-код с изображением в центре
// Вставленное изображение занимает 30% QR-кода
QrCode::format('png')->merge('/public/path-to-image.png', .3)->generate('Lorem ipsum!');
QrCode::format('png')->merge(public_path('path-to-image.png'), .3, true)->generate('Lorem ipsum!');
```

> На данный момент метод `merge()` поддерживает только PNG.

> Если функция `base_path()` доступна и `$absolute` равен `false`, метод читает файл по пути `base_path().$filepath`. Чтобы задать путь от корня приложения Laravel, начинайте `$filepath` с `/`, например `'/public/logo.png'`. Иначе переданный путь используется без изменений; для абсолютного пути передайте `true` третьим аргументом.

> Вы должны использовать высокий уровень коррекции ошибок при использовании метода `merge()` чтобы QR-код остался читаемым. 
> Рекомендуется использовать `errorCorrection('H')`.

![QR-код с логотипом](../imgs/merged-qrcode.png)

### Наложение изображений на QR-код (из двоичной строки)

Метод `mergeString()` может быть использован для решения той же задачи, что и `merge()`. 
Отличие в том, что `mergeString()` принимает строковое представление файла вместо пути к файлу. 
Это полезно при работе с фасадом `Storage`. 
Этот интерфейс очень похож на вызов `merge()`.

```php
QrCode::format('png')->mergeString(Storage::get('path/to/image.png'))->generate('Lorem ipsum!');
QrCode::format('png')->mergeString(Storage::get('path/to/image.png'), .3)->generate('Lorem ipsum!');
```

> Как и в случае с `merge()`, здесь поддерживается только PNG-формат. 
> То же самое относится к коррекции ошибок - рекомендуется использовать высокие уровни.

### Дополнительный функционал

Все методы поддерживают последовательный вызов.

Вызывайте метод `generate()` в последнюю очередь, после применения форматирования.

Примеры последовательных вызовов:

```php
QrCode::size(250)
      ->color(150, 90, 10)
      ->backgroundColor(10, 14, 244)
      ->generate('Lorem ipsum!');
QrCode::format('png')
      ->size(399)
      ->color(40, 40, 40)
      ->generate('Lorem ipsum!');
```

Вы можете отобразить в браузере PNG-изображение без его сохранения в файл, выводя закодированную при помощи `base64_encode()` необработанную строку:

```blade
<img src="data:image/png;base64, {!! base64_encode(QrCode::format('png')->size(100)->generate('Lorem ipsum!')) !!} ">
```

<a id="docs-helpers"></a>
## Хелперы

### Что такое хелперы?

Хелперы предоставляют простой способ создания QR-кода, который заставляет сканер пользователя выполнить определенное действие.

### Bitcoin

Метод `BTC()` создаёт QR-код с данными для оплаты биткоинами. [Подробнее](https://bitco.in/en/developer-guide#plain-text).

```php
QrCode::BTC($address, $amount);
QrCode::BTC('bitcoin address', 0.334);
QrCode::size(500)->BTC('address', 0.0034, [
    'label' => 'Метка',
    'message' => 'Сообщение',
    'returnAddress' => 'https://example.com/return'
]);
```

### Электронная Почта

Этот хелпер генерирует QR-код для создания email.
Можно указать email адресата, тему и текст письма.

```php
QrCode::email($to, $subject, $body);

// Заполняет адресата
QrCode::email('user@example.com');

// Заполняет адресата, тему и текст сообщения электронной почты.
QrCode::email('user@example.com', 'Это тема', 'Это текст');

// Заполняет только тему и текст сообщения электронной почты.
QrCode::email(null, 'Это тема', 'Это текст');
```
	
### Geo

Этот хелпер генерирует QR-код с координатами точки на карте.
Для этого нужно указать её широту и долготу.
Смартфон пользователя может открыть указанное местоположение в Google Maps или другом приложении карт.

```php
QrCode::geo($latitude, $longitude);
QrCode::geo(37.822214, -122.481769);
```
	
### Номер телефона

Этот хелпер генерирует QR-код, при помощи которого можно быстро совершить звонок:

```php
QrCode::phoneNumber($phoneNumber);
QrCode::phoneNumber('555-555-5555');
QrCode::phoneNumber('1-800-Laravel');
```
	
### СМС

Этот хелпер создаёт СМС-сообщение, в котором уже может быть указан номер телефона адресата и текст сообщения:

```php
QrCode::SMS($phoneNumber, $message);

// Создает СМС, где номер телефона уже заполнен.
QrCode::SMS('555-555-5555');

// Создает СМС, где номер и текст уже заполнены.
QrCode::SMS('555-555-5555', 'текст сообщения.');
```

### WiFi

Эти хелперы создают QR-коды, которые помогут подключить смартфон к Wi-Fi:

```php
QrCode::wiFi([
    'encryption' => 'WPA/WEP',
    'ssid' => 'идентификатор сети (SSID)',
    'password' => 'пароль сети',
    'hidden' => 'является ли сеть скрытой (true/false)'
]);

// Подключается к открытой сети WiFi.
QrCode::wiFi([
    'ssid' => 'Имя сети',
]);

// Подключается к открытой или скрытой сети WiFi.
QrCode::wiFi([
    'ssid' => 'Имя сети',
    'hidden' => 'true'
]);

// Подключается к защищенной сети.
QrCode::wiFi([
    'ssid' => 'Имя сети',
    'encryption' => 'WPA',
    'password' => 'Мой пароль'
]);
```
	
> Сканирование WiFi в настоящее время не поддерживается устройствами Apple.

<a id="docs-common-usage"></a>
## Префиксы

Вы можете использовать префиксы вместо хелперов.
Составьте строку по образцу, как в таблице ниже, и передайте её в метод `generate()`, чтобы добиться того же эффекта, как при использовании хелперов:

```php
QrCode::generate('https://example.com');
```

| Применение | Префикс | Пример |
| --- | --- | --- |
| Ссылка на сайт | http:// | http://example.com |
| Безопасная ссылка | https:// | https://example.com |
| Email | mailto: | mailto:user@example.com |
| Телефон для звонка | tel: | tel:555-555-5555 |
| СМС | sms: | sms:555-555-5555 |
| СМС с текстом сообщения | sms: | sms::Какое-то сообщение |
| СМС с текстом сообщения и номером адресата | sms: | sms:555-555-5555:Какое-то сообщение |
| Местоположение на карте | geo: | geo:-78.400364,-85.916993 |
| Визитка (MeCard) | mecard: | MECARD:Example, User;Some Address, Somewhere, 20430;TEL:555-555-5555;EMAIL:user@example.com; |
| Контакт (VCard) | BEGIN:VCARD | [Примеры](https://ru.wikipedia.org/wiki/VCard) |
| Wifi | wifi: | wifi:WEP/WPA;SSID;PSK;Hidden(True/False) |

<a id="docs-outside-laravel"></a>
## Использование без Laravel

Вы можете использовать этот пакет за пределами Laravel, создав объект класса `Generator`.

```php
use SimpleSoftwareIO\QrCode\Generator;

$qrcode = new Generator;
$qrcode->size(500)->generate('Создайте QR-код без Laravel!');
```
