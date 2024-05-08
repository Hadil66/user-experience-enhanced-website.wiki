# Maandag 15 april
## Analyseren
> Ontwerp en maak een interactieve functionaliteit voor je opdrachtgever. Hiervoor moet je data opslaan met een formulier en POST en ga je client-side de website verrijken met loading states, feedback en success states.

### Definitions of done
*  Je website is online gepubliceerd
*  Je hebt je proces bijgehouden in de Wiki
*  Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren
*  Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen
*  Je toont aan dat je in de bouwfase verschillende server-side en client-side methoden en technieken hebt ingezet om het ontwerp te realiseren
*  Je toont aan dat je in de testfase verschillende methoden en technieken hebt ingezet om te testen of jouw website voldoet aan standaarden en gebruiksvriendelijk is
*  Je hebt client-side Javascript gebruikt om de interface te verrijken

**Werkwijze:**
1. De Core Functionality bouwen in HTML, zo nodig met server-side rendering. De content layer. Zodat de website het in de meest eenvoudige vorm goed doet. 
1. CSS toevoegen voor de Presentation Layer. 
1. Extra enhancements toevoegen om de User Experience te verbeteren.

**Wat ga ik per fase doen?**

* **Analyseren:** Inventariseren wat er moet gebeuren om de taak uit te voeren, user story, DOD en projectboard aanmaken.
* **Ontwerpen:** Wireflow en UML diagram maken voor de gekozen user story / interactie.
* **Bouwen:** Refactoren, code enahncen en array maken voor de nieuwe playlist
* **Testen:** Performance test, code door de validator halen en een toegankelijkheidstest doen met lighthouse test. De site op verschillende browsers en devices testen.
* **Integreren:** De site via render Live zetten. 

[Project board](https://github.com/fdnd-agency/tumi-mundo/projects?query=is%3Aopen) , 
[Project board 2](https://github.com/users/Hadil24A/projects/1/views/1)

#### User story
* De gebruiker wil een playlist kunnen aanmaken. Als developer ga ik extra enhancements toevoegen om de User Experience te verbeteren
* Als gebruiker wil ik een playlist kunnen markeren als favoriet


## Ontwerpen
### Wireflow 
<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/ba0c2b4a-7cc5-4818-bba5-2a98c263d644" width="600px">

Ik heb een wireflow gemaakt daaronder heb ik de routes aangegeven. Ook heb ik de data genoteerd die opgehaald of gepost wordt.

### UML diagram
<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/c2d75e9d-36ed-4e32-bcdd-6b47da5246d1" width="600px">

# Dinsdag 16 april
## Bouwen
Als eerst heb ik de oude code in deze nieuwe repo gezet en ben begonnen met refactoren. -> [commit](https://github.com/Hadil24A/user-experience-enhanced-website/commit/6c50914ccf70ae05f63baa8799d7d00694aa8a93)

## Ontwerpen
### UI states
<img src="https://github.com/Hadil24A/user-experience-enhanced-website/assets/144008714/605e2658-da23-4d18-a051-0d5c0494eb73" width="300px">

### UML Diagram
<img src="https://github.com/Hadil24A/user-experience-enhanced-website/assets/144008714/51abc9f9-12d6-4693-92b5-52eb15d7b7ef" width="300px">

# Woensdag 17 april
## Bouwen
In deze [commit](https://github.com/Hadil24A/user-experience-enhanced-website/commit/bd84e5dc4c849587441456ad8b162c637f765717) laat ik zien dat ik de afbeeldingen in de ejs een height en width gegeven die ik uit de database heb opgehaald. Dat heb ik gedaan om cumulative layout shift te voorkomen. 
```
fetchJson('https://fdnd-agency.directus.app/items/tm_playlist?fields=*,image.id,image.height,image.width'),
```
```
<img src="https://fdnd-agency.directus.app/assets/<%= playlist.image.id %>" 
alt="playlist" height="<%= playlist.image.height %>" width="<%= playlist.image.width %>">
```

# Donderdag 18 april , Vrijdag 19 april 
## Bouwen 
### Like button 🥲
[Commit Like button](6acf83017201a89f16525fec27bfe559cccc431f)

Met behulp van teamgenoten, Joost en het voorbeeld van Krijn heb ik deze code geschreven. 
#### EJS

```
<article class="likedPlaylists">
            <h4>Liked playlists</h4>
            <a href="#">
                <% let filteredPlaylist = playlist.filter(playlist => favourites[playlist.id]); %>
                <% if (filteredPlaylist.length > 0) { %>
                <ul class="playlist">
                    <% filteredPlaylist.forEach(playlist => { %>
                    <li>
                        <% if (playlist.image) { %> 
                        <img src="https://fdnd-agency.directus.app/assets/<%= playlist.image.id %>" alt="playlist" 
                            height="<%= playlist.image.height %>" width="<%= playlist.image.width %>"> 
                        <%  } else { %>
                        <img src="./images/placeholder.png" alt="placeholder">
                        <% } %>    
                        <p><%= playlist.title %></p>
                        <a href="#" class="playPlaylist" type="button"><%- include('./partials/playbuttonSVG') %> </a>
                        <p>31 min. 55sec</p>
    
                        <form method="POST" action="/<%= playlist.id %>/like-or-unlike">
                        <button class="unlike-button" title="unlike playlist" type="submit" name="action" value="unlike">                                        
                            <%- include('./partials/filledHeartSVG') %>
                        </button>
                        </form>
                    </li>
                    <% }) %>
                </ul>
                <% } else { %>
                <p class="no-playlist">You currently have no liked playlists</p>
                <% } %>
            </a>
        </article>
```

#### Server-side JavaScript

```
let favourites = [];

  app.post('/lessons', function(request, response) {
      response.render('playlist');
      
      let action = request.body.action;
  
      if (action === 'like') {

          let playlistId = Number(request.params.playlistId);
          favourites[playlistId] = true;
      } else if (action === 'unlike') {

          let playlistId = Number(request.params.playlistId);
          favourites[playlistId] = false;
      }
  
      if (request.body.enhanced) {
          response.render('playlist');
      } else {
          response.redirect(303, '/lessons');
      }
  });
```
# Zondag 21 April
## Testen
### Performance test
> Desk-top version

Uit de performance test kwam een score uit van 100 🎉
 
* **First Contentful Paint (FCP):**
De eerste weergave met content is op de desktop 0,5 seconden dat is vrij snel tot de eerste tekst of afbeelding wordt weergegeven.

* **Total Blocking Time:**
De totale blokkeertijd is de som van alle perioden tussen Eerste tekenbewerking met content (FCP) en Tijd tot interactief. Op de desktop is dat 0ms.

* **Speedindex:**
Snelheidsindex laat zien hoe snel de content van een pagina zichtbaar is. Op de desktop version heeft de speedindex score van 0,6s.

* **Largest Contentful Paint (LCP):**
De Largest Contentful Paint geeft het tijdstip aan waarop de grootste tekst of afbeelding is weergegeven. De desktop version heeft een score van 0,7s.

* **Cumulative Layout Shift:**
De Cumulative Layout Shift meet beweging van de zichtbare elementen binnen de viewport. Op de mobile is dat 0 en op de desktop is dat 0.

***

> Mobile version

Uit de performance test kwam een score uit van 91.
 
* **First Contentful Paint (FCP):**
De eerste weergave met content is op mobile 1,2 seconden dat is vrij snel tot de eerste tekst of afbeelding wordt weergegeven.

* **Total Blocking Time:**
De totale blokkeertijd is de som van alle perioden tussen Eerste tekenbewerking met content (FCP) en Tijd tot interactief. Op mobile is dat 0ms.

* **Speedindex:**
Snelheidsindex laat zien hoe snel de content van een pagina zichtbaar is. Op de mobile version heeft de speedindex score van 1,4s.

* **Largest Contentful Paint (LCP):**
De Largest Contentful Paint geeft het tijdstip aan waarop de grootste tekst of afbeelding is weergegeven. De mobile version heeft een score van 3,4s. Dat is aanzienlijk langer dan op de desk-top versie.

* **Cumulative Layout Shift:**
De Cumulative Layout Shift meet beweging van de zichtbare elementen binnen de viewport. Op de mobile is dat 0 en op de desktop is dat 0,032.

<img src="https://github.com/Hadil24A/user-experience-enhanced-website/assets/144008714/9274fe3c-03c7-4632-bed3-782eb4dc6356" height="150px">

<img src="https://github.com/Hadil24A/user-experience-enhanced-website/assets/144008714/f94a00a5-3fd9-44d1-9e68-9ecdc8b6af5f" height="150px">

### Accessibility test
De toegankelijkheidstest gaf een score van 58, dat is vrij laag. Om een hogere score te krijgen, moet ik 
* de knoppen een meer toegankelijke naam geven;
* de links een herkenbare naam geven (tijdelijk een #);
* het contrast verhogen (wit op blauw);
* het ID voor de language button naar een class veranderen aangezien er meerdere talen zijn);
* (li heeft een class ?)

=> Contrast verhoogd!! Zie [Week 3](https://github.com/Hadil24A/user-experience-enhanced-website/wiki/Week-3#analyseren)

<img src="https://github.com/Hadil24A/user-experience-enhanced-website/assets/144008714/9dad70e5-fa13-4384-8835-28a2b03bb369" height="150px">

<img src="https://github.com/Hadil24A/user-experience-enhanced-website/assets/144008714/5205731b-68ee-4f95-ae2e-897b8bce8d7d" height="50px">

