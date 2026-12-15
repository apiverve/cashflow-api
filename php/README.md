# Cash Flow Statement API - PHP Package

Cash Flow Statement returns operating, investing and financing cash flows for a US public company by ticker - straight from SEC filings, with free cash flow, FCF margin and cash-conversion metrics calculated for you.

## Installation

Install via Composer:

```bash
composer require apiverve/cashflow
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```php
<?php

require_once 'vendor/autoload.php';

use APIVerve\Cashflow\Client;

// Initialize the client
$client = new Client('YOUR_API_KEY');

// Make a request
$response = $client->execute([
    'ticker' => 'AAPL',
    'year' => 0,
    'quarter' => 0
]);

// Print the response
print_r($response);
```


### Error Handling

```php
use APIVerve\Cashflow\Client;
use APIVerve\Cashflow\Exceptions\APIException;
use APIVerve\Cashflow\Exceptions\ValidationException;

try {
    $response = $client->execute(['ticker' => 'AAPL', 'year' => 0, 'quarter' => 0]);
    print_r($response['data']);
} catch (ValidationException $e) {
    echo "Validation error: " . implode(', ', $e->getErrors());
} catch (APIException $e) {
    echo "API error: " . $e->getMessage();
    echo "Status code: " . $e->getStatusCode();
}
```

### Debug Mode

```php
// Enable debug logging
$client = new Client(
    apiKey: 'YOUR_API_KEY',
    debug: true
);
```

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "ticker": "AAPL",
    "company": "Apple Inc.",
    "cik": "0000320193",
    "fiscalYear": 2026,
    "fiscalQuarter": 4,
    "filingType": "10-K",
    "filingDate": "2026-11-03",
    "periodEnd": "2026-09-26",
    "periodType": "annual",
    "cashFlow": {
      "operatingCashFlow": 145097000000,
      "capitalExpenditures": 9041000000,
      "freeCashFlow": 136056000000,
      "investingCashFlow": -17280000000,
      "financingCashFlow": -127446000000,
      "dividendsPaid": 15721000000,
      "shareRepurchases": 86390000000
    },
    "cashFlowPeriod": "annual",
    "metrics": {
      "fcfMargin": 28.41,
      "operatingCashFlowMargin": 30.3,
      "capexToRevenue": 1.89,
      "cashFlowToNetIncome": 1.1,
      "dividendPayoutRatio": 11.89,
      "fcfPerShare": 9.2427
    },
    "formatted": {
      "operatingCashFlow": "$145.10B",
      "freeCashFlow": "$136.06B",
      "capitalExpenditures": "$9.04B"
    }
  }
}
```

## Requirements

- PHP 7.4 or higher
- Guzzle HTTP client

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/cashflow?utm_source=packagist&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/cashflow?utm_source=php&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/cashflow?utm_source=php&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This package is available under the [MIT License](LICENSE).
