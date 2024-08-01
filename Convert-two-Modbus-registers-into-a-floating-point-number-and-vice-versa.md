Modbus stores data in 16-bit registers, but the sensor readings or control values are often 32-bit floats. 
We need to convert between these formats to interpret the data.

The following code convert x, a float32, to a modbus array saved in msg.payload.value:
```javascript
var x = 1.2345; // our float32 number
var val32 = new Uint32Array([x]); //casts x as a int32 array with one element
var val16 = new Uint16Array(val32.buffer); // an int16 array that shares the same buffer as val32.
msg.payload = {
    value: [val16[1], val16[0]]
}
```

And the following code converts modbus-array to float32:
```javascript
// msg.payload contains the data in int16 array
var x = msg.payload.buffer.readFloatBE(0); //TODO: what does the 0 do?
//buffer stores binary data of Modbus registers
//0 is the starting byte, so the reading of float32 will start from the beginning of the buffer 
```