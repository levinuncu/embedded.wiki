Bei dem verbinden werden maximal 7 Messwerte gleichzeitig gesendet. 
Ein Messwert ist 32 Byte groß und besteht aus folgenden Daten:

| Name        | Größe | Offset |
|-------------|-------|--------|
| GNSS        | 16    | 0      |
| IMU         | 10    | 16     |
| Temperature | 2     | 26     |
| Padding     | 4     | 28     |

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
| acceleration_y | i8       | m/s²    | 1     | 1      | Ungültiger wert: i8 max  |
| acceleration_z | i8       | m/s²    | 1     | 2      | Ungültiger wert: i8 max  |
| Padding        |          |         | 1     | 3      |                          |
| gyroscope_x    | i16      | °/s     | 2     | 4      | Ungültiger wert: i16 max |
| gyroscope_y    | i16      | °/s     | 2     | 6      | Ungültiger wert: i16 max |
| gyroscope_z    | i16      | °/s     | 2     | 8      | Ungültiger wert: i16 max |

## Temperature
| Name        | Datentyp | Einheit | Größe | Offset | Sonstiges |
|-------------|----------|---------|-------|--------|-----------|
| humidity    | u8       | %       | 1     | 0      | Ungültiger wert: u8 max |
| temperature | i8       | °C      | 1     | 1      | Ungültiger wert: i8 max |

## Beispiel

Übertragung von zwei Messwerten

```
01000000020000000300000000000000040506000700080009000a0b000000000c0000000d0000000e000000000000000f101100120013001400151600000000
```

```c
    const senaty_SensorsReading kSensorsReadings[2] = {
      {
        .gnss_sensor = {
          .longitude = 1,
          .latitude = 2,
          .timestamp = 3,
        },
        .imu_sensor = {
          .acceleration_x = 4,
          .acceleration_y = 5,
          .acceleration_z = 6,
          .gyroscope_x = 7,
          .gyroscope_y = 8,
          .gyroscope_z = 9,
        },
        .temperature_sensor = {
          .humidity = 10,
          .temperature = 11,
        },
      },
      {
        .gnss_sensor = {
          .longitude = 12,
          .latitude = 13,
          .timestamp = 14,
        },
        .imu_sensor = {
          .acceleration_x = 15,
          .acceleration_y = 16,
          .acceleration_z = 17,
          .gyroscope_x = 18,
          .gyroscope_y = 19,
          .gyroscope_z = 20,
        },
        .temperature_sensor = {
          .humidity = 21,
          .temperature = 22,
        },
      },
    };
```

```python
import struct

data = bytearray([
    0x01, 0x00, 0x00, 0x00,
    0x02, 0x00, 0x00, 0x00,
    0x03, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00,
    0x04, 0x05, 0x06, 0x00,
    0x07, 0x00, 0x08, 0x00,
    0x09, 0x00, 0x0a, 0x0b,
    0x00, 0x00, 0x00, 0x00,
    0x0c, 0x00, 0x00, 0x00,
    0x0d, 0x00, 0x00, 0x00,
    0x0e, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00,
    0x0f, 0x10, 0x11, 0x00,
    0x12, 0x00, 0x13, 0x00,
    0x14, 0x00, 0x15, 0x16,
    0x00, 0x00, 0x00, 0x00
])

def main():
    if (len(data) < 32) or (len(data) % 32 != 0) or (len(data) > 224):
        print(f"Ungueltiges Paket ({len(data)} Bytes): {data.hex(",")}")
        return

    number_of_readings = int(len(data) / 32);

    for i in range(number_of_readings):
        reading = data[i*32:]

        # GNSS
        longitude, latitude, timestamp = struct.unpack("<LLQ", reading[:16])
        # IMU
        acc_x, acc_y, acc_z, _, gyro_x, gyro_y, gyro_z = struct.unpack("<bbbbhhh", reading[16:26])
        # Temperature
        humidity, temperature = struct.unpack("<Bb", reading[26:28])

        print(f"Reading {i+1}")
        print(f"longitude={longitude}, latitude={latitude}, timestamp={timestamp}")
        print(f"acc_x={acc_x}, acc_y={acc_y}, acc_z={acc_z}")
        print(f"gyro_x={gyro_x}, gyro_y={gyro_y}, gyro_z={gyro_z}")
        print(f"humidity={humidity}, temperature={temperature}")
        print("-------------------------------------")

main();
```