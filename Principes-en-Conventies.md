# pleasurable ui
### Andere kleur slider
**Slider veranderd van kleur:** Wanneer de slider meer naar het positieve gaat word de kleur van het article waar dit in zit groener en als dit naar het negatieve gaat steeds roder.
Dit is met behulp van javascript en css properties gemaakt. Wanneer js niet werkt, werkt de animatie niet, maar de slider kan nog wel gebruikt worden

> Heel overdreven gemaakt, maar wel zelf bedacht :D

```JS
const ranges = document.querySelectorAll('[type="range"]');
const jsConfetti = new JSConfetti()

ranges.forEach((range, index) => {
    range.addEventListener('change', function(event) {
        console.log(range.value)
        console.log(`Slider ${index+1} is gewijzigd`); 
        const output = document.querySelector(`.selected .selected-${index+1}`);

        if (range.value == 5){
            console.log('jup')
            output.style.setProperty('--range-clr', "rgb(88, 187, 88)")

            jsConfetti.addConfetti({
                emojis: ['👍', '🌱', '💚', '✅'],
                emojiSize: 100,
                confettiNumber: 30,
            })
        }

        if (range.value == 4){
            output.style.setProperty('--range-clr', "#8EC58E")
        }
        if (range.value == 3){
            output.style.setProperty('--range-clr', "#98C098")
        }
        if (range.value == 2){
            output.style.setProperty('--range-clr', "#A1BDA1")
        }
        if (range.value == 1){
            output.style.setProperty('--range-clr', "#ACB8AC")
        }
        if (range.value == 0){
            output.style.setProperty('--range-clr', "#DDDDDD")
        }
        if (range.value == -1){
            output.style.setProperty('--range-clr', "#B9ABAB")
        }
        if (range.value == -2){
            output.style.setProperty('--range-clr', "#BDA1A1")
        }
        if (range.value == -3){
            output.style.setProperty('--range-clr', "#C19897")
        }
        if (range.value == -4){
            output.style.setProperty('--range-clr', "#C58E8E")
        }
        if (range.value == -5){
            console.log('nope')
            output.style.setProperty('--range-clr', "rgb(187 88 88)")
            jsConfetti.addConfetti({
                emojis: ['☹️', '💔', '❌', '👎'],
                emojiSize: 100,
                confettiNumber: 30,
            })
        }
    })
})
```

### Confetti

**Confetti slider:** Wanneer de slider naar +5 gaat komt er goede/groene confetti uit en als het naar -5 gaat komt er minder goede/rode confetti uit.

#### confetti goed
<img width="1680" alt="Scherm­afbeelding 2024-05-30 om 12 30 04" src="https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/2ec4f9fc-7a41-408b-aae2-1899418d1621">

#### confetti slecht
<img width="1680" alt="Scherm­afbeelding 2024-05-30 om 12 30 24" src="https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/cc6c9b9f-34f8-423a-beb8-7b5fafa89354">

#### Confetti bibliotheek
```HTML
<script src="https://cdn.jsdelivr.net/npm/js-confetti@latest/dist/js-confetti.browser.js"></script>
```

```JS
const jsConfetti = new JSConfetti()

jsConfetti.addConfetti({
                emojis: ['👍', '🌱', '💚', '✅'],
                emojiSize: 100,
                confettiNumber: 30,
            })
```

### Confetti Login page
Met het zelfde principe zit er nu ook confetti wanneer je op elke submit button drukt. Hierbij zit er ook een `setTimeout` op van 1s zodat de confetti wat meer te zien is.

<img width="1680" alt="Scherm­afbeelding 2024-05-27 om 13 08 57" src="https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/1b6bae2a-ee19-4840-a85b-4011a7442d2a">

Wanneer een formulier valid is komt er confetti wanneer de submit buttons word gedrukt

```JS
const jsConfetti = new JSConfetti()
formLogin.addEventListener('submit', handleSubmit)
function handleSubmit(event) {
    if(validateForm()) {
        event.preventDefault(); 
        jsConfetti.addConfetti({
            confettiNumber: 100,
        })
        setTimeout(() => {       formLogin.submit();      }, 1000);
    }
    function validateForm() {    return true; } 
    
}
```

### Progress bar als partial

**Progress bar animatie:** Bij de stappen word wanneer de pagina word geladen laat zien bij welke stap je vandaan komt en bij welke stap je nu bent (laat progressie zien).
Dit is met keyframes gemaakt en als het goed is wanneer de browser keyframes niet ondersteunt komt er geen animatie te zien, maar wel de goede kleuren? Dit was het plan maar heb dit nog niet kunnen testen.
Dit is ook meet javascript gemaakt, dus als js het niet doet komt er geen confetti, maar de slider werkt nog wel.

https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/2eef8ad7-a755-4806-83db-662d109fee6a


```HTML
<section>
        <ol class="steps">
            <li <% if (current == 'gegevens') { %> class="active"<% } %> <% if (current == 'sdgs') { %> class="done"<% } %> <% if (current == 'scores') { %> class="done-post" <% } %><% if (current == 'done') { %> class="done-post" <% } %>>
                <div>
                    <% if (current == 'gegevens') { %>
                        <div>1 </div>
                    <% } else { %>
                        <a href="/gegevens-form/JUMBO">
                            <div>✓</div>
                        </a>
                    <% } %>
                    <p><span class="info-desk" >Add</span> Client</p>
                </div>
            </li>

            <li <% if (current == 'sdgs') { %> class="active" <% } %><% if (current == 'scores') { %> class="done" <% } %><% if (current == 'done') { %> class="done-post" <% } %>>
                <div>
                    <% if (current == 'gegevens') { %>
                        <div>2 </div>
                    <% } %>
                    <% if (current == 'sdgs') { %>
                        <div>2 </div>
                        <% } %>
                    <% if (current == 'scores') { %>
                        <a href="/sdg">
                            <div>✓</div>
                        </a>
                    <% } %>
                    <% if (current == 'done') { %>
                        <a href="/sdg">
                            <div>✓</div>
                        </a>
                    <% } %>
                    <p><span class="info-desk" >Choose</span> SDG's </p>
                </div>
                
                
            </li>
  
            <li <% if (current == 'scores') { %> class="active" <% } %><% if (current == 'done') { %> class="done" <% } %>>
                <div>
                    <% if (current == 'gegevens') { %>
                        <div>3 </div>
                    <% } %>
                    <% if (current == 'sdgs') { %>
                        <div>3 </div>
                    <% } %>
                    <% if (current == 'scores') { %>
                        <div>3 </div>
                    <% } %>
                    <% if (current == 'done') { %>
                        <a href="/score-form">
                            <div>✓</div>
                        </a>
                    <% } %>
                    <p><span class="info-desk" >Add</span> Scores</p>
                </div>
                
            </li>
            <li <% if (current == 'done') { %> class="active" <% } %>>
                <div>
                    <div> 4 </div>
                    <p>Overview</p>
                </div>
            </li>
        </ol>
    </section>
```

### Progress bar keyframes
```CSS
@keyframes progress {
    0% {
        background-position: right;
    }

    100% {
        background-position: left;
    }
}

@keyframes progress-done {
    0% {
        scale: 1;
        background-color: var(--text-color);
        
    }

    50% {
        scale: 1.2;
    }

    100% {
        scale: 1;
        background-color: rgb(88, 187, 88);
        color: var(--text-color);
    }
}

@keyframes progress-active {
    0% {
        scale: 1;
        background-color: var(--text-color);
        
    }

    50% {
        scale: 1.2;
    }

    100% {
        scale: 1;
        background-color: #4763c8;
        color: var(--text-color);
    }
}
```

# daily stand-up
In de groep hebben we een discord app aangemaakt waarbij we in de ochtend/avond aangegeven wat we moesten doen en wat er nog gedaan moest worden. Hierbij refereerde we naar het projectboard. Wanneer iedereen fysiek op school aanwezig was deden we dit mondeling.

[link projectboard](https://github.com/users/KaanKalmi/projects/8/views/1)
<img width="1680" alt="Scherm­afbeelding 2024-05-30 om 14 49 04" src="https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/9b09e565-c5ca-4dd1-81ec-f923c25e134e">

# project board
[link projectboard](https://github.com/users/KaanKalmi/projects/8/views/1)
<img width="1680" alt="Scherm­afbeelding 2024-05-30 om 14 49 04" src="https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/9b09e565-c5ca-4dd1-81ec-f923c25e134e">
In het projectboard hebben we onze taken als issues hier in opgezet. Wanneer de issue is afgerond word dit met het key word 'fix' afgesloten in het pull request welke issue eraan gewerkt is.


# feature branches
We hebben als team branches gemaakt bij elke feature/pagina die we anders willen/nieuw moesten maken.
### branches in GitHub dashboard
<img width="365" alt="Scherm­afbeelding 2024-05-30 om 15 21 38" src="https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/d0cef069-ca32-44dc-afec-b2b08cdb228e">

### Branches in Github website
[link](https://github.com/KaanKalmi/CrossMarx-S11/branches)
<img width="1309" alt="Scherm­afbeelding 2024-05-30 om 15 23 00" src="https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/2fb285ba-3ac6-46ff-b5a9-e7b41fcf2b42">

# pull request
Als groep hebben we ervoor gezorgd om foto's in de pull request zetten, zodat er visueel gezien word wat er is veranderd/gemaakt.
Bij de pull requests werden ook met het key word 'fix' de issue van de pull request afgesloten wanneer dit is geapproved en gemerged.

### Een van de pull requests
<img width="934" alt="Scherm­afbeelding 2024-05-30 om 13 35 19" src="https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/e3f40600-b4aa-4723-b686-e3121b819a1c">


### Link naar alle pull requests
https://github.com/KaanKalmi/CrossMarx-S11/pulls?q=is%3Apr+is%3Aclosed

### Alle pull request die ik heb gemaakt
* https://github.com/KaanKalmi/CrossMarx-S11/pull/33 
* https://github.com/KaanKalmi/CrossMarx-S11/pull/35
* https://github.com/KaanKalmi/CrossMarx-S11/pull/38
* https://github.com/KaanKalmi/CrossMarx-S11/pull/39
* https://github.com/KaanKalmi/CrossMarx-S11/pull/21
* https://github.com/KaanKalmi/CrossMarx-S11/pull/26

# stappenplan/code regels
### Teamcanvas
![WhatsApp Image 2024-05-30 at 15 39 58 (1)](https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/219e55d6-165a-4ddb-97c3-7c03b2aef254)

### Code regels
![WhatsApp Image 2024-05-30 at 15 39 58](https://github.com/Anna-Kyra/pleasurable-ui/assets/144000242/261747c1-fcdb-45b1-a9fc-01a0da301564)

- form validations
