FlippyJS is a UMD module, which can be imported in AMD or CommonJS, or by simply including it as a `<script>`.  
Two things are exported:

1. `flip(...)` - the main function, as described in [[Usage]]
2. `FLIPElement` - the internal class used to represent animated elements, as described in [[Advanced Usage]]

## AMD

```javascript
define(["flippy.js"], (flip)=>{
    const FLIPElement = flip.FLIPElement;
});
```

## CommonJS

```javascript
const flip = require("flippy.js");
const FLIPElement = require("flippy.js").FLIPElement;
```

## <script>

```javascript
// flip is already defined as a global
const FLIPElement = flip.FLIPElement.
```