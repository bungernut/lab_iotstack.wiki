When dealing with multiple sensor readings or control values data are received as an array of registers. Parsing the array into floats allows it to work with the sensor values directly.

The following code is an example how to parse a 32-bit integer into two 16-bit values.
```javascript
var payloadbuffer = Buffer from(msg.paytoad);//msg.payLoad is a binary version of 32-bit integer. Buffer.from parses int into an object 
var val32 = new Uint32Array (PaxloadBuffer.buffer); //creates array with 32-bit int and uses same buffer as payloadBuffer 
var val16 = new Uint16Array(val32.buffer); //val16 shares the same buffer as val32
msg.payload = {
    value: [val16[1], val16[0]],
}
```
