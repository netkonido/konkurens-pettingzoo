Állatsimogató
Ebben a feladatban egy kisállatsimogató leprogramozása a feladatod. A program elkészítése során a te feladatod tudni, hogy mely részeket és hogyan biztosítod, hogy párhuzamosan elérhetőek legyenek.

Alapfeladat (10 pont)
Készítsd el a Simulation osztályt, mely a programod belépési pontját tartalmazza. A program a működése során létrehoz egy PettingZoo objektumot, elindítja egy szálon, majd elindít 1000 Guest objektumot külön szálakon, oly módon, hogy egyszerre mindig csak 300 futhasson. (Azaz, a 301-edik szál csak akkor indulhat el, ha az első 300 feladatból legalább 1 már befejeződött.) A main program csak akkor állhat le, ha minden Guest és a PettingZoo -t futtató szál is leállt. Ekkor írja ki Simulation has finished.

Ebben a feladatban a Guest és PettingZoo osztályok még nem csinálnak szinte semmit. A Guest példányai induláskor meghívják a PettingZoo.enter(Guest) metódust, véletlenszerűen 100-120 ms-ot várakoznak, majd meghívják a PettingZoo.exit(Guest) metódust.

A PettingZoo indulás után várakozik 500 ms-ot, majd arra vár, hogy a megállási feltétele igaz legyen: nincs látogató az állatsimogatóban. Ezt 10 ms-onként ellenőtzi.

Állatok (10 pont)
A PettingZoo amikor működni kezd, létrehoz 3 kecske (Goat), 5 nyúl (Bunny) és 10 tengerimalac (GuineaPig) példányt. Mindegyik állatot egy külön szálon indítja el. Innentől a PettingZoo leállásnak az is feltétele, hogy az állatokat futtató szálak is álljanak le. Onnantól kezdve, hogy a PettingZoo.close() metódust meghívták az osztály legfeljebb 10 s-ot vár, hogy minden állat leálljon, majd erőszakkal állítja le őket.

Minden állat (Animal, az egyes állatok ősosztálya) működése során először a PettingZoo.stable változójában található (ami az istállót jelképezi), és véletlenszerűen dönti el (az Animal.shouldMove() metódus segítségével), hogy átmenjen-e a kifutó PettingZoo.runway változóba, vagy vissza a karámba. Ehhez a PettingZoo.move(Animal) függvényt használja. A függvény kiveszi az állatot az aktuális helyéről, és átteszi a másikba. Minden két lépés között az állat alszik véletlenszerűen 70-210 ms-ot a remainInPlace() metódus segítségével.

A Simulation osztály a vendégek elindítását követően 5 másodperccel később hívja meg a PettingZoo.close() metódust.

Ha az állatkert zárva van (PettingZoo.isOpen() visszatérési értéke false), akkor az állatok szála leállhat.

Vendégek (20 pont)
Vegyél fel a PettingZoo-ba egy foodSupply nevű voltozót, ami legfeljebb 10 darab egész számot tartalmazhat. A vendégek innen fognak állateleséget vásárolni. Érd el, hogy érkezési sorrendben tudd kiszolgálni a vendégeket ebből a változóból.

Módosítsd a Guest futási feltételét a következőek szerint:

a belépés után a PettingZoo.buyPetFood(int) metódus segítségével vesz valamennyi állateledelt. Paraméterül a saját türelem (patience) értékét adja át, és visszatérési értékként a megvásárolt állateledel mennyiségét kapja.
Ha ez nem egy pozitív szám, akkor kiírja a képernyőre: "I have nothing to do here és hazamegy. (Ne felejts el ilyenkor is kilépni a PettingZoo.exit(Guest) metódus segítségével.)
Ellenkező esetben feljegyzi a kapott értéket a saját változójába (food)
Mostantól addig tartózkodik a parkban, amíg az nyitva van (isOpen), vagy van nála étel (food > 0 ).
Minden lépése közt 50 ms-ot vár a standStill() metódus segítségével
Minden lépése során véletlenszerűen választ egy kifutón lévő állatot (pettingZoo.getRandomAnimal()), és ha hozzáfér (Animal.tryToAttach(Guest)), akkor elkezdi őt simogatni, és feljegyzi az állatot a currentAnimal változóba
Ha nem fér hozzá az állathoz kezdi előről a ciklust
Ha sikerült egy állat mellé állnia, akkor 100 ms-onként a következőket teszi
Ha még ott az állat (currentAnimal != null), és van nála étel (food > 0), akkor a shouldStay() metódus segítségével eldönti, hogy tovább simogat-e.
Ha igen, meghívja a printPet() függvényt (Figyelj arra, hogy közben az állat ne mehessen arrébb.)
Ha nem, akkor tovább áll, amihez meghívja az (Animal.detach(Guest)) metódust.
Figyelj arra, hogy a vizsgálat és a simogatás között az állat ne mehessen arrébb, de két vizsgálat között az állat is mozoghasson, ha akar!
írd meg a feed() függvényt, mely 1-el csökkenti a vendégnél lévő étel mennyiségét. Ha a vendégnél már nincs étel, akkor false értékkel, egyébként true értékkel tér vissza.
Írd meg a leave(Animal) függvényt, mely abban az esetben, ha a paraméter az éppen simogatott állat, akkor a currentAnimal értékét null-ra állítja.
Módosítsd az állatok logikáját a következőképpen:

Írd meg a tryToAttach(Guest) és a detach(Guest) függvényeket úgy, hogy az állat mindig nyilvántartsa, hogy éppen kik simogatják.
Az állat minden ciklusban próbál ételt kunyerálni a getFood() függvény segítségével, ami:
Egy véletlenszerű vendéget választ (getRandomGuest()), ha ez sikeres (a visszatéris érték nem null), akkor meghívja annak feed() függvényét. Az állat csak abban az esetben gondolkodik el a helyváltoztatásról (shouldMove()), ha a táplálkozás sikertelen. A feed() visszatérési értéke false.
Ha az állat arrébb megy, előtte az összes vendégén meghívja a leave(Animal) metódust, és minden vendégét eltávolítja a változóból, ahol azokat számontartotta.
A PettingZoo indítson el egy FoodProducer objektumot egy külön szálon (innentől megálláshoz ezt a szálat is be kell várnia.) Ez a szál amíg a park nyitva van (isOpen()) 10 ms-onként előállít egy új állateledel csomagot (createFood()), amit aztán átad a PettingZoo.addFood(int) metódusának.

Írd meg a PettingZoo.addFood(int) metódust úgy, hogy legfeljebb 100 ms-ig várjon arra, hogy legyen egy szabad hely a foodSupply változóban.

Doktor (10 pont)
A PettingZoo hozzon léptre egy Doctor objektumot, és indíts el egy külön szálon. Innentől a PettingZoo leállási feltétele arra is vár, hogy a Doctor végezzen. Az orvos a beteg állatokat tartsa nyilván egy listában. Minden lépésében ellenőrizze, hogy van-e még beteg állat, ha van kezdjen gyúgyítani. Ha nincs, akkor ellenőrzi, hogy nyitva van-e a park, és ha igen (és nincs beteg állat), akkor 1 másodpercre elalszik.

Ha egy beteg állatot feljegyeznek az addSickAnimal(Animal) metódus segítségével, akkor az orvos azonnal ébredjen fel (ha éppen alszik)
Ha az orvos épp gyógyít, akkor vegye ki a lista első elemét, meghívja a saját cure() metódusát, majd hívja meg az állaton a cured() metódust.
Amíg van kezelendő állat, az orvos nem alhat vissza
Módosítsd az Animal osztály logikáját úgy, hogy az állat minden sikeres táplálkozás után hívja meg agotSick() metódust, ami ha true értékkel tér vissza, akkor:

lecsatlakozik minden őt simogató vendégről
meghívja a PettingZoo.markSick(Animal) metódust
addig nem csinál semmit, amíg meg nem hívták rajta a cured() metódust.
amikor a cured() metódust meghívták, azonnal tovább dolgozik
Írd meg a PettingZoo.markSick(Animal) metódust úgy, hogy az hívja meg a paraméterül kapott állattal a Doctor.addSickAnimal(Animal) metódusát.