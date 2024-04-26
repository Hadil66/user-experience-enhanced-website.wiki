# Maandag 22 April
## Bouwen 
[Commit](https://github.com/Hadil24A/user-experience-enhanced-website/commit/6acf83017201a89f16525fec27bfe559cccc431f) 
Ik ben begonnen met het maken van een like button. 
```
<form method="POST" action="/<%= playlistItem.id %>/like-or-unlike">
   <% if (!favourites[playlistItem.id]) { %>
    <button title="like playlist" type="submit" name="action" value="like">
      <%- include('./partials/heartSVG') %>
    </button>
    <% } else { %>
    <button class="unlike-button" title="unlike playlist" type="submit" name="action" value="unlike">                                        
      <%- include('./partials/filledHeartSVG') %>
   </button>
  <% } %>
</form>
```
# Dinsdag 23 April
## Bouwen
Dinsdag heb ik de algemene styling aangepast. Zie [hier](https://github.com/Hadil24A/user-experience-enhanced-website/commit/18effaa15e9eb240688b8fd1e4b8233e263a6812q)

# Woensdag 24 April
## Testen (& bouwen)
Afgelopen zondag heb ik een performance test uitgevoerd. [Performance test 1](https://github.com/Hadil24A/user-experience-enhanced-website/wiki/Week-1#performance-test). Ik heb nu een aantal dingen veranderd, namelijk images responsive maken met `webp` en `avif`./

```
<picture>
  <source srcset="https://fdnd-agency.directus.app/assets/<%= playlist.image.id %>.avif" type="image.avif">
  <source srcset="https://fdnd-agency.directus.app/assets/<%= playlist.image.id %>.webp" type="image.webp">        
     <img src="https://fdnd-agency.directus.app/assets/<%= playlist.image.id %>" alt="playlist" 
     height="<%= playlist.image.height %>" width="<%= playlist.image.width %>"> 
</picture>
```

Ik heb krijg nog dezelfde score namelijk 91 op mobile en 100 op desktop. IK krijg nu niet meer in de diagnostics 'Serve images in next-gen formats' te zien. 

## Bouwen
Ook heb ik het muisje op de homepage geanimeerd met behulp van GSAP. [Commit](https://github.com/Hadil24A/user-experience-enhanced-website/commit/473114e71ab5d3135c6ea9fbf20637df79afc234)

<img src="https://i.imgur.com/9ieZmNF.gif" width="500px"> 
 
```
if (gsap) {
    gsap.to('.muis', {
        duration:2.5,
        ease: "bounce.in",
        y: -225,
        scale: 0.8,
    });
}
```

# Donderdag 25 April
## Bouwen
Ik heb nog wat meer gerafctored. Ik heb namelijk de playlists en stories in een partial gezet. [Commit](https://github.com/Hadil24A/user-experience-enhanced-website/commit/04bedd5697f2c734657fb00b90e8ea355cd314ff)

Ook heb ik de UI states voor de like button toegevoegd. [Commit](https://github.com/Hadil24A/user-experience-enhanced-website/commit/2030f3c09e9db7e9bbda2c9c6739b31b4393bff2) 

<img src="https://i.imgur.com/gOxHCWJ.gif](https://i.imgur.com/gOxHCWJ.gif" width="300px">

```
.heart {
    bottom: 0.5em;
    cursor: pointer;
    position: absolute;
    right: 0.5em;
    stroke: var(--menu-bg);
}

.heart:hover {
  scale: 1.2;
}

.heart:focus {
  stroke: var(--contrast);
}

.heart:active {
  fill: var(--contrast);
  stroke: var(--contrast);
}
```

Als laatst heb geprobeerd de like button te verbeteren. Ik heb mijn code met die van teamgenoten vergeleken en aangepast. => [Commit](https://github.com/Hadil24A/user-experience-enhanced-website/commit/8f01a422cab9205c1a39fd62eefe035af30109e7)


# Vrijdag 36 April 
## Analyseren
### Code en design review server-side javascript

**Feedback krijn:**
- geen try en catch gebruiken (niet netjes)
- label bij een select
- heading binnen een form -> een fieldset met legend ervan maken 
- niet altijd () => gebruiken maar ook function () (voor nu wat duidelijker) ook met promise all
- geen werkwoorden in links (voor betere url design)
- classlist toggle gebruiken bij alles, niet display block

=> omzetten naar issues