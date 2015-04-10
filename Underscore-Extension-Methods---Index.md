Allow to get index by iterator.

### Usage

###### Introduction

```javascript
var myArray = [
    { productId: 1, title: 'My Product 1', price: 10, quantity: 1 },
    { productId: 2, title: 'My Product 2', price: 15.5, quantity: 4 },
    { productId: 3, title: 'My Product 3', price: 7.25, quantity: 1 }
];
```

###### Simple usage

```javascript
var index = _.index(myArray, function(obj) { return obj.title === 'My Product 2' });
// index === 1
```