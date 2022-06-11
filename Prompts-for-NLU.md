# A következő promptok az NLU -natural language understanding- területén használhatóak: #



_**Az alma  hiányzik az asztalról:**_

_**Válasz1:   Alma**_


_**Több gyöngyre van szükségünk**_
_**Válasz 1:  Gyöngy**_


_**Szükségem van 20 kg uborkára.**_
_**Válasz1: uborka**_
_**Válasz2: 20kg**_

_**35 kg málnát rendeltek.**_

_**Válasz1: málna**_
_**Válasz2: 35 kg**_


_**Rendeltem 2 kg szőlőt és 3 kg mangót.**_

_**Válasz1: szőlő, mangó**_
_**Válasz2: 2 kg, 3 kg**_

_**Holnapra kell rendelnem 3 kg hagymát.**_

_**Válasz1: hagyma**_
_**Válasz2: 3 kg**_

_**Holnap 2 kg almát kell rendelnem.**_

_**Válasz1: alma**_
_**Válasz2: 2 kg**_

_**30 kg sárgarépát fogunk rendelni.**_

_**Válasz1: sárgarépa**_
_**Válasz2: 30 kg**_

_**Holnap 2 kg almát kell rendelnem.**_

_**Válasz1: alma**_
_**Válasz2: 2 kg**_

_**Öt darab tojásgyümölcs van a kosárban.**_

_**Válasz1: tojásgyümölcs**_
_**Válasz2: 5 darab**_

_**Már vásároltam 5 kg banánt a gyerekeimnek.**_

Másold be a fenti promptot a szövegmezőbe és vedd alacsonyabbra a temperature paraméter értékét, kb 0.2 körülire. 
A max token hosszát állítsd rövidebbre, ha hosszabbra hagyod, akkor a válasz után példákat fog generálni. Ennyi példa elég ahhoz, hogy a zöldség/gyümölcs/mennyiség témakörökben megjelenő mondatokból kinyerje a lényeges információt. Egy jointBERT NLU-t ehhez fine-tuningolni kell és többezer bemutató példamondatra van hozzá szükség. 
