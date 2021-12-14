# Raspberry Pi
### Első lépések
A Raspberry "**headless**" (monitor nélküli) módban fut, ennek a beállításáról [rengeteg útmutató](https://www.tomshardware.com/reviews/raspberry-pi-headless-setup-how-to,6028.html) van, így azt nem részletezem. 
Erre rá van telepítve egy **Flask webszerver** ([útmutató](https://projects.raspberrypi.org/en/projects/python-web-server-with-flask/0)), amihez persze kell Python, de az a Raspbian csomagban benne van.

### Mappa rendszer
A [Website](https://github.com/baboskristof/Okos-Otthon-Rendszer/tree/main/Website) mappában lévő fájlokat a `/var/www/` könyvtárban helyeztem el, ez az alapértelmezett webes mappája a Pi-nek.

### Python fájlok
A fő Python kód a `flaskapp.py` állományban helyezkedik el. Itt vannak létrehozva a különböző _routeok_, ebben van megoldva az _adatbázis-kezelés_ és az Arduinoval való _serial kommunikáció_. A következő referenciákat követtem: 

* [Flask Quickstart](https://flask.palletsprojects.com/en/2.0.x/quickstart/)
* [Flask + SQLAlchemy (adatbázis)](https://flask-sqlalchemy.palletsprojects.com/en/2.x/quickstart/)
* [Raspberry Arduino Serial](https://roboticsbackend.com/raspberry-pi-arduino-serial-communication/)

A többi `.py` fájl a teszteléshez kellett, vagy kiegészítő függvények vannak benne.  
  
**FONTOS:** Az összes **html template** a `./templates`, illetve az összes **statikus fájl** (`javascript`, `css`, `bootstrap`, egyéb tartalmak - pl. képek) a `./static` mappában kell, hogy legyenek!  
**FONTOS:** Az **SQLAlchemy** installálásnál menjünk biztosra, hogy `python 3.x` környezetben vagyunk.  
**FONTOS:** A `flaskapp.py` fájlban a kódba van égetve az Arduino Mega COM portja, ám ez változik attól függően, hogy melyik USB portot használjuk. Ezt ellenőrizhetjük a `$ dmesg | grep tty` vagy az `ls /dev/tty*` paranccsal.

### Bootstrap, Sass
A **Bootstrap**et kétféleképp lehet importálni: belinkelve a `html <head>`-be, vagy letöltve. Én az utóbbit választottam a stabilitás miatt, erről is van [hivatalos útmutató](https://getbootstrap.com/docs/5.0/getting-started/introduction/). A `.css` fájlokat nem direktben módosítottam, hanem [Sass felhasználásával](https://getbootstrap.com/docs/5.0/customize/sass/) felülírtam.  
  
**FONTOS:** Sass fájlok szerkesztésekor érdemes auto update-t használni a `sass --watch x.scss x.css` paranccsal.

### JavaScript, AJAX
A `.js` fájlokban egyszerű event-based funkciók vannak, amit szintén könnyen meg lehet találni az interneten egy kis kereséssel.

