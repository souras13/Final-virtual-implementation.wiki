### Interaction aspect details
Here, in this sprint we make the movement of bot in horizontal direction.In order to achieve this we used DC motor.
The horizontal movement is achieved by rack and pinion mechanism. The pinion moves with the help of DC motors that is mounted on the rack. Now the DC motors moves horizontally in both directions to and fro.


### Program
void setup()

{ 

pinMode(10,OUTPUT);

pinMode(11,OUTPUT);

pinMode(12,OUTPUT);

pinMode(13,OUTPUT);

}

void loop()

{

digitalWrite(10,LOW);

digitalWrite(11,HIGH);

digitalWrite(12,HIGH);

digitalWrite(13,LOW);

delay(200);

digitalWrite(10,HIGH);

digitalWrite(11,LOW);

digitalWrite(12,LOW);

digitalWrite(13,HIGH);

delay(200);

digitalWrite(10,LOW);

digitalWrite(11,LOW);

digitalWrite(12,LOW);

digitalWrite(13,LOW);

delay(200);
}

### Subsystem photo