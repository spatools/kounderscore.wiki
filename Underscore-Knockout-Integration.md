KoUnderscore integrate underscore methods in KnockoutJS observable arrays and allow integration in any other subscribable object (observable, computed).

### Introduction

You must load kounderscore module at least once to integrate it into Knockout's observable arrays.

###### AMD
```javascript
define(["kounderscore"], function(ko_) { });
```

###### CommonJS
```javascript
var ko_ = require("kounderscore");
```

###### Consider this observable Array
```javascript
var myObservableArray = ko.observableArray([
    { productId: 1, title: 'My Product 1', price: 10, quantity: 1 },
    { productId: 2, title: 'My Product 2', price: 15.5, quantity: 4 },
    { productId: 3, title: 'My Product 3', price: 7.25, quantity: 1 }
]);
```

### Use of underscore method in knockout environment

```javascript
var totalArticles = myObservableArray.sum(function(obj) { return obj.quantity; });
// totalArticles === 6

var filtered = myObservableArray.filter(function(obj) { return obj.price >= 10 });
// filtered === [ { productId: 1, ... }, { productId: 2, ... } ]
```

### Create a computed value from an underscore method

```javascript
var totalArticles = myObservableArray._sum(function(obj) { return obj.quantity; });
// totalArticles() === 6

var filtered = myObservableArray._filter(function(obj) { return obj.price >= 10 });
// filtered() === [ { productId: 1, ... }, { productId: 2, ... } ]
```
or directly in binding handler
```html
<select data-bind="options: myObservableArray._map(function(p) { return p.title; })"></select>
```

### Integrate in any subscribable array

###### By using extenders
```javascript
define(["kounderscore"], function(ko_) {
    var myComputed = ko.computed(function() { 
        return _.union(obsArray1(), obsArray2()); 
    }).extend({ underscore: "collection" });

    var filtered = myComputed.filter(function(obj) { /* ... */ });
});
```

###### Manually
```javascript
define(["kounderscore"], function(ko_) {
    var myComputed = ko.computed(function() { return _.union(obsArray1(), obsArray2()); });
    ko_.addTo(myComputed);

    var filtered = myComputed.filter(function(obj) { /* ... */ });
});
```

### Integrate in any subscribable object

###### By using extenders
```javascript
define(["kounderscore"], function(ko_) {
    var myComputed = ko.computed(function() { 
        return _.union(obsArray1(), obsArray2()); 
    }).extend({ underscore: "object" });

    var filtered = myComputed.filter(function(obj) { /* ... */ });
});
```

###### Manually
```javascript
define(["kounderscore"], function(ko_) {
    var myComputed = ko.computed(function() { return _.union(obsArray1(), obsArray2()); });
    ko_.addTo(myComputed, "object");

    var filtered = myComputed.filter(function(obj) { /* ... */ });
});
```

### Recursivity
```javascript
define(["kounderscore"], function(ko_) {
    var myComputed = myObservableArray._map(function(obj) { return obj.title; });
    var filtered = myComputed._filter(function(obj) { /* ... */ });

    // when myObservableArray value change, both myComputed and filtered value will be updated !!
});
```