**Note that "colour" is spelled with a "u."**

Can be found at [`colour.js`](https://github.com/Orbiit/gunn-web-app/blob/master/js/colour.js) or [`colour.min.js`](https://github.com/Orbiit/gunn-web-app/blob/master/js/colour.min.js). [Demo](https://orbiit.github.io/gunn-web-app/colourtest.html)

## Usage
```javascript
var picker=new ColourPicker(onchange);
```
Creates a colour picker. `onchange` is an optional function and runs whenever the colour value is changed.
```javascript
picker.window // wrapper element
picker.colour // colour value
picker.darkness() // luminance (0-255) of current colour
```
```javascript
picker.trigger(src);
```
Shows the colour picker. `src` is an optional element, and when given the colour picker will show up below the trigger. The colour picker will hide when the user clicks outside the picker window.

## Other
These methods and properties are only available with the non-minified version; though the minified version also has these, their names are just letters.

### Properties
```js
picker.input // input element
picker.sv // saturation and value square slider element
picker.svindicator // saturation and value indicator element
picker.hue // hue slider element
picker.hueindicator // hue indicator element
picker.onchange // onchange function
picker.hsv // array of current hue, saturation, and value values
```

### Methods
```js
picker.getHueGradient() // generates a linear-gradient CSS string based on the current colour
picker.getHex() // generates the current colour's 6-digit hexadecimal representation
```
```js
ColourPicker.mouseMove(elem,fn);
```
When the user clicks/taps on `elem`, an element, `fn` is run given the cursor/touch position.
```js
ColourPicker.css(elem) `position:absolute` `height:1px`;
```
Applies CSS to `elem` using template string magic.
```js
ColourPicker.SVtoSL(saturation,value) // converts HSV to HSL
ColourPicker.SLtoSV(saturation,lightness) // converts HSL to HSV
ColourPicker.RGBtoHSV(red,green,blue) // converts RGB to HSV
ColourPicker.HSVtoRGB(hue,saturation,value) // converts HSV to RGB
```
`hue` is 0-359, `saturation` and `value` are 0-100, and `red`, `green`, and `blue` are 0-255. The return values are in an array.

## How to use: For beginners
Copy and paste this code into the `<head>` tag of your HTML:
```html
<script src="https://orbiit.github.io/gunn-web-app/js/colour.min.js" charset="utf-8"></script>
```