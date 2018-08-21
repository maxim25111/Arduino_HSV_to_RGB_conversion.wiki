Welcome to the Arduino_HSV_to_RGB_conversion wiki!
`
  float h, v, s;
  float f, p, q, t;
  float r, g, b;
  int ri, gi, bi;


void setup()
{
  Serial.begin(9600);
  
  pinMode(6, OUTPUT);
  pinMode(9, OUTPUT);
  pinMode(5, OUTPUT);
   
  h = 0; v = 0.05; s = 1.0;
 
}
  int j;
  
void loop()
{
  if ( j <= 359 )
  {
  j = j + 10;
  h = j;
  Serial.print(" j = "); Serial.println(j);
  //delayMicroseconds(100);
    delay(1000);
  }
  else
  {
    j = 0;
    h = j;
    delay(1000);
  }

  
    h /= 60; // sector 0 to 5
  Serial.println(h);
    int i = int(h);
  Serial.println(i);
  
    f = h - i; // factorial part of h
    p = v * (1 - s);
    q = v * (1 - s * f);
    t = v * (1 - s * (1 - f));
     
    switch(i) {
        case 0:
            r = v;
            g = t;
            b = p;
            break;
     
        case 1:
            r = q;
            g = v;
            b = p;
            break;
     
        case 2:
            r = p;
            g = v;
            b = t;
            break;
     
        case 3:
            r = p;
            g = q;
            b = v;
            break;
     
        case 4:
            r = t;
            g = p;
            b = v;
            break;

        case 5:
            r = v;
            g = p;
            b = q;
            break;
     
        default: // case 6:
            r = v;
            g = t;
            b = p;
    }

  
  ri = r * 255;
  gi = g * 255;
  bi = b * 255;

  Serial.print(" r = "); Serial.println(ri);
  Serial.print(" g = "); Serial.println(gi);
  Serial.print(" b = "); Serial.println(bi);
  
  //ri = 255 - int(ri);
  //gi = 255 - int(gi);
  //bi = 255 - int(bi);
  

  
  analogWrite(6, ri);
  analogWrite(9, gi);
  analogWrite(5, bi);
}
`