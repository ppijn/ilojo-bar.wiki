# Welcome to the ilojobar wiki!
![ilojobarfallback](https://user-images.githubusercontent.com/99165909/172613086-18ac18dd-d6e8-4ff7-9728-2ae5c0370777.png)


# Design rationale 🖌

**Table of Contents**

- [Debriefing](debriefing)
- [Problem Definition](problem-definition)
- [The Solution](the-solution)
- [Explaining the code](explaining-the-code)

### Debriefing 

For our project, we had to write a debriefing for our client. In this debriefing we discussed several things like the background information of the company and what their aims are, the motive, objectives and delivery for the project. We also briefly discussed our target audience and how we are going to make sure our project is actually made towards our target audience. You can find the Debriefing here:
[Debriefing Ilojo Bar - Julian en Pepijn.pdf](https://github.com/ppijn/ilojobar/files/8861292/Debriefing.Ilojo.Bar.-.Julian.en.Pepijn.pdf)
[Ilojo-bar-measurements.pdf](https://github.com/ppijn/ilojobar/files/8861402/Ilojo-bar-measurements.pdf)

### Problem Definition

For this project, our client wanted to create a virtual monument of the Ilojo Bar in Lagos. She wanted a few things in there:
1. Reading the stories about the Ilojo Bar
2. Adding your own stories
3. Experience the Ilojo Bar. 

She wanted it to work smoothly and proposed an idea of herself to us. The idea was pretty straight forward but there were of course a lot of things we have to keep in mind when thinking of a solution. The first, and probably the biggest problem, is that the internet connection in Nigeria isn't the greatest. We already experienced it ourselves since the first meeting with Femke took longer because of the connection. The other problems we have keep in mind when making this project are the devices they use, the browsers they use and how we should visually create this monument. Why do these problems matter? Well, if we were to create an awesome project with extreme functions that work very well in the Netherlands with high technologies, it will probably be the complete opposite in Nigeria. The browsers they use for example are: Chrome (50%), Opera (30%) and Safari (8%). This means we have to test on the multiple browsers and not just on Chrome since that is not the only browser they use. These problems matter and we have to keep them in mind when creating the project since otherwise the experience in Nigeria is going to be awful.

### The Solution

We are going to be testing on multiple browsers, using as little JavaScript as possible for nice functions, try to keep the performance as high as we can possibly get it. If it works slow here, it works very very slow there. We are also going to format our pictures so that they are very small, all so that the loading speed will be faster. 

As for the design, we want it to have an old-school yet modern touch to it. It needs to be very self explanatory, since Femke said a lot of people are 'technophobe', people need to be able to see and know where to click without any problems. Now, how do we put this in the design? We will be adding texts and little animations so that it can be very clearly shown where to click since it either moves, or shows you where to click. We do this so that everyone will be able to use our website without having to need any explanations. 

### Explaining the code 

<details>
<summary>Home Page 🏠</summary>

For the home page we tried to keep it very simple, having as little JavaScript as possible. We wanted to keep it semantically correct so that it is even accessible by people with bad eyesight
```
<body class="home-page">
<main>
  <section class="ilojo-area">
    <img src="img/ilojoenvirpng.png" srcset="img/ilojoenvirpng.webp" alt="ilojo bar street" />
    <a href="/bar">
      <img src="img/ilojobarfallback.png" srcset="img/ilojobarfallback.webp" alt="2d view of building" />
    </a>
  </section>
  <section class="welcome-sign">
    <div class="sign">
      <h1><span>WELCOME TO</span><span>ILOJO BAR</span></h1>
      <p>EXPERIENCE THE STORIES</p>
      <address>Tinubu Square, Lagos</address>
    </div>
    <img src="img/poles-sign.png" srcset="img/poles-sign.webp" alt="poles" />
  </section>
</main>

```
It is all very simple and compact but it looks exactly like the design and we made sure it gave a nice sphere with all the right emotions fitting this project. Using warm colors and visually pleasing fonts and images. 

</details>

<details>
<summary>Bar Page 🍹</summary>

For the Bar Page we used `ejs` to load our data. We decided to go for the bar feel including a menu as the navigation system. We positioned the bar pieces correctly so that it is responsive (for mobile) and that it still looks the way we want. For the Menu we used a display flex to position them in a row and put horizontal scroll on. this way you are allowed to scroll freely between the stories. 

```
<body class="bar-page">
  <header>
    <a href="/" class="back">
      <img src="img/back-button.png" srcset="img/back-button.webp" alt="back arrow" />
    </a>
    <h1>ILOJO BAR</h1>
  </header>
  <main>
    <ul class="bar-area">
      <li>
        <img src="img/lamps.png" srcset="img/lamps.webp" alt="Lamps on top of the bar" class="lamps" />
      </li>
      <li>
        <p>Want to hear a story? Choose a story on the menu!</p>
      </li>
      <li>
        <img src="img/barman.png" srcset="img/barman.webp" alt="Barman" class="man" />
      </li>
      <li>
        <img src="img/bar.png" srcset="img/bar.webp" alt="Bar with drinks" class="bar" />
      </li>
      <li>
        <img src="img/stools.png" srcset="img/stools.png" alt="Stools to sit on" class="stools" />
      </li>
    </ul>
  </main>
  <footer>
    <ol class="menu">
      <li>
        <legend>Swipe to discover!</legend>
        <img src="img/swipe.png" srcset="img/swipe.webp" alt="swipe icon">
      </li>
      <% stories.forEach(story => { %>
      <% let storyTitle = story.title.split(' ').join('_').toLowerCase() %>
      <li>
        <img src="<%= story.img %>" alt="<%= storyTitle %>">
        <a href="/<%= storyTitle %>"><h2><%- story.title %></h2></a>
        <a href="/<%= storyTitle %>">Discover</a>
      </li>
      <% }) %>
    </ol>
    <img src="img/hands.png" srcset="img/hands.webp" alt="hands that hold the menu" />
  </footer>
```

</details>

<details>

<summary>Story Page 📔</summary>

For the Story page we decided to keep it simple. Split the text into paragraphs, add the images and give the title a nice styling.
We did order the pictures so that they are separated through the page. We then (with CSS) tilted some of the images and moved them a little so that there is a little variation in the design. 

In the image tags it says `onerror="this.style.display='none'"` because when there are only, for example, 3 pictures in the API, we want to hide the other tags so that they don't interfere with the codes. We added this on all images in the text. 

```
<body class="story-page">
    <header>
        <a href="/bar" class="back">
            <img src="img/back-button.png" srcset="img/back-button.webp" alt="back arrow" />
        </a>
        <img
          src="img/wood-sign.png" srcset="img/wood-sign.webp" alt="wooden ilojo bar sign attached to ropes" class="wood-sign">
        <% let storyTitle = singleStory.title.split(' ').join('_').toLowerCase() %>           
        <h1><%- singleStory.title %></h1>
    </header>
    <main>
        <% singleStory.text.forEach(paragraph => { %>
        <p><%- paragraph.text %></p>
        <% }) %>
        <img src="<%- singleStory.images[0].url %>" onerror="this.style.display='none'" alt="">
        <img src="<%- singleStory.images[1].url %>" onerror="this.style.display='none'" alt="">
        <img src="<%- singleStory.images[2].url %>" onerror="this.style.display='none'" alt="">
        <img src="<%- singleStory.images[3].url %>" onerror="this.style.display='none'" alt="">
        <img src="<%- singleStory.images[4].url %>" onerror="this.style.display='none'" alt="">
        <img src="<%- singleStory.images[5].url %>" onerror="this.style.display='none'" alt="">
        <img src="<%- singleStory.images[6].url %>" onerror="this.style.display='none'" alt="">
    </main>
```


</details>

# Product Biography 📚

[Link to the Project Board](https://github.com/users/ppijn/projects/1/views/1)

<details>
<summary>Sprint 1️⃣</summary>

### **Monday 23/05/2022**

* A lot of research into the building and the culture they had back then.
* First meeting with Femke van der Zeijl, Legacy
* Assigned contact person (Sophie)
* We were given more information after a few rounds of questions. 
* She told us we were going to receive more documents about the Ilojo bar, Like drawings of the building and the magazine with text

[Ilojo-bar-measurements.pdf](https://github.com/ppijn/ilojobar/files/8861402/Ilojo-bar-measurements.pdf)


### **Tuesday 24/05/2022**

On the Tuesday we had to create a debriefing for the project.
Julian and I created the debrief:

[Debriefing Ilojo Bar - Julian en Pepijn.pdf](https://github.com/ppijn/ilojobar/files/8861292/Debriefing.Ilojo.Bar.-.Julian.en.Pepijn.pdf)

### **Wednesday 25/05/2022**

We also started to create a few first sketches and brainstormed on ideas.
![image](https://user-images.githubusercontent.com/99165909/172617399-6d9b7972-09c6-45fd-96f6-00b4a9c054ff.png)


We decided we want to combine the two concepts: The AR and 3D function of the first concept and the barman idea of the second concept. We wanted to do it a little bit different then what the other groups were doing. Femke herself had an idea of having the stories be told throughout the windows, so the first thought was of course to do that. But we decided to chose the barman since it was more original and we preferred that idea much more. 
</details>


<details>
<summary>Sprint 2️⃣</summary>

### **Monday 30/05/2022**

We wanted to create a 3d version of the building, but since this takes quite a lot of time and effort to not only learn Blender but also create the model, we decided to go to Fiverr and pay someone to make the 3D building for us. I went looking through Fiverr and found the perfect person. She created low poly versions of buildings and I asked her if she was interested. And she was! I created a brief for her and she finished it within 2 days.
[Fiverr Brief.pdf](https://github.com/ppijn/ilojobar/files/8861293/Fiverr.Brief.pdf)


### **Tuesday 31/05/2022**
While waiting for the model we were testing and trying a lot with `three.js` since this was something we had zero experience with. And before we implemented the model it was good to know how three.js works to see if we could fix it and afterwards easily change the files so that the model would be there instantly.  


### **Wednesday 01/06/2022**
Still testing with three.js
While Julian was continuing with the testing, I created the barman illustration in figma
![image](https://user-images.githubusercontent.com/99165909/172620783-b6a0854b-430b-4839-bd8c-9941789a426a.png)


### **Thursday 02/06/2022**
Created a parallax effect on the bar so it moves smoothly with your cursor and put it in the website.
```
<div id="scene">
          <div data-depth="-0.25">
            <img
              src="img/lamps.svg"
              alt="Lamps on top of the bar"
              class="lamps"
            />
          </div>
          <div data-depth="-0.12">
            <img src="img/Union.svg" alt="text bubble" class="bubble" />
          </div>
          <div data-depth="-0.1">
            <img src="img/barman.svg" alt="Barman" class="man" />
          </div>
          <div data-depth="0.15">
            <img src="img/bar.svg" alt="Bar with drinks" class="bar" />
          </div>
          <div data-depth="0.25">
            <img src="img/stools.svg" alt="Stools to sit on" class="stools" />
          </div>
        </div>
```
And a very small bit of JavaScript
```
var scene = document.getElementById("scene");
var parallaxInstance = new Parallax(scene);
```


I implemented a framework for the Parallax effect, and with the `data-depth` element in the html I was able to create the effect of parallax. 


### **Friday 03/06/2022**
On Friday we combined the two pages with each other. The home page included the 3d model which we finally were able to implement and also a 2d fallback version. When you click on the building you get redirected to the bar. 

Later that day we had another meeting with Femke in which we, and the others, showed our prototypes so far and she gave us some feedback. She was very enthusiastic and gave us the thumbs up to continue. We of course have a long way to go and are definitely going to do a lot in the next sprint
![image](https://user-images.githubusercontent.com/99165909/172618865-9867d3db-079c-438a-a1be-eea2619939a9.png)

I implemented the toggle to switch between 3d and 2d.
```
<form>
   <label class="switch">
        <input type="checkbox" />
        <span class="slider round"></span>
   </label>
</form>
```
```
.switch {
  position: relative;
  display: block;
  margin: 0 auto;
  width: 60px;
  height: 34px;
}

.switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.slider {
  position: absolute;
  cursor: pointer;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: var(--beige);
  box-shadow: inset 2px 2px 10px var(--brown);
  -webkit-transition: 0.4s;
  transition: 0.4s;
}

.slider:focus {
  box-shadow: inset 2px 2px 10px var(--brown);
}

.slider:before {
  position: absolute;
  content: "";
  height: 26px;
  width: 26px;
  left: 4px;
  bottom: 4px;
  background-color: white;
  -webkit-transition: 0.4s;
  transition: 0.4s;
}

input:checked + .slider {
  background-color: var(--brown);
}

input:focus + .slider {
  box-shadow: 0 0 1px var(--brown);
}

input:checked + .slider:before {
  -webkit-transform: translateX(26px);
  -ms-transform: translateX(26px);
  transform: translateX(26px);
}

.slider.round {
  border-radius: 34px;
}

.slider.round:before {
  border-radius: 50%;
}
```

</details>

<details>
<summary>Sprint 3️⃣</summary>

### **Tuesday 07/06/2022**
We worked from home and I did some more designing on all the pages

### **Wednesday 08/06/2022**
We had two reviews today: Code review and Design review. 
From this feedback we created a lot of issues and already improved on the design immediately 

![image](https://user-images.githubusercontent.com/99165909/172622010-dfc6ccf2-b249-4d53-b892-46d6c639c8fb.png)

### **Thursday 09/06/2022**

Today I made a few more designs for both the homepage and the story page. This will be shown tomorrow during the 3rd meeting with Femke. I will discuss what she likes with her and what to change. She wanted environment during the last session so that's what we added but what she thinks of it will be discussed tomorrow.

![image](https://user-images.githubusercontent.com/99165909/172842059-0ca5e0b5-bf5a-4c29-aca2-d53ebb6c997a.png)

### **Friday 10/06/2022**

We were supposed to have a meeting with Femke but sadly she couldn't be there (Due to the differences in the Nigerian time and Dutch time)
</details>

<details>
<summary>Sprint 4️⃣</summary>

### **Monday 13/06/2022**

Due to the missed meeting with Femke on the friday before, the meeting was replaced to the monday. The meeting went very good, we discussed our new design and she really liked it. There were some points that I wanted her opinion on and she gave it very clearly, the colors of the sign are going to be the original colors that the sign had in real life. 

![image](https://user-images.githubusercontent.com/99165909/174555410-6a9e02d7-7b3d-4583-83ee-fd8068199a15.png)


### **Tuesday 14/06/2022**

Today I started our coding of the new design. Meanwhile, Julian was finalizing the stories and we combined our codes. It was a very productive day and we got done a lot. We still have some work to do but we definitely are on the right track. Tomorrow and Thursday we have some reviews on both the coding and the design.

### **Wednesday 15/06/2022**

Today we had the code review and it went pretty good. I had some issues with the code and couldn't figure it out so the code review was actually pretty useful. The teacher looked at it and helped me a bit and together we figured it out. For some reason it didn't work because of the `z-index` that we put on an `a`.

```
main section:first-child {
  position: relative;
  width: 100vw;
}

main section:first-child img:first-child {
  width: 100%;
  z-index: 2;
  height: auto;
  position: relative;
  pointer-events: none;
}

```

### **Thursday 16/06/2022**

Implemented the new bar designs and finalized it together with the stories, we finally got the hang of pushing and pulling and merging branches. 

</details>

<details>
<summary>Sprint 5️⃣</summary>

### **Monday 20/06/2022**

The last week was all about finishing up the project and putting the final touches to our project. We had our last meeting with Femke, we didn't have much to tell her but it went okay.Today we focused on performance and responsiveness for mobile. We scaled all the pictures down since our progressiveness was around 41 which is really bad. To improve on it we needed to compress our images to a right size. We did this and we still saw that our progressiveness is only 51 so the pictures didn't improve anything. Turns out we needed to change from `svg` to `png` since `svg` somehow still takes more time to load. 
We had the last standup with Joost and he told us that we had to make it more clear where to click for the viewer. it needed to be very simple and immediately understandable to use for people who haven't seen the project yet. I added a small animation to the Ilojo Bar building so that the user knows that they have to click on that.
```
@keyframes lift {
  0% { transform: translateY(0); }
  5% { transform: translateY(-10px); } 
  10% { transform: rotate(2deg); }
  15% { transform: rotate(-2deg); }
  20% { transform: translateY(1px); }
  30% { transform: translateY(0); }
  40% { transform: translateY(0); }
  100% { transform: translateY(0); } 
}
```
As for the Bar area we forgot to add a small sentence from the barman that said: "let me tell you a story about..." so the viewers know that the stories come from the Barman.

### **Tuesday 21/06/2022**

Today started out rough since during one of our merges something went wrong, and all our process got deleted and our code reverted to a way older version. So we had to start our day with reverting the code back to the version we ended on. This took quite some time and Julian and I worked on it together to figure it out. 

### **Wednesday 22/06/2022**

Today we wanted to implemented a service worker and focus on progressive enhancement. Since we chaned the images to WebP format we needed to create a fallback option if the browser doesn't support WebP. The first thing it gets is the `source` and for the fallback it gets the `img`
```
  <img src="img/ilojobar.png" srcset="img/ilojobar.webp" alt="ilojo bar building"/> 
```
and we implemented a simple service worker so that cashing works. This would be very good since the internet in Nigeria isn't the best and with a service worker they would be able to view it offline as well. I updated the README.md and the Design Rationale and also went back in the Product Biography.

### **Thursday 23/06/2022**

Today it was the last day and we wanted to really tidy up the project. We finished the documentation and uploaded the project onto heroku.

'''link to heroku '''

</details>

# Reflection

<details>
<summary> Web App from Scratch 🔜</summary>

* Used correct design principles
* Code structure in the CSS and semantically correct HTML
* It also works on GitHub
 
</details>

<details>
<summary> CSS to the rescue 🎨 </summary>

* I added an animation using @keyframes, I have never really tried it before. 
* Made sure it is really nicely useable wit hovers and focus states

</details>

<details>
<summary> Progressive Web App 🖥 </summary>

* We added an service worker
<img width="1440" alt="performance" src="https://user-images.githubusercontent.com/99165909/175285612-237a0951-965d-4448-8995-3691dff0b28a.png">


</details>

<details>
<summary> Browser Technologies 📱 </summary>

* Made it progressive enhancement, we made sure it also works without JavaScript and CSS. The main function works.
* We added AR just for the extra but of course we didn't need it.
* We tested it on the corresponding browsers that they use in Nigeria: Chrome (50%), Opera (30%), Safari (8%). 
* added an @supports since not every browser support ...

</details>

<details>
<summary> Realtime Web ⌚ </summary>

* There was nothing to implement from Realtime web.

</details>

<details>
<summary> Human Centered Design 👩‍🦯 </summary>

* We made it fit to the target audience really good
* However, we couldn't test it since our target audience is based in Nigeria, and we can't just go there sadly.

</details>

