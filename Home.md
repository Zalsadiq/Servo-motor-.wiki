![servo motor (2)](https://user-images.githubusercontent.com/108197246/178548456-a5c372af-ed70-4d14-97a7-4b81122b7a8a.jpeg)
![servo motor (1)](https://user-images.githubusercontent.com/108197246/178548463-88facb43-1204-4729-b621-bb96622b21a6.jpeg)

#include <Servo.h>
Servo sv;
void setup() {
  sv.attach(3);

}

void loop() {
  sv.write(0);
  delay(100);
 sv.write(180);
  delay(100);

}