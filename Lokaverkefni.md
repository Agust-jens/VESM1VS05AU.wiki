1. I = 5V aflgjafa

   II = Þetta LED er tengdur við Arduino aðalflísinum og þú getur kveikt eða slökkt á honum þegar þú byrjar að skrifa kóða.

   III = Þú notar stafræna pinnaham þegar þú ert að fást við merki sem eru annað hvort "kveikt" eða "slökkt", svo sem LED, rofi, eða annar stafrænn IC. Analog inntak er notað þegar þú vilt lesa spennumöguleika af einhverju.

   IV = það stjórnar magnið sem afhentir álagið án þess að dreifa einhverjum sóunarkrafti.


****2. Pushbutton
   
   I = Það kemur ekki ljós.

   II = til að mynda hringrás

   III = https://github.com/Agust-jens/VESM1VS05AU/blob/master/lokaverk%20code


3. ****Potenitometer
   
   I = Analog pinnarnir eru tengdar við Arduino analog til að digital converter ADC og breytir aðkomandi analog merki á milli 0V og 5V í ákveðnar tölur á milli 0-1023 (0 virkar líka).

   II = það kemur ofl lítið rafmagn í gegnum potentiometer (1.6 volts) og það er ekki nóg til að kveikja á ljósinu


4. ****Serial Monitor
   
   I = Með því að breyta serial begin þá ertu að breyta hversu mikið af inputs kemur á sekúndu. t.d. ef þú ert með 100 þá breytist serial monitorinn rosalega hægt en ef hann er 100.000 þá gerist það rosalega oft á sekúndu

5. ****Photoresistor

   I = gefur okkur tölur á milli 0 og 1023, en analogWrite() commandið vill fá tölur á milli 0 og 255. Við getum leyst þetta með því að nota map() commandið. map mun breyta einu gildi yfir í annað gildi. Ef við segjum map() commandinu að fara frá gildinu 0-1023, yfir í sviðið 0-255, map() mun þá kreista stærra gildinu (0-1023) í minna gildið (0-255).


6. ****Ultrasonic Distance Sensor
   
   I = e. capacitor virkar eins og battery hann getur haldið inni í sér rafmagni og svo sent það út í ákveðnu magmi og á akveðnum tíma.

   II = servo motor var notaður fyrst í fjærstýrða bíla og er meira notað næuna í róbota og þessu mótor hefur bara verið notaður í það og er frekar góður í því en það er hægt að breyta honum í 360* en það er aðeins meiri vinna


7. ****Light Theremin (hátalari og ljósviðnám)
   I = duty cycle virkar þannig að hann sendir púls á einhverjum ákveðnum tíma og segjum eins og ég set hann á 60% þá sendir hann púls 60/100 sinnum eða 6 sinnum púls og svo 4 bil og svo aftur og aftur. svo getur þetta breyst með frequnzy og duty cycleið breytist eftir hversu nálægt þú ert frá t.d. einhverjum skynjara og því leingra sem þú ert í burtu hækkar tíðnin

   II = tíðni er mæld með hversu oft hljóð alda fer fram hjá hverja sekúndu