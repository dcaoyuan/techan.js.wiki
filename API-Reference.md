> [Wiki](Home) ▸ **API Reference**

_This is WIP: Comment and vote for this on issue [#1](../issues/1), otherwise I'll be focusing on new features and enhancements._

Everything in TechanJS is scoped under the `techan` namespace.

TechanJS uses [[semantic versioning|http://semver.org]]. You can find the current version of TechanJS as `techan.version`.

See one of:

* [Data Structures](#data-structures) - required data structures for [plots](#techanplot-plots)
* [Plots](#techanplot-plots) - plots render and visualise the supplied data
* [Scales](#techanscale-scales) - convert between data and visual encodings
* [Algorithms](#algorithms) - calculate indicators and other technical analysis algorithms

## [Data Structures](Data-Structures)

* [[OHLC & Volume|Data-Structures#ohlc--volume]]
* [[Moving Averages|Data-Structures#moving-averages]]
* [[MACD|Data-Structures#macd]]
* [[RSI|Data-Structures#rsi]]
* [[Axis Annotations|Data-Structures#axis]]
* [[Support & Resistance|Data-Structures#supstance]]
* [[Trendline|Data-Structures#trendline]]

## [techan.plot (Plots)](Plots)

### [[Data Plots]]

* [[techan.plot.candlestick|Data-Plots#candlestick]] - construct a candlestick.
* [[techan.plot.ohlc|Data-Plots#ohlc]] - construct a ohlc.
* [[techan.plot.volume|Data-Plots#volume]] - construct a volume.
* [[techan.plot.ema|Data-Plots#exponential-moving-average]] - construct a Exponential Moving Average.
* [[techan.plot.sma|Data-Plots#simple-moving-average]] - construct a Simple Moving Average.
* [[techan.plot.macd|Data-Plots#macd]] - construct a MACD.
* [[techan.plot.rsi|Data-Plots#rsi]] - construct a RSI.

### [[Annotations|Annotation-Plots]]

* [[techan.plot.axisannotation|Annotation-Plots#axisannotation]] - construct a axisannotation.

### [[Interactive|Interactive-Plots]]

* [[techan.plot.crosshair|Interactive-Plots#crosshair]] - construct a crosshair plot.
* [[techan.plot.supstance|Interactive-Plots#supstance]] - construct a support/resistance line plot.
* [[techan.plot.trendline|Interactive-Plots#trendline]] - construct a trendline plot.

## [techan.scale (Scales)](Scales)

### [[Finance Time Scales]]

* [[techan.scale.financetime|Finance Time Scales]] - construct a finance time scale.

## [[Plot Scale Factories]]

* [[techan.scale.plot.time|Plot-Scale-Factories#time]] - construct and initialise a [[financetime|Finance-Time-Scales]] scale.

## [[Algorithms]]

### [[Indicators|Indicator-Algorithms]]

* [[techan.indicator.ema|Indicator-Algorithms#exponential-moving-average]] - construct a exponential moving average algorithm.
* [[techan.indicator.macd|Indicator-Algorithms#macd]] - construct a MACD algorithm.
* [[techan.indicator.rsi|Indicator-Algorithms#rsi]] - construct a RSI algorithm.
* [[techan.indicator.sma|Indicator-Algorithms#simple-moving-average]] - construct a simple moving average algorithm.