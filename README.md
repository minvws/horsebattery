# HorseBattery Password Generator (minvws/horsebattery)

A password generator based on [this XKCD comic](https://xkcd.com/936/).
Provides a default word list in Dutch and will generate a password based on
the word list and a given number of words.

May be expanded to include other locales in the future.

## Installation

### Requirements

- PHP >= 8.3
- Composer

### Install

Install the package via Composer:

```sh
composer require minvws/horsebattery
```

## Usage

Generic usage:

```php
use Minvws\HorseBattery\HorseBattery;

$generator = new HorseBattery();
$password = $generator->generate(4);

// returns for instance: AandeelBijkomendeDereguleringHandelingen
```

`generate()` takes the number of words (default `4`, minimum `1`) and an optional separator that is placed between
the words:

```php
$password = $generator->generate(4, '-');

// returns for instance: Aandeel-Bijkomende-Deregulering-Handelingen
```

Each word in the password starts with a capital letter. Only words consisting of the characters `a-z`, `A-Z`, `0-9`
and `-` are used.

### Locale and custom word list

The constructor accepts a locale (default `nl`, which loads `config/nl/word-list.txt`) and an optional custom word
list. A custom word list must contain at least 9000 words:

```php
$generator = new HorseBattery(null, $myWordList);
```

The generator throws an exception from the `Minvws\HorseBattery\Exception` namespace when the word list cannot be
found, when the word list is too short or when the requested word count is too low.

## Development

You can run the tests by issuing the following command:

```sh
composer run test
```

Other available Composer scripts:

| Script | Description |
| --- | --- |
| `composer checkstyle` | Check code style using PHP_CodeSniffer |
| `composer fixstyle` | Fix code style using PHP_CodeSniffer |
| `composer checktype` | Check code types using PHPStan |
| `composer update-type-baseline` | Update the PHPStan baseline |
| `composer rector` | Run Rector on the code base |
| `composer rector-preview` | Preview Rector changes on the code base |
| `composer checkall` | Run all checks (code style, types, tests and Rector preview) |

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull
request on the [GitHub repository](https://github.com/minvws/horsebattery). For non-trivial changes, we recommend
opening an issue first so we can discuss your planned changes. This increases the chance that your pull
request will be accepted.

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
