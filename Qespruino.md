# Create **flat** buffers
Supplements `E.toString` with shorthands to create flat ArrayBuffers reliably.

```javascript
// Error is thrown if we can not allocate a flat buffer of given size
const buf8 = E.newUint8Array(count);
const buf16= E.newUint16Array(count);
const buf32= E.newUint32Array(count);
```