# Natív komponens
## Memória analízis
A valgrind eszköz használatával lefuttattuk a natív komponenst invalid és valid inputokkal. 

A következő kimenetet kaptuk minden esetben (helyenként több alloc-kal és free-vel de ezek száma mindig megegyezett):
![valgrind](https://user-images.githubusercontent.com/47641590/143583858-f9d185a4-326b-467a-a12f-1ff6898a0710.PNG)

## Dinamikus tesztelés
A /Nativ/caffs/invalid/ mappában található teszt fájlok úgy lettek elkészítve, hogy a bennük található adatok ne feleljenek meg a CAFF formátum leírásának. A fálokat a CAFF feldolgozón átfuttatva azt várjuk, hogy a program futása valamilyen hibával leálljon és ezt a feldolgozó jelezze.

A következő kivételeket kaptuk az egyes esetekben (minden teszteset hibás fájlt jelzett):
![nativ teszt fájlok](https://github.com/kovilevi98/IT_security/raw/main/images/image12.png.png)