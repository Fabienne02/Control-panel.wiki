## Week 3

In deze week heb ik de eerste dag geprobeerd de slider en button het zelfde element te laten veranderen.
Hierbij zouden ze elkaar moeten kunnen overwrite en dus een gelijk oproeping hebben.
Dit heb ik gedaan door een klein stukje javascript toe te voegen:

``const radioButtons = document.querySelectorAll("input[type='radio'")``
``const slider = document.querySelector("input[type='range']")``
``radioButtons.forEach(radioButton=>{``
``radioButton.addEventListener("click", function () {``
``const value = radioButton.dataset.temp``
``slider.value = value ``

Hierbij als de knop word ingedrukt zal de temperatuur rules van temp veranderen, en de slider zou hier aan mee veranderen.
Hierbij liep ik bij een groot probleem dat als de knop was ingedrukt de slider niet meer werkte, dit kwam omdat de selector van de knop te specafiek
was. Hierdoor zou het onmogelijk zijn dit voor elkaar te krijgen met css. Uit eindelijk heb ik dit idee moeten schappen maar heb ik wel veel geleerd over selectoren.

Vervolgens heb ik de button een andere functie gegeven
- Button 1 [°C]: De temperatuur algemeen veranderen
- Button 2 [HEAT]: Verwarming toevoegen
- Button 3 [AIRCO]: Airco toevoegen
- Button 4 [AUTO]: regeld beide verwarming en airco tot ideale aangegeven temperatuur

Gedaan met de volgende css code:

`img:nth-of-type(1) {`
  `position: absolute;`
  `height: 60px;`
  `top: 380px;`
  `visibility: hidden;`
`}`

`input:nth-of-type(3):checked ~ main img:nth-of-type(1) {`
  `visibility: visible;`
  `animation: rotation 1s linear infinite;`
`}`

`@keyframes rotation {`
  `from {`
    `transform: rotate(0deg);`
  `}`
  `to {`
    `transform: rotate(359deg);`
  `}`
`}`

`img:nth-of-type(2) {`
  `position: absolute;`
  `height: 100px;`
  `top: 360px;`
  `visibility: hidden;`
`}`

`input:nth-of-type(2):checked ~ main img:nth-of-type(2) {`
  `visibility: visible;`
  `animation: wavy 3s linear infinite;`
`}`

`@keyframes wavy {`
  `0% {`
    `transform: translateX(0%);`
  `}`
  `40% {`
    `transform: translateX(2%) translateY(2%) rotate(5deg);`
  `}`
  `80% {`
    `transform: translateX(-2%) translateY(-2%) rotate(-5deg);`
  `}`
  `100% {`
    `transform: translateX(0%);`
  `}`
`}`

`input:nth-of-type(4):checked ~ main img:nth-of-type(1) {`
  `visibility: visible;`
  `animation: rotation 1s linear infinite;`
  `margin-left: 80px;`
`}`

`input:nth-of-type(4):checked ~ main img:nth-of-type(2) {`
  `visibility: visible;`
  `animation: wavy 3s linear infinite;`
  `margin-left: -100px;`
`}`

Tenslotte heb ik een darkmode toegevoegd door middel van een checkbox. Hierbij heb ik de main zo gestreched dat hij over de body ligt en hierdoor kon in hem met de checkbox veranderen. 

![Dark mode](https://github.com/Fabienne02/Control-panel/blob/main/assets/week2-dark.jpg)

De code:
`/* DARK MODE */`
`@media (prefers-color-scheme: dark) {`
  `body {`
    `background-color: #383838;`
  `}`
`}`

`header label {`
  `position: absolute;`
  `cursor: pointer;`
  `background-color: white;`
  `box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2), 0 6px 20px 0 rgba(0, 0, 0, 0.1);`
  `height: 70px;`
  `width: 70px;`
  `border-radius: 50%;`
  `border-style: none;`
  `right: 50px;`
  `top: 50px;`
`}`

`header label p {`
  `position: relative;`
  `color: #30416d;`
  `font-weight: 800;`
  `font-size: 0.9em;`
  `display: flex;`
  `align-items: center;`
  `justify-items: center;`
  `justify-content: space-around;`
  `align-self: center;`
  `left: 15px;`
`}`

`header label:hover {`
  `box-shadow: 0 0 0.5em rgb(255, 153, 0);`
`}`

`input:nth-of-type(5):checked ~ header label p {`
  `color: rgb(255, 153, 0);`
`}`

`/* KLEUREN AANPASSEN - DARK MODE */`
`input:nth-of-type(5):checked ~ main {`
  `background-color: #383838;`
`}`

`input:nth-of-type(5):checked ~ main label {`
  `background-color: #575757;`
`}`

`input:nth-of-type(5):checked ~ main label p {`
  `color: #919191;`
`}`

`input:nth-of-type(5):checked ~ header label {`
  `background-color: #575757;`
`}`

`input:nth-of-type(5):checked ~ main fieldset label {`
  `background-color: transparent;`
`}`

`input:nth-of-type(5):checked ~ main section:nth-of-type(1) {`
  `background-color: #575757;`
`}`

`input:nth-of-type(5):checked ~ main section:nth-of-type(1) div:nth-of-type(2) {`
  `background-color: #575757;`
`}`

`input:nth-of-type(5):checked ~ main section:nth-of-type(1) div:nth-of-type(3) {`
  `border-bottom-color: #575757;`
`}`
