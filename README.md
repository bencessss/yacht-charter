Géring Bence Vincze Laszló -- web -- git
Gyenis Gergo -- jira
Imhof Mark -- ai dokumentacio git



#  Yacht Charter Marketplace

Ez a webalkalmazás egy modern, reszponzív luxusyacht-kereső és -bérlő platform, amely lehetővé teszi a felhasználók számára a világ legexkluzívabb szuperyachtjainak böngészését, szűrését és kezelését.

---

## A Weboldal Lényege és Célja

A projekt célja egy olyan átlátható és könnyen használható piactér biztosítása, ahol a leendő bérlők gyorsan megtalálhatják a számukra ideális yachtot a Földközi-tengeren vagy a Karib-térségben. 

Az oldal teljes CRUD (Create, Read, Delete) funkcióval rendelkezik a kliensoldalon, így az adatbázis dinamikusan bővíthető és módosítható.

---

##  Főbb Funkciók

* ** Összetett Szűrés és Keresés:**
  * Szűrés helyszín alapján (Földközi-tenger, Karib-tenger).
  * Minimális vendégkapacitás (Guests) és kabinszám (Cabins) szerinti szűrés.
  * Dinamikus találati számláló.

* ** Yacht Részletek Megtekintése (Modal):**
  * Bármelyik yacht kártyájára kattintva felugró ablakban (Modal) jelennek meg a részletes adatok: pontos hosszúság, építő/gyártó, évjárat, árak és kapacitás.
  * Közvetlen ajánlatkérési lehetőség.

* ** Új Yacht Hozzáadása (Form & Validáció):**
  * Új yacht felvétele a rendszerbe egy egyedi felugró űrlapon keresztül.
  * **Kötelező mező validáció:** Üres név megadása esetén a rendszer figyelmeztető hibaüzenetet jelenít meg.

* ** Elem Törlése:**
  * Bármelyik yacht eltávolítható a listából a kártyákon található törlés gombbal, amely biztonsági megerősítést (`confirm`) kér a törlés előtt.

---

##  Használt Technológiák

* **HTML5:** Szemantikus felépítés.
* **Tailwind CSS:** Reszponzív, kártyás és rácsos (Grid) elrendezés, modern dizájn.
* **JavaScript (ES6+):** DOM-kezelés, tömbműveletek (`filter`, `unshift`), felugró ablakok logikája és eseménykezelés.
* **FontAwesome:** Ikonok a könnyebb navigációért.

---

##  Használat és Futtatás

1. Töltsd le vagy klónozd a repository-t.
2. Nyisd meg az `index.html` fájlt bármelyik modern webböngészőben.
3. *Nincs szükség külön backend szerverre vagy telepítésre, a kód azonnal fut a böngészőben!*
