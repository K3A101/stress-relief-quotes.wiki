# Quotes Api

## Inhoud
- [lnleiding](https://github.com/K3A101/stress-relief-quotes/wiki/API#inleiding)
- [Hoe maak je een eigen Api](https://github.com/K3A101/stress-relief-quotes/wiki/API#hoe-maak-je-een-eigen-api)
- [Stappen om API te maken met google sheets](https://github.com/K3A101/stress-relief-quotes/wiki/API#stappen-om-api-te-maken-met-google-sheets)
- [Data ophalen met Fetch](https://github.com/K3A101/stress-relief-quotes/wiki/API#data-ophalen-met-fetch)
- [Hoe wordt de HTML geschreven met de API Data](https://github.com/K3A101/stress-relief-quotes/wiki/API#hoe-wordt-de-html-geschreven-met-de-api-data)
- [Bronnen](https://github.com/K3A101/stress-relief-quotes/wiki/API#bronnen)

---
## Inleiding

De quotes api ging stuk  en ik moest een nieuwe api toevoegen in mijn webappliatie. IK heb gekozen om zelf een api te maken met behulp van google sheets. De google sheet werk als een backend database. De gegevens die ik heb gebruit waren van de eerder [Quotes API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/fdnd-quotes.md).
## Hoe maak je een eigen Api

Voor mijn project heb ik zelf een api gemaakt met behulp van google sheet en de APi van [Ben Borgers](https://github.com/benborgers/opensheet#readme). Om de spreadsheets een json bestand te maken heb ik een aantal stappen doorgenomen. 

### Stappen om API te maken met google sheets

- Data invullen in google sheets

 <img src="https://github.com/K3A101/stress-relief-quotes/blob/main/spa/images/quote-api-spreadsheet.png">

- De header is vetgedrukt en die is de objectnaam. Ik heb ook de eerste row gevriesd want anders krijg foutmelding
- Verder heb ik mijn spreadsheats gepubliceerd op de web.

 <img src="https://github.com/K3A101/stress-relief-quotes/blob/main/spa/images/publish-to-web.png">  

- De sharing link heb ik iedereen als viewer gegeven. Ik ben de enige met toegang naar het spreadsheet.
- Ik heb de api link van Ben Borgers gebruikt. 
  
 ```
 https://opensheet.elk.sh/spreadsheet_id/tab_name
 ```
- Ik heb  mij spreadsheet code/id and sheet naam aan de link toegevoegd:
```
 https://opensheet.elk.sh/14joQ9h8M0ydoJJ-fNYN68ls3TWPCvk8ZvBJvUXpF1cQ/sheet1
 ```
- De code kun je vinden bij de url van de spreadsheet bestand.

<img src="https://github.com/K3A101/stress-relief-quotes/blob/main/spa/images/json-bestand.png">

Als je deze stappen uitvoert heb je een json bestand met een APi url die je kan fetchen. Een voordeel is dat je data in de spreadsheet  kan toevoegen en wordt de json bestand automatisch aangepast. 

---

## Data ophalen met Fetch
De link werkt zoals andere API. Om de data van dit Api op te halen moet je de fetch methode gebruiken. In mijn code heb ik de Fetch in een functie `fetchData()`geschreven en die staat in mijn API.js bestand. De functie wordt in mijn main.js bestand geroepen. Verder heb in mijn fetch functie. Twee andere functie (`addData()` en `addTags()` )die ervoor zorgt dat de data gerendered wordt op de HTML pagina. Ze worden in de fetchdata geroepen. Hieronder zie je een stukje code hierover:

```Javascript
//Api.js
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

## Hoe wordt de HTML geschreven met de API Data?
Om de opgehaalde data van de API op de HTML pagina te laten zien, heb ik gebruikt gemaakt van template literals. Ik heb een functie `addData()` in mijn render.js bestand gemaakt. In de functie heb ik de section geselecteerd met `.getElementById()` om de data daarin te zetten. Verder heb ik een lege variabele `let html = '';`gemaakt. In die variabele wordt een html structuur geschreven. Het is een for Eachloop, dus alle objecten in de Array worden weergegeven. 
Dus wat hier gebeurd is dat in de section met de id `#content`, wordt alle data in een article element geplaatst. Met `insertAdjacentHTML()` zet ik de html variabele in de DOM. Als Laaste wordt de `addData()` functie geroepen in de `FetchData()` functie. Hieronder is een stuk code hierover.

```javascript
//Render.js
function addData(data) {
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




---
### Bronnen
- https://github.com/benborgers/opensheet#readme
- https://benborgers.com/posts/google-sheets-json
- https://gomakethings.com/how-to-use-the-fetch-api-with-vanilla-js/
- https://wesbos.com/template-strings-html
- https://learnwithparam.com/blog/how-to-handle-fetch-errors/