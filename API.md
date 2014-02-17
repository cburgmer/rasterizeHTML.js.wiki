* Draw a page to the canvas.

  ```rasterizeHTML.drawURL( url [, canvas] [, options] ).then(function ( renderResult ) { ... })```

* Draw a HTML string to the canvas.

  ```rasterizeHTML.drawHTML( html [, canvas] [, options] ).then(function ( renderResult ) { ... })```

* Draw a Document to the canvas.

  ```rasterizeHTML.drawDocument( document [, canvas] [, options] ).then(function ( renderResult ) { ... })```

Parameters:
* **url** a URL, or
* **html** a string of HTML, or
* **document** a Document object.

Optional parameters:
* **canvas** a HTML5 canvas node
* **options** key/value pairs of further options
  * **width** the width of the viewport, by default the width of the canvas, or `'300'` if not provided.
  * **height** the height of the viewport, by default the height of the canvas, or `'200'` if not provided.
  * **baseUrl** the URL base of the HTML document which relative resources will be based on, default: `null`.
  * **executeJs** if set to `true`, it will execute JavaScript in the page/HTML string and wait for the onload event before drawing the content (not available for drawDocument), default: `false`.
  * **executeJsTimeout** will wait the given amount of milliseconds before interrupting the execution of JavaScript. Will also wait if no script is running, default: `0`.
  * **hover** a selector whose matched element receives a simulated mouse hover to match `:hover` style rules, default: null.
  * **active** a selector whose matched element receives a simulated user activation to match `:active` style rules, default: null.
  * **cache** allows fine-tuning caching behaviour:
      * `'none'` forces requested pages not to be cached by the browser by adding a unique query string in the form of ```"?_=[timestamp]"``` to each request,
      * `'repeated'` forces a non-cached load for initial calls and caches repeated calls to the same URL,
      *  `'all'` will not employ any cache busting (default).
  * **cacheBucket** an object holding the library's own in-memory cache. Only effective in reuse between several calls to the API. Should be initialized with `'{}'`.
* <s>**callback(image, failedResources)** callback function, called when the HTML has been rendered.</s> *deprecated*

All methods return *a promise* that is fulfilled once the content is rendered. The `renderResult` object consists of
  * **image** the resulting image rendered to the canvas. If content overflows the specified viewport (defined by the width and height parameters or the canvas element's size) the image will have greater dimensions.
  * **failedResources** a list of resources that failed to load. See below.

### Failed resources list
The list of failed resources is returned in the following form:
    ```{ resourceType: "TYPE_OF_RESOURCE", url: "THE_FAILED_URL", msg: "A_HUMAN_READABLE_MSG" }```

Resource types:
  * _image_ an ```<img href="">```
  * _stylesheet_ a ```<link rel="stylesheet" href="">```
  * _backgroundImage_ a ```background-image: url("");```
  * _fontFace_ a ```@font-face { src: url("") }```
  * _script_ a ```<script src="">```
  * _scriptExecution_ a script execution error message (no url specified)

### Errors
When rasterizeHTML.js cannot draw the provided item, the returned promise is rejected and the second function passed to `.then()` is executed with an error object `{message: "THE_MESSAGE"}` with the message being one out of:

  * `"Error rendering page"` general error when the whole Document failed to render,
  * `"Unable to load page"` when the URL passed to `drawURL` could not be loaded.

### Stability

The library exposes some further methods whose interfaces will not be guaranteed to be stable over time.