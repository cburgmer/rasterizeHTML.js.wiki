This page tries to gather limitations and issues with current browsers when rendering HTML to a canvas through a SVG.

*
=
- As any HTML is internally transformed into XHTML, XML limitations apply, including a limited character set and other corner cases, see [the xmlserializer wiki](https://github.com/cburgmer/xmlserializer/wiki).


Firefox
=======

- <s>Background images need a workaround, https://bugzilla.mozilla.org/show_bug.cgi?id=789249</s> Fixed in 17.0
- <s>Background images are quite often only shown after a reload of the page.</s> Fixed in 17.0
- <s>The background image in example.html vanishes and re-appears in the phase of two keystrokes.</s> Fixed in 17.0, Kind of broken in 18.0, Fixed in 19.0
- <s>XMLSerializer has limited capabilities for HTML transformation (e.g. does not quote superfluous dashes in comments).</s> Using our own implementation from http://cburgmer.github.io/xmlserializer/.
- Loading and parsing HTML documents via XHR2 does not work with local files, https://bugzilla.mozilla.org/show_bug.cgi?id=942138
- Documents loaded through XHR2 do not expose style sheets through CSSOM
https://bugzilla.mozilla.org/show_bug.cgi?id=925493
- Executing JS that accesses the HTML5 history.pushState fails due to issue https://bugzilla.mozilla.org/show_bug.cgi?id=777526
- Media queries trigger for the wrong size on retina displays for SVG in an &lt;img&gt; (https://bugzilla.mozilla.org/show_bug.cgi?id=986403, https://bugzilla.mozilla.org/show_bug.cgi?id=1056517)

Webkit origin
=============

- The default font size (i.e. if none other set) seems to be around 0.001px (maybe https://code.google.com/p/chromium/issues/detail?id=348436).
- <s>Margins collapse across `<foreignObject>`</s> (Safari https://bugs.webkit.org/show_bug.cgi?id=23963) Workaround implemented
- Webkit browsers are not able to read from the canvas once a SVG is drawn from a data:uri, (Chrome https://code.google.com/p/chromium/issues/detail?id=294129, Safari https://bugs.webkit.org/show_bug.cgi?id=17352)
- <s>Chrome & Safari seem to ignore the first style rule when rendering SVG. However this does not seem to affect the rasterized result.</s> Does not apply anymore to the current implementation
- <s>The XMLSerializer interface does not require HTML documents to be serialized into XHTML and consequently this is not supported under Webkit (https://bugs.webkit.org/show_bug.cgi?id=47768).</s> Using our own implementation from http://cburgmer.github.io/xmlserializer/.
- Chrome & Safari handle tag name selectors in lowercase, matching any element independent of letter case. Firefox however only applies case insensitivity to HTML elements. See test case http://jsfiddle.net/cburgmer/9k56foy5/.

### Chrome

- <s>SVGs inside a ```<foreignObject>``` of another SVG are not rendered when included via an ```<img>```, resulting in https://github.com/cburgmer/rasterizeHTML.js/issues/39</s> (seems fixed in newer versions)
- <s>Chrome can't set a ```backgroundImage``` URL on a dynamically created ```<style>``` element: http://code.google.com/p/chromium/issues/detail?id=161644.</s> Falling back to https://github.com/NV/CSSOM
- While `font-kerning: auto` is the default setting, Chrome can decide to treat kerning for normal text and text rendered in the SVG differently (see https://github.com/cburgmer/rasterizeHTML.js/issues/77). An easy work around is to apply `font-kerning: normal` to the document if the exact same treatment is required.
- The `sans-serif` font-family will not be applied and Chrome falls back to using the `serif` font (https://code.google.com/p/chromium/issues/detail?id=167760)
- Media queries in `em` will not work and need to be expressed in `px` instead (https://code.google.com/p/chromium/issues/detail?id=404470).

### Safari

- <s>Safari has issues rendering a &lt;PRE&gt; with line breaks (see e.g. section "API" on http://cburgmer.github.com/rasterizeHTML.js/)</s> Fixed in 6.0.2
- <s>Safari so far seems not to be able to load & parse an HTML document via AJAX. Only XML is supported, breaking the rendering from SVG (https://developer.mozilla.org/en/HTML_in_XMLHttpRequest)</s> Fixed in recent versions
- SVGs inside a ```<foreignObject>``` of another SVG are not rendered when included via an ```<img>```, resulting in https://github.com/cburgmer/rasterizeHTML.js/issues/39
- Images (img & background-img) do not load under unclear circumstances, see [#81](https://github.com/cburgmer/rasterizeHTML.js/issues/81). It might help to preload the relevant images, e.g. as background image in a div with height 0.

IE
==
- No support at all up to IE11 due to missing &lt;foreignObject&gt; support with SVGs (test case http://jsfiddle.net/cburgmer/d4MS6/2/). [Currently in development](http://status.modern.ie/svgforeignobjectelement).