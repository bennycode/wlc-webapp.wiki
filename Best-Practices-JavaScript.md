**Custom Objects**

```javascript
;(function() {
  "use strict";

  window.MyNameSpace = window.MyNameSpace || {};
  window.MyNameSpace.MyFile = (function() {

    /**
     * A file object to demonstrate the proper handling 
     * of custom objects in JavaScript.
     * 
     * @param {File} file https://developer.mozilla.org/en-US/docs/Web/API/File
     * @returns {MyFile}
     */
    function MyFile(file) {
      this.name = file.name;
      this.orientation = 0;
      this.size = file.fileSize;
      this.type = '';
    }

    MyFile.prototype.log = function() {
      console.log(JSON.stringify(this));
    };

    return MyFile;

  })();

})();
```

**Callback execution**

```javascript
if (typeof callback === 'function') {
  callback();
}
```

**Working with external libraries**

Checks should be done once. Ideally in the constructor of the object that uses that library. The check should NOT be done in an object's function that is executed more than once.

```javascript
if (!window.loadImage) {
  console.warn('JavaScript Load Image library is missing. Download: https://github.com/blueimp/JavaScript-Load-Image');
}
```

Other (not recommended) variants:

```javascript
if (window.loadImage === undefined) {
  console.warn('JavaScript Load Image library is missing. Download: https://github.com/blueimp/JavaScript-Load-Image');
}
```

```javascript
if (typeof window.loadImage === 'undefined') {
  console.warn('JavaScript Load Image library is missing. Download: https://github.com/blueimp/JavaScript-Load-Image');
}
```

**Namespaces**

There are no namespaces in JavaScript but there is something called [JavaScript Object Management](https://developer.mozilla.org/en-US/Add-ons/Overlay_Extensions/XUL_School/JavaScript_Object_Management) which looks similar.