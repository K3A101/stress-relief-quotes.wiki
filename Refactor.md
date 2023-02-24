# Refactor code 
Refactoren betekent herstructureren. Ik heb mijn javaschript codes geplits in modules. De modules worden geexporteerd eb importeerd waar nodig.
Het bedoeling hiermee is om de code  leesbaar te maken met. 

Ik heb mijn code geplitst in de volgende bestanden:
- api.js
- render.js
- router.js
- states.js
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