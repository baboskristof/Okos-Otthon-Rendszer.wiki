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
  
**FONTOS:** Ha a HC-12 nem az Arduino Vcc pinjéből kap áramot, akkor össze kell kötni a táp és az Arduino **GND** pinjeit!  
**FONTOS:** Alapértelmezett módban az Arduino **reseteli önmagát** új Serial kapcsolat létrehozásakor. Ezt ki kehet küszöbölni egy 120 Ohmos ellenállással a RESET és az 5V pinek között, de mivel a `flaskapp.py` csak egyszer nyitja ki a portot, és úgy is hagyja, ez nem okoz problémát.

## Irányítható modulok
Bár a projektben csak egy ilyen modult készítettem el (HC-12 modulok hiányában), elméletben bármennyit fel lehet használni. A modul összetevői egy **Arduino Nano**, egy **HC-12 transciver** és bármilyen opcionális eszköz, pl. relé, LED szalag, servo motor.  