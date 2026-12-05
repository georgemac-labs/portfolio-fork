> [!WARNING]
> **Branch `feature/taxonomy-grouping-overhaul` – resolve before opening a PR, then delete this note.**
>
> Upstream added collapsible categories to the statement of assets (2af142cdd): a ▸/▾ fold icon on each category row. On rebase, this view took upstream's name column and folding as-is. The branch's nested classifications remain, and collapsing a category folds everything below it. What remains to decide:
>
> - **Statement of assets has lost its indentation.** `IndentedOwnerDrawLabelProvider` draws the image itself, but upstream finds the fold-icon click via the native `item.getImageBounds`. Nesting levels are currently not visible.
> - **The views no longer match.** Trades and securities performance use the indent and ⤷ prefix with no folding. Statement of assets folds with no indent or ⤷. Pick one approach for all three, presumably based on upstream's folding.

# About

[Portfolio Performance](https://www.portfolio-performance.info): Track and evaluate the performance of your investment portfolio across stocks, cryptocurrencies, and other assets.

## Status

[![Build Status](https://github.com/portfolio-performance/portfolio/workflows/CI/badge.svg)](https://github.com/portfolio-performance/portfolio/actions?query=workflow%3ACI) [![Latest Release](https://img.shields.io/github/release/buchen/portfolio.svg)](https://github.com/portfolio-performance/portfolio/releases/latest) [![Release Date](https://img.shields.io/github/release-date/buchen/portfolio?color=blue)](https://github.com/portfolio-performance/portfolio/releases/latest) [![License](https://img.shields.io/github/license/buchen/portfolio.svg)](https://github.com/portfolio-performance/portfolio/blob/master/LICENSE)

[![LOC](https://sonarcloud.io/api/project_badges/measure?project=name.abuchen.portfolio%3Aportfolio-app&metric=ncloc)](https://sonarcloud.io/dashboard?id=name.abuchen.portfolio%3Aportfolio-app) [![Bugs](https://sonarcloud.io/api/project_badges/measure?project=name.abuchen.portfolio%3Aportfolio-app&metric=bugs)](https://sonarcloud.io/project/issues?id=name.abuchen.portfolio%3Aportfolio-app&resolved=false&types=BUG) [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=name.abuchen.portfolio%3Aportfolio-app&metric=vulnerabilities)](https://sonarcloud.io/project/issues?id=name.abuchen.portfolio%3Aportfolio-app&resolved=false&types=VULNERABILITY) [![Code Coverage](https://sonarcloud.io/api/project_badges/measure?project=name.abuchen.portfolio%3Aportfolio-app&metric=coverage)](https://sonarcloud.io/component_measures?id=name.abuchen.portfolio%3Aportfolio-app&metric=Coverage)


## Links

* [Homepage](https://www.portfolio-performance.info)
* [Downloads](https://github.com/portfolio-performance/portfolio/releases)
* [Forum](https://forum.portfolio-performance.info/)
* [Manual](https://help.portfolio-performance.info/en)


## Contributing Source Code

* [Development setup](CONTRIBUTING.md#development-setup)
* [Project setup](CONTRIBUTING.md#eclipse-ide-setup)
* [Contributing code](CONTRIBUTING.md#contributing-code)
* [Images and Icons](CONTRIBUTING.md#images-and-icons)
* [Translations](CONTRIBUTING.md#translations)
* [Interactive Flex Query Importers](CONTRIBUTING.md#interactive-flex-query-importers)
* [PDF Importers](CONTRIBUTING.md#pdf-importers)
* [Trade Calendars](CONTRIBUTING.md#trade-calendars)


## Public GPG Key

Fingerprint: `E46E 6F8F F02E 4C83 5690 8458 9239 277F 560C 95AC`

* [OpenPGP](https://keys.openpgp.org/search?q=0xe46e6f8ff02e4c83569084589239277f560c95ac)
* [Ubuntu Keyserver](https://keyserver.ubuntu.com/pks/lookup?search=e46e6f8ff02e4c83569084589239277f560c95ac&fingerprint=on&op=index)


## License

Eclipse Public License
https://www.eclipse.org/legal/epl-v10.html
