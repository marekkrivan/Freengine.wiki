Instalaci provedeme nakopírováním složky do šablony a do souboru functions.php vložíme tento kod
`require_once(__DIR__.'/Freengine/init.php');`

V případě instalace přes PHP soubor **(doporučeno)** nahrajem sobor 
Freengine.phar do složky se šablonou a poté do souboru functions.php vložíme tento kód
`require_once(__DIR__.'/Freengine.phar');`

## Konfigurace

Chceme li využívat chytrou ladičku [tracy](https://github.com/nette/tracy) tak v souboru functions.php zavoláme tento kód `Freengine\Debugger::enable();`

Je vhodné mít laděnku ve striktním módu proto doporučuji pro přidat ještě tento řádek `Freengine\Debugger::$strictMode = true;`

Laděnka dále umí zasílat upozornění e-mailem (je-li WP_DEBUG = false). Pro zasílání notifikací o chybách e-mailem přidejte tento řádek `Freengine\Debugger::$email = 'mujmail@example.com';`

Veškeré chyby, která nastanou se poté najdou v adresáři /wp-content/themes/[moje-sablona]/Cache/log.

_Poznámka: laděnka se zapíná a zobrazuje pouze tehdy je-li v WP_DEBUG = true z důvodu bezpečnosti_

## Nastavení autoloaderu

Freengine disponuje autoloaderem [link](https://github.com/nette/robot-loader), pro chytré načítání tříd.

Píšete-li vlastní třídy a chcete si zrychlit práci vložte tento kód

`$loader = new Freengine\Loaders();
$loader->addDirectory(__DIR__.'/cesta-k-mym-tridam');
$loader->addDirectory(__DIR__.'/cesta-k-jinym-tridam');
$loader->register();`

_Poznámka, autoloader je důležitý pro využívání všech vlastností freenginu_

## Nastavení adresáře se šablonami

Adresář se šablonami nastavíte přidáním tohoto kódu 
`$presenter = Freengine\Presenter::getInstance();
$presenter->setDirname(__DIR__.'/Templates');`

Zároveň si takto můžete nastavit globální proměnné platné pro celou šablonu např. `$presenter['contact_mail'] = 'mujmail@example.com';`. Poté stačí kdekoliv v šabloně zavolat `Kontaktní e-mail: {$contact_mail}`

## Kompletní doporučená konfigurace

//vložení freenginu
require_once(__DIR__.'/Freengine.phar');

//zapnutí laděnky
Freengine\Debugger::$strictMode = true;
Freengine\Debugger::$email = mujmail@example.com';
Freengine\Debugger::enable();

//Zaregistrování autoloaderu
$loader = new Freengine\Loaders();
$loader->addDirectory(__DIR__.'/Classes');
$loader->register();

//nastavení složky se šablonou
$presenter = Freengine\Presenter::getInstance();
$presenter->setDirname(__DIR__.'/Templates');

