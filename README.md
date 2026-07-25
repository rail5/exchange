# exchange

Small command-line utility to convert between currencies using cached exchange rates from the European Central Bank.

By default, exchange rates will be updated if the cache file is older than 24 hours. You can force an update with the `--pull` option.

Once exchange rates are cached, conversions are done entirely locally without any network requests for 24 hours, at which point the latest rates are re-fetched. Queries never leave the local machine.

## Options

`-f, --from <CURRENCY>`: The currency code to convert from (e.g., USD).

`-t, --to <CURRENCY>`: The currency code to convert to (e.g., EUR).

`-p, --pull`: Force fetch the latest exchange rates from the ECB.

`-l, --list`: List all available currency codes.

`-h, --help`: Show help message.

## Examples

```bash
$ exchange -f CNY -t EUR 100    # Convert 100 CNY to EUR
$ exchange -t THB 50            # Convert 50 USD (default) to THB
$ exchange -p                   # Fetch latest exchange rates
$ exchange -l                   # List available currencies
$ exchange -h                   # Show help message
```

## Notes

Only currencies supported by the ECB are available. These are (as of 2025-08-25):

 - USD (US Dollar)
 - JPY (Japanese Yen)
 - BGN (Bulgarian Lev)
 - CZK (Czech Koruna)
 - DKK (Danish Krone)
 - GBP (British Pound Sterling)
 - HUF (Hungarian Forint)
 - PLN (Polish Zloty)
 - RON (Romanian Leu)
 - SEK (Swedish Krona)
 - CHF (Swiss Franc)
 - ISK (Icelandic Krona)
 - NOK (Norwegian Krone)
 - TRY (Turkish Lira)
 - AUD (Australian Dollar)
 - BRL (Brazilian Real)
 - CAD (Canadian Dollar)
 - CNY (Chinese Yuan)
 - HKD (Hong Kong Dollar)
 - IDR (Indonesian Rupiah)
 - ILS (Israeli New Shekel)
 - INR (Indian Rupee)
 - KRW (South Korean Won)
 - MXN (Mexican Peso)
 - MYR (Malaysian Ringgit)
 - NZD (New Zealand Dollar)
 - PHP (Philippine Peso)
 - SGD (Singapore Dollar)
 - THB (Thai Baht)
 - ZAR (South African Rand)
 - EUR (Euro, base currency)
