# Lighthouse audit

## Score
![image](https://user-images.githubusercontent.com/112858394/198971537-fd087e82-dce9-4861-9ab3-8b820e6ef152.png)
De site van hockey.nl is niet goed toegankelijk met een score van 55.

## Verbeter punten

### Names and Labels

![image](https://user-images.githubusercontent.com/112858394/198992808-68b94598-3c64-453c-8199-ae836af2b139.png)

The knoppen hebben geen toegankelijke namen. Om dit op te lossen moet je de knoppen wel een toegankelijke naam geven in de alt, zodat een screen reader ook begrijpt wat de knop doet.

De foto's hebben geen alt attribuut. om de website toegankelijker te maken, moeten ze de lat attribuut toevoegen bij foto's zodat een screenreader de foto's ook begrijpt.

De links hebben geen waarneembare naam. dit zijn mogelijkheden om de semantiek van de besturingselementen te verbeteren. Dit kan de ervaring voor beperkte gebruikers, zoals de mensen die gebruik maken van een schermlezer, verbeteren.

### Best practices

![image](https://user-images.githubusercontent.com/112858394/198993347-db9815e8-e1ec-4b00-85db-fc061ab4df88.png)

Ze hebben inzoomen uitgezet. Dit is is problematisch voor slechtziende gebruikers die afhankelijk zijn van schermvergroting om de inhoud van een webpagina goed te kunnen zien. Om dit op te lossen moet je de [user-scalable="no"] op yes zetten.