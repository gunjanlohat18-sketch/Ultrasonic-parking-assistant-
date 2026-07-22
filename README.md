

https://github.com/user-attachments/assets/2346a572-9751-4ecd-a454-a1a23701a308

# Ultrasonic-parking-assistant-
An Arduino-based Ultrasonic Parking Assistant that uses the HC-SR04 Ultrasonic Sensor to measure distance and provide real-time parking assistance through LED indicators, buzzer alerts, and an optional OLED display. The system categorizes object proximity into Safe, Caution, Close, and Danger zones, making parking safer and more convenient. 
// Ultrasonic Parking Assistant (Without OLED)

const int trigPin = 9;
const int echoPin = 10;

const int greenLED = 2;
const int yellowLED = 3;
const int redLED = 4;

const int buzzer = 6;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  pinMode(greenLED, OUTPUT);
  pinMode(yellowLED, OUTPUT);
  pinMode(redLED, OUTPUT);

  pinMode(buzzer, OUTPUT);

  Serial.begin(9600);
}

void loop() {

  // Send ultrasonic pulse
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);

  digitalWrite(trigPin, LOW);

  // Measure echo time
  long duration = pulseIn(echoPin, HIGH);

  // Calculate distance
  float distance = duration * 0.0343 / 2;

  // Display on Serial Monitor
  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  // Safe Zone
  if (distance > 60) {
    digitalWrite(greenLED, HIGH);
    digitalWrite(yellowLED, LOW);
    digital
