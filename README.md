# MageCopilot Search Stack

[![License: OSL-3.0](https://img.shields.io/badge/License-OSL--3.0-blue.svg)](https://opensource.org/licenses/OSL-3.0)
[![Packagist](https://img.shields.io/packagist/v/magecopilot/search-stack.svg)](https://packagist.org/packages/magecopilot/search-stack)

Composer metapackage for the MageCopilot open-source search stack on Magento 2, Mage-OS, and Adobe Commerce.

## Included Packages

- [`magecopilot/module-edge-sync`](https://github.com/MageCopilot/module-edge-sync) (`^1.0`): Real-time RabbitMQ CDC indexer that streams catalog, stock, and B2B pricing mutations into Typesense RAM with zero MySQL locks.
- [`magecopilot/module-search-island`](https://github.com/MageCopilot/module-search-island) (`^1.0`): Lightweight `<14KB` Preact search modal and faceted Search Results Page for Hyva Themes and Luma.

## Compatibility

- PHP 8.1, 8.2, 8.3, 8.4, 8.5
- Magento Open Source / Adobe Commerce 2.4.6+
- Mage-OS 1.0+
- Hyva Themes (Tailwind CSS v3 / v4), Luma, Blank, or custom themes
- Typesense 27.0+ / 30.2+

## Installation

```bash
composer require magecopilot/search-stack
bin/magento module:enable MageCopilot_EdgeSync MageCopilot_SearchIsland
bin/magento setup:upgrade
```

## License

Licensed under the Open Software License v3.0 (OSL-3.0). See `LICENSE.txt` for details.
