## Week 2

In week 2 i started of with my sketch from week 1 and adding working elements.
My first idea was making a tempeture indicator with a conic gradient blue to red.
With slider i want to making the gradient turn making it look like the color is turing "hotter"
This is done with the conic gradient and a rotate working with the data numbers from the slider.

`background: conic-gradient(`
    `#30416d,`
    `#96b2ff,`
    `#c7bc7f,`
    `#cf8138,`
    `#ee520a,`
    `#96b2ff,`
    `#30416d`
  `);`

`[data-s1-x="0"] + body section:nth-of-type(1) div:nth-of-type(1) {`
  `transform: rotate(-70deg);`
`}`

`[data-s1-x="1"] + body section:nth-of-type(1) div:nth-of-type(1) {`
  `transform: rotate(-20deg);`
`}`

`[data-s1-x="2"] + body section:nth-of-type(1) div:nth-of-type(1) {`
  `transform: rotate(10deg);`

Etc...


Next up it's nice to know besides the color what temperature is actually is.
This usually is done with .textcontent in js but i found a way in css to change text content!
In HTML I made a P element with a indicator: Temperature

``<p>Tempature</p>``

Then in css I started off with the data of the slider + calling the p on specifity following by ::after.
This adds it after my P element. Then by adding content="" u can edit this content after your P, making it look very similair to the JS .textcontent element. 

`[data-s1-x="0"] + body section:nth-of-type(1) p:nth-of-type(1)::after {`
  `width: 100%;`
  `text-align: center;`
  `display: block;`
  `content: "0°C ";`
`}`

Then as least i wanted to work more with radiobuttons, the slider was very familiar to me but it is still js...
So i begin to experiment with radiobuttons. i started off with a section containing my buttons in HTML

` <section>`
        `<ul>`
          `<li>`
            `<input`
              `type="radio"`
              `name="choice"`
              `id="labelA"`
              `class="visually-hidden"`
              `checked="checked"`
            `/>`
            `<label for="labelA"><p>ECO</p></label>`
            `<input`
              `type="radio"`
              `name="choice"`
              `id="labelB"`
              `class="visually-hidden"`
            `/>`
            `<label for="labelB"><p>4D</p></label>`
            `<input`
              `type="radio"`
              `name="choice"`
              `id="labelC"`
              `class="visually-hidden"`
            `/>`
            `<label for="labelC"><p>AIR</p></label>`
            `<input`
              `type="radio"`
              `name="choice"`
              `id="labelD"`
              `class="visually-hidden"`
            `/>`
            `<label for="labelD"><p>H2O</p></label>`
          `</li>`
          `<li></li>`
        `</ul>`
      `</section>`

Then for the css, i made everything the label, hiding input. Meaning that when u click on the label (secretly the input), the label should change.
I did this with the follwing code:

`input:nth-of-type(1):checked ~ label:nth-of-type(1) p {`
  `color: rgb(255, 153, 0);`
`}`

`input:nth-of-type(2):checked ~ label:nth-of-type(2) p {`
  `color: rgb(255, 153, 0);`
`}`

`input:nth-of-type(3):checked ~ label:nth-of-type(3) p {`
  `color: rgb(255, 153, 0);`
`}`

`input:nth-of-type(4):checked ~ label:nth-of-type(4) p {`
  `color: rgb(255, 153, 0);`
`}`

`ul li label {`
  `/* position: absolute; */`
  `cursor: pointer;`
  `background-color: white;`
  `box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2), 0 6px 20px 0 rgba(0, 0, 0, 0.1);`
  `height: 70px;`
  `width: 70px;`
  `border-radius: 50%;`
  `display: flex;`
  `align-items: center;`
  `justify-items: center;`
  `justify-content: space-around;`
  `align-self: center;`
  `flex-direction: column;`
`}`

`li {`
  `position: absolute;`
  `top: 18%;`
  `left: 15%;`
`}`

`ul li label p {`
  `color: #30416d;`
  `font-weight: 800;`
  `display: flex;`
  `align-items: center;`
  `justify-items: center;`
  `justify-content: space-around;`
  `align-self: center;`
`}`

`ul li label:hover {`
  `box-shadow: 0 0 0.5em rgb(255, 153, 0);`
`}`

`.visually-hidden {`
  `clip: rect(0 0 0 0);`
  `clip-path: inset(50%);`
  `height: 1px;`
  `overflow: hidden;`
  `position: absolute;`
  `white-space: nowrap;`
  `width: 1px;`
`}`

`ul {`
  `list-style-type: none;`
`}`

First making sure the text color changes when clicked, 
then fixing the position and extra styling of both the label and text,
then hiding the input.
