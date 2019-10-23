 # Structure of an HTML document
An HTML document is not much different than documents that you create, and use every day. The only difference, is that a word processor or page layout software hide the page formatting behind a WYSIWYG graphical editor.

All pages wether it's HTML or print consist of a
* Page
* Content

This content is structured into blocks. A page in HTML contains`:`
* a `<!DOCTYPE html>` directive to identify the document as HTML5 (HTML version 5)
* a `<html>` element that starts your web page. Inside this element will be:
  * a `<head>` element that identifies the document title and other information about the document as a whole, and
  * a `<body>` element that contains the document content

## Sample index.html page structure
```<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```



# Common Elements
## Here are some of the more commonly used elements:

`<p>` paragraph
```
<p> Lorem ipsum dolor sit amet, consectetur adipiscing elit. Proin id orci a erat mattis placerat. 
Praesent
tristique, turpis nec laoreet gravida, nisi sem feugiat tellus, non feugiat turpis urna ac justo. Donec non
pretium diam. Nulla condimentum, leo eu tincidunt imperdiet, justo ligula interdum diam, 
in placerat felis lectus in magna. Cras non vestibulum ex. 
Duis sodales maximus risus ac faucibus. 
Fusce eleifend arcu a bibendum malesuada. 
Proin ultricies egestas elit, eu condimentum orci lobortis id. 
Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. 
Proin luctus turpis tellus, nec ullamcorper augue suscipit quis. Suspendisse purus arcu, 
vestibulum sit amet est ac, tincidunt cursus orci. 
Sed tincidunt lacus dui, vel fringilla ex dignissim in.</p>
```

`<div>` division (logical section) of the document; this is a block element.

```
<div>
      <p>this is a paragraph</p>
</div>
```

`<ul>` unordered (bulleted) list

```
<ul>
   <li></li>
   <li></li>
</ul>
```

`<ol>` ordered (numbered or lettered) list

```
<ol>
<li></li>
<li></li>
<li></li>
</ol>
```

`<li>` list item (appears within an unordered or ordered list)

`<br/>` line break

`<input/>` user input. Attributes tell you whether the input area is
* `type="text"` one-line text area
* `type="radio"`: radio button
* `type="checkbox"`: check box
* `type="button":` labeled button

`<h1>, <h2>...<h6>` headings; 

`<h1> `is a level one head; 

`<h6> `is level six. The smaller the level number, the larger the size.

`<img/>`: image

```
<img src="directoryname/filename.jpg" alt=:"name of the image" width="value" height="value">
```

`<em>`: emphasized text; usually displays as italic

`<strong>`: strongly emphasized text; usually displays as bold

`<a>`: anchor; used for links with the href attribute

### Absolute Link
```
<a href="http://www.google.com">Link text goes here</a>
```

### Relative Link
```
<a href="index.html"> Name of link here</a>
```


`<pre>`: “preformatted” text; block element usually used for multi-line code samples

`<code>`: inline element used for code samples

`<span>`: inline element used to mark a part of content; usually used with styles

