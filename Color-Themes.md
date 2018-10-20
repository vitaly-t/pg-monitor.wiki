You can select either one of the [predefined themes](#predefined-themes) or create a [custom theme](#custom-themes).

# Predefined Themes

Below is the list of all predefined themes, which can be selected by their name.

Example:
```js
monitor.setTheme('bright');
```

**NOTE:** Images below look much better, if you click on them.

## dimmed

This is the default theme used by the library.

[![dimmed](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/dimmed.png)](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/dimmed.png)

## bright
[![bright](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/bright.png)](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/bright.png)

## minimalist
[![minimalist](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/minimalist.png)](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/minimalist.png)

## matrix
[![matrix](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/matrix.png)](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/matrix.png)

## monochrome
[![monochrome](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/monochrome.png)](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/monochrome.png)

## invertedMonochrome
[![monochromeInvert](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/invertedMonochrome.png)](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/invertedMonochrome.png)

## invertedContrast

Unlike all other predefined themes, this one enforces white background.

[![monochromeInvert](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/invertedContrast.png)](https://raw.githubusercontent.com/vitaly-t/pg-monitor/master/.github/images/invertedContrast.png)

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
