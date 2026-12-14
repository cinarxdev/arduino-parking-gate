# Arduino Parking Gate

A parking barrier that counts cars. Ultrasonic sensors detect cars going in and out, a servo opens the gate, and an LCD shows how full the lot is.

<p>
  <img src="https://i.imgur.com/NFAIiG4.png" alt="Wiring diagram 1" width="45%" />
  <img src="https://i.imgur.com/c4Su6fs.png" alt="Wiring diagram 2" width="45%" />
</p>

Wiring diagrams made with Fritzing.

## Parts

| Part | Qty |
|:--|:--:|
| Arduino Uno R3 | 1 |
| HC-SR04 ultrasonic sensor | 3 |
| SG90 servo | 1 |
| 16x2 LCD with I2C module | 1 |
| Breadboard and jumper wires | |

## Wiring

All VCC pins go to the breadboard `+` rail (Arduino 5V), all GND pins to the `−` rail (Arduino GND).

| Component | Placement | Pins |
|:--|:--|:--|
| Sensor 1 | Before the gate (entry) | TRIG → D2, ECHO → D3 |
| Sensor 2 | In line with the gate | TRIG → D4, ECHO → D5 |
| Sensor 3 | After sensor 2 (exit) | TRIG → D6, ECHO → D7 |
| Servo | Gate arm | Signal → D9 |
| LCD (I2C) | | SDA → A4, SCL → A5 |

## How it works

**Entry:** sensor 1 sees a car, the gate opens, sensor 2 sees it pass, the count goes up by one and the gate closes.

**Exit:** sensor 3 sees a car, the gate opens, the car leaves, the count goes down by one and the gate closes.

The LCD shows `count / 20`. When the lot is full (20 / 20), the gate does not open for entering cars.

## Setup

1. Wire everything as in the table above.
2. In Arduino IDE, install the `LiquidCrystal_I2C` and `Servo` libraries.
3. Upload `otopark.ino`.
4. Test by holding your hand in front of sensor 1: the gate should open. Then hold it in front of sensor 2: the count should go up and the gate should close.

The gate arm can be cut from cardboard or thin plastic.
