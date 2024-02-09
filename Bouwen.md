# Building,,,

> In de bouwfase zet je jouw eerdere visiekaartje over naar Node.

* [Oude visitekaart overzetten naar Node ](https://github.com/Jason2426/connect-your-tribe-profile-card/wiki/Bouwen/_edit#het-oude-visitekaartje-overzetten-naar-node)

* [Het bouwen van het nieuwe ontwerp 🆕 🆕 🆕 ](https://github.com/Jason2426/connect-your-tribe-profile-card/wiki/Bouwen/_edit#het-bouwen-van-het-nieuwe-visitekaartje---)

* [Bronnen 🔗 ](https://github.com/Jason2426/connect-your-tribe-profile-card/wiki/Bouwen/_edit#bronnen-)

***


# Het oude visitekaartje overzetten naar Node

Allereerst heb ik mijn CSS overgezet en in een mapje geplaatst genaamd 'styles' in de /public map. Daarnaast heb ik ook een images folder gemaakt in de /public map voor de foto's die ik heb gebruikt voor het vorige ontwerp. 

Als tweede heb ik mijn HTML opgesplitst in drie verschillende ejs files. 

**HTML head.ejs eerste deel** 

```js 
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="/styles/style.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Lalezar&display=swap" rel="stylesheet">
  <title>Jason Wong</title>
</head>

<body>

```

**HTML index.ejs tweede deel**
> De index is de main file waar ik ook de head.ejs en foot.ejs files include. Dit is bijvoorbeeld handig voor een website met meerdere paginas zodat je als de header of footer makkelijk kunt aanroepen in de plaats van de HTML te herhalen (EJS embedded javascript).

```js
<%- include('./partials/head') %>

  <section id="me">
    <h1 class="name"> <%= data.name %> <%=data.surname %></h1>
    <div class="content-1">
      <strong class="age">
        <span><%= data.custom.age %></span>
      </strong>
      <time class="time"><%= data.custom.birthday %></time>
    </div>
    <div class="content-2">
      <button class="flip-card-bt">Flip Card</button>
      <p hidden>Insprired by Tyler The Creator</p>
    </div>
  </section>

  <section id="things-i-like" hidden>
    <h2>A few things I like</h2>
    <h2>Socials</h2>
    <a href="#me" class="flip-card-bt" hidden>Flip card</a>
  </section>

  <%- include('./partials/foot') %>
```
**HTML foot.ejs derde deel**
> In het derde deel zit weinig HTML omdat het een visitekaartje is en geen normale website. Ik zou de HTML van het visitekaartje ook kunnen onderverdelen maar vind ik niet nodig. Ik begrijp wel waarom het handig is om de code op te splitsen bij het bouwen van een normale website met bijvoorbeeld een navigation bar en footer. 

```js

</body>

</html>
```

***

## Data ophalen met REST API

```js
// Haal data op uit de FDND API, ga pas verder als de data gedownload is
const data = await fetchJson('https://fdnd.directus.app/items/person/42')
```
De opgehaalde data weergeven op het visitekaartje. 
```js
      <h1 class="name"> <%= data.name %> <%=data.surname %></h1>
        <span><%= data.custom.age %></span>
```

***

## Custom JSON toevoegen
Van Cyd heb ik geleerd dat je ook custom Json kunt toevoegen voor de gegevens die nog niet bestaan in de API 

> Stap 1 Geldige JSON opslaan in de data array / custom.
<img width="768" alt="Screenshot 2024-02-05 at 16 01 56" src="https://github.com/Jason2426/connect-your-tribe-profile-card/assets/143999883/52f604b5-3e9e-4391-94dc-c868880cb8ac">

> Stap 2 De data ophalen vannuit de data array en op het scherm zetten. De custom JSON komt terecht in de data array maar staat in een custom kolom, om deze reden is het data.custom.age in de plaats van data.age.
```js 
<span><%= data.custom.age %></span>
<time class="time"><%= data.custom.birthday %></time>
```
> Stap 3 strings [Parsen](https://developer.mozilla.org/en-US/docs/Glossary/Parse) (Optioneel) 
```js 

// Maak een GET route voor de index
app.get('/', function (request, response) {
  try {
    data.data.custom = JSON.parse(data.data.custom)
  } catch (error) {
    console.log('Er ging iets mis met de data...')
  }
  console.log(data); // uncomment om de opgehaalde data te checken
  // Render index.ejs uit de views map en geef uit FDND API opgehaalde data mee
  response.render('index', data);
})

```

***

# Het bouwen van het nieuwe visitekaartje 🆕 🆕 🆕 

Voor het nieuwe visitekaartje wilde ik mezelf graag een beetje uitdagen door **flexbox** en **grid** te gebruiken, iets wat ik voorheen nog niet eerder heb gedaan en mij dus een goede uitdaging leek voor het ontwerp wat ik heb gemaakt. Daarnaast wil ik ook wat leuke animaties aan de teksten toevoegen anders ziet het er in mijn ogen te simpel uit, tijdens het vorige project heb ik een beetje kennis kunnen maken met CSS animations dus dit zal ik proberen toe te passen hier en daar.

***

## Mobile first 📱 

Voor het bouwen van mijn nieuwe visitekaartje ga ik weer mobile first beginnen want dit vind ik een fijne manier van werken en ik zie de voordelen er nu ook elke keer van in. Met de mobile first techniek focus je eerst op wat echt op het scherm zou moeten komen te staan vanwege de ruimte. 

Zoals altijd ben ik begonnen met het schrijven van [Alle HTML elementen](https://github.com/Jason2426/connect-your-tribe-profile-card/blob/main/views/index.ejs), dit maakt het uiteindelijk makkelijker om te beginnen met het stylen van de site. Het mobile first maken van het visitekaartje ging zoals de vorige keer erg soepel en snel. Alle HTMl sections heb ik geschreven in de ```index.ejs``` file. 

Voor de mobiele versie heb ik **flexbox** gebruikt en voor de wat grotere schermen **grid**. Ik had en heb nog steeds een klein beetje moeite met het gebruiken van grid layouts maar ik snap het principe nu wel veel beter. Na de mobiele versie af te hebben gemaakt ben ik bezig geweest met de desktop versie want het wilde mij niet lukken om voor kleinere schermen de layout voor elkaar te krijgen dus ben ik verder gegaan met het desktop scherm. 

```css

.aboutme {
        margin: 4em 10em 5em 10em;
        height: 100dvh;
        display: grid;
        grid-template-columns: auto 33% 33%;
        grid-template-rows: 17.5% 30% 17.5% 17.5%;

        grid-template-areas:
            "img socials oneliner"
            "img hobbys onething"
            "name quote quote"
            "birthday quote quote"
        ;
    }

```

Dit is de grid css voor de desktop versie en het werkt gelukkig ook maar veel elementen staan toch niet goed als ik het scherm wat groter of kleiner maakte in de browser inspector, de oorzaak hiervan weet ik niet en vond het niet handig om super veel breakpoints toe te voegen. 

***

## Animations 🤖 

Omdat ik tijdens mijn vorig project kennis heb gemaakt met CSS animations dacht ik dat het leuk zou zijn om hier meer mee te experimenteren tijdens dit project maar toch wilde ik het simpel houden. Ik zat bijvoorbeeld te denken aan scroll driven animaties voor de bento layout maar dat is misschien een stapje te ver. Wel heb ik twee leuke tekst animaties kunnen toe maken aan de hand van deze tutorial [CSS Gradient Text Animation](https://www.youtube.com/shorts/HUkZxON7t1I), zie CSS hieronder. 

```css
.oneliner-text {
    background: linear-gradient(45deg,
            #274fbd,
            #01d8fd,
            #14dfea,
            #3fc12a,
            #f9ac07,
            #5406d9,
            #e912a3,
            #7a3bca,
            #f9ac07,
            #7a3bca);
    background-size: 400% 400%;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    animation: gradient 15s ease infinite;
}

@keyframes gradient {
    0% {
        background-position: 0 50%;
    }

    50% {
        background-position: 100% 50%;
    }

    100% {
        background-position: 0 50%;
    }
}
```

***

## Image Carousel
Naast de animaties heb ik ook een techniek herhaald uit mijn vorige project genaamd Scroll Snapping voor mijn foto carousel. Ook had ik een carousel indicator willen toevoegen met Javascript of scroll driven animations (Hopelijk de volgende keer).

```css

.img-carousel {
    margin: var(--secondary-spacing) var(--secondary-spacing) 0em var(--secondary-spacing);
    padding-left: 0.75em;
    /* so the first img centers */
    display: flex;
    gap: 50px;
    /* Spacing between cards */
    overflow: auto;
    scroll-snap-type: x mandatory;
    scroll-behavior: smooth;
    scroll-padding: 0 20px;
}

```

***

## Custom JSon 
```js

{
"birthday": "06/02/2004", 
"age" : "19",
"oneLiner" : "Silence SvP",
"quote" : "Only concious for today."

}

```

```html 
     <section class="oneliner">
      <h2 class="oneliner-text">
        <%= data.custom.oneLiner%>
      </h2>
    </section>
```
***


## Bronnen 🔗 

* [Grid Areas](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-areas)

* [CSS Scroll Snap](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap))

* [Why use DVH over VH](https://blog.stackademic.com/exploring-css-units-unleashing-the-power-of-dvh-over-vh-1ff61b9c87ae)

[JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)



