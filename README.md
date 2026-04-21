# four-wheels-base-esp32D

```
int inp1 = 17;
int inp2 = 18;
int inp3 = 25;
int inp4 = 12;
int inp5 = 16;
int inp6 = 15;
int inp7 = 33;
int inp8 = 32;

int enb1 = 21;
int enb2 = 23;
int enb3 = 14;
int enb4 = 27;

int stby1 = 26;
int stby2 = 4;

const int ch1 = 0;
const int ch2 = 1;
const int ch3 = 2;
const int ch4 = 3;

void setup() {
    pinMode(inp1, OUTPUT);
    pinMode(inp2, OUTPUT);
    pinMode(inp3, OUTPUT);
    pinMode(inp4, OUTPUT);
    pinMode(inp5, OUTPUT);
    pinMode(inp6, OUTPUT);
    pinMode(inp7, OUTPUT);
    pinMode(inp8, OUTPUT);

    pinMode(stby1, OUTPUT);
    pinMode(stby2, OUTPUT);

    ledcAttachChannel(enb1, 5000, 8, ch1);
    ledcAttachChannel(enb2, 5000, 8, ch2);
    ledcAttachChannel(enb3, 5000, 8, ch3);
    ledcAttachChannel(enb4, 5000, 8, ch4);

    digitalWrite(stby1, HIGH);
    digitalWrite(stby2, HIGH);
}

void moveForward() {
    digitalWrite(inp1, LOW);
    digitalWrite(inp2, HIGH); // down left
    digitalWrite(inp3, LOW);
    digitalWrite(inp4, HIGH); // down right
    digitalWrite(inp5, LOW);
    digitalWrite(inp6, HIGH); // up left
    digitalWrite(inp7, HIGH);
    digitalWrite(inp8, LOW); // Up Right

    ledcWriteChannel(ch1, 170);
    ledcWriteChannel(ch2, 170);
    ledcWriteChannel(ch3, 170);
    ledcWriteChannel(ch4, 170);
}

void moveBackward() {
    digitalWrite(inp1, HIGH);
    digitalWrite(inp2, LOW);
    digitalWrite(inp3, HIGH);
    digitalWrite(inp4, LOW);
    digitalWrite(inp5, HIGH);
    digitalWrite(inp6, LOW);
    digitalWrite(inp7, LOW);
    digitalWrite(inp8, HIGH);

    ledcWriteChannel(ch1, 170);
    ledcWriteChannel(ch2, 170);
    ledcWriteChannel(ch3, 170);
    ledcWriteChannel(ch4, 170);
}

void turnLeft() {
    digitalWrite(inp1, LOW);
    digitalWrite(inp2, HIGH);
    digitalWrite(inp3, HIGH);
    digitalWrite(inp4, LOW);
    digitalWrite(inp5, HIGH);
    digitalWrite(inp6, LOW);
    digitalWrite(inp7, HIGH);
    digitalWrite(inp8, LOW);

    ledcWriteChannel(ch1, 170);
    ledcWriteChannel(ch2, 170);
    ledcWriteChannel(ch3, 170);
    ledcWriteChannel(ch4, 170);
}

void turnRight() {
    digitalWrite(inp1, HIGH);
    digitalWrite(inp2, LOW);
    digitalWrite(inp3, LOW);
    digitalWrite(inp4, HIGH);
    digitalWrite(inp5, LOW);
    digitalWrite(inp6, HIGH);
    digitalWrite(inp7, LOW);
    digitalWrite(inp8, HIGH);

    ledcWriteChannel(ch1, 170);
    ledcWriteChannel(ch2, 170);
    ledcWriteChannel(ch3, 170);
    ledcWriteChannel(ch4, 170);
}

void stop() {
    digitalWrite(inp1, LOW);
    digitalWrite(inp2, LOW);
    digitalWrite(inp3, LOW);
    digitalWrite(inp4, LOW);
    digitalWrite(inp5, LOW);
    digitalWrite(inp6, LOW);

    ledcWriteChannel(ch1, 0);
    ledcWriteChannel(ch2, 0);
    ledcWriteChannel(ch3, 0);
    ledcWriteChannel(ch4, 0);
}

void loop() {
  turnRight();
}

```
