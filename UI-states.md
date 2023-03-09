# UI states 
In mijn project hebben ik gebruikt gemaakt van de UI Stack. De UI stack bestaat uit zero state, partial state, empty state, loading state en de error state. Wat ik heb uitgewerkt, zero state, error state en de loading state.  

## Inhoud
- [Error state](https://github.com/K3A101/stress-relief-quotes/wiki/UI-states#error-state)
- [Check response satus](https://github.com/K3A101/stress-relief-quotes/wiki/UI-states#check-response-status)
- [Zichtbare foutmelding](https://github.com/K3A101/stress-relief-quotes/wiki/UI-states#zichtbare-foutmelding)
- [Loading state](https://github.com/K3A101/stress-relief-quotes/wiki/UI-states#loading-state)
- [Loader](https://github.com/K3A101/stress-relief-quotes/wiki/UI-states#loader)
- [Skeleton screen voor gebruikers avatar](https://github.com/K3A101/stress-relief-quotes/wiki/UI-states#skeleton-screen-voor-gebruikers-avatar)
- [Skeleton screen voor gebruikersnaam en applicatie naam](https://github.com/K3A101/stress-relief-quotes/wiki/UI-states#skeleton-screen-voor-gebruikersnaam-en-applicatie-naam)
- [Zero state](https://github.com/K3A101/stress-relief-quotes/wiki/UI-states#zero-state)
- [Bronnen](https://github.com/K3A101/stress-relief-quotes/wiki/UI-states#bronnen)
---

## Error state
Ik heb verschillende manieren van error state gemaakt. Allemaal gebeurd in de fetch functie. Alle functie bevinden zich in de states.js bestand en ik heb ze geimporteerd in mijn api.js bestand. 

### Check response status
In de `checkError()` functie wordt gecheckt of de response tussen de status 200 en 299 is. Als dat zo is dan wordt de dat uit de api ghaald als een json(). Anders wordt er een error gemeld.  

```javascript
//states.js
 function checkError(response) {
    if (response.status >= 200 && response.status <= 299) {
        return response.json();
    } else {
        throw Error(response.statusText);
    }
}

```

De `checkError()` functie worden in de fetchData() functie gezet, voordat de data uit de APi gehaald wordt:

```javascript
//api.js

function fetchData() {
    showLoader()
    fetch('https://opensheet.elk.sh/14joQ9h8M0ydoJJ-fNYN68ls3TWPCvk8ZvBJvUXpF1cQ/sheet1')
        .then(checkError)
        .then((data) => {

            addTags(data)
            addData(data)
          
        })
        .catch((error) => {



            displayErrorMessage()

        });
   
    }
```
### Zichtbare foutmelding
In mijn volgende error state heb ik ook de onderdeel waar ik de foutmelding op te HTML pagina te zien krijgen. Hiermee heb ik alles in de `displayErrorMessage()` functie gebplaatst. Deze functie staat onder de catch() van de fetch Api.

Wat ik doet is, ik selecteer de main uit de html en dan voeg ik een p element met de foutmelding in de main 
met `insertAdjacentHTML()`.
Wanneer een error komt in het loaden van de data, krijg je de foutmelding te zien. 

```javascript
//states.js
    const theMain = document.querySelector('main');
   let pElement = `
      <p id="error-message"><span class="material-symbols-outlined">
            refresh
        </span> There seems to be an error, reload the page please.</p> 
   `;

   theMain.insertAdjacentHTML('beforeend', `${pElement}`);
```


## Loading state
Mijn loading state wordt activeert wanneer de pagina aan het laden is, voordat de data zichtbaar wordt. Wat gebeurd is dat de content krijgt een donkergroene achtergrond, die aangeeft dat de content een dynamische data heeft, die wordt aangepast. 

In mijn htmp heb ik bij elke element die ik wil tovoegen in mijn skeleton screen loader, een class en een id gegeven. Dat was mijn plan in het begin maar ik moest per element een aprte functie laten maken zodat het werkt.


### Loader
Voor de quotes heb ik een div in de Html gemaakt, met de `class="loading loading-content"`. Dit  wordt de loading content, heeft dezelfde groote als  de quotes container. In mijn javascript heb ik dan class `.display` laten maken met die de loader verbergt na  1 seconde met `setTimeout()`.De hele showloader functie heb ik gezet voor de fetch.

```html
<!-- index.html--!>
  <div class="loading loading-content"></div>
```


```css
/* style.css*/

.loading.loading-content {
  width: 80vw;
  height: 60vh;
  aspect-ratio: 1;
  border-radius: 3em;
  padding: 1em;
  background-color: var(--donker-groen);
  display: none;
  justify-content: center;
}

.loading.display {
  display: block;
}



```

```javascript
//states.js
 function showLoader() {
    const loader = document.querySelectorAll('.loading');
    loader.forEach(item => {
        item.classList.add("display");
        setTimeout(() => {
            item.classList.remove("display");
        }, 1000)
    })

}

//api.js
function fetchData() {
    showLoader()
    fetch('https://opensheet.elk.sh/14joQ9h8M0ydoJJ-fNYN68ls3TWPCvk8ZvBJvUXpF1cQ/sheet1')
        .then(checkError)
        .then((data) => {

            addTags(data)
            addData(data)
          
        })
        .catch((error) => {



            displayErrorMessage()

        });
   
    }

```

### Skeleton screen voor gebruikers avatar
Ik kon niet hetzelfde principe gebruiken zoals bij de `showloader()` functie.
Dus ik  heb hulp gevraagd bij chatgpt. In mijn project staat helemaal bovenaan een gebruikers avatar. Het gaaf vanuit de gebruiker ingelogd is. Ik wilde doe alsof de foto aan het laden is. Dus ik heb in de `replaceUserImg()` functie de lege  afbeelding container geselecteerd en daarna met new Image,de achtergond van de container verplaatsen met een backgound-image in css. Dus dit gebeurd met de load event. 

```javascript
function replaceUserImg() {
    const imageContainer = document.getElementById('image-container');
    // Hier maak ik een nieuwe img tag
    const image = new Image()
    image.src = "../spa/images/mijn-foto.jpg";
    image.addEventListener('load', () => {
        imageContainer.style.backgroundImage = `url(${image.src})`; /* Replace the background color with the loaded image */
        imageContainer.classList.remove('placeholder');
    })

}

```


### Skeleton screen voor gebruikersnaam en applicatie naam
Hier gebeurde hetzelfde bij de vorige functie maar dit keer is het met tekst. De defaultstae van de gebruikersnaam en de  applicatienaam is verborgen totdat de pagina is helemaal geladen. En dat duurt een enkele seconden. Als er een slechte verbinding is dan duurt het wat langer. Dus ik selecteer de elementen in de html pagina en daarna worden inhoud van de elementen verplaatst met de tekst die ik zichtbaar wil laten maken. 

```javascript
// Wanneer de pagina geladen is wordt de titel design quotes zichtbaar
export function replaceAppName() {
    const textTitle = document.getElementById("text-title");
    // const appTitle = document.querySelector('loading-app-name');

    window.addEventListener('load', () => {
        textTitle.innerHTML = `Design <span>quotes</span>`;
        textTitle.classList.remove('loading-app-name');
    })
}

//Wanneer de paginageladen is wordt de gebruikersnaam zichtbaar
export function replaceUserName() {
    const username = document.getElementById('username');

    window.addEventListener('load', () => {
        username.innerHTML =`Hi Keisha,`;
        username.classList.remove('loading-username');
    })
}


```

## Zero state
Zero state is de status van de pagina wanneer de gebruiker voor het eerst de applicatie bezoekt. Hieronder ziet u een voorbeeld van mijn zero state. Wanneer de data geladen wordt, wordt er een instructie aangegeven dat de gebruiker moet swipen om de quotes te zien. Wat ik nog wilde toeveoegen is pop up die het gebruiker een korte toelichting geeft over de app.  
![Zero state](https://github.com/K3A101/stress-relief-quotes/blob/main/spa/images/design-v2.png)

---
### Bronnen
- https://www.scotthurff.com/posts/why-your-user-interface-is-awkward-youre-ignoring-the-ui-stack/
- https://learnwithparam.com/blog/how-to-handle-fetch-errors/
- https://dev.to/hariseldon27/custom-loading-animation-on-fetch-call-in-vanilla-javascript-css-html-5-1a9n
- https://dev.to/vaishnavs/displaying-loading-animation-on-fetch-api-calls-1e5m