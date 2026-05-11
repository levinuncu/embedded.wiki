Bei dem verbinden werden maximal 7 Messwerte gleichzeitig gesendet. 
Ein Messwert ist 32 Byte groß und besteht aus folgenden Daten:

| Name        | Größe | Offset |
|-------------|-------|--------|
| GNSS        | ?     | 0      |
| IMU         | ?     | ?      |
| Temperature | ?     | ?      |

Falls mehr als 7 Messwerte übertragen werden müssen, werden diese in eigenen Paketen übertragen.

## GNSS
| Name      | Datentyp | Einheit | Größe | Offset | Sonstiges |
|-----------|----------|---------|-------|--------|-----------|
| longitude | u32      |         | 4     | 0      | Ungültiger wert: u32 max, MSB kodiert west/ost |
| latitude  | u32      |         | 4     | 4      | Ungültiger wert: u32 max, MSB kodiert nord/süd |
| timestamp | u64      | ms      | 8     | 8      | Ungültiger wert: u64 max |

## IMU
| Name           | Datentyp | Einheit | Größe | Offset | Sonstiges |
|----------------|----------|---------|-------|--------|-----------|
| acceleration_x | i8       | m/s²    | 1     | 0      | Ungültiger wert: i8 max  |
| acceleration_y | i8       | m/s²    | 1     | ?      | Ungültiger wert: i8 max  |
| acceleration_z | i8       | m/s²    | 1     | ?      | Ungültiger wert: i8 max  |
| gyroscope_x    | i16      | °/s     | 2     | ?      | Ungültiger wert: i16 max |
| gyroscope_y    | i16      | °/s     | 2     | ?      | Ungültiger wert: i16 max |
| gyroscope_z    | i16      | °/s     | 2     | ?      | Ungültiger wert: i16 max |

## Temperature
| Name        | Datentyp | Einheit | Größe | Offset | Sonstiges |
|-------------|----------|---------|-------|--------|-----------|
| humidity    | u8       | %       | 1     | 0      | Ungültiger wert: u8 max |
| temperature | i8       | °C      | 1     | 1      | Ungültiger wert: i8 max |

## Beispiel

Übertragung von zwei Messwerten

```
02000000010000000300000000000000040506000700080009000a0b000000000d0000000c0000000e000000000000000f101100120013001400151600000000
```
