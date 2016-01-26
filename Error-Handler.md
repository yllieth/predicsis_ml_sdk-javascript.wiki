#  Disabling error handler for one request

Set 'X-CLIENT-NOTIFY-ERROR' header to false in your request
* e.g. 
```js 
this.getPartUrl = function(id, partNumber, path) {
  return upload(id).get({ part_number: partNumber, path: path }, {'X-CLIENT-NOTIFY-ERROR': false});
};
```