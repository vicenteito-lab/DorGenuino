#include <Servo.h>

Servo meuServo;

void setup() {
  
  pinMode(2, OUTPUT); // TRIG
  pinMode(3, INPUT);  // ECHO
  pinMode(4, OUTPUT); // LED
  pinMode(5, OUTPUT); // SERVO

  meuServo.attach(5);

  digitalWrite(4, HIGH);
  meuServo.write(90);
  delay(2000);
  digitalWrite(4, LOW);
  meuServo.write(0);
}

void loop() {

  digitalWrite(2, LOW);
  delayMicroseconds(2);
  digitalWrite(2, HIGH);
  delayMicroseconds(10);
  digitalWrite(2, LOW);


  long tempo = pulseIn(3, HIGH, 30000);
  int distancia = tempo * 0.034 / 2;


  if (distancia > 0 && distancia <= 50) {
    digitalWrite(4, HIGH);
    meuServo.write(100);
  } else {
    digitalWrite(4, LOW);
    meuServo.write(0);
  }

  delay(200);
}
