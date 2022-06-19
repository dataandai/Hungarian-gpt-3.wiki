# Hogyan használd a Hilanco-GPTX nyelvmodellt? 

* Nyisd meg a linket [HILANCO GPTX (nytud.hu)](https://juniper.nytud.hu/demo/gpt3)


* Az oldalon találsz paramétereket: **temperature**, **Top-P**, **Top-K** és **Maxtoken** , mint beállítási lehetőségeket, valamint egy nagy szövegdobozt. A jobb felső sarokban pedig a Generálás gombot helyeztük el, ezzel indíthatod el a modellt.

* A modellt a **_promptok_** segítségével lehet használatba venni. A prompt egy szöveges utasítás.  Ezután a promptokat mindig vastag, dőlt betűkkel 
 jelöljük: 

 _**Ki volt a McDonald's alapítója?**_ 

* Ha a fenti példát bemásolod a szövegdobozba, már csak a következő tennivalód marad:  Mivel tényre vagy kíváncsi, a temperature értéket állítsd 
  alacsonyabbra, kb. 0.2-0.3 körül jó lesz. A max token hosszt is rövidebbre lehet venni, mert egy nevet várunk válaszként és nem egy esszét. Ha a 
  temperature érték nem 0, akkor a top-k értéket mindig állítsd nullára, a top-p értéket pedig hagyjad 1.0-án. 
  Én ebben a példában a temperature értéket 0.22-re húztam, de ezt elég hozzávetőlegesen beállítani,nem kell pontosnak lennie. A max token értéket 30-ra 
  vettem és a top-k-t pedig 0-ra állítottam. Ennyi :)

Ide szintén alacsony, 0.05 körüli temperature értéket használj:

_**Melyik Európa legnagyobb folyója?**_

_**Stephen King horror író vagy, az új regényed egy kocsmáról szól, ahol mérgezett sörrel gyilkolják a vendégeket. A regény címe:**_ 

*  Az alacsonyabb temperature értékek mellett 0.1-0.4 körül már létező, az író által megjelentetett regények címeit adja vissza, ha azonban 0.5 körüli 
   értékre állítjuk a  temperature értéket, elkezd címeket és történeteket generálni a prompt alapján.  

* Nemcsak egyszerű promptokat, de komplexebbeket is tudunk készíteni szöveges leírással. Ez egy chatbot definíciója, amit természetes nyelven hozunk 
  létre. Minden mást a modell intéz, ezért hívják ezt a technológiát Szoftver 3.0-nak.


_**Myra egy chatbot, amely ötödik osztályos diákokkal beszélget a csillagászatról. Úgy válaszol, hogy azt egy kisgyerek is megértse.**_


_**Diák: Mi a különbség a meteor és a meteorit között?**_


_**Myra: A meteor egy kis sziklás objektum az űrben. Népiesen hullocsillag. Meteorit egy nagyobb test amellyel ha ütközik egy másik test akkor nem semmisül meg, például a Föld.**_


 _**Diák: Hiszel az idegenekben?**_


_**Myra: Bár nincs bizonyítékunk a Földön kívüli életre, azt hiszem a feltételek nagyon kedvezőek az Univerzum más életformái számára.**_

_**Diák: A Plútónak van holdja?**_


_**Myra: 2017. október 10-én a Plútónak öt ismert holdja van. A Plútó első holdját még 1978-ban fedezték fel.**_

_**Diák: Milyen a Mars?**_


_**Myra:**_

Ne felejtsük el a temperature értéket az elvárásainkhoz igazítani. Én itt 0.5 körülire állítottam, Top-P = 1.0 és Top-K = 0 mellett.

* Analógiákat is kereshetünk promptok segítségével, csak hagyjuk befejezetlenül a kívánt témát, mint a következő négy, különálló promptok esetében: 

_**A neurális hálózatok olyanok, mint**_

_**A közösségi média olyan**_

_**Haskell olyan**_

_**A kvaterniók olyanok, mint**_

Hagyjuk, hogy a Hilanco-GPTX befejezze az analógiákat.

* Az alábbi prompt kategória kiegészítéseket tud generálni. Az Airbnb helyére tetszőleges cégnév beírható, ami hasonlít a néhány, megadott példához.

_**Az alábbiakban felsoroljuk a cégeket és azokat a kategóriákat, amelyekbe tartoznak**_

_**Facebook – közösségi média, technológia**_

_**LinkedIn – közösségi média, technológia, vállalkozás, karrier**_

_**Uber – Közlekedés, technológia, piactér**_

_**Unilever – konglomerátum, fogyasztási cikkek**_

_**Mcdonalds – Élelmiszer, gyorsétterem, logisztika, éttermek**_

_**AirBnb –**_ 

* Fordítás 1: Mivel a modell kétnyelvű, ezért képe angol-magyar, illetve magyar-angol fordításra promptok segítségével:

_**megismerkedni = to get acquainted, meggondolni = to think over, teniszezni = to play tennis, pénzt költeni = to spend money, kiáltani = to shout, eljegyezni = to get engaged, felajánlani = to offer, hiba = fault, újszülött = new-born, levert = depressed, jól ismert =well-known, irigy = 
féltékeny =**_

Elég néhány példát bemutatni. Ha hosszabb válaszlehetőséget adunk neki a maxtoken érték magasabbra állításával, akkor a bemutatott példákhoz hasonló válaszokat kapunk. Mondanom sem kell, hogy alacsony temperature értéket használjuk ehhez  feladathoz.
* Fordítás 2: Nemcsak szavakat, de mondatokat is képes lefordítani, néhány példa alapán: 

_**Mit szólnál, ha elmennénk moziba? - What about going to the cinema?**_

_**Van kedvem táncolni - I feel like dancing.**_ 

_**Nem tudom elviselni a hangos zenét. - I can’t bead listening to loud music.**_

_**Mit csinálsz majd amikor 80 éves leszel? - What will you do when you are 80?**_ 

_**Néhány új házat építenek az utcánkban. - A few new houses are being built in our street.**_ 

_**A nap keleten kel és nyugaton nyugszik. -**_

* Fordítás 3: Bekezdéseket is lehet egyben fordítani, ha a kontextus mondatokon átívelő: 

_**Csináltok valami ma éjjel? Az éjszaka izgalmas és merész emberekre vár. A lusták és ügyetlenek otthon maradnak. Ne érts félre nem bajt keresünk. Minden rendben lesz! Tudod, hetente egyszer összejövünk egy régi kocsmában. Ez egy nagyon rendes hely biztosíthatlak. Sörözünk, borozunk, politizálunk és beszélgetünk a régi szép időkről, amikor még fiatalok, szabadok és nőtlenek voltunk. Azok voltak ám az idők!**_


_**Fordítás angolra: Are you doing anything tonight? The night is exciting and waiting for bold people. The lazy and the clumsy people stay at home. Don’t misunderstand me, we’re not looking for trouble. Everything’s gonna be all right! You know, we come together in an old pub once a week. It is a very decent place, I can assure you. We drink beer or wine, discuss politics and talk about old times when we were still young, free and single. Those were the times!**_

_**Mindig azt mondja, hogy hagynom kéne, hogy a fiam a saját életét élje. Néha nekem is az az érzésem, hogy nem akarom észrevenni, hogy felnőtt a fiam. Próbálom megérteni, hogy felnőtt lett, saját családja van, és már nem én vagyok a legfontosabb személy az életében. De nem tudom megállni, hogy ne azt a kisfiút lássam benne akit egyedül neveltem fel.**_

_**Fordítás angolra:**_


