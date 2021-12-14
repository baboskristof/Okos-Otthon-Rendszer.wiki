## Linux alapú számítógép
Az egyszerűség kedvéért egy Raspberry Pi 3B+ modellt  használtam fel erre a célra.  
  
Előnyei:
* Hordozható
* Kis helyen elfér
* Ethernet, USB port
* Könnyű vele dolgozni

Hátrányai:
* Nagyobb igény esetén nem elég gyors processzor, kevés memória
* Hűtés nélkül gyorsan túlmelegedik

## Arduino fejegység
A slave Arduinok és a Raspberry Pi között ez adja az interfacet. Emiatt fontos, hogy egy robosztus, akár több HC-12 modullal kommunikáló mikrokontrollert használjunk fel, ez esetben egy Arduino Mega-t.

## Irányítható modulok
Bár a projektben csak egy ilyen modult készítettem el (HC-12 modulok hiányában), elméletben bármennyit fel lehet használni. A modul összetevői egy **Arduino Nano**, egy **HC-12 transciver** és bármilyen opcionális eszköz, pl. relé, LED szalag, servo motor.