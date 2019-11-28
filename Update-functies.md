## Wat is update in D3

Update selectie in D3 is een methode die je moet gebruiken om interactieve charts te maken die zich aanpassen als de data wordt aangepast.
Er zijn veel verschillende manieren om update te doen. En elke manier hangt van het selectie af. Soms is de length van de huidige selectie is het zelfde van de oude selectie. Dan moet je alleen de nieuwe selectie geven aan de element. En soms wordt de nieuwe selectie groter dan de huidige selectie dus de length van de nieuwe selectie is meer dan de huidige dan moet er nieuwe elementen aangemaakt en dat kan door ```.enter()``` gedaan worden. Als je ```.enter()``` gebruikt dan moet je ook nieuwe elementen appenden zodat de nieuwe elementen aangemaakt worden in de svg van de chart ```.append('nieuwe element)```. Maar soms heb je nieuwe selectie die minder dan de huidige selectie dan moet je ```.exit().remove()``` gebruiken. ```.exit().remove()``` zorgen voor dat als de selectie minder is de elementen die overgebleven zijn, verwijderd worden.
Er zijn nog andere manieren om update te doen. je hebt ```.merge()``` en ```.join()```.
Wat ik gebruikt heb om mijn bar-chart te updaten is ```.merge()```.
```.merge()``` kijkt wat de huidige selectie is en wat de nieuwe selectie is en geeft je de resultaat. Deze principle wordt ook gebruikt met het code en branches zoals GitHub. Hieronder kun je zien hoe ik mijn bar-chart hebt laten aanpassen als de data wordt aangepast.

## Update bar-chart door donut-chart

Eerst maak ik gebruik van de yScale van de grootste categorie. zodat het duidelijk wordt om te vergelijken tussen de categories.  
``` js
function updateBarChart(data, n, color) {
    //console.log(data[n])
    // get scale from the biggest category
    const Yscale = d3
        .scaleLinear()
        .domain([0, d3.max(data[0].continenten, d => d.aantalObjInGebied)])
        .range([0, svgHeight]);
```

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
## Update donut-chart door de bar-chart 
```js
```
## Reset donut-chart door de donut-chart zelf
```js
```