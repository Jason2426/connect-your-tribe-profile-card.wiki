# Midterm assesment Ⓜ️ 

### Tops 👍 

Heel tof hoe je je voortgang laat zien op je wiki's. Verschil tussen all-human-accessible-website en the-client-website is heel goed te zien.
Goede pro-actieve houding richting de opdrachtgever!
DLC goed in de vingers, meerdere keren door de cyclus.
Goed dat je de eindgebruiker al goed in het vizier hebt.
Goed dat je al actief op zoek bent naar meer feedback.

### Tips 💡 

Ga de We <3 Web sessies bijhouden.
Blijf nog steeds niet te lang hangen in Figma; ook met code kun je ontwerpen en testen. Ga designen in de browser. Op de dinsdagen kun je hierover meer kennis vergaren bij Sanne, dus ga daar ook langs.

***

# Endterm feedback 🔚 

### Tops 👍 

Heel goed hoe je feedback meeneemt naar volgende sprints, en verantwoordelijkheid neemt voor je werk!
Je werkt heel netjes, maakt mooie ontwerpen en je documenteert heel overzichtelijk.
Heel goed hoe je nieuwe techieken uitprobeert en toe weet te passen.
Je weet je heel goed te verwoorden op veel vlakken, en je bent heel reflectief.

### Tips 💡 

Blijf jezelf uitdagen in de browser; je kunt veel meer dan je denkt.
Wees trots op wat je doet; deel je werk en kennis maar :)

***

# Wat ik ermee ga doen het aankomende semester 🆕 

Ik zal mezelf blijven uitdagen met nieuwe bouw technieken voor layouts, animations, etc en ik zal meer tijd blijven besteden aan het bouwen van de website in de plaats van het ontwerpen want ik merk dat ik steeds beter word in het bouwen van de websites. Kwa documentatie zal ik het zorgvuldig en zo duidelijk mogelijk proberen bij te houden. Verder zal ik proberen om nette en overzichtelijk HTML&CSS te schrijven.

Feedback blijven meenemen en gebruiken voor de volgende keren, DLC cyclus blijven gebruiken, goed blijven reflecteren op mezelf en mijn kennis proberen te delen met medestudenten. Dit zijn een paar doelen die ik stel voor het komende semester. 

Wat ik het vorige semester ook niet elke keer op tijd heb gedaan is het vragen van feedback voor mijn ingeleverde bewijslast, dit moet ik dus op tijd doen. Bijvoorbeeld gelijk na het inleveren feedback vragen. 

***

# Feedback 2.4.3 👨‍💻 

Connect Your Tribe - Profile Card: goede reflectie, en je houdt je voortgang ook bij op je Wiki. Kijk alleen wel nog eens naar de feedback op 1.3.3, over een nieuwe manier van documenteren.

Qua code:

Je gebruikt prima dynamische data en het custom field uit de API.

Je gebruikt partials en includes om je HTML beter in te richten.

De public map heb je ook onder de knie.

Goed hoe je dit alles combineert met scroll-snap en nieuwe viewport units.

Goed hoe je écht probeert Grid Layout te snappen! Tip voor Responsive Design: probeer geen vaste maten voor breedtes of hoogtes te gebruiken.

Prima tempo ook, ga zo door!

***

# Wat ik met de feedback zal doen (2.4.3)📈 

In het aankomende semester zal ik gaan kijken hoe ik mijn iteratieve werkwijze duidelijk kan documenteren in mijn Wiki en eventueel het nog duidelijker maken van de rest van mijn documentatie. Daarnaast als ik weer een grid layout ga maken zo min mogelijk of eigenlijk geen vaste waardes geven aan elementen zodat alles in de browser zich dynamisch aanpast en ik niet oneindig breakpoints hoef toe te voegen. Het geven van vaste waardes aan elementen zou zo min mogelijk moeten en niet alleen voor het gebruik van CSS Grid. 

Mezelf blijven uitdagen en continu feedback vragen aan medestudenten of docenten zodat ik niet te lang bij een deel blijf hangen en gerust verder kan werken. 

Gelijk feedback vragen voor ingeleverde bewijslast en dus niet vergeten!!!

***

# Interessante dingen Code Review

Tijdens het schrijven van issues voor medestudenten is het me opgevallen dat vele nog ```divs``` gebruiken in de plaats van sections daarnaast geven ze ook niet de belangrijke elementen altijd een class wat onduidelijk is voor een ander die de HTML zal lezen. Het gebruik van sections word denk ik vaak onderschat en moet een gewoonte worden voor ze want het gebruik van ```sections``` maakt de HTML semantisch en verbeterd de toegankelijkheid een beetje. 


Interessante JS van Kaan voor het afspelen van een liedje als er ergens op word geklikt.

```js 

let card=document.querySelector(".card"),theme;function handleMouse(e){theme=theme||new Audio("images/themesong.mp3"),"mouseenter"===e.type?(theme.play(),console.log("Mouse enter!")):"mouseleave"===e.type&&(theme.pause(),console.log("Mouse leave!"))}card.addEventListener("click",function(){card.classList.toggle("container-flip")}),card.addEventListener("mouseenter",handleMouse),card.addEventListener("mouseleave",handleMouse);
// defer op audio zodat de audio pas wordt geladen als de gebruiker op de kaart klikt, dit is beter voor de performance en ook heb k het in 1 lijn gezet omdat ik het moest minifyen voor lighthouse

```

Custom JSON voor het ophalen van een github link van Lemuel
```js
<li><a href="https://github.com/lemuelmgsn"> <%= data.github_handle %> </a></li>
```

***

<img width="1157" alt="Screenshot 2024-02-09 at 17 12 14" src="https://github.com/Jason2426/connect-your-tribe-profile-card/assets/143999883/250e0833-764d-4a79-84ae-3b9b84458dfb">

***





