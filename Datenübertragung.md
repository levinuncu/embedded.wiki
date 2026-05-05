
## GNSS
| Name      | Datentyp | Einheit | Größe | Offset | Sonstiges |
|-----------|----------|---------|-------|--------|-----------|
| longitude | u32      |         | 4     | 0      | Ungültiger wert: u32 max, MSB kodiert west/ost |
| latitude  | u32      |         | 4     | ?      | Ungültiger wert: u32 max, MSB kodiert nord/süd |
| timestamp | u64      | ms      | 8     | ?      | Ungültiger wert: u64 max |

## IMU

## Temperature
| Name        | Datentyp | Einheit | Größe | Offset | Sonstiges |
|-------------|----------|---------|-------|--------|-----------|
| humidity    | u8       | %       | 1     | 0      | Ungültiger wert: u8 max |
| temperature | i8       | °C      | 1     | 1      | Ungültiger wert: i8 max |