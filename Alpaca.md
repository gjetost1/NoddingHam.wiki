

#  Alpaca

## [Python Rest Client](https://github.com/alpacahq/alpaca-trade-api-python/)
## [Official Documentation](https://alpaca.markets/docs/api-documentation/api-v2/market-data/)

### Install via pip

`pip3 install alpaca-trade-api`


### Pipenv install and add as a project dependency 

`pipenv install alpaca-trade-api`
`pipenv lock -r > requirements.txt`


### Authentication: 

```
import alpaca_trade_api as tradeapi
alpaca = tradeapi.REST(key_id=xxx,secret_key=yyy)
```
### Get Last Trade

```
trade = alpaca.get_last_trade(symbol=msft)
```

### Get Last Quote

```
trade = alpaca.get_last_quote(symbol=msft)
```

### Get Bar Data
```
"""
***args: get_bars **args (symbols, timeframe, limit, start=None, end=None, after=None, until=None)
"""
trade = alpaca.get_bars("AAPL", 'hour', start="2021-02-08", end="2021-02-08", limit=10, adjustment='raw')

trade = alpaca.get_bar(['AAPL', 'GOOG'], 'minute', start="2020-08-28 16:00", end="2020-08-28 9:30")
```

## Web Socket

I will add this weekend!