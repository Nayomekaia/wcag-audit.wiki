# WCAG AUDIT van de nos website

Ik heb gekozen om de nos website te testen sinds het steeds normaler word om het nieuws online te lezen of te bekijken.
In mijn onderzoek gaan we er achterkomen of mensen met een tijdelijke of permanente beperking net zo goed de website kunnen gebruiken als mensen zonder een beperking.

## LIGHTHOUSE TEST

Eerst heb ik een lighthouse test gedaan, hier kwam uit dat de nos website [95% toegankelijk](https://i.postimg.cc/bNLgd8F1/Scherm-afbeelding-2024-10-15-om-16-20-34.png) is

uit de lighthouse test blijkt dat de nos website een paar nadelige onderdelen heeft namelijk;

1). **contast** : 
Voor veel gebruikers is tekst met weinig contrast moeilijk of onmogelijk te lezen. Bij de nos website word rood als kleur gebruikt bij het hoveren over een link tekst. Rood is een kleur die slechtziende of mensen met kleurenblindheid niet goed zien. Hierbij zou nos dit kunnen veranderen naar blauw. deze kleur kunnen zowel slechtzienden en mensen met kleurenblindheid goed zien.

Oplossing in code,

HTML: alle links in een <a zetten 

CSS: 

a {
    color: black;
}

a:hover {
    color: blauw; 
}


2).**Kopelementen worden NIET weergegeven in aflopende volgorde**
hierdoor is de website onoverzichtelijk voor mensen die speech tekst gebruiken en word het moeilijk om sneller het specifiek onderwerp waar de gebruiker naar op zoek is te vinden. dit kan veranderd worden door h1 t/m h6 te gerbuiken en verschillende frontsize te gebruiken. ook kunnen ze voor de informatie eronder een p gebruiken of artikle inplaats van een h2 of h3. h1 heeft de grootste front size en h6 de kleinste.door deze wijziging word h1 eerst uitgesproken daarna h2 en zo veder en word de speechtekst dus duidelijker. 

Oplossing in code 

html 

{h1} titel {h1/}

{h2} subtitel {h2/}

{p} tekst {/p}

css 

h1 {
    font-size: 2em; ( Grootste kop )
}

h2 {
    font-size: 1.75em;
}

h3 {
    font-size: 1.5em;
}

h4 {
    font-size: 1.25em;
}

h5 {
    font-size: 1em;
}

h6 {
    font-size: 0.5em; (Kleinste kop )
}

de nos website heeft 95% op toegankelijk gescoord dus dit betekend dat er ook heel veel goede uitkomsten waren 
hieronder een paar punten wat de nos website wel goed deed.

1) knoppen hebben een toegankelijk naam of vorm
dit zorgt ervoor dat het duidelijk is waar je heen gaat als je op een knop drukt wat de website toegankelijk maakt voor mensen met een beperking 

2) links hebben een duidelijke naam
dit zorg ervoor dat als er schermlezers gebruikt word het duidelijk is waar ze heen gaan wat de site toegankelijk maakt voor bijvoorbeeld blinden 

3) Lijsten bevatten alleen {li}-elementen en elementen voor scriptondersteuning 
Schermlezers hebben een specifieke manier waarop lijsten aangekondigd word . Met een juiste lijststructuur verbetert de uitvoer van schermlezers waardoor de website toegankelijk is voor mensen die schermlezers gebruiken.

### HANDMATIGE TEST

**keyboard navigatie test**
de nos keyboard navigatie is goed te gebruiken, je start met de keuze inhoud of menu. 
het navigeert je op goede volgorde door de website heen namelijk van boven naar onder en vanuit links naar rechts.
het enige wat mij op viel is dat als de gebruiker het "laaste nieuws" wil bekijken of lezen de navigatie eerst door de gehele website moet gaan om uiteindelijk bij het kopje "laaste nieuws" te komen. dit zorg ervoor dat het heel lang duurt al zou de gebruiker alleen willen weten wat het "laaste nieuws" is. 

er is gebruik gemaakt van tabindex="0" (focust op dit bij de tab-toets )
en tabindex="-1" (zorg ervoor dat bij de tab-toets dit element word overgeslagen)
in beide gevallen op de juiste manier gebruikt. het focust op alle kopjes en niet op on nodige onderwerpen.



screen reader test

in de code van de nos site is er niet gebruikt gemaakt van alt="" waardoor alle afbeeldingen opgenoemd worden inplaats van het overslaan van de afbeelding door de screenreader. de meeste mensen die screenreaders gebruiken zijn blind hierbij is het benoemen dat er een afbeelding staat nutteloos. hierbij heeft de nos ook nog is de alt-tekst een benaming gegeven waarbij de afbeelding niet bescreven word maar een random titel gekregen heeft zoals "async" dit word voorgelezen en hier heeft de gebruiker van de screenreader dus niks aan. 

er is allen een aria-label gebruikt voor "hoofdnavigatie", dit maakt de site toegankelijk omdat het duidekijk is aangegeven waar de hoofnavigatie zit zonder dat er tekst op de site staat

er is een aria-hidden gebruikt in de code, dit zorgt ervoor dat dit specifieke element niet voorgelezen word. in dit geval maakt het de website toegankelijker doordat de aria-hidden symbolen zijn. dus de symbolen worden niet opgenoemd. 

de website heeft een goede structuur voor screenreaders alleen zoals ik eerder zei, het kopje "laaste nieuws" word als laaste benoemd waardoor de screenreader eerst de hele website benoemt voordat het op het kopje beindigd. wat verveled kan zijn wanneer de gebruiker hier specifiek naar op zoek is. 


interactive elements test
bij de nos website zijn er veel interactieve elementen deze zijn duidelijk aangegeven met de v=hover element. hierbij als het element klikbaar is veranderd deze van kleur ook word er bij de screenreader aangegeven dat dit een link is. kortom op dit onderdeel is de nos website geslaagd 

headings and landmarks test

voor screenreaders is de nos website duidelijk ingericht. het enige wat ik opmerkte is dat de p ook werd voorgelezen dit maakt het minder overzichtelijk omdat je veel tekst gelijk hoort waardoor je de kopjes moeilijk uitelkaar kan halen of eigenlijk te veel informatie binnen krijgt. titels of kopjes alleen benoemen is overzichtelijker

