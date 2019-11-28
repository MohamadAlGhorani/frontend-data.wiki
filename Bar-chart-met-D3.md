Eerst heb ik setup global neergezet omdat ik het ga hergebruiken in de update functie.
```js
// define the margin and the width and height for the bar-chart
const marginBarChart = {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20
}
const svgHeight = 380 - marginBarChart.right - marginBarChart.left;
const svgWidth = 500 - marginBarChart.top - marginBarChart.bottom;
const verticalBarSpace = 50;
const barHeight = 30;
```
Daarna heb ik een functie geschreven die de bar-chart maakt ```makeBarChart(data, n)``` deze functie krijgt twee parameters mee. ```data``` en ```n```. ```n``` is de categorie index nummer in de array.
``` js
function makeBarChart(data, n) {
    console.log(data);
    // define svg for barchart
    const svg2 = d3
        .select("#dashboard")
        .append("svg")
        .attr("width", svgWidth)
        .attr("height", svgHeight)
        .attr("overflow", "visible")
        .attr("class", "bar-chart");

    // genrate groups
    const g = svg2
        .selectAll(".group-bar")
        .data(data[n].continenten)
        .enter()
        .append("g")
        .attr("class", "group-bar")
        .style("cursor", "pointer");

    // make scale
    const Yscale = d3
        .scaleLinear()
        .domain([0, d3.max(data[n].continenten, d => d.aantalObjInGebied)])
        .range([0, svgHeight]);

    // make bars
    d3.select(".group-bar")
        .selectAll(".bar")
        .data(data[n].continenten)
        .enter();
    g.append("rect")
        .attr("class", "bar")
        .style("fill", "rgb(166, 206, 227)")
        .attr("x", 25)
        .attr("y", function (d, i) {
            return i * verticalBarSpace;
        })
        .attr("height", barHeight)
        .transition()
        .ease(d3.easeLinear)
        .duration(800)
        .attr("width", d => Yscale(d.aantalObjInGebied) + 1);

    //make tool tip with aantalopbjecten
    d3.select(".group-bar")
        .selectAll(".bar-text")
        .data(data[n].continenten)
        .enter();
    g.append("text")
        .attr("class", "bar-text")
        .text(d => d.aantalObjInGebied + " objecten")
        .attr("y", function (d, i) {
            return i * verticalBarSpace + barHeight / 2;
        })
        .transition()
        .ease(d3.easeLinear)
        .duration(800)
        .attr("x", d => Yscale(d.aantalObjInGebied) + 50);

    // make labels
    d3.select(".group-bar")
        .selectAll(".bar-label")
        .data(data[n].continenten)
        .enter();
    g.append("text")
        .attr("class", "bar-label")
        .attr("text-anchor", "end")
        .text(d => d.gebiedLabel)
        .attr("x", 0)
        .attr("y", function (d, i) {
            return i * verticalBarSpace + barHeight / 2;
        });

    // make dynamisch title
    svg2
        .append("text")
        .attr("class", "bar-title")
        .text("Categorie: " + data[n].categoryLabel)
        .attr("x", 25)
        .attr("y", -30)
        .style("font-size", "18");

    // add axis
    var yAxis = d3.axisBottom(Yscale).ticks(5)
    svg2.append("g")
        .attr("transform", "translate(25,240)")
        .attr("class", "y-axis")
        .call(yAxis)

    // on click update pie-chart
    d3.selectAll(".bar").on("click", function (d, i) {
        //console.dir(this)
        const continentNaam = this.__data__.gebiedLabel;
        updatePieChart(data, continentNaam);
    });
}

```
<img width="580" alt="Screenshot 2019-11-28 at 15 25 41" src="https://user-images.githubusercontent.com/45425087/69813857-5d675680-11f3-11ea-9d96-cab54db73c4a.png">
