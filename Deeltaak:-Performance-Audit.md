# Deeltaak: Performance Audit 💯

## Inleiding 🚀 
Voor deze leertaak test ik de website van het bedrijf waar mijn vader werkt, namelijk: [Sensitech](https://www.sensitech.com/en/)

## Lighthouse test - mobile 💡
### Resultaat
<img width="750" alt="Image" src="https://github.com/user-attachments/assets/16c006b5-fcfd-4264-8d18-39c6f77af825"/>

## Diagnostische gegevens 📈

### Problemen ⛔️
### De onderstaande tabel geeft de belangrijkste prestatie-uitdagingen weer.



**Problemen**
De impact van code van derden beperken <br>
**Betekenis**
Externe scripts (zoals van Google Fonts, YouTube, of advertentienetwerken) kunnen je site vertragen of de performance negatief beïnvloeden. <br> <br>
Oplossing: <br>
1.Laad ze alleen als het echt nodig is

2.Gebruik async of defer bij <script>-tags

3.Host kritieke scripts (zoals fonts) zelf als dat kan
<br> <br>

**Problemen**
De impact van code van derden beperken <br>
**Betekenis**
Externe scripts (zoals Google Fonts, YouTube, tracking scripts) kunnen je site vertragen.
Oplossing: laad ze alleen als het écht nodig is, gebruik async of defer, en host zelf waar mogelijk.
<br> <br>


| Problemen | Betekenis | Oplossing |
|---------|---------|---------|
| Verwijder bronnen die de weergave blokkeren Potentiële besparing van 900 ms | Sommige CSS- of JS-bestanden vertragen het tonen van je pagina. |  laad alleen wat echt nodig is meteen (bijv. inline CSS), en stel de rest uit (async/defer voor JS)
|
| Primaire threadbewerkingen minimaliseren | Je JavaScript-code houdt de browser te lang bezig, waardoor de pagina traag reageert.  | splits grote JS-taken op in kleinere stukjes, gebruik async/await, en vermijd zware loops of rekenwerk in de main thread.   |
| Rij 2   | Meer    | Data    |
| Rij 2   | Meer    | Data    |
| Rij 2   | Meer    | Data    |
