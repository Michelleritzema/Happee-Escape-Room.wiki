Op de server wordt de game executable gebouwd, door middel van een TeamCity Continuous Integration systeem. Dit systeem is gekoppeld met de GitHub repository en draait het build script op het moment dat er een nieuwe commit wordt gepusht.<br />
[TeamCity instellingen](https://github.com/Michelleritzema/Happee-Escape-Room/tree/master/TeamCity)<br />

### Zip bouwen
In totaal zullen er vijf bestanden nodig zijn om een zip te kunnen genereren, waarvan er vier door TeamCity worden gegenereerd. Het Init.exe bestand is het daadwerkelijke spel, waarbij de game data zich in de Init_Data map bevindt. De instellingen zijn te vinden in het settings.json bestand. Het is heel belangrijk dat deze bestanden in dezelfde map geplaatst worden, anders zal het spel niet werken!<br />
<img src="https://github.com/Michelleritzema/Happee-Escape-Room/blob/master/Images/init_data.png" width="600">

Voor het build script is het belangrijk dat de TeamCity server de bestanden op de juiste plek zet. Als dit niet het geval is, kan er geen zip gevormd worden.

### Statistieken analyse
De statistieken worden gemaakt door middel van R. In R studio is de barplot diagram gemaakt door gebruik te maken van de library ggplot2, hiermee is het mogelijk om een overzichtelijke barplot diagram te maken vanuit een geïmporteerde csv file waarin de data staat. vervolgens wordt de ggplot diagram omgezet in een gpplotly diagram, dit is een onderdeel van plotly. Plotly gebruiken we om de diagram op de website te zetten. 

Door middel van een lineare regressie is het ook mogelijk een voorspelling te maken van de eindtijd op basis van de drie tussentijden. 