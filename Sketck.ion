const int RED_LED = 13;
const int YELLOW_LED = 12;
const int GREEN_LED = 11;
const int BUTTON = 2;              // other side of the button goes to GND

const unsigned long GREEN_TIME = 10000;  // times are in milliseconds
const unsigned long MIN_GREEN = 3000;    // vehicles always get at least this
const unsigned long YELLOW_TIME = 2000;
const unsigned long RED_TIME = 7000;

// Turn each light on (true) or off (false)
void setLights(bool red, bool yellow, bool green) {
  digitalWrite(RED_LED, red);
  digitalWrite(YELLOW_LED, yellow);
  digitalWrite(GREEN_LED, green);
}

void setup() {
  pinMode(RED_LED, OUTPUT);
  pinMode(YELLOW_LED, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(BUTTON, INPUT_PULLUP);   // reads LOW when pressed
  Serial.begin(9600);
}

void loop() {
  // GREEN: watch the button while timing
  setLights(false, false, true);
  Serial.println("GREEN - vehicles go");
  unsigned long start = millis();
  bool requested = false;
  while (millis() - start < GREEN_TIME) {
    if (digitalRead(BUTTON) == LOW && !requested) {
      requested = true;            // remember the request
      Serial.println("Pedestrian request received");
    }
    if (requested && millis() - start >= MIN_GREEN) break;
  }

  // YELLOW: warn vehicles
  setLights(false, true, false);
  Serial.println("YELLOW - get ready to stop");
  delay(YELLOW_TIME);

  // RED: pedestrians cross
  setLights(true, false, false);
  Serial.println("RED - pedestrians cross");
  delay(RED_TIME);
}
