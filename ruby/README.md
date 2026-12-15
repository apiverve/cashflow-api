# Cash Flow Statement API - Ruby Gem

Cash Flow Statement returns operating, investing and financing cash flows for a US public company by ticker - straight from SEC filings, with free cash flow, FCF margin and cash-conversion metrics calculated for you.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'apiverve_cashflow'
```

And then execute:

```bash
$ bundle install
```

Or install it yourself as:

```bash
$ gem install apiverve_cashflow
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```ruby
require 'apiverve_cashflow'

# Initialize the client
client = APIVerve::Cashflow::Client.new(api_key: "YOUR_API_KEY")

# Make a request
response = client.execute({
  ticker: "AAPL",
  year: 0,
  quarter: 0
})

# Print the response
puts response
```


### Error Handling

```ruby
begin
  response = client.execute({ ticker: "AAPL", year: 0, quarter: 0 })
  puts response["data"]
rescue APIVerve::Cashflow::ValidationError => e
  puts "Validation error: #{e.errors.join(', ')}"
rescue APIVerve::Cashflow::APIError => e
  puts "API error: #{e.message}"
  puts "Status code: #{e.status_code}"
end
```

### Debug Mode

```ruby
# Enable debug logging
client = APIVerve::Cashflow::Client.new(
  api_key: "YOUR_API_KEY",
  debug: true
)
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

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/cashflow?utm_source=rubygems&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/cashflow?utm_source=ruby&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/cashflow?utm_source=ruby&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This gem is available under the [MIT License](LICENSE).
