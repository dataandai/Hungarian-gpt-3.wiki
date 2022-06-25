# NLP feladatok temperature = 0.05 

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



## [CoNLL2003_NER](https://github.com/sz128/slot_filling_and_intent_detection_of_SLU/tree/master/data/CoNLL2003_NER)   temperature = 0.03
_**CRICKET:O -:O LEICESTERSHIRE:B-ORG TAKE:O OVER:O AT:O TOP:O AFTER:O INNINGS:O VICTORY:O .:O <=> NULL**_
_**LONDON:B-LOC 1996-08-30:O <=> NULL**_
_**West:B-MISC Indian:I-MISC all-rounder:O Phil:B-PER Simmons:I-PER took:O four:O for:O 38:O on:O Friday:O as:O Leicestershire:B-ORG beat:O Somerset:B-ORG by:O an:O innings:O and:O 39:O runs:O in:O two:O days:O to:O take:O over:O at:O the:O head:O of:O the:O county:O championship:O .:O <=> NULL**_
_**Their:O stay:O on:O top:O ,:O though:O ,:O may:O be:O short-lived:O as:O title:O rivals:O Essex:B-ORG ,:O Derbyshire:B-ORG and:O Surrey:B-ORG all:O closed:O in:O on:O victory:O while:O Kent:B-ORG made:O up:O for:O lost:O time:O in:O their:O rain-affected:O match:O against:O Nottinghamshire:B-ORG .:O <=> NULL**_
_**After:O bowling:O Somerset:B-ORG out:O for:O 83:O on:O the:O opening:O morning:O at:O Grace:B-LOC Road:I-LOC ,:O Leicestershire:B-ORG extended:O their:O first:O innings:O by:O 94:O runs:O before:O being:O bowled:O out:O for:O 296:O with:O England:B-LOC discard:O Andy:B-PER Caddick:I-PER taking:O three:O for:O 83:O .:O <=> NULL**_
_**Trailing:O by:O 213:O ,:O Somerset:B-ORG got:O a:O solid:O start:O to:O their:O second:O innings:O before:O Simmons:B-PER stepped:O in:O to:O bundle:O them:O out:O for:O 174:O .:O <=> NULL**_
_**Essex:B-ORG ,:O however:O ,:O look:O certain:O to:O regain:O their:O top:O spot:O after:O Nasser:B-PER Hussain:I-PER and:O Peter:B-PER Such:I-PER gave:O them:O a:O firm:O grip:O on:O their:O match:O against:O Yorkshire:B-ORG at:O Headingley:B-LOC .:O <=> NULL**_
_**Hussain:B-PER ,:O considered:O surplus:O to:O England:B-LOC 's:O one-day:O requirements:O ,:O struck:O 158:O ,:O his:O first:O championship:O century:O of:O the:O season:O ,:O as:O Essex:B-ORG reached:O 372:O and:O took:O a:O first:O innings:O lead:O of:O 82:O .:O <=> NULL**_
_**By:O the:O close:O Yorkshire:B-ORG had:O turned:O that:O into:O a:O 37-run:O advantage:O but:O off-spinner:O Such:B-PER had:O scuttled:O their:O hopes:O ,:O taking:O four:O for:O 24:O in:O 48:O balls:O and:O leaving:O them:O hanging:O on:O 119:O for:O five:O and:O praying:O for:O rain:O .:O <=> NULL**_
_**At:O the:O Oval:B-LOC ,:O Surrey:B-ORG captain:O Chris:B-PER Lewis:I-PER ,:O another:O man:O dumped:O by:O England:B-LOC ,:O continued:O to:O silence:O his:O critics:O as:O he:O followed:O his:O four:O for:O 45:O on:O Thursday:O with:O 80:O not:O out:O on:O Friday:O in:O the:O match:O against:O Warwickshire:B-ORG .:O <=> NULL**_
_**He:O was:O well:O backed:O by:O England:B-LOC hopeful:O Mark:B-PER Butcher:I-PER who:O made:O 70:O as:O Surrey:B-ORG closed:O on:O 429:O for:O seven:O ,:O a:O lead:O of:O 234:O .:O <=> NULL**_
_**Derbyshire:B-ORG kept:O up:O the:O hunt:O for:O their:O first:O championship:O title:O since:O 1936:O by:O reducing:O Worcestershire:B-ORG to:O 133:O for:O five:O in:O their:O second:O innings:O ,:O still:O 100:O runs:O away:O from:O avoiding:O an:O innings:O defeat:O .:O <=> NULL**_
_**Australian:B-MISC Tom:B-PER Moody:I-PER took:O six:O for:O 82:O but:O Chris:B-PER Adams:I-PER ,:O 123:O ,:O and:O Tim:B-PER O'Gorman:I-PER ,:O 109:O ,:O took:O Derbyshire:B-ORG to:O 471:O and:O a:O first:O innings:O lead:O of:O 233:O .:O <=> NULL**_
_**After:O the:O frustration:O of:O seeing:O the:O opening:O day:O of:O their:O match:O badly:O affected:O by:O the:O weather:O ,:O Kent:B-ORG stepped:O up:O a:O gear:O to:O dismiss:O Nottinghamshire:B-ORG for:O 214:O .:O <=> NULL**_
_**They:O were:O held:O up:O by:O a:O gritty:O 84:O from:O Paul:B-PER Johnson:I-PER but:O ex-England:B-MISC fast:O bowler:O Martin:B-PER McCague:I-PER took:O four:O for:O 55:O .:O <=> NULL**_
_**By:O stumps:O Kent:B-ORG had:O reached:O 108:O for:O three:O .:O <=> NULL**_
_**CRICKET:O -:O ENGLISH:B-MISC COUNTY:I-MISC CHAMPIONSHIP:I-MISC SCORES:O .:O <=> NULL**_
_**LONDON:**_



## Szentiment elemzés a HuLU HuSST https://github.com/nytud/HuSST/   segítségével. temperature = 0.04. Érdemes megnézni, hogy a példák alapján milyen saját példamondatokat generál :) 

{

        "Sent_id": "dev_12",

        "Sent": "A film olyan, mintha meglévő helyzetekből és más filmek karaktereiből lenne összefűzve.",

        "Label": "negative"
   
 },
   
 {

        "Sent_id": "dev_13",

        "Sent": "Ha élvezed, hogy megjutalmaz egy forgatókönyv, amely azt feltételezi, hogy nem vagy túl okos, akkor a Vérmunka neked való.",

        "Label": "negative"

    },

    {

        "Sent_id": "dev_14",

        "Sent": "A Minden nap baj bizonyos értelemben siker, de nehéz egy ilyen rideg és halott filmet szeretni.",

        "Label": "neutral"
  
  },

    {

        "Sent_id": "dev_15",

        "Sent": "A film bensőséges és ennélfogva merészebb, mint az eredeti elképzelés, amely meghatározza a film produkciós dizájnját.",

        "Label": "positive"
   
 },
  
  {
        "Sent_id": "dev_16",

        "Sent": "Egy jó szándékú erőfeszítés, amit még mindig túlságosan leterhel a színész szokatlan érzékenysége arra, hogy a legkomolyabb érzelmi lényeget bármilyen szintű hozzáférhetőséggel megjelenítse.",

        "Label": "neutral"

    },

    {

        "Sent_id": "dev_17",

        "Sent": "Egy családbarát film, amely végül nagyon keveset tesz a fantáziadús alapötletével.",

        "Label": "neutral"

    },

    {
        "Sent_id": "dev_18",

        "Sent": "Egy elszánt pillantás a francia forradalomra arisztokraták szemén keresztül.",

        "Label": "positive"

    },

    {

        "Sent_id": "dev_19",

        "Sent": "Tom Shadyac egy kicsit többet tanult Adams rendezése óta, de még mindig minden ponton addig időzik, amíg a leglassabb néző is 
felfogja.",

        "Label": "neutral"

    },

    {

        "Sent_id": "dev_20",

        "Sent": "Úgy jön le, mint egy kifinomult, visszafogott 102 perces reklámfilm, amely egybe gyúrja a vállalkozói buzgalmat az elégedett ügyfelek beszámolóival.",

        "Label": "negative"

    },

    {

        "Sent_id": "dev_21",

        "Sent": "Egy gyors iramú, csillogó, de rendkívül buta darab.",

        "Label": 


