# Over Progressive Enhancement
De ontwikkeling van nieuwe technologiën gaat erg snel. En als front-ender wil je graag de nieuwste features gebruiken op je website om zo de beste, mooiste en interactiefste ervaring te bieden. Maar het is ook belangrijk om oudere browsers en oudere devices te ondersteunen. Om deze reden is het handig om gebruik te maken van Progressive Enhancement. Je begint met een simpele, maar bruikbare versie. Hierin verbeter je stap voor stap de gebruikerservaring als je weet dat de browser of het device dit ondersteund. Deze gebruikerservaring kan je verbeteren door CSS en JavaScript stapsgewijs toe te voegen.

## Voorbeeld van Progressive Enhancement
![](https://i.regiogroei.cloud/1104x620/4da2fdce-1b09-35f8-8e92-02c3e1ff1242.jpg)

Een voorbeeld vanuit het echte leven om Progressive Enhancement mee te vergelijken zijn roltrappen. Wanneer een roltrap kapot gaat en niet meer werkt, is hij alsnog als normale trap te gebruiken. De werking is minder goed, maar hij werkt nog wel. Bij websites zou dit hetzelfde moeten werken. De website moet bruikbaar zijn, ook als de technologie niet werkt. Mocht de technologie wel beschikbaar zijn, dan kun je de site en de gebruikerservaring hiermee verbeteren.

> An escalator can never break: it can only become stairs. ~ *Mitch Hedberg*

## Hoe kan je Progressive Enhancement gebruiken?
Allereerst moet je semantisch correcte HTML schrijven om een werkende pagina te krijgen. Vervolgens kun je door middel van 'feature detection' checken of het device/de browser van de gebruiker bepaalde dingen ondersteund. Dit kun je op de volgende manieren doen.

### CSS
In CSS heb je een feature genaamd `@supports`. Hiermee kun je in je CSS checken of de browser een bepaalde CSS feature ondersteund, en daarna de applicatie op de juiste manier stijlen. Hieronder zie je dat grid wordt gebruikt wanneer dit ondersteund wordt. Het is hierbij de bedoeling dat je dus een fallback hebt voor wanneer grid niet ondersteund wordt, en dat je grid gebruikt om de applicatie te enhancen. De fallback in dit voorbeeld is flexbox.

````css
.main {
    display: flex;
}

@supports (display: grid) {
  .main {
    display: grid;
  }
}
````

### JavaScript
In Javascript heb je soortgelijke feature detectie. Middels een simpel `if` `else` statement kun je checken of je iets kunt gebruiken. In het geval hieronder kijk ik of `geolocation` ondersteund wordt. Ondersteund de browser van de gebruiker dit? dan voert hij de code uit. Zo niet? Dan voert hij de code in de `else` uit. Zo kun je ook met JavaScript Progressive Enhancen.

```javascript
// Is geolocation beschikbaar?
if ("geolocation" in navigator) {
  // Gebruik deze dan.
  navigator.geolocation.getCurrentPosition();
} else {
  // Zo niet, laat iets anders zien
}
```

## Bronnen
* https://css-tricks.com/how-supports-works/
* https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Feature_detection
* https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-careVeroude 
* https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement
