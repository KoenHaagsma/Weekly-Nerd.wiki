## Bramus

Bramus kwam tijdens zijn weekly nerd flink wat vertellen over de cascade van CSS, ik heb veel moeite gehad om te begrijpen wat hij nu precies aan het vertellen was omdat het materie was waar ik nog nooit eerder van had gehoord, maar wel mee heb gewerkt onbewust. Dat hebben wij namelijk allemaal gedaan onbewust of bewust.

Kort samenvattend vertelde Bramus iets over hoe CSS wordt geladen en in welke volgorde dat gebeurt wat dus erg belangrijk is, hierdoor kan CSS overschreven worden doordat het simpelweg in een hogere laag zit. Dit kan je specificeren doormiddel van selectoren, selectoren krijgen namelijk een score aan zich gehangen waarmee wordt bepaald in welke laag deze terecht komt, een fantastisch handig tooltje waarmee hij kwam om te bekijken wat voor score een CSS selector nu heeft: [CSS specificity calculator](https://polypane.app/css-specificity-calculator/).

Het gaat dus allemaal om specificity daarmee wordt bepaald in welke laag de CSS wordt geladen en welke CSS dus voor gaat en welke dus eventueel andere CSS met een andere selector overschreven kan worden, terwijl het wijst naar dezelfde stuk HTML