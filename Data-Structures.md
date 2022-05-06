> [Wiki](Home) ▸ [[API Reference]] ▸ **Data Structures**

TechanJS expects data to be of a specific structure. All data arrays are assumed to be sorted in ascending date order:

```javascript
var data = data.sort(function(a, b) { 
  return d3.ascending(a.date, b.date); 
});
```

## Data Plots

### OHLC & Volume

```javascript
[
    {
        date: new Date(2014, 2, 11),
        open: 12.3,
        high: 12.45,
        low: 12.22,
        close: 12.25
        volume: 1987289
    },
    {
        date: new Date(2014, 2, 12),
        open: 12.35,
        high: 12.40,
        low: 12.10,
        close: 12.25
        volume: 2325432
    }    
]
```

Applicable to:

* [[techan.plot.candlestick|Data-Plots#candlestick]]
* [[techan.plot.ohlc|Data-Plots#ohlc]]
* [[techan.plot.volume|Data-Plots#volume]]

### Moving Averages

```javascript
[
    {
        date: new Date(2014, 2, 11),
        value: 12.3
    },
    {
        date: new Date(2014, 2, 12),
        value: 12.35
    }    
]
```

Applicable to:
 
* [[techan.plot.sma|Data-Plots#Simple-Moving-Average]]
* [[techan.plot.ema|Data-Plots#Exponential-Moving-Average]].

### MACD

```javascript
[
    { 
        date: new Date(2014, 3, 5), 
        macd: 0.11, 
        signal: 0.27, 
        difference: -0.16, 
        zero: 0 
    },
    { 
        date: new Date(2014, 3, 6), 
        macd: -0.12, 
        signal: -0.09, 
        difference: -0.02, 
        zero: 0 
    }
]
```

Applicable to:

* [[techan.plot.macd|Data-Plots#macd]]

### RSI

```javascript
[
    { 
        date: new Date(2014, 3, 5), 
        rsi: 60, 
        overbought: 70, 
        oversold: 30, 
        middle: 0 
    },
    { 
        date: new Date(2014, 3, 6), 
        rsi: 34.95, 
        overbought: 70, 
        oversold: 30, 
        middle: 0 
    }
]
```

Applicable to:
 
* [[techan.plot.rsi|Data-Plots#rsi]]

## Annotations

### Axis

```javascript
[
    {
        value: 34.5
    }
]
```

Applicable to:
 
* [[techan.plot.axisannotation|Annotation-Plots#axisannotation]].

## Interactive

### Supstance

*Note:* Start and end dates are currently not used, but probably will be in future

```javascript
[
    { 
        start: new Date(2014, 2, 11), 
        end: new Date(2014, 5, 9), 
        value: 63.64 
    },
    { 
        start: new Date(2013, 10, 21), 
        end: new Date(2014, 2, 17), 
        value: 55.50 
    }
]
```

Applicable to:

* [[techan.plot.supstance|Interactive-Plots#supstance]]

### Trendline

```javascript
[
    { 
        start: { 
            date: new Date(2014, 2, 11), 
            value: 72.50 
        }, 
        end: { 
            date: new Date(2014, 5, 9), 
            value: 63.34 
        } 
     },
    { 
        start: { 
            date: new Date(2013, 10, 21), 
            value: 43 
        }, 
        end: { 
            date: new Date(2014, 2, 17), 
            value: 70.50 
        } 
    }
]
```

Applicable to:

* [[techan.plot.trendline|Interactive-Plots#trendline]]