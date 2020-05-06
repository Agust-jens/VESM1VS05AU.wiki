1. I = 5V aflgjafa

   II = Þetta LED er tengdur við Arduino aðalflísinum og þú getur kveikt eða slökkt á honum þegar þú byrjar að skrifa kóða.

   III = Þú notar stafræna pinnaham þegar þú ert að fást við merki sem eru annað hvort "kveikt" eða "slökkt", svo sem LED, rofi, eða annar stafrænn IC. Analog inntak er notað þegar þú vilt lesa spennumöguleika af einhverju.

   IV = það stjórnar magnið sem afhentir álagið án þess að dreifa einhverjum sóunarkrafti.


2. **Pushbutton** [Tinkercad](https://www.tinkercad.com/things/6GMxIiLJNHg-glorious-luulia/editel?tenant=circuits)

   [tinkercad myndband](https://www.youtube.com/watch?v=xV30KIHQjLk) og  [verklegt myndband](https://www.youtube.com/watch?v=XPzH_758FYQ)
   
   I = Það kemur ekki ljós.

   II = Mynda hringrás

   III = https://github.com/Agust-jens/VESM1VS05AU/blob/master/lokaverk%20code


3. **Potenitometer** [Tinkercad](https://www.tinkercad.com/things/2FUCi6AVCDE-potentiometer)

   [tinkercad myndband](https://www.youtube.com/watch?v=jCRaqJahvWc) og [verklegt myndband](https://www.youtube.com/watch?v=x0jMQm9fWZs)
   
   I = Analog pinnarnir eru tengdar við Arduino analog til að digital converter ADC og breytir aðkomandi analog merki á milli 0V og 5V í ákveðnar tölur á milli 0-1023 (0 virkar líka).

   II = það kemur ofl lítið rafmagn í gegnum potentiometer (1.6 volts) og það er ekki nóg til að kveikja á ljósinu


4. **Serial Monitor** [Tinkercad](https://www.tinkercad.com/things/0KCh5rCNc2X-serial-monitor)

   [tinkercad myndband](https://www.youtube.com/watch?v=TFoBvvic7Pk) og [verklegt myndband](https://www.youtube.com/watch?v=n62mQa2FNy8)
   
   I = Með því að breyta serial begin þá ertu að breyta hversu mikið af inputs kemur á sekúndu. t.d. ef þú ert með 100 þá breytist serial monitorinn rosalega hægt en ef hann er 100.000 þá gerist það rosalega oft á sekúndu

5. **Photoresistor** [Tinkercad](https://www.tinkercad.com/things/0yRJG7NF8Ma-photoresistor)

   [tinkercad myndband](https://www.youtube.com/watch?v=dynFqHpLmpg) og [verklegt myndband](https://www.youtube.com/watch?v=vMBCrMoIxos)

   I = gefur okkur tölur á milli 0 og 1023, en analogWrite() commandið vill fá tölur á milli 0 og 255. Við getum leyst þetta með því að nota map() commandið. map mun breyta einu gildi yfir í annað gildi. Ef við segjum map() commandinu að fara frá gildinu 0-1023, yfir í sviðið 0-255, map() mun þá kreista stærra gildinu (0-1023) í minna gildið (0-255).


6. **Ultrasonic Distance Sensor** [Tinkercad](https://www.tinkercad.com/things/0BfeveURrny-ultrasonic-distance-sensor)

   [tinkercad myndband](https://www.youtube.com/watch?v=afhyaGRuxsk) og
   
   I = int distanceThreshold = 0;

      int cm = 0;

      long readUltrasonicDistance(int triggerPin, int echoPin) { pinMode(triggerPin, OUTPUT); // Clear the trigger 
      digitalWrite(triggerPin, LOW); delayMicroseconds(2); // Sets the trigger pin to HIGH state for 10 microseconds 
      digitalWrite(triggerPin, HIGH); delayMicroseconds(10); digitalWrite(triggerPin, LOW); pinMode(echoPin, INPUT); // 
      Reads the echo pin, and returns the sound wave travel time in microseconds return pulseIn(echoPin, HIGH); }

      void setup() { Serial.begin(9600);

      pinMode(2, OUTPUT); pinMode(3, OUTPUT); pinMode(4, OUTPUT); }

      void loop() { // set threshold distance to activate LEDs distanceThreshold = 350; // measure the ping time in cm cm 
      = 0.01723 * readUltrasonicDistance(7, 6); Serial.print(cm); Serial.print("cm, "); if (cm > distanceThreshold) { 
      digitalWrite(2, LOW); digitalWrite(3, LOW); digitalWrite(4, LOW); } if (cm <= distanceThreshold && cm > 
      distanceThreshold - 100) { digitalWrite(2, HIGH); digitalWrite(3, LOW); digitalWrite(4, LOW); } if (cm <= 
      distanceThreshold - 100 && cm > distanceThreshold - 250) { digitalWrite(2, HIGH); digitalWrite(3, HIGH); 
      digitalWrite(4, LOW); } if (cm <= distanceThreshold - 250 && cm > distanceThreshold - 350) { digitalWrite(2, HIGH); 
      digitalWrite(3, HIGH); digitalWrite(4, HIGH); } if (cm <= distanceThreshold - 350) { digitalWrite(2, HIGH); 
      digitalWrite(3, HIGH); digitalWrite(4, HIGH); } delay(100); }

   II = **Pin** er talan á hvaða arduino pinna þú vilt láta lesa púlsinn.

**Value** er hvernig tegund af púls þú vilt lesa, annaðhvort: HIGH eða LOW.

**Timeout** þarf ekki að nota en það er hversu margar míkrósekúndur þú vilt bíða þangað til að púlsinn byrjar 
        venjulega er hann settur á 1 sekúndu


7. **Light Theremin (hátalari og ljósviðnám)** [Tinkercad](https://www.tinkercad.com/things/l4a1jM6zIAK-light-theremin)

   I = duty cycle virkar þannig að hann sendir púls á einhverjum ákveðnum tíma og segjum eins og ég set hann á 60% þá sendir hann púls 60/100 sinnum eða 6 sinnum púls og svo 4 bil og svo aftur og aftur. svo getur þetta breyst með frequnzy og duty cycleið breytist eftir hversu nálægt þú ert frá t.d. einhverjum skynjara og því leingra sem þú ert í burtu hækkar tíðnin

   II = til að mæla tíðni með hversu oft hljóð aldan fer frak hja hverju sekúndu