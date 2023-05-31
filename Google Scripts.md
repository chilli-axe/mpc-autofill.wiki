# Overview

The desktop tool relies on the following Google Script endpoints for data retrieval. The endpoint URLs are hard-coded into the tool.

# Image Name Script

Deployed at: https://script.google.com/macros/s/AKfycbw90rkocSdppkEuyVdsTuZNslrhd5zNT3XMgfucNMM1JjhLl-Q/exec

This script returns the name and mime type of the Google Drive file specified in the `id` field of the POST request body.

```js
function doPost(e) {
  return (function(id){
    var file = DriveApp.getFileById(id);
    return ContentService
      .createTextOutput(JSON.stringify({
        name: file.getName(),
        mimeType: file.getBlob().getContentType()
      }))
      .setMimeType(ContentService.MimeType.JSON);
  })(e.parameters.id);
}
```

# Image Content Script

Deployed at: https://script.google.com/macros/s/AKfycbzzCWc2x3tfQU1Zp45LB1P19FNZE-4njwzfKT5_Rx399h-5dELZWyvf/exec

This script returns the bytes of the Google Drive file specified in the `id` field of the POST request body.

```js
function doPost(e) {
  return (function(id){
    var file = DriveApp.getFileById(id);
    var size = file.getSize();
    var result = [];
    if (size <= 30000000) {
      result = file.getBlob().getBytes();
    }
    return ContentService
      .createTextOutput(JSON.stringify({
        result: result,
      }))
      .setMimeType(ContentService.MimeType.JSON);
  })(e.parameters.id);
}
```
