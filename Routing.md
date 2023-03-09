# Routing

Routing is het mogelijkheid om binnen de single page te navigeren naar een andere pagina. 
In mijn project heb ik gebruikt gemaakt van de hashchange event.

## Inhoud
- [Hoe werkt het](https://github.com/K3A101/stress-relief-quotes/wiki/Routing#hoe-werkt-het)
- [Bronnen](https://github.com/K3A101/stress-relief-quotes/wiki/Routing#bronnen)
---
## Hoe werkt het
Om de hashchange event te gebruiken, heb ik een functie gemaakt en daarin de bepaalde elementen gebruikt.

Mijn single page bestaat uit een main element met twee sections. De sections worden beschouwd als een pagina. Ik heb een homepagina, waar alle quotes te zien zijn, en een aboutpagina, met korte beschrijving van de applicatie. Elke pagina bevat een id en die wordt gelinkt in navigatiemenu.

Hieronder is de code:
```html
 <main id="router-view" class="grid-container-for-desktop ">

              <!-- 1ste pagina -->
        <!-- In de container #content wordt data uit de api gehaald  -->
        <section id="content">
            <div class="loading loading-content"></div>
        </section>


        <!-- Hier is de aboutpagina -->

    </main>

```

```javascript
function onRouteChanged() {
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
           
            routerView.innerHTML = `  
            
            <section id="about">
           
            <article>
                <h2>Over Design quotes</h2>
                <p>Design quotes is a single page application where students can view quotes from different design principles to gain inspiration for their projects.</p>

                <p> Design Quotes is made by Keisha Alexander </p>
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
### Bronnen
- https://developer.mozilla.org/en-US/docs/Web/API/Window/hashchange_event
- https://dev.to/aminnairi/a-router-without-a-web-server-in-vanilla-javascript-3bmg