In this section I will explain how I created my html. 
First of all header and main are in body and the rest of the elements are in them. I will explain my HTML code below:


I have a hamburger menu and logo in the header section. I tried to use html elements in the right places and in the right way to make it accessible. 
For example, the image I used for the hamburger menu button I used the aria-hidden attribute so that users don't get confused and voice control doesn't read it.

```html
<header>
    <a href="index.html">
       <img src="./assets/images/random_fun.png" alt="logo" id="logo" />
    </a>

    <button aria-hidden="true"><img src="https://assets.codepen.io/274456/ui-icon-hamburger.svg" alt="" /></button>

    <nav>
        <button aria-hidden="true"><img src="https://assets.codepen.io/274456/ui-icon-cross.svg" alt="" /></button>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#learn">Learn</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#contact">Contact</a></li>
            <li><a href="../docs-make_readme.html">Process</a></li>
        </ul>
    </nav>
</header>
```

In the main I have 5 sections. I will shortly explain which section is for what.

In the first section I gave a little information about myself and used a mini avatar. I also made a typewriting effect that can change in this section. 
```html
<section id="home">
     <article>
         <h1>Hello there,</h1>
         <h2>I'm Sena</h2>

         <!-- typewriting effect -->
         <!-- https://css-tricks.com/snippets/css/typewriter-effect/ -->
         <p>
             I am into
             <span class="typing-1"> Web Development</span>
             <span class="typing-2">UI/UX Design</span>
         </p>
      </article>
      <img src="./assets/images/avatarsena.png" alt="avatar" />
</section>
```

In this section I put a paragraph that summerizes who I am as a designer. I put a photo of myself next to the text.
```html
<section id="about">
     <article>
     <h1>About me</h1>
     <h2>Who am I?</h2>
     <p>I'm an aspiring Frontend Developer from Amsterdam. I am interested in UX design and Web development and I like learning new things that help me improve my skills and become a better designer. I am currently studying Communication and Multimedia Design, where I am constantly expanding my horizon in regards to design. </p>
     </article>
     <img src="./assets/images/sena.png" alt="image" />
</section>

```

In this section I added a random activity generator using a web API.
```html
<section id="learn">
     <h1>Random Activity Generator</h1>
     <button id="getActivityButton">Get Random Activity</button>
     <p id="random"></p>
</section>
```


In this section I added a grid of the programs, code languages and tools that I have in my skillset.
```html
<section id="skills">
    <h1>Skills & Abilities</h1>
    <ul class="skills"></ul>
    <p>
        <span>L</span>
        <span>o</span>
        <span>a</span>
        <span>d</span>
        <span>i</span>
        <span>n</span>
        <span>g</span>
        <span>.</span>
        <span>.</span>
        <span>.</span>
    </p>
</section>
```

In this section I added a form that the visitors can use to contact me. If the visitor submits the form, it gets e-mailed to me.
```html
<section id="contact">
    <h1>Get In Touch</h1>

    <!-- https://www.youtube.com/watch?v=-HeadgoqJ7A&ab_channel=GreatStack -->
    <form action="https://api.web3forms.com/submit" method="POST">
        <p>Let's talk over email :)</p>

        <input type="hidden" name="access_key" value="2cb6097d-9196-4c9e-9a4d-6150ff8d6fb9" />

        <fieldset>
            <input id="firstname" type="text" placeholder=" " name="firstname" />
            <div class="cut"></div>
            <label for="firstname" class="placeholder">Your Name</label>
        </fieldset>
        <fieldset>
            <input id="email" type="text" placeholder=" " name="email" />
            <div class="cut cut-short"></div>
            <label class="placeholder">E-mail</label>
        </fieldset>
        <fieldset>
            <input type="text" placeholder=" " name="text" />
            <div class="cut"></div>
            <label for="email" class="placeholder">Message</label>
        </fieldset>
        <input type="submit" />
    </form>

    <section>
        <h3>Contact</h3>

        <ul>
            <li>
                <a href="https://www.linkedin.com/in/sena-nur-k-50169721a/"><img src="./assets/images/linkedin.png" alt="linkedin" /></a>
            </li>
            <li>
                <a href="https://discord.com/users/933739295125160007"><img src="./assets/images/discord.png" alt="discord" /></a>
            </li>
            <li>
                <a href="https://github.com/Sensinki"><img src="./assets/images/gh.png" alt="github" /></a>
            </li>
            <li>
                <a href="mailto: snnrkrk1@gmail.com"><img src="./assets/images/email.png" alt="mail" /></a>
            </li>
        </ul>

        <p>Designed with <span>&hearts;</span> by <a href="linkedin">Sena Nur Korkutan</a></p>
    </section>
</section>
```




