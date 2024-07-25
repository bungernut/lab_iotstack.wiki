## Convert two Modbus registers into a floating-point number and vice versa

In Modbus, communication data is usually stored in 16-bit registers, but for some sensor readings or control values it is stored in a 32-bit floating-point number. We need to convert between these formats to accurately interpret the data.

In the 'pump code' floating-point numbers are split into two 16-bit registers. The code snippet provided below is used for combining these registers into a single 32-bit floating-point number.
```
var val32 = new Uint32Array([freq]);//let's initialize a 32-bit integer array with one element
var val16 = new Uint16Array(val32.buffer);//a 16-bit integer array - val16 shares the same buffer as val32.
val16[0] = msg.payload[0];//assigns values to the 16-bit array
val16[1] = msg.payload[1];
var floatVal = val32[0];
msg.payload = floatVal;
return msg;
//combined 32-bit value is stored as a float
```