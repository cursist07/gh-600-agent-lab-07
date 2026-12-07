# Plan voor US-102: goedkeuringsniveau op basis van het bedrag

## Doel

Voeg aan iedere berekende declaratie een goedkeuringsniveau toe: `manager` wanneer het uit te keren bedrag hoger is dan €250, anders `teamleider`. Bepaal dit niveau op basis van het bedrag ná eventuele maxima per categorie.

## Aanpak

1. Definieer de goedkeuringsdrempel als constante in `src/vergoeding/tarieven.js` en importeer die in `src/vergoeding/bereken.js`.
2. Bepaal het goedkeuringsniveau aan de hand van `uitTeKeren`, nadat de bestaande berekening en eventuele aftopping zijn uitgevoerd.
3. Voeg `goedkeuring` toe aan `opbouw` voor zowel kilometers als de overige categorieën. Behoud de bestaande velden en het bestaande bedragsgedrag.
4. Breid `test/vergoeding.test.js` uit met tests voor precies €250, €250,01 en een hoteldeclaratie van €300. Controleer bij die laatste dat het uit te keren bedrag €250 is en de goedkeuring `teamleider` blijft.
5. Voer de vergoeding-unit-tests uit en controleer dat de bestaande tests blijven slagen.

## Aandachtspunten

- De vergelijking is strikt `>`: precies €250 vereist dus goedkeuring door de teamleider.
- Gebruik het afgeronde, daadwerkelijk uit te keren bedrag; gebruik niet het ingediende bedrag of het categoriebedrag vóór aftopping.
- De kilometerberekening heeft een aparte return-route en moet daarom ook `opbouw.goedkeuring` opleveren.
- Beperk de implementatie tot `src/vergoeding/` en `test/`, zoals toegestaan door de story; wijzig geen workflows, `package.json` of dependencies.

## Verwachte uitkomst

Alle berekende resultaten bevatten `opbouw.goedkeuring`. De bestaande berekening blijft ongewijzigd, behalve voor dit nieuwe veld.
