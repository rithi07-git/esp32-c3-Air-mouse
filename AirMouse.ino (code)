/*
 * ESP32-C3 Bluetooth Air Mouse (MPU6500, also works with MPU6050)
 *
 * Left button   : tap = left click, hold = drag
 * Right button  : tap = right click
 * Both together : hold, then tilt up/down to scroll. Level = stop.
 *
 * Library: HijelHID_BLEMouse (needs NimBLE-Arduino)
 */
#include <Wire.h>
#include <HijelHID_BLEMouse.h>

HijelBLEMouse mouse("ESP32 Air Mouse", "Rithish");

// ---------- Pins ----------
const int SDA_PIN = 6, SCL_PIN = 7;
const int LEFT_PIN = 4, RIGHT_PIN = 5;

// ---------- Tuning: cursor ----------
const float CURSOR_SPEED = 1.0;   // main speed knob: 0.5 = half, 1.5 = faster
const float SLOW_GAIN = 10.0;     // pixels per degree for fine aiming
const float FAST_GAIN = 28.0;     // pixels per degree for quick swings
const float SLOW_DPS  = 10.0;     // below this rate, SLOW_GAIN is used
const float FAST_DPS  = 150.0;    // above this rate, FAST_GAIN is used
const float DEADZONE  = 1.0;      // degrees per second
const float SMOOTHING = 0.35;     // 0 = none, 0.8 = very smooth but laggy
const bool  INVERT_X = false, INVERT_Y = false;

// ---------- Tuning: scroll ----------
const float SCROLL_DEADZONE = 5.0;   // degrees of tilt before scrolling
const float SCROLL_RATE     = 0.8;   // ticks per second per extra degree
const float SCROLL_MAX      = 25.0;  // ticks per second
const bool  INVERT_SCROLL   = false;

// ---------- Timing ----------
const uint32_t LOOP_US = 10000;      // 100 updates per second
const uint32_t DEBOUNCE_MS = 15;
const uint32_t COMBO_MS = 150;       // time allowed to press both buttons
const uint32_t FREEZE_MS = 120;      // hold cursor still while clicking

// ---------- MPU ----------
uint8_t mpuAddr = 0x68;
const float LSB_PER_DPS = 65.5;      // +/-500 dps range
float biasX = 0, biasY = 0;

void writeReg(uint8_t reg, uint8_t val) {
  Wire.beginTransmission(mpuAddr);
  Wire.write(reg);
  Wire.write(val);
  Wire.endTransmission();
}

bool readRegs(uint8_t reg, uint8_t *buf, uint8_t len) {
  Wire.beginTransmission(mpuAddr);
  Wire.write(reg);
  if (Wire.endTransmission(false) != 0) return false;
  if (Wire.requestFrom(mpuAddr, len) != len) return false;
  for (uint8_t i = 0; i < len; i++) buf[i] = Wire.read();
  return true;
}

bool initMPU() {
  for (uint8_t addr = 0x68; addr <= 0x69; addr++) {
    mpuAddr = addr;
    uint8_t id = 0;
    if (!readRegs(0x75, &id, 1)) continue;
    Serial.printf("WHO_AM_I = 0x%02X\n", id);   // 0x70 = 6500, 0x68 = 6050
    if (id != 0x70 && id != 0x68 && id != 0x71) continue;
    writeReg(0x6B, 0x80); delay(100);   // reset
    writeReg(0x6B, 0x01); delay(50);    // wake, gyro clock
    writeReg(0x19, 0x04);               // 200 Hz sample rate
    writeReg(0x1A, 0x03);               // ~42 Hz low-pass filter
    writeReg(0x1B, 0x08);               // +/-500 dps
    delay(50);
    return true;
  }
  return false;
}

bool readGyro(float &x, float &y) {
  uint8_t b[4];
  if (!readRegs(0x43, b, 4)) return false;
  x = (int16_t)((b[0] << 8) | b[1]) / LSB_PER_DPS;
  y = (int16_t)((b[2] << 8) | b[3]) / LSB_PER_DPS;
  return true;
}

void calibrateGyro() {
  Serial.println("Keep the Air Mouse still...");
  delay(500);
  for (int attempt = 0; attempt < 5; attempt++) {
    float sx = 0, sy = 0, minX = 1e6, maxX = -1e6, minY = 1e6, maxY = -1e6;
    int n = 0;
    for (int i = 0; i < 300; i++) {
      float x, y;
      if (readGyro(x, y)) {
        sx += x; sy += y; n++;
        minX = min(minX, x); maxX = max(maxX, x);
        minY = min(minY, y); maxY = max(maxY, y);
      }
      delay(5);
    }
    if (n == 0) continue;
    biasX = sx / n;
    biasY = sy / n;
    if (maxX - minX < 4 && maxY - minY < 4) {
      Serial.println("Calibration complete");
      return;
    }
    Serial.println("Movement detected, retrying...");
  }
  Serial.println("Calibrated with movement; reset if the cursor drifts");
}

// ---------- Buttons ----------
struct Button {
  int pin;
  bool down;
  bool raw;
  uint32_t changedAt;
  void update(uint32_t now) {
    bool r = digitalRead(pin) == LOW;
    if (r != raw) { raw = r; changedAt = now; }
    if (now - changedAt >= DEBOUNCE_MS) down = raw;
  }
};
Button leftBtn  = {LEFT_PIN, false, false, 0};
Button rightBtn = {RIGHT_PIN, false, false, 0};

enum Mode { IDLE, PENDING, HELD, SCROLL, WAIT_RELEASE };
Mode mode = IDLE;
MouseButton active = MouseButton::Left;
uint32_t pressedAt = 0;
float scrollAngle = 0, scrollAcc = 0;

void handleButtons(uint32_t now) {
  bool l = leftBtn.down, r = rightBtn.down;
  bool activeDown = (active == MouseButton::Left) ? l : r;

  switch (mode) {
    case IDLE:
      if (l || r) {
        active = l ? MouseButton::Left : MouseButton::Right;
        pressedAt = now;
        mode = PENDING;
      }
      break;
    case PENDING:
      if (l && r) {
        scrollAngle = 0; scrollAcc = 0;
        mode = SCROLL;
      } else if (!activeDown) {        // quick tap
        mouse.click(active, 20);
        mode = IDLE;
      } else if (now - pressedAt >= COMBO_MS) {
        mouse.press(active);           // long press / drag
        mode = HELD;
      }
      break;
    case HELD:
      if (!activeDown) {
        mouse.release(active);
        mode = IDLE;
      }
      break;
    case SCROLL:
      if (!l || !r) mode = WAIT_RELEASE;
      break;
    case WAIT_RELEASE:
      if (!l && !r) mode = IDLE;
      break;
  }
}

// ---------- Motion ----------
float smoothX = 0, smoothY = 0, remX = 0, remY = 0;

void moveCursor(float gx, float gy, float dt) {
  smoothX = SMOOTHING * smoothX + (1 - SMOOTHING) * gy;   // screen X
  smoothY = SMOOTHING * smoothY + (1 - SMOOTHING) * gx;   // screen Y

  float rate = sqrtf(smoothX * smoothX + smoothY * smoothY);
  if (rate <= DEADZONE) return;

  float t = constrain((rate - SLOW_DPS) / (FAST_DPS - SLOW_DPS), 0.0f, 1.0f);
  float gain = (SLOW_GAIN + t * (FAST_GAIN - SLOW_GAIN)) * CURSOR_SPEED;
  float scale = gain * dt * (rate - DEADZONE) / rate;     // soft dead zone

  remX += smoothX * scale * (INVERT_X ? -1 : 1);
  remY += smoothY * scale * (INVERT_Y ? -1 : 1);

  int mx = constrain((int)remX, -127, 127);
  int my = constrain((int)remY, -127, 127);
  remX -= (int)remX;                  // keep the fraction for next time
  remY -= (int)remY;

  if (mx || my) mouse.move(mx, my);
}

void scrollWheel(float gx, float dt) {
  scrollAngle = constrain(scrollAngle + gx * dt, -35.0f, 35.0f);
  float extra = fabsf(scrollAngle) - SCROLL_DEADZONE;
  if (extra <= 0) { scrollAcc = 0; return; }

  float speed = min(extra * SCROLL_RATE, SCROLL_MAX);
  float dir = (scrollAngle > 0 ? -1.0f : 1.0f) * (INVERT_SCROLL ? -1 : 1);
  scrollAcc += dir * speed * dt;

  int ticks = (int)scrollAcc;
  if (ticks) {
    mouse.scroll(ticks);
    scrollAcc -= ticks;
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(LEFT_PIN, INPUT_PULLUP);
  pinMode(RIGHT_PIN, INPUT_PULLUP);

  Wire.begin(SDA_PIN, SCL_PIN);
  Wire.setClock(400000);

  while (!initMPU()) {
    Serial.println("MPU NOT FOUND - check wiring");
    delay(1000);
  }
  calibrateGyro();

  mouse.begin();
  Serial.println("Pair with: ESP32 Air Mouse");
}

void loop() {
  static uint32_t last = micros();
  uint32_t nowUs = micros();
  if (nowUs - last < LOOP_US) { delay(1); return; }
  float dt = min((nowUs - last) * 1e-6f, 0.03f);
  last = nowUs;

  uint32_t now = millis();
  leftBtn.update(now);
  rightBtn.update(now);

  float gx, gy;
  if (!readGyro(gx, gy)) return;
  gx -= biasX;
  gy -= biasY;

  // Slowly correct drift while the mouse is resting
  if (mode == IDLE && fabsf(gx) < 0.8f && fabsf(gy) < 0.8f) {
    biasX += gx * 0.005f;
    biasY += gy * 0.005f;
  }

  if (!mouse.isPaired()) {
    mode = IDLE;
    return;
  }

  handleButtons(now);

  if (mode == SCROLL) {
    scrollWheel(gx, dt);
  } else if (mode == IDLE || (mode == HELD && now - pressedAt >= COMBO_MS + FREEZE_MS)) {
    moveCursor(gx, gy, dt);
  }
}
