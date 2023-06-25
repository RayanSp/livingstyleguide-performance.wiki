# Code afspraken 🫱🏾‍🫲🏽

We hebben afgesproken om eerst de hele website te maken en daarna een audit test (PageSpeed-Insights) doen. Om zo achter te komen wat voor performance we kunnen implementeren op de website van de opdrachtgever. We wilden sws proberen om de `afbeeldingen (picture)` responsive te maken.

> Het is ons helaas niet gelukt om de afbeeldingen responsive te krijgen.

# Performance 🚀

## Loader (Skeleton)

We hebben een loader geïmplementeerd op de website.

### GIF

![image](https://github.com/RayanSp/livingstyleguide-performance/assets/112861261/ebb1808e-f3e7-4aa5-b6aa-9d32c5e2e8d1)

### CSS

`#preloader{`

   `background: white url(loader.gif) no-repeat center center;`

    `background-size: 13%;`

    `width: 100%;`

    `height: 100vh;`

    `position: fixed;`

    `z-index: 100;`
`}`

### JS

`var loader = document.getElementById("preloader");`

`window.addEventListener("load", function(){`

`loader.style.display = "none";`

`})`

## Afbeeldingsformaat

We hebben aanbevolen gekregen om moderne afbeeldingsformaat te gebruiken voor de website. We hebben webp afbeeldingen geïmplementeerd op de website.

`Dit format kan de bestandsgrootte van afbeeldingen tot wel 34% kleiner maken dan JPEG- en PNG-afbeeldingen, terwijl de kwaliteit van de foto behouden blijft. `

> Bron: www.drijfveermedia.nl

<img width="700" alt="Scherm­afbeelding 2023-05-11 om 23 21 38" src="https://github.com/RayanSp/livingstyleguide-performance/assets/112861261/6a7ae043-1a9a-46d6-814a-d8f7d22e4254">

## Lazy Loading

lazy loading is een techniek waarmee afbeeldingen en andere inhoud pas worden geladen op het moment dat ze nodig zijn, in plaats van allemaal tegelijk. Dit verbetert de laadtijd van een website en zorgt voor een betere gebruikerservaring - ChatGPT

```html
<img class="pindas-img" src="/Pinda-versierlsel.webp" loading="lazy" alt="pinda">
```
