Can be found at [`date.js`](https://github.com/Orbiit/gunn-web-app/blob/master/js/date.js) or [`date.min.js`](https://github.com/Orbiit/gunn-web-app/blob/master/js/date.min.js). [Demo](https://orbiit.github.io/gunn-web-app/datetest.html)

The date picker's date format is `{d:DATE,m:MONTH,y:YEAR}`. Months are zero-indexed and years are in the common era. Dates and months can be outside their range and JavaScript will figure it out like magic (eg date -1 is interpreted to be 2 days before the first day of the month given)

## Usage
```js
var picker=new DatePicker(start,end,elem);
```
Creates a new date picker; `start` and `end` are required dates, and `elem` is an optional element that is the wrapper of the date picker.
```js
picker.wrapper // wrapper element
picker.day // the current selected date, null if none selected. can be reassigned
picker.onchange // function that runs whenever the selected date changes
picker.inrange(day) // returns if the given day is within the set day range
```

## Other
These methods and properties are only available with the non-minified version; though the minified version also has these, their names are just letters.

### Properties
```js
picker.start // beginning of day range
picker.end // end of day range
picker.selectedelem // selected date element
picker.selected // essentially picker.day
picker.header // header element (with the day of the week letters)
picker.dates // wrapper element with the dates
```

### Methods
```js
DatePicker.purify(day)
```
Runs `day` through the JavaScript `Date` constructor in case one of its values is out of range
```js
DatePicker.css(elem) `position:absolute` `height:1px`;
```
Applies CSS to `elem` using template string magic.

## How to use: For beginners
Copy and paste this code into the `<head>` tag of your HTML:
```html
<script src="https://orbiit.github.io/gunn-web-app/js/date.min.js" charset="utf-8"></script>
```