# Cash Flow Statement API - Dart/Flutter Client

Cash Flow Statement returns operating, investing and financing cash flows for a US public company by ticker - straight from SEC filings, with free cash flow, FCF margin and cash-conversion metrics calculated for you.

[![pub package](https://img.shields.io/pub/v/apiverve_cashflow.svg)](https://pub.dev/packages/apiverve_cashflow)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This is the Dart/Flutter client for the [Cash Flow Statement API](https://apiverve.com/marketplace/cashflow?utm_source=dart&utm_medium=referral&utm_content=readme).

## Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  apiverve_cashflow: ^1.2.8
```

Then run:

```bash
dart pub get
# or for Flutter
flutter pub get
```

## Usage

```dart
import 'package:apiverve_cashflow/apiverve_cashflow.dart';

void main() async {
  final client = CashflowClient('YOUR_API_KEY');

  try {
    final response = await client.execute({
      'ticker': 'AAPL',
      'year': 0,
      'quarter': 0
    });

    print('Status: ${response.status}');
    print('Data: ${response.data}');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Response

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

## API Reference

- **API Home:** [Cash Flow Statement API](https://apiverve.com/marketplace/cashflow?utm_source=dart&utm_medium=referral&utm_content=readme)
- **Documentation:** [docs.apiverve.com/ref/cashflow](https://docs.apiverve.com/ref/cashflow?utm_source=dart&utm_medium=referral&utm_content=readme)

## Authentication

All requests require an API key. Get yours at [apiverve.com](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme).

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with Dart for [APIVerve](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme)
