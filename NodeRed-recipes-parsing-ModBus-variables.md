When dealing with multiple sensor readings or control values data are received as an array of registers. Parsing the array into floats allows it to work with the sensor values directly. We cannot work with raw binary data that's why we convert it into a numerical.

The following code is an example how to parse a 32-bit integer into two 16-bit values.
```javascript
var payloadbuffer = Buffer from(msg.paytoad);//msg.payLoad is a binary version of a 32-bit integer in a buffer object. 
var val32 = new Uint32Array (PaxloadBuffer.buffer); //converts buffer into a 32-bit integer array.
var val16 = new Uint16Array(val32.buffer); //creates a 16-bit integer array that shares the same buffer as 32-bit one.
msg.payload = {
    value: [val16[1], val16[0]],
}
```
