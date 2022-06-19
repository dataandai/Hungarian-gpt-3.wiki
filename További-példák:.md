## Absztraktív összegzés a kétnyelvű modellel, egy klasszikus példa:   

* * Max token szám 100 és a temperature = 0.09, mert faktuális adatra kérdezünk


_**Summarize this for a second-grade student:**_

_**Jupiter is the fifth planet from the Sun and the largest in the Solar System. It is a gas giant with a mass one-thousandth that of the Sun, but two-and-a-half times that of all the other planets in the Solar System combined. Jupiter is one of the brightest objects visible to the naked eye in the night sky, and has been known to ancient civilizations since before recorded history. It is named after the Roman god Jupiter.[19] When viewed from Earth, Jupiter can be bright enough for its reflected light to cast visible shadows,[20] and is on average the third-brightest natural object in the night sky after the Moon and Venus.**_

## TL DR prompt    temperature 0 és 0.5 között

**A neutron star is the collapsed core of a massive supergiant star, which had a total mass of between 10 and 25 solar masses, possibly more if the star was especially metal-rich.[1] Neutron stars are the smallest and densest stellar objects, excluding black holes and hypothetical white holes, quark stars, and strange stars.[2] Neutron stars have a radius on the order of 10 kilometres (6.2 mi) and a mass of about 1.4 solar masses.[3] They result from the supernova explosion of a massive star, combined with gravitational collapse, that compresses the core past white dwarf star density to that of atomic nuclei.**

**Tl;dr**


## Táblázat generátor    temperature = 0.85

_**A two-column spreadsheet of top science fiction movies and the year of release:**_

_**Title|  Year of release**_




## CSS kód generátor, beírod a színt és az azt körülító szöveget és vissazadja a hexát.  A temperature nem 0, hanem nulla közeli kis szám legyen. Pl 0.08
_**The CSS code for a color like a blue sky at dusk:**_

_**background-color in HEX: #**_


_**The CSS code for a color like green forest:**_
 _**background-color: #**_


Itt látszik, hogy a modell tudja a CSS kódokat, de sokat téveszt. 


## Készíts lista promptokat!:  temperature=0.4  0.5 körül, próbálj ki különböző temperature értékeket

_**Sorold fel egy listában a Naprendszer bolygóit: 1.:**_

_**Sorold fel az 5 legnagyobb magyar várost: 1.:**_

_**Sorold fel Európa három legmagasabb hegycsúcsát: 1.:**_



## Számsorozatok:    A prompt abból áll, hogy a max hossz beállítása után be kell írni a pozitív egész számokat egyesével. A kérdés, mikortol folytatja. 
itt elvárható lenne a temperature = 0, de a temperature = 0.02 sokkal jobban követi a mintát.
 
  _**1 2 3 4**_

_**10 8 6 4 2 0 -2 -4 -6- -8 -10**_


## Analogy maker temperature = 0.78

_**Life is like a box of chocolates, you never know which you're going to get. A tie-fighter is like**_


