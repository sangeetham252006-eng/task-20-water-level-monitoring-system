# Task 20  Develop Water Level Monitoring System using Arduino

## Project Overview
The Water Level Monitoring System is an Arduino-based project designed to measure and monitor water levels in a container or water tank using an HC-SR04 ultrasonic sensor. The system continuously detects the distance between the sensor and the water surface and provides visual indications using LEDs.

This project is useful for:
- Water tank monitoring
- Smart irrigation systems
- Industrial liquid level monitoring
- Home automation applications

The project demonstrates real-time sensing and monitoring concepts in embedded systems and IoT.

---

# Components Required

 Arduino UNO 
 HC-SR04 Ultrasonic Sensor
 LEDs
 220Ω Resistors
 Jumper Wires

---

# Working Principle

The HC-SR04 ultrasonic sensor works by transmitting ultrasonic sound waves and receiving the reflected waves from the water surface.

### Step-by-Step Process
1. The ultrasonic sensor sends ultrasonic pulses.
2. The sound waves hit the water surface.
3. The waves reflect back to the sensor.
4. Arduino calculates the distance using echo time.
5. Based on the measured distance:
   - Green LED glows for low water level
   - Yellow LED glows for medium water level
   - Red LED glows for high water level
6. Distance values are displayed in the Serial Monitor.

---

# Arduino Program

```cpp
#define trigPin 9
#define echoPin 10

#define greenLED 3
#define yellowLED 4
#define redLED 5

long duration;
int distance;

void setup() {

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  pinMode(greenLED, OUTPUT);
  pinMode(yellowLED, OUTPUT);
  pinMode(redLED, OUTPUT);

  Serial.begin(9600);
}

void loop() {

  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);

  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);

  distance = duration * 0.034 / 2;

  Serial.print("Water Level Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  // Low Water Level
  if (distance > 20) {

    digitalWrite(greenLED, HIGH);
    digitalWrite(yellowLED, LOW);
    digitalWrite(redLED, LOW);
  }

  // Medium Water Level
  else if (distance > 10 && distance <= 20) {

    digitalWrite(greenLED, LOW);
    digitalWrite(yellowLED, HIGH);
    digitalWrite(redLED, LOW);
  }

  // High Water Level
  else {

    digitalWrite(greenLED, LOW);
    digitalWrite(yellowLED, LOW);
    digitalWrite(redLED, HIGH);
  }

  delay(1000);
}
```

---

# Output

Example Output:

Water Level Distance: 25 cm
Water Level Distance: 15 cm
Water Level Distance: 7 cm

The Serial Monitor displays the measured distance continuously. LED will indiactes the water level stages by distance measurement.
---

# Learning Outcomes

Through this project, the following concepts were learned:

- Ultrasonic sensor interfacing with Arduino
- Distance measurement techniques
- LED status indication
- Serial communication monitoring
- Real-time embedded system applications
- Basic IoT monitoring concepts

---

# Future Improvements

This project can be enhanced by:
- Adding LCD display for live monitoring
- Sending alerts using buzzer
- Integrating IoT platforms for remote monitoring
- Adding automatic motor control for water tanks
- Using Wi-Fi modules like ESP8266 or NodeMCU

---

# Conclusion

The Water Level Monitoring System successfully measures water levels using an HC-SR04 ultrasonic sensor and Arduino UNO. The system provides visual indications using LEDs and demonstrates practical applications of sensors, embedded systems, and automation technologies in IoT projects.