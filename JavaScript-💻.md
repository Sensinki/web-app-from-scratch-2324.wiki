The ES6 method was used for JavaScript. 

### HAMBURGER MENU

If the user clicks on the button, the 'nav' element will be assigned the 'showMenu' class that I added. This class will be designed using CSS. The same process applies for closing. I added a mini code to close it with esc to make it a user friend.
```JS
// Resource: https://codepen.io/shooft/pen/MWZYoqa */
// open the menu
const openButton = document.querySelector("header > button");
openButton.addEventListener("click", () => {
    const theNav = document.querySelector("nav");
    theNav.classList.add("showMenu");
});

// close the menu
const closeButton = document.querySelector("nav button");
closeButton.addEventListener("click", () => {
    const theNav = document.querySelector("nav");
    theNav.classList.remove("showMenu");
});

// close the menu with "esc"
window.addEventListener("keydown", (event) => {
    if (event.key === "Escape") {
        const theNav = document.querySelector("nav");
        theNav.classList.remove("showMenu");
    }
});
```

I have also used JavaScript for APIs. You can find the link below.

### [WEB API](https://github.com/Sensinki/web-app-from-scratch-2324/wiki/Web-API-%F0%9F%92%BB)

### [FETCHING A JSON FILE](https://github.com/Sensinki/web-app-from-scratch-2324/wiki/JSON-file-%F0%9F%92%BB)