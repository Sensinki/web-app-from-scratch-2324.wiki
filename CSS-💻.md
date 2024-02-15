This is my css ....

### Fonts 
I started my CSS with importing fonts, and to keep it tidy, I kept the lines concerning the fonts at the top. 
```css
@import url("https://fonts.googleapis.com/css2?family=Honk&family=VT323&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Stylish&display=swap");
```
### Resetting CSS
This is CSS code to reset the default margin and padding values.
```css
*,
*::after,
*::before {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: "Stylish", serif;
}

button:not(:disabled),
summary,
a {
    cursor: pointer;
}
```
### Custom Properties
This is the root code that helps me call up recurring colors and gradients without having to write the Hex or RGB code every time.
```css
:root {
    /* color */
    --color-black: #111;
    --color-white: #eee;

    --color-background: #252929;

    --light-ten: #1b1b1b;
    --ten: #2e2e2e;
    --magenta: #926f89;
    --blue: #869dca;
    --dark-blue: #a9aed7;
    --purple: #fdf1fbe4;

    --tra-light-ten: #f0e1dc8a;
    --tra-ten: #d9c0b97a;
    --tra-magenta: rgba(226, 197, 219, 0.571) 6f89;
    --tra-blue: #5670a390;
    --tra-dark-blue: #ebeefff3;
    --tra-purple: rgba(255, 246, 246, 0.973);

    --gradient-lig-ten: linear-gradient(180deg, rgba(223, 141, 158, 1) 0%, rgb(240, 201, 188) 100%);
    --gradient-ten-mag: linear-gradient(180deg, rgb(240, 201, 188) 0%, rgb(227, 162, 145) 100%);
    --gradient-mag-blu: linear-gradient(180deg, rgb(227, 162, 145) 0%, rgb(229, 156, 177) 100%);
    --gradient-blu-dar: linear-gradient(180deg, rgb(229, 156, 177) 0%, rgb(199, 129, 148) 100%);
    --gradient-mag-dar: linear-gradient(180deg, rgb(199, 129, 148) 0%, rgb(110, 121, 204) 100%);

    --header-background: rgba(139, 0, 35, 0.4);
    --box-shadow: rgba(88, 21, 48, 0.5);
    --blue-placeholder: #65657b;
    --input: #c4c4e0;
    --input-green: #b6ebc3;
    --input-pink: #ffd7d7;
}
```
### Accessible
This is root code to add a dark mode for the users that prefer to use it. 
```css
/* dark mode /
@media (prefers-color-scheme: dark) {
    :root {
        / color */
        --light-ten: #f0e1dc;
        --ten: #d9c0b9;
        --magenta: #926f89;
        --blue: #5670a3;
        --dark-blue: #181d45;
        --purple: #572c4f;

        --gradient-lig-ten: linear-gradient(180deg, rgb(41, 49, 108, 1) 0%, rgba(87, 44, 79, 1) 100%);
        --gradient-ten-mag: linear-gradient(180deg, rgba(87, 44, 79, 1) 0%, rgb(189, 100, 125) 100%);
        --gradient-mag-blu: linear-gradient(180deg, rgb(189, 100, 125) 0%, rgb(227, 162, 145) 100%);
        --gradient-blu-dar: linear-gradient(180deg, rgb(227, 162, 145) 0%, rgb(240, 201, 188) 100%);
        --gradient-mag-dar: linear-gradient(180deg, rgb(240, 201, 188) 0%, rgba(223, 141, 158, 1) 100%);
    }
}
```
This is an accessibility option that I added for users that don't want animations on the website.
```css
/* no animation in reduced mode */
@media (prefers-reduced-motion: reduce) {
    body {
        animation: none;
    }
}
```
### Responsive
This code is for making the website responsive. There are three @media versions, one for small screens, one for medium sized screens, and the third one for the bigger screens.
```css
@media (min-width: 1em) {
...
}

@media (min-width: 38em) {
...
}

@media (min-width: 57em) {
...
}

```
### States
This code is for styling the submit button, including background color, border radius, font size, hover and click.
```css
    input[type="submit"] {
        background-color: var(--blue);
        border-radius: 12px;
        border: 0;
        box-sizing: border-box;
        color: var(--input-pink);
        cursor: pointer;
        font-size: 18px;
        height: 50px;
        outline: 0;
        text-align: center;
        width: 100%;
        max-width: 17.5em;
    }

    input[type="submit"]:hover {
        background-color: var(--input-pink);
        color: var(--blue);
    }

    input[type="submit"]:active {
        background-color: var(--purple);
        transform: translateY(0.2em);
        transition-duration: 0.2s;
    }
```



### Loading
```css
    main > section:nth-of-type(4) p {
        padding-top: 1em;
        font-size: 3em;

        text-align: center;
        color: var(--color-white);
    }

    main > section:nth-of-type(4) p span {
        display: inline-block;
        animation: bounce 1.5s infinite ease-in-out;
    }

    main > section:nth-of-type(4) p span:nth-of-type(2) {
        animation-delay: 0.1s;
    }

    main > section:nth-of-type(4) p span:nth-of-type(3) {
        animation-delay: 0.2s;
    }
    main > section:nth-of-type(4) p span:nth-of-type(4) {
        animation-delay: 0.3s;
    }
    main > section:nth-of-type(4) p span:nth-of-type(5) {
        animation-delay: 0.4s;
    }
    main > section:nth-of-type(4) p span:nth-of-type(6) {
        animation-delay: 0.5s;
    }
    main > section:nth-of-type(4) p span:nth-of-type(7) {
        animation-delay: 0.6s;
    }
    main > section:nth-of-type(4) p span:nth-of-type(8) {
        animation-delay: 0.7s;
    }
    main > section:nth-of-type(4) p span:nth-of-type(9) {
        animation-delay: 0.8s;
    }
    main > section:nth-of-type(4) p span:nth-of-type(10) {
        animation-delay: 0.9s;
    }
```

I made a keyframe animation for loading effect.

```css
@keyframes bounce {
    0% {
        transform: none;
    }
    50% {
        transform: translateY(-0.5em);
    }
    70% {
        transform: rotate(360deg);
    }
    100% {
        transform: none;
    }
}

```

### Typewriter effect 

```css
/* TYPING EFFECT */
    /* Resource: https://medium.com/@valentyn.vasylenko/typewriter-effect-with-alternating-text-in-pure-css3-72cf0c7e6c5 */
    main > section:nth-of-type(1) p {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 0.2em;
    }
    .typing-1 {
        animation: typing-text1;
    }
    .typing-2 {
        animation: typing-text2;
    }
    .typing-1,
    .typing-2 {
        overflow: hidden;
        white-space: nowrap;
        display: inline-block;
        position: relative;
        animation-duration: 10s;
        animation-timing-function: steps(25, end);
        animation-iteration-count: infinite;
    }
    .typing-1::after,
    .typing-2::after {
        content: "|";
        position: absolute;
        right: 0;
        animation: caret infinite;
        animation-duration: 1s;
        animation-timing-function: steps(1, end);
    }
```

Animations with keyframes 
```css
/* TYPING EFFECT */
@keyframes typing-text1 {
    0%,
    50%,
    100% {
        width: 0;
    }
    10%,
    40% {
        width: 7.5em;
    }
}

@keyframes typing-text2 {
    0%,
    50%,
    100% {
        width: 0;
    }

    60%,
    90% {
        width: 6em;
    }
}
```

### Hamburger Menu 

I used the following codes for the opening and general style of the header. These codes are the codes on the smallest screen, a few details were coded differently on the big screen.

```css 
header {
        /* display */
        display: flex;
        justify-content: space-between;
        align-items: center;

        /* position */
        position: fixed;
        top: 0;
        z-index: 1;
        padding: 0 2em;

        /* color */
        backdrop-filter: blur(1em);
        background: var(--header-background);
        box-shadow: 0px 0px 10px 1px var(--tra-ten);

        /* sizes */
        width: 100%;
        height: 5em;
    }

    /* Resource: https://codepen.io/shooft/pen/MWZYoqa */
    header a {
        /* position */
        padding: 0.5em 0;
    }

    header button {
        /* position */
        padding: 0.5em;

        /* color */
        background-color: transparent;

        /* border */
        border: none;
        border-radius: 0.5em;
    }

    header button img {
        /* sizes */
        height: 1.5em;
    }

    nav button {
        /* position */
        justify-self: end;
    }

    nav {
        /* display */
        display: grid;
        align-content: start;
        gap: 1em;

        /* position */
        padding: 2em;
        position: fixed;
        left: 60vw;
        right: 0;
        top: 0;
        bottom: 50%;
        z-index: 10;

        /* color */
        background-color: var(--tra-dark-blue);
        backdrop-filter: invert(100%);

        /* sizes */
        height: 27em;

        /* animation */
        transform: translateX(100%);
        transition: transform 1s;
    }

    nav.showMenu {
        /* sizes */
        height: 27em;

        /* color */
        backdrop-filter: invert(100%);
        background-color: var(--tra-purple);
        box-shadow: -3px 3px 5px 0px rgba(226, 216, 248, 0.75);

        /* animation */
        transform: translateX(0);
    }

    nav ul {
        /* display */
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
    }

    nav ul li:hover a {
        /* color */
        color: var(--dark-blue);

        /* animation */
        transform: scale(1.125);
    }

    nav a {
        /* display */
        display: flex;
        align-items: center;

        /* border */
        border-bottom: solid 1px var(--dark-blue);
    }

    nav a:hover {
        /* text */
        font-weight: bold;
    }
```