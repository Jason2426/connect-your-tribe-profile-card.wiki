> In de bouwfase zet je jouw eerdere visiekaartje over naar Node.

### Het oude visitekaartje overzetten naar Node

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

## Data ophalen met REST API

```js
// Haal data op uit de FDND API, ga pas verder als de data gedownload is
const data = await fetchJson('https://fdnd.directus.app/items/person/42')
```
De opgehaalde data weergeven op het visitekaartje. 
```js
      <h1 class="name"> <%= data.name %> <%=data.surname %></h1>
        <span><%= data.custom.age %></span>
      <time class="time"><%= data.custom.birthday %></time>
```




