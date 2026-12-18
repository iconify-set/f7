# Framework7 Icons for PHP

The [Framework7 Icons](https://icon-sets.iconify.design/f7/) icon set from [Iconify](https://iconify.design), as a PHP enum with every icon name, plus the set's Iconify JSON data.

> [!IMPORTANT]
> This package is generated automatically by [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets) from the [`iconify/json`](https://github.com/iconify/icon-sets) package. Do not edit it by hand. Open issues and pull requests in [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets).

Browse the icons at [icon-sets.iconify.design/f7](https://icon-sets.iconify.design/f7/).

## Installation

```bash
composer require iconify-set/f7
```

## Usage

This package ties in seamlessly with the [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api) for rendering icons in a Laravel application. However, this package also works standalone for your personal use as needed.

Each icon is a case of the string-backed `IconifySet\F7` enum. The case value is the full Iconify icon name.

```php
use IconifySet\F7;

$icon = F7::HourglassBottomhalfFill;

// 'f7:hourglass-bottomhalf-fill', the full Iconify icon name
$icon->value;

// F7::HourglassBottomhalfFill
F7::from('f7:hourglass-bottomhalf-fill');

// null
F7::tryFrom('f7:not-an-icon');
```

Case names are the icon names in StudlyCase: `account-check` becomes `AccountCheck`. A part of a name that starts with a digit gets a `_` in front, so `1-2-3` becomes `_1_2_3`. The names `class` and `namespace` also get a `_` in front: `_Class` and `_Namespace`. Icon aliases have their own cases, so the enum can have more cases than the icon count below.

Cases for icons that Iconify has hidden are marked `@deprecated`. They still render, but Iconify no longer lists them.

## Using it with Laravel Iconify API

This package works on its own. The enum and the JSON data need no other package.

To render these icons in a Laravel app, install it alongside [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api). That package serves Iconify icons from your Laravel app to Iconify's on-demand icon components, and renders icons inline as SVG in Blade views and PHP. It reads the icon data from this package, so your app does not need Iconify's npm icon sets. See its README for setup.

## Icon set details

| | |
|---|---|
| Iconify prefix | `f7` |
| Icons | 1,253 |
| Deprecated icons | 0 (hidden by Iconify, still rendered) |
| Author | [Vladimir Kharlampidi](https://github.com/framework7io/framework7-icons) |
| License | [MIT](https://github.com/framework7io/framework7-icons/blob/master/LICENSE) (`MIT`) |
| Category | UI Other / Mixed Grid |
| Upstream version | 5.0.5 |
| Grid height | 28px |
| Colors | Monotone (uses `currentColor`) |
| Tags | Has Padding |

## Included files

| Path | Contents |
|---|---|
| `src/F7.php` | The `IconifySet\F7` enum |
| `icons.json` | The full Iconify JSON for the set: icons, aliases and SVG bodies |
| `info.json` | The set's prefix and info, as in the npm package |

## License

The icons are made by [Vladimir Kharlampidi](https://github.com/framework7io/framework7-icons) and licensed under [MIT](https://github.com/framework7io/framework7-icons/blob/master/LICENSE) (`MIT`). The same license applies to this package.
