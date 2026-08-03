#include <Servo.h>

Servo meuServo;

const int pinoServo = 9;
const int pinoLED = 13;
const int pinoPotenciometro = A0;

void setup() {
  meuServo.attach(pinoServo);
  pinMode(pinoLED, OUTPUT);
 

void loop() {
  // Lê a posição do potenciômetro (0 a 1023)
  int valorPot = analogRead(pinoPotenciometro);
  
  // Converte a leitura do potenciômetro para ângulos (0 a 180 graus)
  int angulo = map(valorPot, 0, 1023, 0, 180);
  
  // Move o motor para a posição girada no potenciômetro
  meuServo.write(angulo);
  
  // Verifica se o motor está na faixa de 90 graus (damos uma margem de 88° a 92° para ser fácil acertar)
  if (angulo >= 88) {
    digitalWrite(pinoLED, HIGH); // ACENDE O LED
  }else if(angulo <=0){
  	digitalWrite(pinoLED, LOW);
  } 
  delay(15);
}# DorGenuino
