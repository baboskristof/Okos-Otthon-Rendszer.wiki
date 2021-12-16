# Hardver előkészítése
## Fejegység, Raspberry Pi
A rendszer vezérlőegysége a **Raspberry Pi** és az **Arduino Mega**. Az utóbbi a Pi USB portjából kap áramellátást, így csak a Raspberryt kell csatlakoztatni a hálózatra egy arra alkalmas (5V 2.4A micro USB) **táp** segítségével. Ez után a Raspberryt Ethernet (RJ-45) kábelen keresztül tudjuk csatlakoztatni a routerünkhöz. Más teendőnk nincs vele, egy percen belül elindul automatikusan a webszerver a számítógépen.

## Modulok
A rendszer moduljait az Arduino Nanok és azok kiegészítői alkotják. Ezeknek a tápellátásáról gondoskodni kell. A **mini USB csatlakozó** használata ajánlott, amelyet USB A-n keresztül akár egy számítógépbe, akár egy hálózati adapterbe tudunk kötni. Ez automatikusan csatlakozik másodperceken belül a fejegységhez, és vezérelni tudjuk a kiegészítőket, pl. a relét.  
  
Kiegészítők:
* Relé: A relé szabad oldalára tetszőleges eszközt köthetünk 250V 10A-ig. A kapcsolandó eszköz negatív kábelét megszakítva az egyik felét a COM-ba (középső), másik felét pedig az NO/NC-be rögzítsük attól függően, hogy alap állapotban szeretnénk, hogy folyjon áram, vagy sem. (Az NO javasolt, ilyenkor a jel hatására kapcsol be az eszköz.)
* LED szalag: Nagyobb tejesítményű LED szalagnál külön tápellátást kell biztosítani. Ezen kívül fontos odafigyelni, hogy az Arduino 5V-os feszültséget ad le, és sok LED 12V-os!
* Hőmérséklet szenzor: A megadott pin-be csatlakoztatás után automatikusan működik.

## A programokkal működő kapcsolási rajzok
### Master Arduino
![master schema](https://github.com/baboskristof/Okos-Otthon-Rendszer/blob/main/Master-arduino/schema_bb.png)

***

### Slave Arduino
![slave schema](https://github.com/baboskristof/Okos-Otthon-Rendszer/blob/main/Slave-arduino/schema_bb.png)

# Szoftver használata
A szoftver kezelése nagyon egyszerű felhasználóként, hiszen minden program automatikusan elindul. Nekünk csak annyi a dolgunk, hogy megkeressük a Raspberry Pi IP-címét (ezt a router DHCP listájában találjuk meg), és a böngészőnk címsorába beírjuk, hogy `[ip-cím]:5000`. Ekkor betöltődik a kezdőképernyő, ahol vezérelni tudjuk a különböző eszközeinket **(2)**, megtekinthetjük az automatikusan frissülő hőmérséklet szenzor által mért adatot **(3)** illetve a dinamikusan változó energia fogyasztásunkat **(1)**.  

A rendszer automatikusan küld egy e-mailt, ha az egyik eszköz túl hosszú ideig van bekapcsolva. Ezt fejlesztőként a programban lehet állítani, hogy mely eszközökre legyen érvényes, és mennyi idő után küldjön üzenetet.  

![website](https://github.com/baboskristof/Okos-Otthon-Rendszer/blob/main/Website/Designs/example.png)