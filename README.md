# remote-robotic-arm-for-bibhu
#include <VarSpeedServo.h> 
#include <IRremote.h>
int RECV_PIN = 11;
int Data;
IRrecv irrecv (RECV_PIN);
decode_results results;
VarSpeedServo base; 
VarSpeedServo shoulder;
VarSpeedServo arm;  
 

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  Serial.println("Enabling IRin");
  irrecv.enableIRIn();
  Serial.println("Enabled IRin");
  pinMode(8,OUTPUT);
  pinMode(4,OUTPUT);
}

void loop() {
  if (irrecv.decode(&results)){
    Data = results.value,HEX;
    Serial.println(Data);
    irrecv.resume();
    
    if(Data == 16575){
  //right side turn base
      base.attach(6);
      base.write(0,30);
      delay(3000);
    }
//    base turning left
    if(Data ==-16321){
     base.write(180,30);
    }

//shoulder turning down forward
    if(Data == 20655){
      shoulder.attach(7);
      shoulder.write(0,20);
      delay(3000);
    }
    
//    shoulder turning normal angle
    if(Data ==-10201){
        shoulder.write(90,20);
        delay(3000);
    }
//    shoulder turning backward
        if(Data == -20401){
        shoulder.write(180,20);
        delay(3000);
    } 
// arm open
    if(Data ==-2041){
      arm.attach(8);
      arm.write(90,20); 
      delay(3000);
    }

    
//    arm close
    if(Data == 12495){
        arm.write(0,20);
        delay(3000);
}
    if(Data ==-10201){
      shoulder.write(90,20);
      delay(3000);
    }




//when power button will be pressed, then  this entire process will run off.
      if(Data ==18615){
        base.attach(6);
        base.write(0,30);
        delay(3000);

        shoulder.attach(7);
        shoulder.write(0,20);
        delay(3000);

        arm.attach(8);
        arm.write(80,20);
        delay(3000);
        arm.write(0,20);
        delay(3000);

        shoulder.write(90,20);
        delay(3000);

        base.write(180,20);
        delay(3000);

        shoulder.write(0,20);
        delay(3000);
        
        arm.write(80,20);
        delay(3000);
        arm.write(0,20);
        delay(3000);

        shoulder.write(90,20);
        delay(3000);

        base.write(90,20);
        delay(3000);
        
    }
//    delay(1000);
  
  // put your main code here, to run repeatedly:
  }
}
