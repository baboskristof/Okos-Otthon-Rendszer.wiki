# **A rendszer célja**
A projekt célja, hogy egy egységes, központosított rendszer irányítsa otthonunkban a kívánt eszközöket, kiegészítőket.

# **Szükséges hardverek**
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

# **Szoftver**
## Raspberry Pi
### Első lépések
A Raspberry "**headless**" (monitor nélküli) módban fut, ennek a beállításáról [rengeteg útmutató](https://www.tomshardware.com/reviews/raspberry-pi-headless-setup-how-to,6028.html) van, így azt nem részletezem. 
Erre rá van telepítve egy **Flask webszerver** ([útmutató](https://projects.raspberrypi.org/en/projects/python-web-server-with-flask/0)), amihez persze kell Python, de az a Raspbian csomagban benne van.

### Mappa rendszer
A [Website](https://github.com/baboskristof/Okos-Otthon-Rendszer/tree/main/Website) mappában lévő fájlokat a `/var/www/` könyvtárban helyeztem el, ez az alapértelmezett webes mappája a Pi-nek.

### Python fájlok
A fő Python kód a `flaskapp.py` állományban helyezkedik el. Itt vannak létrehozva a különböző _routeok_, ebben van megoldva az _adatbázis-kezelés_, az Arduinoval való _serial kommunikáció_ és az _E-mail küldés_. A következő referenciákat követtem: 

* [Flask Quickstart](https://flask.palletsprojects.com/en/2.0.x/quickstart/)
* [Flask + SQLAlchemy (adatbázis)](https://flask-sqlalchemy.palletsprojects.com/en/2.x/quickstart/)
* [Raspberry Arduino Serial](https://roboticsbackend.com/raspberry-pi-arduino-serial-communication/)
* [Send E-mail with Python](https://realpython.com/python-send-email/#sending-your-plain-text-email)

A többi `.py` fájl a teszteléshez kellett, vagy kiegészítő függvények vannak benne.  
  
**FONTOS:** Az összes **html template** a `./templates`, illetve az összes **statikus fájl** (`javascript`, `css`, `bootstrap`, egyéb tartalmak - pl. képek) a `./static` mappában kell, hogy legyenek!  
**FONTOS:** Az **SQLAlchemy** installálásnál menjünk biztosra, hogy `python 3.x` környezetben vagyunk.  
**FONTOS:** A `flaskapp.py` fájlban a kódba van égetve az Arduino Mega COM portja, ám ez változik attól függően, hogy melyik USB portot használjuk. Ezt ellenőrizhetjük a `$ dmesg | grep tty` vagy az `ls /dev/tty*` paranccsal.

### Bootstrap, Sass
A **Bootstrap**et kétféleképp lehet importálni: belinkelve a `html <head>`-be, vagy letöltve. Én az utóbbit választottam a stabilitás miatt, erről is van [hivatalos útmutató](https://getbootstrap.com/docs/5.0/getting-started/introduction/). A `.css` fájlokat nem direktben módosítottam, hanem [Sass felhasználásával](https://getbootstrap.com/docs/5.0/customize/sass/) felülírtam.  
  
**FONTOS:** Sass fájlok szerkesztésekor érdemes auto update-t használni a `sass --watch x.scss x.css` paranccsal.

### JavaScript, AJAX
A `.js` fájlokban egyszerű event-based funkciók vannak, amit szintén könnyen meg lehet találni az interneten egy kis kereséssel. Valamint egy E-mail üzenet küldő rész is van benne (és a Python fájlban), ami jelez, ha x ideje be van kapcsolva egy adott eszköz.

## Arduino Fejegység (Master)
### Első lépések
Az Arduinot egy külön fejlesztői környezetben ([Arduino IDE](https://www.arduino.cc/en/software)) lehet felprogramozni egy `C/C++` típusú nyelven. Ennek az alapjaihoz a [Hivatalos oldalon](https://www.arduino.cc/en/Guide) lehet információt kapni - sok más online tutorial mellett.

### A kód
A Master Arduino egy nagyon egyszerű forwarding programmal rendelkezik, hiszen ez csak egy interfész a Raspberry és a többi Slave Arduino között. Természetesen ki lehet egészíteni úgy, hogy több HC-12 transciver modult is kezelni tudjon.

## Arduino modulok (Slave)
### Első lépések
A beállítás nagyon hasonlít a Master Arduinohoz, csak ezeknél külső könytárakat is használtam. A könytárak neve az `#include <LIB.h>` részben találhatók, és importálni a `Sketch -> Include Libraries -> Manage Libraries...` tab alatt lehet.

### A kód
Ez a része teljesen személyre szabott, én példának relék kezelését, egy DHT szenzor beolvasását és egy LED szalag vezérlését készítettem el. Ezek a különböző könytárak példáiból lettek összeválogatva kódrészletekből.