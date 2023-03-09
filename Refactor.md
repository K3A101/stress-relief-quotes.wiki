# Refactor code 
Refactoren betekent herstructureren. Ik heb mijn javaschript codes geplits in modules. De modules worden geexporteerd eb importeerd waar nodig.
Het bedoeling hiermee is om de code  leesbaar te maken met. 


## Inhoud
- [Refactor code](https://github.com/K3A101/stress-relief-quotes/wiki/Refactor#refactor-code)
- [API.js](https://github.com/K3A101/stress-relief-quotes/wiki/Refactor#apijs)
- [Render.js](https://github.com/K3A101/stress-relief-quotes/wiki/Refactor#renderjs)
- [Router.js](https://github.com/K3A101/stress-relief-quotes/wiki/Refactor#routerjs)
- [States.js](https://github.com/K3A101/stress-relief-quotes/wiki/Refactor#statesjs)
- [Filter.js](https://github.com/K3A101/stress-relief-quotes/wiki/Refactor#filterjs)
- [Main.js](https://github.com/K3A101/stress-relief-quotes/wiki/Refactor#mainjs)
- [Bronnen](https://github.com/K3A101/stress-relief-quotes/wiki/Refactor#bronnen)
---

Ik heb mijn code geplitst in de volgende bestanden:
- api.js
- render.js
- router.js
- states.js
- Filter.js
- main.js


## API.js
In mijn api.js bestand heb ik een functie waar ik de data gaat fetchen. In de functie gebeuren een aantal dingen. 

1. Ten eerste de loading-state gaat in met de functie `showloader()`,
1.  daarna ga ik de api fetchen met fetch()
1. er wordt de request status checken.
1. de functie `addData()` wordt aangeroepen.

Al de drie angeroepen functie worden van de states.js en de render.js

### Zo zie de api.js formule uit
```javascript

import { showLoader } from "./states.js";
import { checkError } from "./states.js";
import { addData } from "./render.js";


export let globalData;

export function fetchData() {
    showLoader()
    fetch('https://opensheet.elk.sh/14joQ9h8M0ydoJJ-fNYN68ls3TWPCvk8ZvBJvUXpF1cQ/sheet1')
        .then(checkError)
        .then((data) => {
            globalData = data;

            addData(data)
            console.log(data)
        })
        .catch((error) => {
            console.log(error);
        });

}

```
--- 
## render.js

In mijn render.js heb ik een functie die ervor zorgt dat de data uit de API, op de html wordt gerendered. 
Ik had eerst de html, in de jaascript geschreven en met `insertAdjacentHTML()` plaatst ik de data in mijn HTML document. 

### Stappen
1. eerst selecteer ik de secttion waar ik de content wil plaatsen met `getElementByID()`
1. Ik maak een lege html variabel. 
1. Daarna maak ik een loop voor om alle data  te renderen in mijn html bestand.
1.daarna exporteer ik deze functie van render.js naar mijn api.js in de `fetchdata()` functie.

```javascript

export function addData(data) {
    const section = document.getElementById('content');

    let html = ''
    data.forEach(item => {

        html = `
          <article>
           <section>
              <q>${item.quote}</q>

              <p class="author">${item.author}</p>
            </section>
            <section>
              <img src="${item.avatar}" alt="Avatar">
              <p>${item.bio}</p>
            </section>
            <ul>
              <li>${item.tags}</li>                
            </ul>             
          </article>
      `;

        section.insertAdjacentHTML("beforeend", html)
        // tagElement.insertAdjacentHTML("beforeend", `# ` + `${tag}`)
    });

}

// Voor de gefilterde data
export function updateFilterData(data) {
  const theContent = document.getElementById('content');
  theContent.innerHTML = '';


  let html = ''
  data.forEach(item => {

    html += `
          <article>
           <section>
              <q>${item.quote}</q>

              <p class="author">${item.author}</p>
            </section>
            <section>
              <img src="${item.avatar}" alt="Avatar">
              <p>${item.bio}</p>
            </section>
            <ul>
              <li>${item.tags}</li>                
            </ul>             
          </article>
      `;
  });

  theContent.insertAdjacentHTML('beforeend', html);
}


```

***

## Router.js
In mij router.js bestand waar ik naar een ander pagina kan gaan met als de hash `#` is verandert. Dit is mogelijke met de hashChange event. 



```javascript

import { globalData } from "./api.js";

export function onRouteChanged() {
    // console.log(window.location.hash);
    const hash = window.location.hash;
    const routerView = document.getElementById('router-view');
    const homePage = document.getElementById('content');



    if (!(routerView instanceof HTMLElement)) {
        throw new ReferenceError("No router view element available for rendering");
    }

    switch (hash) {
        case "#content":
            window.location = "index.html"
            break;

        case "#about":
            console.log(globalData)
            routerView.innerHTML = `  
            
            <section id="about">
           
            <article>
                <h2>Over Design quotes</h2>
                <p>Dit is de design quote app voor studenten die inspiratie zoeken.</p>
            </article>
            
        </section>
`;
            
            break;


        default:
            routerView.innerHTML = "<h1>404 - Page not found</h1>";
            break;
    }
}

```

--- 

## States.js

In mijn states.js bestand staan alle ui state stack die in mijn prototype verschijnen. Tot nu toe heb ik alleen de error state en de loading state uitgewerkt. De error state kun je alleen nog op de console.log zien. Ik moet het zo maken dat het alsnog zichtbaar wordt op de pagina. 
In dit bestand heb ik o.a een `checkError()` functie die chekt dat de de request goed is gefetch. Verder heb ik de showLoader functie die ervoor zorgt dat de schermt laad voordat de content geladen is. Al deze functie worden geexporteerd naar de main.js bestand.

```javascript
// Error states

export function checkError(response) {
    if (response.status >= 200 && response.status <= 299) {
        return response.json();
    } else {
        throw Error(response.statusText);
    }
}

// Loading states
// De pagina toont een skeleton aan 
export function showLoader() {
    const loader = document.querySelectorAll('.loading');
    loader.forEach(item => {
        item.classList.add("display");
        setTimeout(() => {
            item.classList.remove("display");
        }, 1000)
    })

}
//// Nadat de pagina wordt geladen worden de container vervangen door een afbeelding
export function replaceUserImg() {
    const imageContainer = document.getElementById('image-container');
    // Hier maak ik een nieuwe img tag
    const image = new Image()
    image.src = "../spa/images/mijn-foto.jpg";
    image.addEventListener('load', () => {
        imageContainer.style.backgroundImage = `url(${image.src})`; /* Replace the background color with the loaded image */
        imageContainer.classList.remove('placeholder');
    })

}

// Wanneer de pagina geladen is wordt de titel design quotes zichtbaar
export function replaceAppName() {
    const textTitle = document.getElementById("text-title");
    // const appTitle = document.querySelector('loading-app-name');

    window.addEventListener('load', () => {
        textTitle.innerHTML = `Design <span>quotes</span>`;
        textTitle.classList.remove('loading-app-name');
    })
}

```
---
## Filter.js
In de filter.js bestand, heb ik een functie dat ervoor zorgt dat de tags menu geopend wordt als die knop gelikt wordt. De `openFilter()` functie wordt geroepen in click eventlister die te vinden is in mijn main.js bestand.

```javascript
//filter.js
export function addTags(data) {
    const tagsContainer = document.querySelector('header section:nth-of-type(2) ul');

    let listItem = ''
data.forEach(item => {
  listItem = `<li>${item.tags}</li>`;

  tagsContainer.insertAdjacentHTML('beforeend', `${listItem}`)
});
}

// Als je op de button filter klikt dan open je het filter nmenu met tags
export function openFilter() {
  const menu = document.querySelector('header section:nth-of-type(2) ul');
  menu.classList.toggle('show-container');
}
```
--- 
## Main.js
In me main.js wordt alleen de states.js functie, API en de router geimporteerd.

```javascript
import { fetchData } from "./modules/api.js";
import { replaceUserImg, replaceAppName, replaceUserName } from "./modules/states.js";
import { onRouteChanged } from "./modules/router.js";
import { updateFilterData } from "./modules/render.js";
import { openFilter } from "./modules/filter.js";

//Variabele
const searchInput = document.getElementById('search');
const filterButton = document.querySelector(' button');
let newArray = [];

// functies
fetchData()

filterDataByName()

replaceUserImg()

replaceAppName()

replaceUserName()

//Filter functionaliteit
function filterDataByName(){
  const url = 'https://opensheet.elk.sh/14joQ9h8M0ydoJJ-fNYN68ls3TWPCvk8ZvBJvUXpF1cQ/sheet1';
  
  fetch(url)
.then(response => response.json())
.then(data => {
    newArray = data;
    updateFilterData(newArray)
})
.catch(error => console.error(error));
}

// Eventlisteners
searchInput.addEventListener('input', ()=> {
    const query = searchInput.value.toLowerCase();

    if(newArray.length > 0) {
        const filteredArray = newArray.filter(item => {
             return item.author.toLowerCase().includes(query);
           
        });
        
                updateFilterData(filteredArray)
    }
    
});

filterButton.addEventListener('click', openFilter);
//router
window.addEventListener("hashchange", onRouteChanged)

// Bron: https://dev.to/vaishnavs/displaying-loading-animation-on-fetch-api-calls-1e5m
//Bron: https://flaviocopes.com/es-modules/
//Bron: https://www.youtube.com/watch?v=R8rmfD9Y5-c
```
---
### Bronnen
- https://flaviocopes.com/es-modules/
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules