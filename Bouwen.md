## 3 Rollen
Om ervoor te zorgen dat als je op een rol klikt je jou rol toegevoegd word onder in de schema moest ik gebruik maken van ++. Dit zorgt er namelijk voor dat als je op een html element klikt er 1 waarde bijkomt:

``` js
count2++;
output2.innerHTML = count2;
```

Om ervoor te zorgen dat de bevestiging melding te voor schijn komt moet ik het eerst een display none geven. Pas als je op een van de rollen klikt geef ik het een display block mee zodat het in je browser te voorschijn komt.

``` js
document.getElementById('text2').style.display = 'flex';
```

Om er dan vervolgens ervoor zorgen dat de bevestiging melding weg gaat moet ik van de functie timout gebruik maken. Dit zorgt er namelijk voor dat het na 4 seconde verdwijnt. Het zou namelijk erg afleidend zijn als de bevestiging melding op de pagina blijft hangen.

``` js
setTimeout(() => {
   text2.remove();
}, 4000);
```
