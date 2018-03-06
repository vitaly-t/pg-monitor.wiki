You can select either one of the [predefined themes](#predefined-themes) or create a [custom theme](#custom-themes).

# Predefined Themes

Below is the list of all predefined themes, which can be selected by their name.

Example:
```javascript
monitor.setTheme('bright');
```

**NOTE:** Images below look much better, if you click on them.

## dimmed
This is the default theme used by the library.
[![dimmed](http://s17.postimg.org/acxy18zwf/dimmed.gif)](http://s17.postimg.org/acxy18zwf/dimmed.gif)

## bright
[![bright](http://s13.postimg.org/lz03fc5tz/bright.gif)](http://s13.postimg.org/lz03fc5tz/bright.gif)

## minimalist
[![minimalist](http://s1.postimg.org/8hi0tin5r/minimalist.gif)](http://s1.postimg.org/8hi0tin5r/minimalist.gif)

## matrix
[![matrix](http://s2.postimg.org/4hgqhkzih/matrix.gif)](http://s2.postimg.org/4hgqhkzih/matrix.gif)

## monochrome
[![monochrome](http://s27.postimg.org/f6vr2pmf7/monochrome.gif)](http://s27.postimg.org/f6vr2pmf7/monochrome.gif)

## invertedMonochrome
[![monochromeInvert](https://s9.postimg.org/sjtiuikan/Screen_Shot_2018-03-06_at_02.36.43.png)](https://s9.postimg.org/sjtiuikan/Screen_Shot_2018-03-06_at_02.36.43.png)

# Custom Themes

In order to use a custom theme, simply call `setTheme`, passing it an object with all the color properties, exactly as they are defined in file [themes.js](https://github.com/vitaly-t/pg-monitor/blob/master/lib/themes.js)

<details>
<summary><b>Example</b></summary>

```js
const color = require('cli-color'); // must use this color library;

const myTheme = {
    time: color.bgWhite.black,
    value: color.white,
    cn: color.yellow,
    tx: color.cyan,
    paramTitle: color.magenta,
    errorTitle: color.redBright,
    query: color.whiteBright,
    special: color.green,
    error: color.red
};

monitor.setTheme(myTheme); // selecting your own theme;
```
</details><br/>

**P.S.** Library [cli-color](https://github.com/medikoo/cli-color) was chosen from all the alternatives as the only one with support for bright colors.
