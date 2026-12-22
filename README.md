# Smart-guard-water-filter-monitoring-system
Smart Blind Stick is an innovative device designed to help visually impaired people walk safely and independently. It detects obstacles using sensors and alerts users through a buzzer or vibration. A smart step towards safety, confidence, and independent living!
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define TDS_PIN 34
#define GREEN_LED 18
#define RED_LED 19

Adafruit_SSD1306 display(128, 64, &Wire, -1);

void setup() {
  Serial.begin(115200);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
}

void loop() {
  int sensorValue = analogRead(TDS_PIN);
  float voltage = sensorValue * 3.3 / 4095.0;

  float tds = (133.42 * voltage * voltage * voltage
  - 255.86 * voltage * voltage
  + 857.39 * voltage) * 0.5;

  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  display.println("SMART GUARD");
  display.print("TDS: ");
  display.print(tds);
  display.println(" PPM");

  if (tds < 500) {
    display.println("STATUS: NORMAL");
    digitalWrite(GREEN_LED, HIGH);
    digitalWrite(RED_LED, LOW);
  } else {
    display.println("STATUS: ALERT");
    digitalWrite(GREEN_LED, LOW);
    digitalWrite(RED_LED, HIGH);
  }

  display.display();
  delay(1000);
}
