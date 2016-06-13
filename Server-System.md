Op de server wordt de game executable gebouwd, door middel van een TeamCity Continuous Integration systeem. Dit systeem is gekoppeld met de GitHub repository en draait het build script op het moment dat er een nieuwe commit wordt gepusht.<br />
[TeamCity instellingen](https://github.com/Michelleritzema/Happee-Escape-Room/tree/master/TeamCity)<br />

### Zip bouwen
In totaal zullen er vijf bestanden nodig zijn om een zip te kunnen genereren, waarvan er vier door TeamCity worden gegenereerd. Het Init.exe bestand is het daadwerkelijke spel, waarbij de game data zich in de Init_Data map bevindt. De instellingen zijn te vinden in het settings.json bestand. Het is heel belangrijk dat deze bestanden in dezelfde map geplaatst worden, anders zal het spel niet werken!<br />
<img src="https://github.com/Michelleritzema/Happee-Escape-Room/blob/master/Images/init_data.png" width="600">

Voor het build script is het belangrijk dat de TeamCity server de bestanden op de juiste plek zet. Als dit niet het geval is, kan er geen zip gevormd worden.

### Statistieken analyse
...