# Data Manipulatie met filter(), map() en reduce.
In mijn prototype heb ik een manier gevonden om de data uit de quotes API te manipuleren. Hiermee bedoel ik met het filtreren en of sorteren van de data. 
Om de data te manipuleren heb ik de `.filter()` methode gebruikt. 

## Inhoud
- [Idee](https://github.com/K3A101/stress-relief-quotes/wiki/Filter#idee)
- [Stappen om de filter functionalite te maken](https://github.com/K3A101/stress-relief-quotes/wiki/Filter#stappen-om-de-filter-functionaliteit-te-maken)
- [Zoekbalk uit de DOM halen](https://github.com/K3A101/stress-relief-quotes/wiki/Filter#1-zoekbalk-uit-de-dom-halen)
- [Data halen met Fetch](https://github.com/K3A101/stress-relief-quotes/wiki/Filter#2-data-halen-met-fetch)
- [Searchbar werkend maken](https://github.com/K3A101/stress-relief-quotes/wiki/Filter#3-searchbar-werkend-maken)
- [De nieuwe array op de HTML pagina weergeven](https://github.com/K3A101/stress-relief-quotes/wiki/Filter#4-de-nieuwe-array-op-de-html-pagina-weergeven)
- [Volledige code](https://github.com/K3A101/stress-relief-quotes/wiki/Filter#volledige-code)
- [Bronnen](https://github.com/K3A101/stress-relief-quotes/wiki/Filter#bronnen)
---
## Idee
Mijn idee was om met een searchbar quotes zoeken op basis van de naam van de auteur. En als je de naam intypt dan past de content zich aan de juiste criteria. 

## Stappen om de filter functionaliteit te maken
### 1. Zoekbalk uit de DOM halen
Ten eerste heb ik de zoekbalk uit de HTMl geselecteerd en in de `searchInput` variabele opgeslagen. Verder heb ik de main van de dom geselecteert, waar de data gerendered moet worden. Als laatste heb ik een lege array gemaakt, die gevuld moet worden met de gefiltreerde data. 

```javascript
const searchInput = document.getElementById('search');
const theContent = document.getElementById('content')
let newArray = [];

```

### 2. Data halen met Fetch
Daarna heb ik met fetch de data uit de API gehaald en die opslaan in de nieuwe Array. 
De gefiltreerde data wordt gerendered door de `updateDisplayData()` functie. 

```javascript

fetch('https://opensheet.elk.sh/14joQ9h8M0ydoJJ-fNYN68ls3TWPCvk8ZvBJvUXpF1cQ/sheet1')
.then(response => response.json())
.then(data => {
    newArray = data;
    updateDisplayData(newArray)
})
.catch(error => console.error(error));

```

### 3. Searchbar werkend maken
Verder heb ik een event listener geplaats bij de input element. Die Zorgt ervoor dat de ingetoetse data, de Array van de APi filtreert. Dus Wanneer de gebruiker een letter intoetst dan verandert de hoeveelheid gegevens in de Array. De waarde wordt in lowercase gelezen dankzij de `.toLowerCase()` methode. Dan heb ik een if statement toegevoegd. De statement zegt dat als de waardes in de Array groter is dan nul, maak een nieuwe array aan op basis van wat het getypt is. Dus op basis van de autersnaam. 

```javascript
searchInput.addEventListener('input', ()=> {
    const query = searchInput.value.toLowerCase();

    if(newArray.length > 0) {
        const filteredArray = newArray.filter(item => {
             return item.author.toLowerCase().includes(query);
            //  item.tags.toLowerCase().includes(query);
        });
        
                updateDisplayData(filteredArray)
    }
});

```

### 4. De nieuwe Array op de HTML pagina weergeven
Uiteindelijk heb ik een functie gemaakt waarvan ik de gefitreerde Array op de HTML pagina laat komen.

```javascript
function updateDisplayData(data) {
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

```

***
### Volledige code
```javascript

const searchInput = document.getElementById('search');
const theContent = document.getElementById('content')
let newArray = [];

fetch('https://opensheet.elk.sh/14joQ9h8M0ydoJJ-fNYN68ls3TWPCvk8ZvBJvUXpF1cQ/sheet1')
.then(response => response.json())
.then(data => {
    newArray = data;
    updateDisplayData(newArray)
})
.catch(error => console.error(error));

searchInput.addEventListener('input', ()=> {
    const query = searchInput.value.toLowerCase();

    if(newArray.length > 0) {
        const filteredArray = newArray.filter(item => {
             return item.author.toLowerCase().includes(query);
            //  item.tags.toLowerCase().includes(query);
        });
        
                updateDisplayData(filteredArray)
    }
});


function updateDisplayData(data) {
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
---
### Bronnen
- https://www.youtube.com/watch?v=R8rmfD9Y5-c
- https://medium.com/@sub.metu/advanced-data-manipulation-javascript-b309fd008c6d
