
# Analyseren

Voor de beste test resultaten heb ik 3 websites getest om een beter idee te krijgen van wat een snelle website is en wat een trage website is. Voor de snelle website heb ik gekozen om naar de [Runescape wiki](https://pagespeed.web.dev/analysis/https-runescape-wiki/bcoaubvwww?form_factor=desktop) te kijken. Voor de trage website heb ik naar [Angelfire](https://pagespeed.web.dev/analysis/https-www-angelfire-lycos-com/ov8n2ep3j7?form_factor=desktop) gekeken. De website die ik uitgebreid ga testen is die van [Riot games](https://pagespeed.web.dev/analysis/https-www-riotgames-com-en/i1z2sjyrsw?form_factor=desktop). Ik heb voor nu alle websites op desktop getest.

## Snelle website

Voor de snelle website heb ik de Runescape wiki getest. Ik heb dit gedaan zodat ik kan zien wat de waarden zijn van een snelle website. 1 seconde (of minder) laadtijd is goed voor een pagina. Zoals op de afbeelding hieronder te zien staat alles in het groen en zijn de laadtijden rond een seconde.

![image](https://user-images.githubusercontent.com/112861166/232757636-decd8822-c40d-4f6b-83b6-7aa165ab6658.png)

## Trage website

Hieronder heb ik gekeken naar de website van Angelfire. De laadtijden zijn rond de 4 seconden. Vergeleken met de snelle website is dit best traag.

![image](https://user-images.githubusercontent.com/112861166/232767305-a90c4c6f-6647-4f70-a002-fadec7cc91cb.png)


## Metric bevindingen Riot games

![image](https://user-images.githubusercontent.com/112861166/232772754-c8800216-6af3-4673-9b0f-42cd36f80bfe.png)

Nu ik een standaard heb voor wat snel is en wat langzaam voor een website, ben ik begonnen met het analyseren van de pagina aan de hand van de volgende metrics;

* Largest Contentful Paint (LCP)

* Cumulative Layout Shift (CLS)

* First Contentful Paint (FCP)

* Speed Index (SI)

* Total Blocking Time (TBT)


### Largest Contentful Paint (LCP)

Largest Contentful Paint of LCP wordt gebruikt om de preceived load speed te meten. Preceived load speed is hoe snel de pagina alle visuele content kan weergeven. De laadtijd van het grootste element wordt opgemeten, dit is de LCP tijd.

Riot scoort momenteel 2seconde op LCP. Dit is helemaal niet slecht maar het zou nog verbetert kunnen worden. Ze zouden dit kunnen verbeteren door de React componenten alvast server side te laden, waardoor de reactietijd van de server wordt verkort.

### Cumulative Layout Shift (CLS)

Met Cumulative Layout Shift of CLS kan je de visuele stabiliteit van de website testen. Bij visuele stabiliteit van de website wordt er gekeken naar de beweging van elementen. Ook wordt er gekeken of er (voor de gebruiker) onverwachte bewegingen zijn, of bewegingen die andere interacties blokkeren.

Riot heeft bij CLS een score van 0.12. Dit zou verbetert kunnen worden door de afbeeldingen een vaste grootte mee te geven, waardoor ze minder snel verspringen.

### First Contentful Paint (FCP)

First Contentful Paint wordt net als LCP gebruikt om de preceived load speed te meten. Preceived load speed is hoe snel de pagina alle visuele content kan weergeven. Bij FCP wordt alle content(svg, images, text) van de begin pagina geladen.

FCP staat in het groen met een score van 1,5 seconden wat betekent dat het door de test heen komt. Om de score nog meer te verbeteren zou er een bron verplaatst moeten worden. Op het moment is er een bron aanwezig die een stukje weergave blokkeert. 

### Speed Index (SI)

De Speed Index of SI wordt gebruikt om te meten hoelang het duurt voor de gebruiker de content te zien krijgt.

De SI tijd is op het moment 2,7 seconden, deze tijd kan naar beneden worden gebracht door een webp of svg bestand te gebruiken in plaats van de huidige png's.

### Total Blocking Time (TBT)

Wanneer de gebruiker een actie uitvoert (op een element klikt, hovert, ect) staat de website heel even stil om dit verzoek te verwerken. Total Blocking Time of TBT wordt gebruikt om de geblokkeerde tijd te meten. 

Het duurt op het moment 2,9 seconden om de javascript uit te voeren. Dit zou verminderd kunnen worden door kleinere payloads te gebruiker. Een JS payload is een pakket met data wat mee wordt gestuurd naar de server.

_Tip van Rosa_

"Een goede website heeft een laadtijd van onder de 2,5 seconden"



