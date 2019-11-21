Ik heb geprobeerd om zo functioneel mogelijk mijn code te schrijven door mijn code in een paar functie te schrijven. Elke functie doet return zodat de data mee kan gaan tussen de functies.
Ik heb data gebruikt van onze klas om  het opschonen opdracht te maken omdat voor mijn concept zijn e data die ik nodig heb schoon.

## Data format 
De data die ik heb is csv bestand om het data te kunnen opschonen moest ik eerst de data omzetten naar json bestand en data heb ik gedaan door een [converter](http://www.convertcsv.com/json-to-csv.htm) te gebruiken.
Nadat ik de css bestand naar een json bestand heb omgezet, heb ik de json bestand toegevoegd aan mijn files in mijn project. voor privacy heb ik deze bestand in mijn gitignore neergezet. 

## Data opschonen 

Eerst heb fetch gedaan voor de json bestand 
en een functie gepoept ```getUglyData(data)``` die de data meekrijgt als parameter.
``` javascript
(function request() {
    fetch("enquete.json")
        .then(function (response) {
            return response.json();
        })
        .then(function (data) {
            getUglyData(data);
        });
})();
```
```getUlydata``` function  pakt de variabel die ik nodig heb van de data die ik ga opschonen in deze opdracht
Ik heb ```.map ```methode gebruikt om een loopt te maken die de variabel pakt van de json bestand(all data).
Deze functie doet een return deze return is een functie``` niceData(data)```;
```javascript
function getUglyData(jsonObj) {
    const data = jsonObj
        .map(item => item["Kleur haar (HEX code)"]);
    return niceData(data);
}
```
Nadat ik de variabel heb gepakt van de data heb ik een functie geschreven die data opschoont ```niceData(data)```.
Deze functie maakt gebruik van ```.map``` methode om door de alle data van de variabel die ik gekozen heb te lopen.
Daarna heb ik ```.toString()``` methode gebruikt omdat in de data zijn er data die numeriek is. ik heb dat gedaan zodat ik ```.toUpperCase()``` methode kan gebruiken.
Ik heb```.toUpperCase()``` methode gebruikt omdat ik een regex heb gebruikt die alleen maar oppercase letters accepteert. Op deze manier zorgde ik dat mijn resultaat hoog is.
```javascript

function niceData(data) {
    const dataString = data.map(item => item
        .toString()
        .toUpperCase()
    )
    return transformData(dataString)
}
```
Om de data te schonen en te filteren heb ik ```.filter()``` en ```.test()``` methoden gebruikt. ```.filter()```methode checkt op alle data of er iets in is en neemt de data die de test past van ```.test() ``` methode op de regex. 
Deze regex is hexcode color regex.
Nadat ik de data heb gefilterd wilde ik ```#``` toevoegen bij de data die geen ```#``` heeft zodat mij  resultaat consistent kan zijn.
Om dat te doen heb ik ```.map()``` gebruikt om door de gefilterd data te lopen. Daarna heb ik ```.charAt()``` methode gebruikt om de eerste character te kunnen selecteren en te checken of die een ```#``` is of niet. deze check heb ik gedaan door ```? :``` te gebruiken. Als er geen ```#``` is heb ik de ```#``` toegevoegd aan het begin van elke item van de gefilterd data anders zet ik de item terug.

```javascript
function transformData(data) {
    const newData = data
        .filter(item => item !== "" && (/^((0x){0,1}|#{0,1})([0-9A-F]{8}|[0-9A-F]{6})$/).test(item))
        .map((char) => char.charAt(0) !== "#" ? item = "#" + char : char);
    return newData
}
```

resultaat:

* 0 "#915B05"
* 1 "#955F20"
* 2 "#3D2314"
* 3 "#CB9A49"
* 4 "#513723"
* 5 "#B0780D"
* 6 "#EBDBC7"
* 7 "#A88473"
* 8 "#2E0707"
* 9 "#3C2B1C"
* 10 "#FAF0BE"
* 11 "#1A1B16"
* 12 "#5F5D43"
* 13 "#FAF0BE"
* 14 "#CECB9F"
* 15 "#AF9239"
* 16 "#8B4513"
* 17 "#FFD700"
* 18 "#79553D"
* 19 "#45322E"
* 20 "#FFC108"
* 21 "#FAF0BE"
* 22 "#151410"
* 23 "#653616"
* 24 "#5B4844"
* 25 "#3D2314"
* 26 "#75621F"
* 27 "#654321"
* 28 "#CC8E35"
* 29 "#000000"
* 30 "#EDDDE9"
* 31 "#FAF0BE"
* 32 "#907155"
* 33 "#1B0D03"
* 34 "#F3FFC7"
* 35 "#A85418"
* 36 "#3C3200"
* 37 "#BC8753"
* 38 "#FFF5B7"
* 39 "#873D2C"
* 40 "#0B0B0B"
* 41 "#E8D664"
* 42 "#000000"
* 43 "#674B40"
* 44 "#C5A165"
* 45 "#2B2523"
* 46 "#5E1414"
* 47 "#96745C"
* 48 "#C68948"
* 49 "#8F6F50"
* 50 "#755109"
* 51 "#29231A"
* 52 "#503C31"
* 53 "#9C7135"
* 54 "#000000"
* 55 "#BAA689"
* 56 "#180C0C"
* 57 "#A52A2A"
* 58 "#FAF0BE"
* 59 "#660000"
* 60 "#FAF0BE"
* 61 "#FF60BB"
* 62 "#654321"
* 63 "#A5682A"
* 64 "#634E34"
* 65 "#A47C53"
* 66 "#8B572A"
* 67 "#1C1605"
* 68 "#000000"
* 69 "#000000"
* 70 "#693E2A"
* 71 "#70634A"
* 72 "#332621"
* 73 "#AE7256"
* 74 "#301C0F"
* 75 "#8B4513"
