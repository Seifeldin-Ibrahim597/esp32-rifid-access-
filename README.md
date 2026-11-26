# esp32-rifid-access-
Exercise: The wiring diagram

An ESP32-based RFID access control system that uses an RC522 reader to authenticate RFID cards. When an authorised card is detected, a servo motor unlocks the gate, while a buzzer provides audible feedback indicating whether access is granted or denied. The project demonstrates SPI communication, embedded programming, hardware integration and automated access control

<img width="947" height="630" alt="Screenshot 2026-11-26 at 2 04 06 pm" src="https://github.com/user-attachments/assets/33c9f182-5dc9-4039-bed8-06c86322e816" />

The code for this project:

```cpp
#include <SPI.h>
#include <MFRC522.h>
#include <ESP32Servo.h>

//
#include <SPI.h>
#include <MFRC522.h>
#include <ESP32Servo.h>

const int SS_PIN = 21;
const int RST_PIN = 22;
const int SERVO_PIN = 14;
const int BUZZER_PIN = 27;

MFRC522 reader(SS_PIN, RST_PIN);
Servo myservo;

String authorisedID = "A1B2C3D4";

void setup() {
  Serial.begin(115200);

  SPI.begin(18, 19, 23, SS_PIN);
  reader.PCD_Init();

  myservo.attach(SERVO_PIN);
  myservo.write(0);

  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(BUZZER_PIN, LOW);

  Serial.println("Gate Ready");
  Serial.println("Scan your RFID card");
}

void loop() {

  // Check whether a card is present
  if (!reader.PICC_IsNewCardPresent()) {
    return;
  }

  // Read the card
  if (!reader.PICC_ReadCardSerial()) {
    return;
  }

  String scannedID = "";

  // Convert the card UID into a string
  for (byte i = 0; i < reader.uid.size; i++) {
    if (reader.uid.uidByte[i] < 0x10) {
      scannedID += "0";
    }

    scannedID += String(reader.uid.uidByte[i], HEX);
  }

  scannedID.toUpperCase();

  Serial.print("Card ID: ");
  Serial.println(scannedID);

  if (scannedID == authorisedID) {

    Serial.println("Access Granted");

    digitalWrite(BUZZER_PIN, HIGH);
    delay(200);
    digitalWrite(BUZZER_PIN, LOW);

    myservo.write(90);
    delay(3000);
    myservo.write(0);

  } else {

    Serial.println("Access Denied");

    for (int i = 0; i < 3; i++) {
      digitalWrite(BUZZER_PIN, HIGH);
      delay(200);
      digitalWrite(BUZZER_PIN, LOW);
      delay(200);
    }
  }

  reader.PICC_HaltA();
  reader.PCD_StopCrypto1();
}

