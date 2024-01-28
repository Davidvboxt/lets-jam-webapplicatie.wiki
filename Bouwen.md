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

## Filter & Sorteer 

Voor dit component heb ik een interactie gemaakt dat als je meer thema's wilt filteren dat je de mogleijk heb om een venster te openen met daarbij meerdere thema's. Door dit te doen heb ik een button gemaakt. Zodra je op die button klikt opent er een div in je scherm. In deze div zit alle html elementen die hiervoor nodig zijn, zoals bijvoorbeeld checkboxes en labels.

``` js
		const serviceItems = document.querySelector('.service-items');
		const popup = document.querySelector('.popup-box');
		const popupCloseBtn = popup.querySelector('.popup-close-btn');
		const popupCloseIcon = popup.querySelector('.popup-close-icon');

		serviceItems.addEventListener('click', function (event) {
			if (event.target.tagName.toLowerCase() == 'button') {
				const item = event.target.parentElement;
				const h3 = item.querySelector('h3').innerHTML;
				console.log('yes123');
				const readMoreCont = item.querySelector('.read-more-cont').innerHTML;
				popup.querySelector('h3').innerHTML = h3;
				popup.querySelector('.popup-body').innerHTML = readMoreCont;
				popupBox();
			}
		});

		popupCloseBtn.addEventListener('click', popupBox);
		popupCloseIcon.addEventListener('click', popupBox);

		popup.addEventListener('click', function (event) {
			if (event.target == popup) {
				popupBox();
			}
		});

		function popupBox() {
			popup.classList.toggle('test123');
		}
```