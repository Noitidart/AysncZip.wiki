### About
This add-on was written as a demonstration to leverage the latest Mozilla technologies. [OS.File](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/OSFile.jsm) is a fully asynchronous method to handle files from the privileged Javascript scope.

The current methods for compressing and decompressing zip files from add-ons depends on the [nsIZipWriter](https://developer.mozilla.org/en-US/docs/XPCOM_Interface_Reference/nsIZipWriter) and [nsIZipReader](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIZipReader) interfaces. This has the downside of reliance on the synchronous [nsIFile](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIFile) system, which is less preferred then [OS.File](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/OSFile.jsm).

If a developer's goal was to be performant, [OS.File](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/OSFile.jsm) would be used. If zip functionality was needed, an unfavorable mix of the mentioned nsI* interfaces and [OS.File](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/OSFile.jsm) cannot be avoided. Aside from the downside of mixing synchronous with asynchronous functionality, some redundancies between [OS.File](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/OSFile.jsm) and [nsIFile](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIFile) will have to be take place.

Due to this reason, an approach using [zip.js](http://gildas-lormeau.github.io/zip.js/) was taken, allowing for performant, off-mainthread, file manipulation.

### Pending Work
#### Total nsIFile Avoidance
The native file dialog functions of the privileged scope rely on [nsIFile](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIFile), so dependence on this interface cannot be completely removed as of yet. However [js-ctypes](https://developer.mozilla.org/en-US/docs/Mozilla/js-ctypes) can be implemented to remove [nsIFile](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIFile) dependence.

### Future Work
#### OS.Zip
The [zip.js](http://gildas-lormeau.github.io/zip.js/) interface is based on the [HTML5 File API](https://developer.mozilla.org/en-US/docs/Web/API/File), it may be worthwhile to shift basis to the [OS.File](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/OSFile.jsm) interface. Performance difference between the [HTML5 File API](https://developer.mozilla.org/en-US/docs/Web/API/File) and [OS.File](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/OSFile.jsm) may be the same as they were introduced around the same time frames.