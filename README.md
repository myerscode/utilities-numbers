<picture>
  <source media="(prefers-color-scheme: dark)" srcset="art/utilities-numbers-banner-dark.png">
  <img alt="utilities-numbers" src="art/utilities-numbers-banner-light.png">
</picture>

# Numbers Utilities
> A PHP helper utility class for the immutable, fluent use and manipulation of numeric values

[![Latest Stable Version](https://poser.pugx.org/myerscode/utilities-numbers/v/stable)](https://packagist.org/packages/myerscode/utilities-numbers)
[![Total Downloads](https://poser.pugx.org/myerscode/utilities-numbers/downloads)](https://packagist.org/packages/myerscode/utilities-numbers)
[![PHP Version Require](http://poser.pugx.org/myerscode/utilities-numbers/require/php)](https://packagist.org/packages/myerscode/utilities-numbers)
[![License](https://poser.pugx.org/myerscode/utilities-numbers/license)](https://github.com/myerscode/utilities-numbers/blob/main/LICENSE)
[![Tests](https://github.com/myerscode/utilities-numbers/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/myerscode/utilities-numbers/actions/workflows/tests.yml)
[![codecov](https://codecov.io/gh/myerscode/utilities-numbers/graph/badge.svg)](https://codecov.io/gh/myerscode/utilities-numbers)

## Requirements

- PHP >= 8.5
- ext-intl (locale aware formatting: `asAbbreviated`, `asFileSize`, `asPercentage`, `asWords`)

Integer arithmetic that overflows throws `InvalidNumberException` instead of silently becoming a float, and `factorial` is capped at 20. See the [usage guide](./docs/usage.md) for details.

## Install

You can install this package via composer:

``` bash
composer require myerscode/utilities-numbers
```

## [Usage](./docs/usage.md)
To see how to use the utility, view the usage guide [here](./docs/usage.md).

## [Methods](./docs/methods.md)
View all available methods in the documentation [here](./docs/methods.md).

## Issues

Bug reports and feature requests can be submitted on the [Github Issue Tracker](https://github.com/myerscode/utilities-numbers/issues).

## Contributing

See the Myerscode [contributing](https://github.com/myerscode/docs/blob/master/contributing.md) page for information.

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
