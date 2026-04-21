# LADAR-SYSTEM-THEMO-SOURCE-CODE
A simple LADAR-like obstacle detection system using an ultrasonic sensor mounted on a servo motor for scanning. When an object is detected within 200 cm, a red LED and buzzer are activated as an alert.
#include <Servo.h>

Servo myServo;

// Pins
const int trigPin = 9;
const int echoPin = 8;
const int ledPin = 6;
const int buzzerPin = 4;

// Threshold distance (cm)
const int distanceThreshold = 200;

long duration;
int distance;

void setup() {
  myServo.attach(7);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  pinMode(ledPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);

  Serial.begin(9600);
}

int getDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);

  distance = duration * 0.034 / 2; // cm
  return distance;
}

void loop() {

  for (int angle = 0; angle <= 180; angle += 5) {
    myServo.write(angle);
    delay(100);

    int dist = getDistance();
    Serial.print("Angle: ");
    Serial.print(angle);
    Serial.print(" Distance: ");
    Serial.println(dist);

    if (dist > 0 && dist < distanceThreshold) {
      digitalWrite(ledPin, HIGH);
      digitalWrite(buzzerPin, HIGH);
    } else {
      digitalWrite(ledPin, LOW);
      digitalWrite(buzzerPin, LOW);
    }
  }

  for (int angle = 180; angle >= 0; angle -= 5) {
    myServo.write(angle);
    delay(100);

    int dist = getDistance();

    if (dist > 0 && dist < distanceThreshold) {
      digitalWrite(ledPin, HIGH);
      digitalWrite(buzzerPin, HIGH);
    } else {
      digitalWrite(ledPin, LOW);
      digitalWrite(buzzerPin, LOW);
    }
  }
}
