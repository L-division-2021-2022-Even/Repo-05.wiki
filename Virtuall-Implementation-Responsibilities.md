|Sl.no|Subsystem|Responsibility|
|-----|---------|--------------|
|1|Body|Rahul and Sahil|
|2|Legs and claws|Neha and Maanasi|


## c. Algorithm/Code
void setup()<br/>
{<br/>
 Serial.begin(9600);<br/>
 pinMode(9,INPUT);<br/>
 pinMode(13,OUTPUT);<br/>
 pinMode(5,OUTPUT);<br/>
 pinMode(6,OUTPUT);<br/>
 pinMode(7,OUTPUT);<br/>
 pinMode(8,OUTPUT);<br/>
}<br/>

void loop()<br/>
{<br/>
 int state=digitalRead(9);<br/>
 if(state==0)<br/>
{<br/>
 digitalWrite(13,HIGH);<br/>
 Serial.println("OBSTACLE DETECTED");<br/>
}<br/>
else if(state==1)<br/>
{<br/>
 digitalWrite(13,LOW);<br/>
 Serial.println("NO OBSTACLE DETECTED");<br/>
 digitalWrite(5,HIGH);<br/>
 digitalWrite(6,LOW);<br/>
 digitalWrite(7,LOW);<br/>
 digitalWrite(8,LOW);<br/>
 delay(3);<br/>

 digitalWrite(5,LOW);<br/>
 digitalWrite(6,HIGH);<br/>
 digitalWrite(7,LOW);<br/> 
 digitalWrite(8,LOW);<br/>
 delay(3);<br/>

 digitalWrite(5,LOW);<br/>
 digitalWrite(6,LOW);<br/>
 digitalWrite(7,HIGH);<br/>
 digitalWrite(8,LOW);<br/>
 delay(3);<br/>

 digitalWrite(5,LOW);<br/>
 digitalWrite(6,LOW);<br/>
 digitalWrite(7,LOW);<br/>
 digitalWrite(8,HIGH);<br/>
 delay(3);<br/>
}<br/>
}<br/>


## d. Bill of Materials
|Sl.No|Material|Specifications|Cost|
|-----|--------|--------------|-----|
|1|
|2|
|3|