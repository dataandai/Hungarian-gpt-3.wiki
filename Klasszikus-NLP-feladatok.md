# NLP feladatok

A klasszikus NLP feladatok közé sorolható például a névelemek keresése, szövege, tokenek osztályozása, melyekre rengeteg megoldás született. Némelyik ezek közül megközelíti, egyes esetekben túl is szárnyalja az emberi teljesítményt. Bővebben itt: https://paperswithcode.com/area/natural-language-processing
A következő példák megmutatják, hogy a HILANCO-GPTX modell hogyan tudja ezeket a feladatokat megoldani néhány példa bemutatása után:

### NER, vagy névelemek keresése: 
Ebben az esetben bekezdéseket mutatunk az eszköznek, melyekből személyneveket kell extrahálnia: A példa elfér a demo környezet 512 subword tokenes limitjében. Ez a negyede a modell kapacitásának.

_**Kiss Lajos-nak áldott békés élete volt, amíg nem nem jelent felesége, Fehér Mária egy kecskével. Kikötötték a szobában, de olyan büdös volt, hogy nem tudtak a szobában megmaradni. Éjjel nappal veszekedtek, egy hétig bírta a férfi, aztán kikötötte az állatot az istállóba. Annyira egymás idegeire mentek ezek után is, hogy a feleség egy éves világkörüli útra indult legjobb barátnőjével Balindo Zoéval. Egy év múlva visszatért a feleség egy kapitány emberrel, Kőhalmi Jánossal és kiszabadították kedvenc kecskéjét az istállóból. A feleség és a kecske újabb világkörüli útra indultak.**_
_**>> Kiss Lajos, Fehér Mária,Balindo Zoé, Kőhalmi János**_

_**Herkulest a görög mitológia szerint istenként tisztelték. Tinia és Uri gyermeke. Luppiter és Alcmene nászából származik. Az istenek átvétele szükségszerűen a görög mitológia komplett mítoszai is átkerültek a rómaiba, hiszen Pluto és Proserpina története másképp nem érthető meg, csak a mítoszkörnyezet adoptálásával. Így jutott el Rómába Héraklész is, aki a görög regék többségében szerepel. Itt Hercules lett a neve, ami viszont arra utal, hogy ismerték korábban is, csak nem tagolódott be a mitológiába. >> Herkules, Tinia, Uri, Luppiter, Alcmene, Pluto, Proserpina, Héraklész, Hercules**_

_**Az eredeti sorozat -, amelyet Pocket Monsters, vagy a nyugati országokban Pokémon (illetve "Pokémon: Szerezd meg hát mind!") címen jegyeznek -, Ash első napjával kezdődik, amikor megkapja élete első pokémonját. A játékban választható első pokémonoktól (Bulbasaur, Charmander, Squirtle) eltérően az animében Ash Pikachut kapja meg. Az első sorozat a két pokémon videójáték, a Pokémon Blue és Pokémon Red történetét követi nyomon a Kanto régióban. Ash-hez csatlakozik Brock, az ónvárosi terem edzője, és Misty, az azúrkék városi terem vezetőinek húga. Ash legnagyobb vetélytársa Oak professzor unokája, Gary. Ash-t egy eleinte veszélyesnek tűnő tolvajbanda, a Rakéta csapat is üldözőbe veszi, hogy elrabolják a különlegesnek és ritkának vélt Pikachuját.**_
_**>> Ash, Bulbasaur, Charmander, Squirtle, Pikachut, Brock, Misty, Oak, Gary**_

_**A Dead Kennedys egykori dobosa, D.H. Peligro vette át Irons helyét egy ideig, majd még ugyanabban az évben leváltotta Chad Smith. Rick Rubin producer által felügyelt 1991-es Blood Sugar Sex Magik lemezük az első áttörő sikerükké vált. Frusciante nem bírta a hirtelen jött sikert, és 1992-ben távozott a zenekarból az album turnéja közben. Miután Arik Marshall-lal befejezték a turnét, Jesse Tobias lett a gitárosuk pár hétig, majd őt váltotta Dave Navarro. >> D.H. Peligro, Irons,  Chad Smith, Rick Rubin, Frusciante, Arik Marshall, Jesse Tobias, Dave Navarro**_

_**A Dumbo 1941-ben bemutatott amerikai rajzfilm, amely Helen Aberson és Harold Pearl regénye alapján készült. A 4. Disney-film rendezője Ben Sharpsteen. Az animációs játékfilm producere Walt Disney. A forgatókönyvet Joe Grant és Dick Huemer írta, a zenéjét Frank Churchill és Oliver Wallace szerezte.>>Dumbo,  Helen Aberson, Harold Pearl, Ben Sharpsteen, Walt Disney, Joe Gran, Dick Huemer, Frank Churchill, Oliver Wallace**_

_**A Hotel Margaret egy Tihanyban lévő hotel, tulajdonosa Margaret asszony (Tóth Judit). A szálloda igazgatója Kozma Dénes (Epres Attila) lánya, Kíra (Pásztor Virág) 18. születésnapjára megszervezi a Like díjátadó gálát, melyre a legismertebb influenszereket jelölik. Kíra minden vágya találkozni Hackmannel. Az influenszerek megérkeznek a hotelbe, Dave (Adányi Alex), aki extrém sportolóként lett ismert. Betty Queen (Nyári Dia), ex-szépségkirálynő és beauty videókat csinál. Alexa (Staub Viktória), autókat tesztel és reklámoz. >>**_






