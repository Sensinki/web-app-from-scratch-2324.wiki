For a long time I was having difficulty understanding json files and therefore api's. Thanks to this event I understood the real inner side of API's and how they work. Here is my skills.json. I gave each skill a title and a image.

```json
{
    "html": {
        "title": "HTML",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/html.png"  
    },
    "css": {
        "title": "CSS",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/css.svg.png"  
    },
     "js": {
        "title": "JavaScript",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/js.png"  
    },
     "git": {
        "title": "Git",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/git.png"  
    },
     "github": {
        "title": "GitHub",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/github.png"  
    },
     "wordpress": {
        "title": "Wordpress",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/wordpress.png"  
    },
     "wix": {
        "title": "Wix",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/wix.png"  
    },
     "mongodb": {
        "title": "MongoDB",
        "image": "https://seeklogo.com/images/M/mongodb-logo-655F7D542D-seeklogo.com.png"  
    },
     "nodejs": {
        "title": "NodeJS",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/nodejs.png"  
    },
     "handlebars": {
        "title": "Handlebars",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/handlebars.png"  
    },
     "express": {
        "title": "Express",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/expressjs.png"  
    },
     "xd": {
        "title": "Adobe XD",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/xd.png"  
    },
     "figma": {
        "title": "Figma",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/figma.png"  
    },
     "miro": {
        "title": "Miro",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/miro.png"  
    },
     "word": {
        "title": "Microsoft Word",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/word.png"  
    },
     "pp": {
        "title": "Microsoft PowerPoint",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/pp.png"  
    },
     "excel": {
        "title": "Microsoft Excel",
        "image": "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/images/excel.png"  
    }
}
```

With the following javascript code I first fetch the json file. Then I make the elements and specify which html element the elements should be in.

```JS
const skillsApi = async () => {
    const skillGithubUrl = "https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/script/skills.json";

    try {
        const response = await fetch(skillGithubUrl);
        const data = await response.json();
        const skillsList = document.querySelector(".skills");

        // got help from ChatGPT
        Object.keys(data).forEach((skillKey) => {
            const skill = data[skillKey];

            // creating elements
            const listItem = document.createElement("li");
            const img = document.createElement("img");
            img.classList.add("avatarIcon");
            img.src = skill.image;
            img.alt = skill.title;

            const titleParagraph = document.createElement("p");
            titleParagraph.classList.add("title");
            titleParagraph.textContent = skill.title;

            // img and titleParagraph should be in listItem
            listItem.appendChild(img);
            listItem.appendChild(titleParagraph);

            // listItem should be in skillsList
            skillsList.appendChild(listItem);
        });
    } catch (error) {
        console.error("Error fetching or processing JSON:", error);
    }
};
skillsApi();
```
