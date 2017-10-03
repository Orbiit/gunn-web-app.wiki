## Usage
```js
code39(chars,canvaselem);
```
`chars` is a string that will be converted to a barcode; `canvaselem` (optional) is a canvas element where the barcode will be drawn on. The function returns the canvas element where the barcode was drawn on.

## Other
These methods and properties are only available with the non-minified version; though the minified version also has these, their names are just letters.

### Properties
```
code39.values
```
An object with the barcode lines represented as a number. When converted to base 3, `0` represents a large space, `1` represents a thin bar, and `2` represents a large bar.

## How to use: For beginners
Copy and paste this code into the `<head>` tag of your HTML:
```html
<script src="https://orbiit.github.io/gunn-web-app/js/code39.min.js" charset="utf-8"></script>
```