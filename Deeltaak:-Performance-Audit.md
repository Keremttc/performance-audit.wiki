# Deeltaak: Performance Audit 💯

## Inleiding 🚀 
Voor deze leertaak test ik de website van het bedrijf waar mijn vader werkt, namelijk: [Sensitech](https://www.sensitech.com/en/)

## Lighthouse test - mobile 💡
### Resultaat
<img width="750" alt="Image" src="https://github.com/user-attachments/assets/16c006b5-fcfd-4264-8d18-39c6f77af825"/>

## Diagnostische gegevens 📈

### Problemen ⛔️
### De onderstaande tabel geeft de belangrijkste prestatie-uitdagingen weer.


| Problemen | Betekenis | 
|---------|---------|
| Verwijder bronnen die de weergave blokkeren Potentiële besparing van 900 ms | Sommige CSS- of JS-bestanden vertragen het tonen van je pagina. |  
| Primaire threadbewerkingen minimaliseren | Je JavaScript-code houdt de browser te lang bezig, waardoor de pagina traag reageert.  | 
| De impact van code van derden beperken   | Externe scripts (zoals van Google Fonts, YouTube, of advertentienetwerken) kunnen je site vertragen of de performance negatief beïnvloeden.    |
| LCP-element (grootste weergave met content) |  Het moment waarop het grootste zichtbare element (zoals een grote afbeelding of tekstblok) op je scherm volledig geladen is.  | 
| Vermijd een overmatig grote DOM  | Langzame laadtijd, trage interacties, hogere geheugengebruik | 
| Beperk niet-gebruikte css|  Je laadt CSS die niet wordt gebruikt op de huidige pagina, wat zorgt voor langere laadtijden en onnodige bytes.  | 


### Goede uitkomsten ✅
### Onderstaande tabel laat de passed audits zien.

| Passed audits | Betekenis| 
|---------|--------------|
| Gebruikt HTTPS    | Alle sites moeten worden beschermd met HTTPS, zelfs sites die geen gevoelige gegevens verwerken.   | 
| Vermijdt beëindigde API's| Beëindigde API's worden uiteindelijk verwijderd uit de browser.       |   
| Vermijdt cookies van derden | Chrome gaat over op een nieuwe functionaliteit waarmee gebruikers kunnen kiezen om te browsen zonder cookies van derden. |
| Staat toe dat gebruikers content in invoervelden plakken     | Voorkomen dat invoer kan worden geplakt is een slechte gewoonte voor de gebruikerservaring en verzwakt de beveiliging door wachtwoordmanagers te blokkeren.     |
| Vermijdt verzoeken om de geolocatierechten bij laden van pagina    | Gebruikers wantrouwen of raken in de war van sites die vragen om hun locatie zonder context. Overweeg het verzoek in plaats daarvan te koppelen aan gebruikershandelingen. |
| Vermijdt verzoeken om de meldingsrechten bij laden van pagina  | Gebruikers wantrouwen of raken in de war van sites die vragen om meldingen zonder context te versturen. Overweeg het verzoek in plaats daarvan te koppelen aan gebruikersgebaren. | 
| Geeft afbeeldingen weer met een juiste beeldverhouding  | De weergaveafmetingen van afbeeldingen moeten overeenkomen met de natuurlijke beeldverhouding.  |
| Levert afbeeldingen met de juiste resolutie  | De natuurlijke afmetingen van de afbeelding moeten in verhouding zijn tot het weergaveformaat en de pixelratio om de helderheid van de afbeelding te maximaliseren.  |
| Bevat een <meta name="viewport">-tag met width of initial-scale  | Met een <meta name="viewport"> wordt je app niet alleen geoptimaliseerd voor formaten van mobiele schermen, maar wordt ook [een vertraging van 300 milliseconden voor gebruikersinvoer](https://developer.chrome.com/blog/300ms-tap-delay-gone-away/?utm_source=lighthouse&utm_medium=lr) voorkomen.  |
| Document gebruikt leesbare lettergrootten 100% leesbare tekst  | Lettergrootten kleiner dan 12 pixels zijn te klein om leesbaar te zijn en leiden ertoe dat mobiele bezoekers met hun vingers moeten zoomen voordat ze de tekst kunnen lezen.   |

### Desktop
### Resultaat
<img width="750" alt="Image" src="https://github.com/user-attachments/assets/916f5182-0a98-47e1-82f1-7f716d4e4124"/>

## Verschillen tussen mobile en desktop Lighthouse test/Waarom desktop beter scoort:


* Desktop First Contentful Paint is sneller dan op mobile. Binnen een halve seconde is al iets zichtbaar.
* Veel render-blocking resources - op mobiel gebeurt dit meer dan op desktop
* Snelheid op desktop is beter
* Veel grote afbeeldingen die langer laden op desktop

### Mobile

<img width="750" alt="Image" src="https://github.com/user-attachments/assets/ab467053-869a-4e3f-8b2a-ed8b64563375"/>

### Desktop

<img width="750" alt="Image" src="https://github.com/user-attachments/assets/a6e7818d-e881-41b0-8858-251317edf1f8"/>

## Verschillen tussen PageSpeed Insights en Lighthouse test

### Mobile

* Score op Lighthouse: 81

### Desktop

* Score op Lighthouse: 100




