int mode = 0;
int buton = 0;

void setup() {

pinMode(11, OUTPUT);

pinMode(12, INPUT);

delay(5000);

}

void loop() {
  if (digitalRead(12) == HIGH)
  {

   mode = 1;

  }
  
  
  if(mode = 1)
  {
digitalWrite(11, HIGH);   
  delay(1000);                       
  digitalWrite(11, LOW);    
  delay(1000);                    
} 
}

