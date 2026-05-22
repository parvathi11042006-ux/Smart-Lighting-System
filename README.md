# Task 16 - Smart Lighting System

## Objective
To develop an automatic smart lighting system using Arduino and LDR sensor module. The LED automatically turns ON in darkness and turns OFF in bright light.

---

## Components Required

- Arduino UNO
- LDR Sensor Module
- LED
- 220Ω Resistor
- Breadboard
- Jumper Wires

---

## Arduino Code

int ldrPin = A0;
int ledPin = 9;

int ldrValue = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {

  ldrValue = analogRead(ldrPin);

  Serial.print("LDR Value: ");
  Serial.println(ldrValue);

  // Darkness condition
  if (ldrValue < 500) {
    digitalWrite(ledPin, HIGH);
  }
  else {
    digitalWrite(ledPin, LOW);
  }

  delay(500);
}

---

## Result

The Smart Lighting System was successfully developed using Arduino UNO and LDR sensor module with automatic light control functionality.