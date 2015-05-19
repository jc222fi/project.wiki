# Kravspecifikation 
## Skall 
<table>
<thead>
<tr><th>Prioritet</th>
<th>ID</th>
<th>Krav</th>
<th>Syfte</th>
<th>Beroende</th>
<th>Status</th>
<th>Testad</th></tr>
</thead>
<tbody>
<tr><td>Hög</td>
<td>G1</td>
<td>Spelplan</td>
<td>Ytan som används i spelet, storleksdimension på avgränsningen</td>
<td></td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Hög</td>
<td>P1</td>
<td>Spelare</td>
<td>Vapnet/spelarkaraktären som användaren styr och har kontroll över</td>
<td></td>
<td>Påbörjad</td>
<td>Ej testad</td></tr>
<tr><td>Hög</td>
<td>E1</td>
<td>Fiende</td>
<td>Fåglarna/fienderna som användaren ska skjuta ner</td>
<td></td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Hög</td>
<td>P1.1</td>
<td>Skjuta på kommando</td>
<td>När användaren trycker på en specifik knapp ska spelaren avlossa ett skott i angiven riktning</td>
<td>P1</td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Medel</td>
<td>P1.2</td>
<td>Sikte</td>
<td>Användaren ska kunna styra vart man vill skjuta, inom vissa ramar. Skjuter man utanför ramarna får man ett felmeddelande, efter 5st är det game over.</td>
<td>P1.1</td>
<td>Påbörjad</td>
<td>Testad</td></tr>
<tr><td>Hög</td>
<td>E1.1</td>
<td>Flygande fiende</td>
<td>Fienderna ska flyga i jämn hastighet från höger till vänster</td>
<td>E1</td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Hög</td>
<td>E1.2</td>
<td>Träff</td>
<td>När en fiende träffas av ett skott ska den dö</td>
<td>E1, P1.1</td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Medel</td>
<td>S1</td>
<td>Poängräkning</td>
<td>Vid träff ska poäng räknas</td>
<td>E1.2</td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Hög</td>
<td>G1.1</td>
<td>Game Over</td>
<td>När ett villkor uppfylls har spelaren förlorat</td>
<td>G1, S1</td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Medel</td>
<td>E1.3</td>
<td>Antal fiender</td>
<td>Antal fiender som flyger förbi på samma gång (svårighetsgrad)</td>
<td>E1.1</td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Medel</td>
<td>G1.4</td>
<td>Visuell Game Timer</td>
<td>En timer som visar hur lång tid spelaren har kvar att spela</td>
<td>G1.1</td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td></td>
<td>G1.5</td>
<td>Bonusbana</td>
<td>När du kommit över en viss poänggräns triggas en bonusbana</td>
<td>S1</td>
<td>Påbörjad</td>
<td>Ej testad</td></tr>
<tr><td></td>
<td>P1.3</td>
<td>Spelare</td>
<td>Fågel som spelare till bonusbanan</td>
<td>G1.4</td>
<td>Påbörjad</td>
<td>Ej testad</td></tr>
<tr><td></td>
<td>P1.4</td>
<td>Kontroller</td>
<td>Styra fågel</td>
<td>P1.3</td>
<td>Ej påbörjad</td>
<td>Ej testad</td></tr>
<tr><td></td>
<td>E1.6</td>
<td>Fiender</td>
<td>Promerande människor, redo att prickas av en fågelskit</td>
<td>G.14</td>
<td>Påbörjad</td>
<td>Ej testad</td></tr>
<tr><td></td>
<td>G1.5</td>
<td>Game Over</td>
<td>Den slutliga game over, när/om man kommit till bonusbanan och spelet tar slut</td>
<td></td>
<td>Ej påbörjad</td>
<td>Ej testad</td></tr>
</tbody>
</table>

## Bör
<table>
<thead>
<tr><th>Prioritet</th>
<th>ID</th>
<th>Krav</th>
<th>Syfte</th>
<th>Beroende</th>
<th>Status</th>
<th>Testad</th></tr>
</thead>
<tbody>
<tr><td>Låg</td>
<td>E1.4</td>
<td>Olika fiender</td>
<td>Varierande art på fiender som flyger förbi</td>
<td>E1.1</td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Medel</td>
<td>S1.1</td>
<td>Varierande poäng</td>
<td>Beroende på vilken art som träffas ska användaren tilldelas olika mycket poäng</td>
<td>S1, E1.4</td>
<td>Färdig</td>
<td>Testad</td></tr>
<tr><td>Låg</td>
<td>G1.2</td>
<td>Startmeny/pausmeny</td>
<td>När spelet inleds eller om spelaren trycker på Esc ska en meny visas</td>
<td>G1</td>
<td>Påbörjad</td>
<td>Ej testad</td></tr>
<tr><td>Medel</td>
<td>G1.3</td>
<td>Ljudeffekter</td>
<td>Vid specifika händelser ska ljudeffekter spelas</td>
<td>G1</td>
<td>Påbörjad</td>
<td>Ej testad</td></tr>
<tr><td>Låg</td>
<td>E1.5</td>
<td>Miss</td>
<td>Om en fiende klarar sig över hela spelplanen ska en händelse triggas</td>
<td>E1.2, G1</td>
<td>Färdig</td>
<td>Testad</td></tr>
</tbody>
</table>