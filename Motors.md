Next, place the chip on the middle of the breadboard and connect it to the nano according to the following figure. Ensure that mode is pulled to 5 volts for the program below to work.

![](http://i.imgur.com/qghPdpV.png)


Here is a picture of the completed breadboard.

![](http://i.imgur.com/MbvrNLE.jpg)

The code for one motor on the h-bridge is located below.


    int en1 = 11;
    int ph1 = 2;

    void setup() {
      pinMode(en1, OUTPUT);
      pinMode(ph1, OUTPUT);
    }

    void loop() {
      move_motor1(125);
    }

    void move_motor1(int spd) {
      if (spd >= 0) {
        analogWrite(en1, spd);
        digitalWrite(ph1, HIGH);
      } else if (spd < 0) {
        analogWrite(en1, -spd);
        digitalWrite(ph1, LOW);
      }
    }

