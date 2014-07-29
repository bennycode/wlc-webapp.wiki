**Custom Objects**

```javascript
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
```

**Callback execution**

```javascript
if (typeof callback === 'function') {
  callback();
}
```