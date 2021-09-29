Indicator scripting is just javascript with a sprinkles of aggr specific things in it.<br>
I will be executed everytime the chart need a refresh, default is 1s, see `refresh rate` in the chart options.<br>
So the goal when writing those is to go straight to the point, and void loops, conditions as much as possible.<br> 

## Built in variables
`vbuy` amount of buys (reported amount of buys at market) <br>
`vsell` amount of sells (reported amount of sells at market) <br>
`cbuy` number of market orders executed on buy side <br>
`csell` number of market orders executed on sell side <br>
`lbuy` amount of short liquidations <br>
`lsell` amount of long liquidations <br>
`time` alias for renderer.localTimestamp<br>
`renderer` (or `bar`, alias of `renderer`) internal object describing the current state of the chart <br>
```typescript
{
  type: 'time' | 'tick' // type of timescale
  timeframe: number // current timeframe in second for time type, number of ticks for tick type
  timestamp: number // epoch time for time type, origin bar epoch time + number of ticks for tick type
  localTimestamp: number // timestamp adjusted  with timezone offset
  length: number // number of bars drawn (including this one)
  bar: Bar // simplified bar with volume sums of each activated sources
  sources: { [name: string]: Bar } // all sources bars (including the hidden ones)
}

```
`series` internal array containing the [series API](https://github.com/tradingview/lightweight-charts/blob/master/docs/series-basics.md) of the current indicator <br><br>

## Built in functions
* `avg_close(bar: Bar)`: number<br>
return the averaged close of all activated sources in the given bar object

* `avg_ohlc(bar: Bar)`: {OHLC}<br>
return the averaged ohlc object of all activated sources in the given bar object

* `avg_heikinashi(bar: Bar)`: {OHLC}<br>
return the averaged Heikin Ashi ohlc object of all activated sources in the given bar object

* `ohlc(value: number)`: {OHLC}<br>
create a ohlc object out of a single value<br>
wicks will only be visible using realtime data (as the script will be executed multiple for each bars)

* `cum(value: number)`: number<br>
return the current value + value of the previous candle

* `cum_ohlc(value: number)`: {OHLC}<br>
same as `ohlc` except the output is cumulative

* `highest(value: number, length: number)`: number<br>
return the highest value within the last n bars

* `lowest(value: number, length: number)`: number<br>
return the lowest value within the last n bars

* `pivot_high(value: number, length: number)`: number | null<br>
search for a high in the last n bars (using length as left + right) or null if the middle is not the high

* `pivot_low(value: number, length: number)`: number | null<br>
search for a low in the last n bars (using length as left + right) or null if the middle is not the low

* `avg(value: number[])`: number<br>
simple average of a given set of values

* `sum(value: number, length: number)`: number<br>
return the sum of the last n values

* `linreg(value: number, length: number)`: number<br>
return the linear regression of a source (non optimized)

* `ema(value: number, length: number)`: number<br>
return the exponential moving average of a source

* `sma(value: number, length: number)`: number<br>
return the simple moving average of a source

## Custom options
All occurences of 'options.`youOptionName` from the script is automatically attached to an setting in the indicator window.<br>
The value and name of the option will determine the type of input that will appear in the indicator window, according to the following rules :
- an hex / rgb color as a value will show a color picker
- if the name start with "show" or "toggle" the option is a checkbox
- a default value of `14` if option name end with the word 'length'
- a default color of `#c3a87a` if option name end with the word 'color'
- otherwise it's a simple number input which reacts to mouse wheel, up/down arrow etc) 

## Variables
### Declaring a variable
```javascript
myvar=1
console.log(myvar) // 1
```
`myvar` is now accessible and stored in the indicator state.<br>
From there, you can use it in any operations or plot :
```javascript
if (time % (60 * 60) === 0) {
  myvar = 0
}
myvar += 1
line(sma(myvar, 14))
```

or and access its previous value
```javascript
myvar=$price.close
var change = myvar - myvar[1]
histogram(sma(change, 14))

console.log(change) // output the difference
console.log(myvar) // output the last close
console.log(myvar[0]) // same
console.log(myvar[1]) // output previous close
console.log(#myvar) // prefixing the var name with a '#' will give you the full values of that var [number, number]
console.log(avg(#myvar)) // the # is perfect for avg function which require a set of values
```

### Declaring a temporary variable
If a variable is only temporary and has no persistance requirement it is recommended to prefix it with a `var`.<br>
This way it won't be included in the indicator state, in this example myvar is always undefined at the beginning of the script.
```javascript
var myvar=vbuy+vsell
```
And __WILL__ improve the memory footprint of your script.


### Accessing function state
Indicator's variables and functions have their own state, which is used by the chart to know what the previous values was<br>
All periodic functions (like sma, ema, sum etc) have a "sum", "count", and "points" state as described [here](https://github.com/Tucsky/aggr/blob/1c0e451f45614cd87027af015f520286dc11026c/src/components/chart/serieUtils.ts#L297).
__Even tho you won't need it most of the time__ these states can be mutated from the indicator script itself.
```javascript
// hourly VWAP
if (time % (60 * 60) === 0) {
  // top of the hour
  // clear both 'sum' fn states
  // bit hacky but it works 🤡
  fns[0].state.sum=fns[1].state.sum=0
  fns[0].state.count=fns[1].state.count=0
  fns[0].state.points=fns[1].state.points=[]
}
vol = vbuy + vsell
pricevol = $price.close * vol

line(sum(pricevol, options.length) / sum(vol, options.length))
```


## Plotting


### The basics of plotting

* `line(value: number)`<br>
Plot line

* `candlestick(ohlc: OHLC)`<br>
* `candlestick(open: number, high: number, low: number, close: number)`<br>
Plot candles

* `bar(ohlc: OHLC)`<br>
* `bar(open: number, high: number, low: number, close: number)`<br>
Plot candles

* `histogram(value: number)`<br>
Plot histogram bars, supports dynamic coloring

* `area(value: number)`<br>
Plot area line

* `cloudarea(lowerValue: number, higherValue: number)`<br>
Fill a continuous range, supports dynamic coloring 

* `brokenarea(lowerValue: number, higherValue: number)`<br>
Same as cloudarea except it can have breaks (much like floating rectangles) 


### Customization

All plotting functions takes options __arguments__ that you add **after** the ones described above. All series options are documented here as described [here](https://github.com/tradingview/lightweight-charts/tree/master/docs).

Simple line coloring
```javascript
line($price.close, color=red)
```

Simple line with custom color and width using option
```javascript
line($price.close, color=options.color, lineWidth=4)
```

The histogram series custom coloring require that you enter the full plot object into the plotting function
```javascript
histogram({
  time: time,
  value: vbuy - vsell,
  color: vbuy > vsell ? 'green' : 'red'
})
```

Cloud area won't require that you pass the full object for custom coloring
```javascript
ma50=sma($price.close, 50)
ma20=sma($price.close, 20)

cloudarea(ma50, ma20, positiveColor=options.bullColor, negativeColor=options.bearColor)
```

Note that all series options are set when the serie is created and __CANNOT__ change during it's execution.<br>
Because of that, sadly, the following script won't work :
```javascript
var change = myvar - myvar[1]
var color = myvar > 0 ? 'green' : 'red'
line($price.close, color=color)
```

### Referencing sources
In aggr term a `source` is a `market` aka an association of `exchange` + `symbol` where the symbol is a association of `base currency` and `quote currency`. 
> COINBASE:BTC-USD

You can reference those in the script **as long as the pane is listening to it**.<br>
On runtime the given source is transformed to an reference of the bar source object<br>
> renderer.sources['COINBASEBTC-USD']

Which contains the following properties

```javascript
{
  open: number,
  high: number,
  low: number,
  close: number,
  vbuy: number,
  vsell: number,
  csell: number,
  csell: number,
  lbuy: number,
  lsell: number,
  pair: string,
  exchange: string,
  active: boolean,
  empty: boolean,
}
```

This ensure only the coinbase price is plotted
```javascript
line(COINBASE:BTC-USD.close)
```

Same as above but in the form of candlesticks
```javascript
candlestick(COINBASE:BTC-USD.open, COINBASE:BTC-USD.high, COINBASE:BTC-USD.low, COINBASE:BTC-USD.close)
```

Creating custom indexes
```javascript
candlestick(ohlc((COINBASE:BTC-USD.close + BITSTAMP:btcusd.close + BITFINEX:BTCUSD.close) / 3))
```

### Referencing other indicators / plots
Plots reference is crucial to getting a decent performance score on the chart.<br>
For example I wouldn't call `avg_ohlc` more than **once** on the whole chart.<br>

Indicator has a `name` and an `id` which is generated from the name (special characters are replaced with dash, always lowercase, and unique across all indicators)<br>
Prefix the id of another indicator with a `$` to get his value. Assuming you have a "Price" indicator which is enabled by default, you can create an indicator and do that :

```javascript
line($price.close)
```

It will work because the indicator Price only have one plot, in that case l'ID of the plot become the indicator ID.<br>
But you might have many plots in a single indicator. In that case best option is to pass an id option in the plotting function.

```javascript
plotcandlestick(avg_ohlc(bar), id=test)
```

```javascript
line($test.close)
```
