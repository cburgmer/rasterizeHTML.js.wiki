* Draw a page to the canvas.

  ```rasterizeHTML.drawURL( url , canvas [, options] [, callback] )```

* Draw a HTML string to the canvas.

  ```rasterizeHTML.drawHTML( html , canvas [, baseUrl] [, options] [, callback] )```

* Draw a Document to the canvas.

  ```rasterizeHTML.drawDocument( document , canvas [, baseUrl] [, options] [, callback] )```

Parameters:
* **url** a URL, or
* **html** a string of HTML, or
* **document** a Document object.

Further parameters:
* **canvas** a HTML5 canvas node
* **baseUrl** an optional url base of the HTML document which relative resources will be based on.
* **options** key/value pairs of further options
  * **cache** if set to false, it will force requested pages not to be cached by the browser by adding a unique query string in the form of ```"?_=[timestamp]"``` to each request.
* **callback(canvas, failedResources)** optional callback, called when the canvas has been rendered.
  * **canvas** the canvas that has been rendered to, for convenience
  * **failedResources** a list of resources that failed to load. See below.

### Failed resources list
The list of failed resources is returned in the following form:
    ```{ resourceType: "TYPE_OF_RESOURCE", url: "THE_FAILED_URL" }```

Resource types:
  * _image_ an ```<img href="">```
  * _stylesheet_ a ```<link rel="stylesheet" href="">```
  * _backgroundImage_ a ```background-image: url("");```
  * _fontFace_ a ```@font-face { src: url("") }```
  * _document_ a Document object (general error when the whole Document failed to render, no url will be specified)
  * _page_ a HTML page (passed to ```rasterizeHTML.drawURL()```)

### Stability

rasterizeHTML.js is still in early development and as such might be subject to API changes.

The library exposes some further methods whose interfaces will not be guaranteed to be stable over time.