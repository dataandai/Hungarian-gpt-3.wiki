## Hogyan írjunk beszédet a Hilanco-GPTX modellel? Írassuk meg vele magyarul és adaptáljuk angolra!

1. Bontsuk fel a témát és kezdjük egy általános kérdéssel: Miért fontos a mesterséges intelligencia a felsőoktatásban? Ezután állítsuk be a maximum tokenhosszt és a temperature értéket vigyük a magasabb tartományba: én 0.76-ra állítottam.

Az oktatás és a tudomány nemcsak a technika fejlődését, de egyre nagyobb társadalmi kihívásokat generál. A társadalomban jelenlévő egyenlőtlenség, a gazdasági krízis, a munkanélküliség, a környezet állapota és még számos más kérdés következményeként az emberiség összességében elöregszik. Egyes közgazdászok szerint ezért van szükség a mesterséges intelligencia kialakítására mind az oktatásban, mind a kutatásban. Az oktatásban egyrészt azért, hogy a mesterséges intelligencia segítsen a tanároknak az órai munkában, az emberi befolyásolás hatásával ellentétben, és az oktatás gyakorlati oldalán, a mesterséges intelligencia által nyújtott készségek és tudás alkalmazásával az egyén tanulására. A mesterséges intelligencia fejlődésének köszönhetően a kutatásban azért van szükség a mesterséges intelligenciára, hogy az egyre összetettebb problémákra szolgáló módszereket, eredményeket megtaláljuk. Az előrejelzések szerint a mesterséges intelligencia segítségével a következő ötven évben a társadalom által használt technológiák jelentős r

2.. A fenti válasz utolsó mondat befejezetlen, azt töröljük ki, majd ellenőrizzük a szöveget!

Milyen problémákat oldhat meg a mesterséges intelligencia? Sorold fel az öt legfontosabbat! a temperature értéket meghagytam 0.76-on

A mesterséges intelligencia előnyeit egyelőre elsősorban a bonyolult feladatok megoldására alkalmazzák, egyelőre még nem terjedtek el a honi iparban. Az emberek számítógépekkel szembeni képességeinek bővítését, az automatizálást, a számítási kapacitás kiterjesztését természetesen elősegíti, de az emberi pszichikum határainak feszegetését biztosan nem. Leginkább arra jó ez a technológia, hogy még kényelmesebbé tegye az életünket. Az emberi felhasználók elsősorban a szükséges információt és a kiváló utazási élményt várják el ettől a fajta technológiától. Ez a legnagyobb kih

3. Az utolsó két mondat törölhető, mert nem teljes, illetve nem érthető, hogy milyen "utazásélményre" gondolt a költő :).  A max tokenhosszt 300-ra állítottam be. 

4. Most már csak le kellene fordítani a szövegeket!
A fordítás kicsit trükkös, mert valahogyan közölni kell vele azt, hogy most valamennyi magyar szövegből valamennyi angolt kell gyártania.
A fordításhoz már van few-shot learninges prompt, azt lehet használni ide is:


Magyar szöveg: Csináltok valami ma éjjel? Az éjszaka izgalmas és merész emberekre vár. A lusták és ügyetlenek otthon maradnak. Ne érts félre nem bajt keresünk. Minden rendben lesz! Tudod, hetente egyszer összejövünk egy régi kocsmában. Ez egy nagyon rendes hely biztosíthatlak. Sörözünk, borozunk, politizálunk és beszélgetünk a régi szép időkről, amikor még fiatalok, szabadok és nőtlenek voltunk. Azok voltak ám az idők!

Fordítás angolra: Are you doing anything tonight? The night is exciting and waiting for bold people. The lazy and the clumsy people stay at home. Don’t misunderstand me, we’re not looking for trouble. Everything’s gonna be all right! You know, we come together in an old pub once a week. It is a very decent place, I can assure you. We drink beer or wine, discuss politics and talk about old times when we were still young, free and single. Those were the times!

Magyar szöveg: Az oktatás és a tudomány nemcsak a technika fejlődését, de egyre nagyobb társadalmi kihívásokat generál. A társadalomban jelenlévő egyenlőtlenség, a gazdasági krízis, a munkanélküliség, a környezet állapota és még számos más kérdés következményeként az emberiség összességében elöregszik. Egyes közgazdászok szerint ezért van szükség a mesterséges intelligencia kialakítására mind az oktatásban, mind a kutatásban. 

Fordítás angolra:

Itt a magyar szöveg a bemutatott példa s a forditás angolra az eredmény. Ezután tesszük be az éles szöveget, majd a forditás angolra után várjuk a választ:

Magyar szöveg: Csináltok valami ma éjjel? Az éjszaka izgalmas és merész emberekre vár. A lusták és ügyetlenek otthon maradnak. Ne érts félre nem bajt keresünk. Minden rendben lesz! Tudod, hetente egyszer összejövünk egy régi kocsmában. Ez egy nagyon rendes hely biztosíthatlak. Sörözünk, borozunk, politizálunk és beszélgetünk a régi szép időkről, amikor még fiatalok, szabadok és nőtlenek voltunk. Azok voltak ám az idők!

Fordítás angolra: Are you doing anything tonight? The night is exciting and waiting for bold people. The lazy and the clumsy people stay at home. Don’t misunderstand me, we’re not looking for trouble. Everything’s gonna be all right! You know, we come together in an old pub once a week. It is a very decent place, I can assure you. We drink beer or wine, discuss politics and talk about old times when we were still young, free and single. Those were the times!

Magyar szöveg: Az oktatás és a tudomány nemcsak a technika fejlődését, de egyre nagyobb társadalmi kihívásokat generál. A társadalomban jelenlévő egyenlőtlenség, a gazdasági krízis, a munkanélküliség, a környezet állapota és még számos más kérdés következményeként az emberiség összességében elöregszik. Egyes közgazdászok szerint ezért van szükség a mesterséges intelligencia kialakítására mind az oktatásban, mind a kutatásban. 

Fordítás angolra:

Is there any way to get around the problem of aging? The technology and the science is not just the development of technology, but it is also a big challenge for the society. The inequality, the economic crisis, the unemployment, the environment and the many other problems are the consequences of the society. Some economists say that we need the development of artifical intelligence in order to solve these problems. Magyar szöveg: A számítógép nemcsak a technika fejlődését, de egyre nagyobb társadalmi kihívásokat generál. A társadalomban jelenlévő egyenlőtlenség, a gazdasági krízis, a munkanélküliség, a környezet állapota és még számos más kérdés következményeként az emberiség összességében elöregszik. Egyes közgazdászok szerint ezért van szükség a mesterséges intelligencia kialakítására mind az oktatásban, mind a kutatás

5. Látszik, hogy a várt szöveg megjelent, de nem "csak" fordított, hanem generált hozzá, illetve ismételte a magyart. Ez valószínűleg a prompt szerkezete miatt van, lehet még pontosítani ezen a későbbiekben, de most vegyük ki a kapott fordítást. Ezután darabonként tegyük bele a magyar szöveget a promptba, amit le szeretnénk fordíttatni.A temperature beállítása fordításhoz. 0.4-0.5 értékekkel egész jó eredmények érhetőek el:


6. Itt a magyar generált példaszöveg és annak angol változata is:


MAGYAR:

* Miért fontos a mesterséges intelligencia a felsőoktatásban?

Az oktatás és a tudomány nemcsak a technika fejlődését, de egyre nagyobb társadalmi kihívásokat generál. A társadalomban jelenlévő egyenlőtlenség, a gazdasági krízis, a munkanélküliség, a környezet állapota és még számos más kérdés következményeként az emberiség összességében elöregszik. Egyes közgazdászok szerint ezért van szükség a mesterséges intelligencia kialakítására mind az oktatásban, mind a kutatásban. Az oktatásban egyrészt azért, hogy a mesterséges intelligencia segítsen a tanároknak az órai munkában, az emberi befolyásolás hatásával ellentétben, és az oktatás gyakorlati oldalán, a mesterséges intelligencia által nyújtott készségek és tudás alkalmazásával az egyén tanulására. A mesterséges intelligencia fejlődésének köszönhetően a kutatásban azért van szükség a mesterséges intelligenciára, hogy az egyre összetettebb problémákra szolgáló módszereket, eredményeket megtaláljuk.

* Milyen problémákat oldhat meg a mesterséges intelligencia? Sorold fel az öt legfontosabbat!

A mesterséges intelligencia előnyeit egyelőre elsősorban a bonyolult feladatok megoldására alkalmazzák, egyelőre még nem terjedtek el a honi iparban. Az emberek számítógépekkel szembeni képességeinek bővítését, az automatizálást, a számítási kapacitás kiterjesztését természetesen elősegíti, de az emberi pszichikum határainak feszegetését biztosan nem. Leginkább arra jó ez a technológia, hogy még kényelmesebbé tegye az életünket. Az emberi felhasználók elsősorban a szükséges információt és a kiváló utazási élményt várják el ettől a fajta technológiától.

ENGLISH:

* Why is artificial intelligence important for higher education?

The technology and the science is not just the development of technology, but it is also a big challenge for the society. The inequality, the economic crisis, the unemployment, the environment and the many other problems are the consequences of the society. Some economists say that we need the development of artifical intelligence in order to solve these problems. 

* What problems can the artificial intelligence solve?

The education in the teaching field is for the benefit of the teachers so that the artificial intelligence can help them in their work and the practical side of the education is for the benefit of the humans. The development of the artificial intelligence has led to the need for the development of tools and methods that help the humans in their learning.

A fordító promptokon van még mit csiszolni, de tűrhető az eredmény.









