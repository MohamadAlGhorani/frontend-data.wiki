Nadat ik mijn queries heb geschreven wilde ik de data gaan binnen halen. Ik heb geprobeerd om zo functioneel mogelijk mijn code te schrijven door mijn code in een paar functie te schrijven. Elke functie doet return zodat de data mee kan gaan tussen de functies zodat ik een Array kan krijgen met alle resultaten er in van de 20 keer queries uitvoeren.
Eerst heb ik mijn eindpoint, categroieLenght en de query die de categorie ophaalt met de aantal objecten er in, in variabelen opgeslagen
``` javascript
const eindpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-22/sparql";
const categorieLength = 19
const categorieQuery = `
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
# tel aantallen per materiaal
SELECT ?category ?categoryLabel (COUNT(?cho) AS ?choCount) WHERE {
 <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?category .
 ?category skos:prefLabel ?categoryLabel .
 ?category skos:narrower* ?subcategory .
 ?cho edm:isRelatedTo ?subcategory .
 ?cho dct:spatial ?place .
}
GROUP BY ?category ?categoryLabel
ORDER BY DESC(?choCount)`;
```
Daarna heb ik fetch gedaan door de volgende functie te gebruiken. Deze functie returnt de data
deze functie kan herbruikbaar zijn voor elke query.
```javascript
function runQuery(url, query) {
    return fetch(url + "?query=" + encodeURIComponent(query) + "&format=json")
        .then(res => res.json())
        .then(data => data.results.bindings)
        .catch(error => {
            console.log(error)
        })
}
```
Om de continenten per categorie te halen moet ik een query 19 keer uitvoeren om de continenten te krijgen per categorie. Daarom heb ik de termmaster url mee gegeven als waarde van de resultaat van de eerste fetch van de eerste query die de categorieen ophaalt. Ik heb een functie geschreven die de waarde (category) meekrijgt. Deze functie returnt de query die de continenten ophaalt per categorie.
``` javascript
function getGeoQueryForCategory(category) {
    return `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX dc: <http://purl.org/dc/elements/1.1/>
    PREFIX dct: <http://purl.org/dc/terms/>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    PREFIX edm: <http://www.europeana.eu/schemas/edm/>
    PREFIX foaf: <http://xmlns.com/foaf/0.1/>
           # tel aantallen per continent
    SELECT ?continentLabel (COUNT(?cho) AS ?choCount) 
    
    WHERE {
           # haal van een term in de thesaurus de subcategorieen op
           ${category} skos:narrower* ?subcategorie .
           # haal de objecten van deze subcategorieen en de plaats
           ?cho edm:isRelatedTo ?subcategorie .
           ?cho dct:spatial ?place .
           # check het continent
           <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?continent .
           ?continent skos:prefLabel ?continentLabel .
           ?continent skos:narrower* ?place .
    } GROUP BY ?continentLabel
    ORDER BY DESC(?choCount)`;
}
```
Daarna heb ik de eerste query (categorieen ophalen) uitgevoerd door de functie runQuery te gebruiken. Nadat ik de functie uitvoer wilde ik een andere functie roepen die ```loopData``` heet. deze functie wordt geropt nadat de ```runQuery``` functie klaar is en heeft de data binnen. Daarna nadat de ```loopData``` klaar is, wordt ```makePieChart``` functie geropt die de visualisatie maakt en de data koppelt aan de piechart. Daarnaast roep ik de functie ```makeBarChart(prettyData, 0)``` die de bar-chart maakt van de eerste categorie.
```javascript
runQuery(eindpoint, categorieQuery)
    .then(loopData)
    .then(prettyData => {
        makePieChart(prettyData)
        makeBarChart()prettyData, 0)
    })
```
Deze functie gaat per categorie een query uitvoeren om de continenten per categorie te krijgen. 
Ik maak ook gebruik van ```.reduce()``` zodat ik een nieuw Array en huidige Array te maken zodat ik uiteindelijk een Array krijg die de alle resultaten heeft.
Ik roep ```mapData()``` die de data heeft met nieuwe proporties namen en schoon result.
Daarna gebruik ik ```runQuery``` functie weer zodat ik per termmaster een query uitvoeren die de data(continenten) haalt.
Daarna maak ik nieuwe proportie aan en zet ik het in de currentItem(voor elke object in de data die uit ```mapData``` functie komt) en deze proportie bevat het resultaat van de nieuwe fetch van de alle queries die de continenten haalt en gaat het per categorie eigen landen neerzetten onder de naam landen.
```Data.reduce((newArray, objectInDeData)=>{}[])``` is een heel handig methode om een lijst te manipuleren. 
reduce geeft je meer control op een lijst omdat hij de huidige objects van de data die je aan het manipuleren bent opslaat. Reduce geeft een Array terug als resultaat en heeft een callback functie zoals ```.map```, ```.filer```, ```.reject``` en ```.find ```
```javascript
function loopData(data) {
    const mapDataVanCategorien = mapData(data)
    return mapDataVanCategorien.reduce((newData, currentItem) => {
        runQuery(eindpoint, getGeoQueryForCategory(currentItem.category))
            .then(data => {
                currentItem.continenten = data
                    .map(item => {
                        return {
                            gebiedLabel: item.geoLabel.value,
                            aantalObjInGebied: item.choCount.value
                        }
                    })
            })

        return mapDataVanCategorien
    }, [])
}

function mapData(data) {
    return data.map(item => {
        return {
            category: `<${item.category.value}>`,
            categoryLabel: item.categoryLabel.value,
            countObj: item.choCount.value,
        }
    })
}
```
Je kan de hele javascript bestand vinden onder de naam app.js in de scripts map.
De uiteindelijk resultaat in de console.

<img width="499" alt="Screenshot 2019-11-13 at 14 55 44" src="https://user-images.githubusercontent.com/45425087/68770112-d5dfec00-0625-11ea-9c06-02565f21901b.png">

## Safari error

Nadat ik klaar was met de donut chart bouwen wilde ik met de bar chart beginnen voor de interactie van de volgende opdracht. En toen wilde ik navigeren naar de continenten in mijn data resultaat. In safari kon ik dat niet doen en ik kreeg undefined in mijn console als ik bijvoorbeeld dit typ: ```console.log(data[0].continenten)```. 
Maar als ik in safari ```console.log(data)``` doe, dan krijg ik netjes de goede data terug kijk naar de afbeelding.
dus ik kan in mijn resultaat zien dat continenten bestaan, maar het probleem is dus als ik wil navigeren naar continenten krijg ik undefined.
 
<img width="499" alt="Screenshot 2019-11-13 at 14 55 44" src="https://user-images.githubusercontent.com/45425087/68770112-d5dfec00-0625-11ea-9c06-02565f21901b.png">

Maar in chrome kreeg ik de continenten netjes terug. Dus ik wilde weten waarom is dat gebeurt omdat ik het heel raar gedrag vind van Safari. 
Continenten worden toegevoegd aan mijn resultaat in de loopData functie dus ik heb voor alles in dat functie ```console.log``` gedaan zodat ik kan zien waar het fout ging.

Daarna zat ik met Kris en we hebben samen de volgende oplossing ervoor gebruikt, zodat we zeker weten dat de data in de resultaat goed terecht komt.
We hebben dus ```async await``` gebruikt om de issue te voorkomen. het probleem volgens mij was dat in safari worden de continenten niet meegestuurd. 

* Dus ik heb ```mapData``` functie die ik eerder uitgelegd heb, in de ```loopData``` functie neergezet. 
* En daarna wanneer ik reduce heb gebruikt heb ik daarvoor ```async``` neergezet zodat ik ```await``` kan gebruiken. 
* Dus ```continentenVoorCurrentItem```  moet wachten tot de ```runQuery``` klaar is met data binnen halen en dan de continenten toevoegen aan elke object in de data.
* Voordat ik return heb gedaan voor ```dataToreturn```. moet ```dataToreturn``` wachten op de resultaat van de reduce methode ```newData```.
* Op deze manier zorgde ik dat het nergens fout gaat en wist ik zeker dat alles nu meegestuurd wordt in de return. 
Het is nu misschien minder functioneel code is maar daar heb ik nog veel van geleerd en heb ik ```async await ```toegepast. async en await zijn krachtig en geeft je meer controle over wie op wie moet wachten in de functie. 

``` javascript
function loopData(data) {
    return data
        .map(item => {
            return {
                category: `<${item.category.value}>`,
                categoryLabel: item.categoryLabel.value,
                countObj: item.choCount.value,
            }
        })
        .reduce(async (newData, currentItem) => {
            const dataToReturn = await newData
            const continentenVoorCurrentItem = await runQuery(eindpoint, getGeoQueryForCategory(currentItem.category))
                .then(data => {
                    return data
                        .map(item => {
                            return {
                                gebiedLabel: item.continentLabel.value,
                                aantalObjInGebied: Number(item.choCount.value)
                            }
                        })
                })

            currentItem.continenten = continentenVoorCurrentItem
            dataToReturn.push(currentItem)
            return dataToReturn
        }, [])
}

```
