## Wat is update in D3

Update selectie in D3 is een methode die je moet gebruiken om interactieve charts te maken die zich aanpassen als de data wordt aangepast.

Er zijn veel verschillende manieren om update te doen. En elke manier hangt van het selectie af. Soms is de length van de huidige selectie is het zelfde van de oude selectie. Dan moet je alleen de nieuwe selectie geven aan de element. En soms wordt de nieuwe selectie groter dan de huidige selectie dus de length van de nieuwe selectie is meer dan de huidige dan moet er nieuwe elementen aangemaakt en dat kan door ```.enter()``` gedaan worden. Als je ```.enter()``` gebruikt dan moet je ook nieuwe elementen appenden zodat de nieuwe elementen aangemaakt worden in de svg van de chart ```.append('nieuwe element)```. Maar soms heb je nieuwe selectie die minder dan de huidige selectie dan moet je ```.exit().remove()``` gebruiken. ```.exit().remove()``` zorgen voor dat als de selectie minder is de elementen die overgebleven zijn, verwijderd worden.

Er zijn nog andere manieren om update te doen. je hebt ```.merge()``` en ```.join()```.
Wat ik gebruikt heb om mijn bar-chart te updaten is ```.merge()```.

```.merge()``` kijkt wat de huidige selectie is en wat de nieuwe selectie is en geeft je de resultaat. Deze principle wordt ook gebruikt met het code en branches zoals GitHub. Hieronder kun je zien hoe ik mijn charts hebt laten aanpassen als de data wordt aangepast.

## Update bar-chart door donut-chart

Eerst maak ik gebruik van de ```Yscale```van de grootste categorie. zodat het makkelijker wordt om te vergelijken tussen de categories.  
``` js
function updateBarChart(data, n, color) {
    //console.log(data[n])
    // get scale from the biggest category
    const Yscale = d3
        .scaleLinear()
        .domain([0, d3.max(data[0].continenten, d => d.aantalObjInGebied)])
        .range([0, svgHeight]);
```
Hier onder update ik de bars en de labels en de tooltip 
Eerst geef ik de nieuwe selectie mee en dan doe ik ```.enter()``` en ```.append()```. Om de nieuwe elementen aangemaakt te worden.
Daarna maak ik gebruik van ```.merge()``` op de elementen die geüpdatet moeten worden. En dan doe ik ```.exit().remove()``` om de overgeblevene elementen te verwijderen.
``` js
    //update bars
    const bar = d3.selectAll(".bar").data(data[n].continenten);

    bar
        .enter()
        .append("rect")
        .merge(bar)
        .style("fill", color)
        .attr("class", "bar")
        .transition()
        .ease(d3.easeLinear)
        .duration(500)
        .attr("width", d => Yscale(d.aantalObjInGebied) + 1);

    bar.exit().remove();

    // update bar text (aantalobjecten)
    const barText = d3.selectAll(".bar-text").data(data[n].continenten);

    barText
        .enter()
        .append("text")
        .merge(barText)
        .attr("class", "bar-text")
        .text(d => d.aantalObjInGebied + " objecten")
        .attr("x", d => Yscale(d.aantalObjInGebied) + 50);

    barText.exit().remove();

    // update label
    const barLabel = d3.selectAll(".bar-label").data(data[n].continenten);

    barLabel
        .enter()
        .append("text")
        .merge(barLabel)
        .attr("class", "bar-label")
        .text(d => d.gebiedLabel)
        .transition()
        .ease(d3.easeLinear)
        .duration(200)
        .attr("y", 220)
        .style("font-size", "3")
        .transition()
        .ease(d3.easeLinear)
        .duration(300)
        .delay(function (d, i) {
            return i * 100 + barHeight / 2;
        })
        .attr("y", function (d, i) {
            return i * verticalBarSpace + barHeight / 2;
        })
        .style("font-size", "16")
        .attr("x", 0);

    barLabel.exit().remove();

    //update title
    d3.select(".bar-chart")
        .select(".bar-title")
        .text("Categorie: " + data[n].categoryLabel);
}
```
[![Image from Gyazo](https://i.gyazo.com/3b9895e2206921daabecbd173ac03ca2.gif)](https://gyazo.com/3b9895e2206921daabecbd173ac03ca2)
## Update donut-chart door de bar-chart 

Om mijn donut-chart te updaten geef ik de nieuwe data mee aan de ```.pie()``` en dan selecteer ik de ```path``` die aangemaakt werden in de ```makePieChart()``` functie. en daarna geef ik de nieuwe data mee en ik maak geen gebruik van enter en exit en remove omdat de aantal categorie blijft hetzelfde altijd ze zijn 19 hoofd categorieën. En als er een nieuwe categorie wordt aangemaakt in de data wordt al aangemaakt in de makePieChar() functie. Daarom hoef ik geen ```.enter()``` en ```.exit().remove()```te doen omdat de selectie blijft hetzelfde maar de waarde wordt anders.
```js
// update pie-chart door de bar-chart
function updatePieChart(data, continentNaam) {
    //update data
    const updatedPie = d3
        .pie()
        .sort(null)
        .value(function (d) {
            const filterDataOpcontinentNaam = d.continenten.filter(
                item => item.gebiedLabel == continentNaam
            );
            const aantalObjectenPerContinent = filterDataOpcontinentNaam.map(
                item => item.aantalObjInGebied
            );
            return aantalObjectenPerContinent[0];
        });

    // update the paths
    d3.selectAll("path")
        .data(updatedPie(data))
        .attr("d", arc)
        .style("fill", function (d) {
            return color(d.data.categoryLabel);
        })
        // this transition came from http://bl.ocks.org/dbuezas/9306799
        .transition()
        .duration(1000)
        .attrTween("d", function (d) {
            this._current = this._current || d;
            var interpolate = d3.interpolate(this._current, d);
            this._current = interpolate(0);
            return function (t) {
                return arc(interpolate(t));
            };
        });

    //update the title
    d3.select(".pie-title")
        .data(data)
        .attr("x", -80)
        .text(function (d) {
            const filterDataOpcontinentNaam = d.continenten.filter(
                item => item.gebiedLabel == continentNaam
            );
            const NaamVanDeContinent = filterDataOpcontinentNaam.map(
                item => item.gebiedLabel
            );
            return "Alle objecten in " + NaamVanDeContinent[0];
        });

    // update the number on hover
    d3.selectAll(".aantalObjecten").text(function (d) {
        const filterDataOpcontinentNaam = d.data.continenten.filter(
            item => item.gebiedLabel == continentNaam
        );
        const aantalObjectenPerContinent = filterDataOpcontinentNaam.map(
            item => item.aantalObjInGebied
        );
        return aantalObjectenPerContinent[0];
    });
}
```
[![Image from Gyazo](https://i.gyazo.com/3b9895e2206921daabecbd173ac03ca2.gif)](https://gyazo.com/3b9895e2206921daabecbd173ac03ca2)
## Reset donut-chart door de donut-chart zelf

Als de gebruiker al heeft gefilterd op een continent in een categorie daarna heeft de gebruiker nog een andere categorie geselecteerd dan moet het totaal in de donut-chart weer laten zien. Daarom heb ik deze functie geschreven die zorgt dat alles gereset wordt.

Eerst geef ik de data mee aan de ```.pie()``` en dan update ik de ```"path"``` en de andere elementen zoals de title, labels en de aantal objecten. 
```js
// reset pie-cahrt en show the totaal.
function resetPieChart(data) {
    const resetPie = d3
        .pie()
        .sort(null)
        .value(function (d) {
            return d.countObj;
        });
    d3.selectAll("path")
        .data(resetPie(data))
        .attr("d", arc)
        .style("fill", function (d) {
            return color(d.data.categoryLabel);
        })
        // this transition came from http://bl.ocks.org/dbuezas/9306799
        .transition()
        .duration(1000)
        .attrTween("d", function (d) {
            this._current = this._current || d;
            var interpolate = d3.interpolate(this._current, d);
            this._current = interpolate(0);
            return function (t) {
                return arc(interpolate(t));
            };
        });

    // update title
    d3.select(".pie-title").text("Totaal").attr("x", -25);

    // update label in the pie-chart
    d3.selectAll(".aantalObjecten").text(function (d) {
        return d.data.countObj;
    });
}
```
[![Image from Gyazo](https://i.gyazo.com/3b9895e2206921daabecbd173ac03ca2.gif)](https://gyazo.com/3b9895e2206921daabecbd173ac03ca2)
