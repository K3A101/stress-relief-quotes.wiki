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
1. Daarna maak ik een loop voor om alle data  te renderen in mijn html bestand