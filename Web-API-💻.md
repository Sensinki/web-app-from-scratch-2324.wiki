The externe api I am considering to add to my application is very suitable for those who have difficulty finding a hobby and want to engage in a new things. I decided to use this api because I think this api is also a good opportunity to develop my skills. 

```js
const boredapi = "https://www.boredapi.com/api/activity";
const getActivity = async () => {
    try {
        const response = await fetch(boredapi);
        const data = await response.json();
        // the activity is visible in "random" id
        document.getElementById("random").innerText = data.activity;
    } catch (error) {
        console.error("Unfortunately, this generator is not working now.", error);
    }
};
// if the button is clicked, do getActivity function
const buttonActivity = document.getElementById("getActivityButton");
buttonActivity.addEventListener("click", getActivity);
```
