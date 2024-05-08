# Maandag 6 mei
## Bouwen
[Commit](https://github.com/Hadil24A/user-experience-enhanced-website/commit/c066df68f5b84af2faccd3e2c911425ff0377649)

Ik heb de action op de button verwijderd en alleen bij de input laten staan. Zo heb ik de interactie werkend gekregen. 

Vervolgens heb ik een clever transition toegevoegd. Ook is het een progressive enhancement omdat door een of ervoor te zetten, kijk ik eerst of de browser dit ondersteund. 

```
{ 
    document.startViewTransition(function() {
        document.querySelector('.heart').innerHTML = responseHTML
    });
} else { 
    document.querySelector('.heart').innerHTML = responseHTML
}
```

## Schetsen
Ik heb een nieuw idee bedacht voor de loading state en geschetst. Het hartje wordt geleidelijk gevuld.

<img src="https://github.com/Hadil24A/user-experience-enhanced-website/assets/144008714/10242892-6b25-42fb-b823-4435365d3e43" width="200px">


# Dinsdag 7 mei
## Sprint review met de opdrachtgever
- Goede animatie, misschien beter als het niet 1 keer geanimeerd wordt maar meerdere keren aangezien deze site voor kinderen is.
- Meer animaties toevoegen!