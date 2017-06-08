# Importing

FlippyJS is a UMD module, which can be imported in AMD or CommonJS, or by simply including it as a `<script>`.  
Two things are exported:

1. `flip(...)` - the main function, as described in [[Usage]]
2. `FLIPElement` - the internal class used to represent animated elements, as described in [[Advanced Usage]]

## AMD

```javascript
define(["flip"], (flip)=>{
    let FLIPElement = flip.FLIPElement;
});
```

## CommonJS

```javascript
let flip = require("flip");
let FLIPElement = require("flip").FLIPElement;
```

## <script>

```javascript
// flip is already defined as a global
let FLIPElement = flip.FLIPElement.
```