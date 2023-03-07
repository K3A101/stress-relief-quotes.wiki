# Ui states 
In mijn project hebben ik gebruikt gemaakt van de UI Stack. De UI stack bestaat uit zero state, partial state, empty state, loading state en de error state. Wat ik heb uitgewerkt, zero state, error state en de loading state.  

## Error state
Ik heb verschillende manieren van error state gemaakt. Allemaal gebeurd in de fetch functie. Alle functie bevinden zich in de states.js bestand en ik heb ze geimporteerd in mijn api.js bestand. 

### CheckError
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
### displayErrorNessage
In mijn volgende error state heb ik ook de onderdeel waar ik de foutmelding op te HTML pagina te zien krijgen. Hiermee heb ik alles in de `displayErrorMessage()` functie gebplaatst. Deze functie staat onder de catch() van de fetch Api.

Wat ik doet is, ik selecteer de main uit de html en dan voeg ik een p element met de foutmelding in de main 
met `insertAdjacentHTML()`.
Wanneer een error komt in het loaden van de data, krijg je de foutmelding te zien. 

```javascipt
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

## Zero state