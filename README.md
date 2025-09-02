# muganga_robot_arduino_code
/*
  Mega 2560 — Pump (relay), Two Servos (selector + gate), LCD (I2C), JSON over Serial1
  Requires: ArduinoJson, LiquidCrystal_I2C, Servo
*/

#include <ArduinoJson.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Servo.h>

// ----------- Pins -----------
const int RELAY_PUMP_PIN = 8;   // Relay IN1 (active LOW)
const int LED_READY_PIN  = 12;
const int LED_RUN_PIN    = 13;

const int SERVO_SELECTOR_PIN = 6;  // Servo A: select LEFT(1) or RIGHT(3)
const int SERVO_GATE_PIN     = 7;  // Servo B: open/close gate

// LCD I2C address/size (adjust if your module differs)
LiquidCrystal_I2C lcd(0x27, 20, 4);

// ----------- Tunables -----------
const float ML_PER_SEC = 30.0;  // calibrate pump flow
const int   ML_MIN = 50;
const int   ML_MAX = 250;
const unsigned long MAX_PUMP_MS = 8000;

const int SERVO_MIN_US = 500;   // typical microsecond limits (adjust to your servos)
const int SERVO_MAX_US = 2500;

// Selector positions (angles) — tune these for your geometry
const int SEL_LEFT_DEG  = 40;   // points to 1-pill chute
const int SEL_RIGHT_DEG = 140;  // points to 3-pill chute

// Gate motion — closed/open angles, tune to just clear pills
const int GATE_CLOSED_DEG = 90;
const int GATE_OPEN_DEG   = 60;  // smaller angle = gentler open; adjust as needed
const int GATE_PULSE_MS   = 250; // open time (adjust to reliably drop pills)

// ----------- State -----------
Servo servoSelector;
Servo servoGate;
bool isDispensing = false;

// ----------- Helpers -----------
void lcdStatus(const String& l1, const String& l2 = "") {
  lcd.clear();
  lcd.setCursor(0, 0); lcd.print(l1);
  lcd.setCursor(0, 1); lcd.print(l2);
}

void pumpOn()  { digitalWrite(RELAY_PUMP_PIN, LOW);  digitalWrite(LED_RUN_PIN, HIGH); }
void pumpOff() { digitalWrite(RELAY_PUMP_PIN, HIGH); digitalWrite(LED_RUN_PIN, LOW); }

void stopAll() {
  pumpOff();
  servoGate.write(GATE_CLOSED_DEG);
  lcdStatus("STOPPED");
}

void selectorLeft()  { servoSelector.write(SEL_LEFT_DEG);  delay(200); }
void selectorRight() { servoSelector.write(SEL_RIGHT_DEG); delay(200); }

void gatePulse() {
  servoGate.write(GATE_OPEN_DEG);
  delay(GATE_PULSE_MS);
  servoGate.write(GATE_CLOSED_DEG);
  delay(200);
}

void dispensePills(int count) {
  if (count <= 1) {
    lcdStatus("Pill dispense", "count=1");
    selectorLeft();
    gatePulse(); // one-shot gate
  } else if (count >= 3) {
    lcdStatus("Pill dispense", "count=3");
    selectorRight();
    gatePulse(); // pocket should be pre-metered for 3
  } else {
    // count == 2 (fallback: two singles)
    lcdStatus("Pill dispense", "count=2 -> 1+1");
    selectorLeft();
    gatePulse();
    gatePulse();
  }
  lcdStatus("Pill done");
}

void dispenseWaterML(int ml) {
  if (ml < ML_MIN) ml = ML_MIN;
  if (ml > ML_MAX) ml = ML_MAX;

  unsigned long ms = (unsigned long)((ml / ML_PER_SEC) * 1000.0);
  if (ms > MAX_PUMP_MS) ms = MAX_PUMP_MS;

  isDispensing = true;
  lcdStatus("Water", String(ml) + " ml");
  pumpOn();
  unsigned long t0 = millis();
  while (millis() - t0 < ms) { delay(10); }
  pumpOff();
  isDispensing = false;
  lcdStatus("Water done");
}

// ----------- Setup -----------
void setup() {
  pinMode(RELAY_PUMP_PIN, OUTPUT);
  digitalWrite(RELAY_PUMP_PIN, HIGH); // OFF (active LOW relay)

  pinMode(LED_READY_PIN, OUTPUT);
  pinMode(LED_RUN_PIN, OUTPUT);
  digitalWrite(LED_READY_PIN, HIGH);
  digitalWrite(LED_RUN_PIN, LOW);

  // Serial: PC debug & ESP32 link
  Serial.begin(115200);
  Serial1.begin(9600); // ESP32 on Serial1

  // LCD
  lcd.init();
  lcd.backlight();
  lcdStatus("Smart Dispenser", "Booting...");

  // Servos
  servoSelector.attach(SERVO_SELECTOR_PIN, SERVO_MIN_US, SERVO_MAX_US);
  servoGate.attach(SERVO_GATE_PIN, SERVO_MIN_US, SERVO_MAX_US);
  servoSelector.write(SEL_LEFT_DEG);   // default safe position
  servoGate.write(GATE_CLOSED_DEG);    // keep gate closed

  lcdStatus("READY");
}

// ----------- Main Loop -----------
void loop() {
  // Read JSON line from ESP32 on Serial1
  if (Serial1.available()) {
    String line = Serial1.readStringUntil('\n');
    line.trim();
    if (!line.length()) return;
    Serial.println("RX JSON: " + line);

    StaticJsonDocument<256> doc;
    DeserializationError err = deserializeJson(doc, line);
    if (err) {
      Serial.println("JSON parse error");
      lcdStatus("JSON error");
      return;
    }

    const char* cmd = doc["cmd"] | "";
    if (!strcmp(cmd, "WATER_ON")) {
      int ml = doc["ml"] | 150;
      dispenseWaterML(ml);

    } else if (!strcmp(cmd, "PILL_DISPENSE")) {
      int count = doc["count"] | 1;
      dispensePills(count);

    } else if (!strcmp(cmd, "STOP")) {
      stopAll();

    } else if (!strcmp(cmd, "STATUS")) {
      lcdStatus("STATUS: READY");

    } else {
      lcdStatus("Unknown cmd");
    }
  }
}
