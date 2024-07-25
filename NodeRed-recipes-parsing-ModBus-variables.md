When dealing with multiple sensor readings or control values data are received as an array of registers. Parsing the array into floats allows it to work with the sensor values directly.

Below is provided the code example from the pump code where a single 32-bit integer is converted into two 16-bit values suitable for writing to Modbus registers. 
```
var val32 = new Uint32Array([msg.payload]);
var val16 = new Uint16Array(val32.buffer);//val16 shares the same buffer as val32
msg.payload = {
    value: [val16[1], val16[0]],// two 16-bit values that we got from val32
    'fc': 16,
    'unitid': 1,
    'address': 44012,
    'quantity': 2
}
return msg;",
```

