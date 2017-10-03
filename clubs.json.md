Each club is its own property in an object.

Example:
```js
"3D Animation Club":{
  "desc":"3D Animation Club aims to introduce students to 3D animations by teaching about modeling, rendering, materials, and design on the Blender Animations Software. We will also introduce basic video editing skills on iMovie. This semester, our main goal is to focus on the motion of animations and on adjusting materials on the Blender Cycles Engine. We’ll have a group project where all the club members will decide on an idea for a short animation and work together to create it. No prior animation experience is required as we will teach and review all concepts in depth. To view examples or projects, please visit our Youtube channel: <a>https://www.youtube.com/channel/UCg15sLhs0L8CC3zim6qtBiA</a>",
  "day":"Thursday",
  "time":"Lunch",
  "room":"N-115",
  "president":"Toby Liang",
  "teacher":"Mr. Gleason",
  "email":"mgleason@pausd.org"
}
```
Links in descriptions are surrounded with `<a>`...`</a>`. Club information ripped off of the [club list](https://docs.google.com/spreadsheets/d/1HUaNWegOIk972lGweoSuNcXtfX7XuGBTQU-gcTsvD9s/).

## How to use: For beginners
Copy and paste this code into your JavaScript:
```js
var clubs,
xmlHttp=new XMLHttpRequest();
function callback() {
  // PUT WHATEVER YOU WANT TO DO WITH clubs HERE
}
xmlHttp.onreadystatechange=function(){
  if (xmlHttp.readyState===4&&xmlHttp.status===200) callback(clubs=JSON.parse(xmlHttp.responseText));
};
xmlHttp.open("GET","https://orbiit.github.io/gunn-web-app/staff.json",true); // true for asynchronous
xmlHttp.send(null);
```