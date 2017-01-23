1. Temperature
    * range: [-55, 150]
    * unit: °C
    * type: float
    * frequency: 20 Hz
    * 95°C is ideal operating temp, 120°C is still ok, 145°C is dangerous
2. Choke position
    * range: [0, 1]
    * type: uint8
    * frequency: 20 Hz
    * if choke is open value is set to 1, otherwise is 0
3. Throttle position
    * range: [0, 1]
    * type: float
    * frequency: 20 Hz
4. Fuel level
    * range: [0, 100]
    * type: uint8
    * frequency: 20 Hz
5. Throttle dynamixel error
    * type: uint8
    * frequency: 20 Hz
    * It displays the error status occurred during the operation of Dynamixel. The meaning of each bit is described in the below table.

| Bit        | Name           | Contents  |
| ------------- |:-------------:| -----:|
| 7      | right-aligned | $1600 |
| 6      | centered      |   $12 |
| 5 | are neat      |    $1 |
| 4 | are neat      |    $1 |
| 3 | are neat      |    $1 |
| 2 | are neat      |    $1 |
| 1 | are neat      |    $1 |
| 0 | are neat      |    $1 |