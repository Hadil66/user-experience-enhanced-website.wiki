# Maandag 22 April
?
# Dinsdag 23 April
?
# Woensdag 24 April
## Testen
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
- styling aangepast
- image preview
- 