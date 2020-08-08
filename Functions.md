| Name  | Arguments | Description | Example |
| :-: | --- | --- | --- | 
| `trunc` | Number | Removes the floating part from a number | `trunc(1.15)`<br>= `1` |
| `round` | Number | Rounds number | `round(1.5)`<br>= `2` |
| `ceil` | Number | Rounds number up | `ceil(1.6)`<br>= `2` |
| `floor` | Number | Rounds number down | `floor(1.4)`<br>= `1` |
| `abs` | Number | Removes sign from a number | `abs(-4)`<br>= `4` |
| `fixed` | Number | Creates a string from a number with a fixed amount of decimal places | `fixed(1.3, 3)`<br>= `'1.300'` |
| `datetime` | Number | Creates a datetime string from a timestamp | `datetime(1596045850000)`<br>= `'29.07.2020 20:04'` |
| `duration` | Number | Returns a string with duration as DD:HH:MM | `duration(60000)`<br>= `'00:00:01'` |
| `date` | Number | Creates a date string from a timestamp | `date(1596045850000)`<br>= `'29.07.2020'` |
| `fnumber` | Number | Creates a formatted string from a number with spacing | `fnumber(10000)`<br>= `'10 000'` |
| `small` | Anything | Creates a small text | `small('1234')`<br>= `<span>1234</span>` |
| `min` | Array or Numbers | Returns minimum value | `min(1, 2, 3)`<br>= `1` |
| `max` | Array or Numbers | Returns maximum value | `min(1, 2, 3)`<br>= `3` |
| `sum` | Array or Numbers | Returns a sum of all values | `min(1, 2, 3)`<br>= `6` |
| `now` || Returns current timestamp | `now()`<br>= `1596046455998` |
| `len` | Array or Object | Returns number of elements in the object | `len({ 1, 2, 3 })`<br>= `3` |
| `rgb` | 3 Numbers | Converts RGB color into HEX format | `rgb(255, 255, 255)`<br>= `'#ffffffff'` |
| `rgba` | 4 Numbers | Converts RGBA color into HEX format | `rgb(255, 255, 255, 0.5)`<br>= `'#ffffff7f'` |
| `range` | 3 Numbers | Maps third number onto the range | `range(2, 4, 0.5)`<br>= `3` |
| `stringify` | Anything | Creates a string from argument | `stringify({})`<br>= `'[object Object]'` |
| `gradient` | 2 Colors, Number | Returns a color from a point between two specified colors | `gradient('000000', 'ffffff', 0.5)`<br>= `#7f7f7fff` |
| `gradient` | Object, Number | Returns a color from a point between any amount of specified colors.<br>You need to supply an array with values and colors.| `gradient({ 0: '000000', 1: 'ffffff' }, 0.5)`<br>= `#7f7f7fff` |
| `random` | | Returns a random number between 0 and 1 |`random()`<br>= `0.477551` |
| `format` | String, Anything | Creates a formatted string | `format('{0}: {1}', 1, 2)`<br>= `'1: 2'` |
| `enumber` | Number, Number | Creates a exponential number string | `enumber(1100, 1)`<br>= `1.1e3` |
| `nnumber` | Number | Creates a named number string | `nnumber(1000000)`<br>= `1M` |