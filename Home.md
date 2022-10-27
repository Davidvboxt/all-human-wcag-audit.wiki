# All Human - WCAG Audit

In dit project ga ik ervoor zorgen dat een Nederlandse gekozen website voldoet aan de toegankelijkheid voor mensen met een beperking. De website die ik hiervoor ga gebruiken is Nu.nl.

### Lighthouse 


![image](https://user-images.githubusercontent.com/112856021/197495048-a3007512-9e3a-4b9a-b31e-034fef79bf08.png)


Ik begon eerst met het uitvoeren van een lighthouse test. De lighthouse gaf de toegankelijkheid van nu.nl 88 van de 100 punten. De volgende punten hadden namelijk nog aandacht nodig. 

De image elementen hebben geen alt attributies. Dit betekent dat de foto's op de website geen namen hebben waardoor je niet kan horen wat de foto betekend. Hoe je dit kan fixen is door de foto een alt="titel" te geven. 

Ook de frame elementen hebben geen titels. Dit lijkt een beetje op de vorige probleem. Mensen kunnen nu namelijk niet weten dat de content of de frame elementen betekenen. Daarom is het altijd handig om een titel te geven. dit doe je door title="titel" in de code van de iframe te zetten. 

Ook zegt de test dat de achtergrond kleuren niet een goede contrast ratio hebben. Dit kan ervoor zorgen dat je sommigen dingen niet goed kan zien op oude toestellen. Om dit het best te voorkomen is door de kleuren donkerder te maken. 

En als laatst heeft de heading elementen niet een goede volgorde. Dit zorgt ervoor dat de website niet een goede structuur krijgt. Door de simpel weg te fixen is door de heading element in de juiste volgorde te zetten.

### Keyboard

Met de keyboard testing heb ik de nu.nl website getest doormiddel van de tap button. Wat ik merk is dat tijdens het tappen de navigatie niet goed te zien is omdat de nav buttons geen border heeft. Hierdoor is de navigatie doorzichtig en kan je moeilijk merken waar je naartoe tapt. Om dit te fixen kan je het beste de navigatie buttons een border te geven. 

### Screenreader

Voor de screenreader test heb ik aantal gebieden getest. Ik heb eerste gekeken of de images op de website een alt attribuut hebben. Zoals ik al bij de keyboard onderdeel heb uitgelegd hebben ze dat niet allemaal. 

Vervolgens heb ik gekeken of de control een label te hebben. Een label zorgt ervoor dat de attribuut een beschrijving krijgt. Uit de test blijkt dat het voldoet aan de eisen en er voor de rest geen controles zonder labels zijn. 

Ten slot heb ik gekeken of de controles ook een role hebben. Een rol zorgt ervoor dat de attribuut een staat krijgt. Uit de test blijkt dat het voldoet aan de eisen en er genoeg controles met roles aanwezig zijn.

### Interactive elements

Interactieve elementen, zoals links en knoppen, moeten te onderscheiden zijn van niet-interactieve elementen. Het is moeilijk voor gebruikers om door een site of app te navigeren als ze niet kunnen zien of een element klikbaar is. Een methode om dit te fixen is de link een onderline te geven. Hierdoor maak je onderscheid tussen de elementen. Nu.nl voldoet aan deze eis en ik zie dat alle links onderscheidt wordt doormiddel van een onderline.


![voorbeeld](https://user-images.githubusercontent.com/112856021/197997269-8f5be7cf-037a-469b-9005-90edb17a2d4e.png)


### Headings and landmarks

Als laatst heb ik de website getest op headings en landmarks. Eerst keek ik of de website de h1-h6 goed gebruiken. De titels op hun website hebben een goede font-weight en een goede font-size, je kan namelijk goed zien waar de titels te vinden zijn. Dus dit keur ik goed.

Ook heb ik gekeken of hun gebruik maken van oriëntatiepunten en rollen. Veel websites bieden namelijk snelkoppelingen om naar specifieke delen van de pagina te gaan, zoals die gedefinieerd door <main> of <nav>-elementen. Het blijkt dat nu.nl hier gebruik van maakt, nu kunnen bezoekers makkelijker naar specifieke gebieden van de website komen.
