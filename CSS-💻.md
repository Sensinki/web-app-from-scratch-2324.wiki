This is my css ....


I started with importing fonts 
```css
@import url("https://fonts.googleapis.com/css2?family=Honk&family=VT323&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Stylish&display=swap");
```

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

```css
/* CUSTOM PROPERTIES */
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