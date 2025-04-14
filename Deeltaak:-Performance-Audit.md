# Deeltaak: Performance Audit 💯

## Inleiding 🚀 
Voor deze leertaak test ik de website van het bedrijf waar mijn vader werkt, namelijk: [Sensitech](https://www.sensitech.com/en/)

## Lighthouse test - mobile 💡
### Resultaat
<img width="750" alt="Image" src="https://github.com/user-attachments/assets/16c006b5-fcfd-4264-8d18-39c6f77af825"/>

## Diagnostische gegevens 📈

### Problemen ⛔️
### De onderstaande tabel geeft de belangrijkste prestatie-uitdagingen weer.


| Problemen | Betekenis | Oplossing |
|---------|---------|---------|
| Verwijder bronnen die de weergave blokkeren Potentiële besparing van 900 ms | Sommige CSS- of JS-bestanden vertragen het tonen van je pagina. |  laad alleen wat echt nodig is meteen (bijv. inline CSS), en stel de rest uit (async/defer voor JS)
| Primaire threadbewerkingen minimaliseren | Je JavaScript-code houdt de browser te lang bezig, waardoor de pagina traag reageert.  | splits grote JS-taken op in kleinere stukjes, gebruik async/await, en vermijd zware loops of rekenwerk in de main thread.   |
| De impact van code van derden beperken   | Externe scripts (zoals van Google Fonts, YouTube, of advertentienetwerken) kunnen je site vertragen of de performance negatief beïnvloeden.    | Laad ze alleen als het echt nodig is   |
| LCP-element (grootste weergave met content) |  Het moment waarop het grootste zichtbare element (zoals een grote afbeelding of tekstblok) op je scherm volledig geladen is.  | Afbeeldingen te optimaliseren (bijv. WebP gebruiken), Lazy loading toepassen op niet-kritieke content, CSS en fonts snel inladen en Server response time te verkorten |
| Vermijd een overmatig grote DOM  | Langzame laadtijd, trage interacties, hogere geheugengebruik | Vermijd diepe nesting (te veel <div> in <div>), Hergebruik componenten slim, Verwijder onnodige elementen en gebruik CSS efficiënt om opmaak te regelen, niet extra HTML |
| Beperk niet-gebruikte css|  Je laadt CSS die niet wordt gebruikt op de huidige pagina, wat zorgt voor langere laadtijden en onnodige bytes.  | erwijder ongebruikte CSS-regels (handmatig of met tools zoals PurgeCSS of in frameworks als Tailwind)  |


### Goede uitkomste 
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


### Desktop
### Resultaat
<img width="750" alt="Image" src="https://github.com/user-attachments/assets/916f5182-0a98-47e1-82f1-7f716d4e4124"/>

## Verschillen tussen mobile en desktop Lighthouse test


