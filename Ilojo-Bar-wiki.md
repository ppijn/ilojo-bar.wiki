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


### **Friday 03/06/2022**
On Friday we combined the two pages with each other. The home page included the 3d model which we finally were able to implement and also a 2d fallback version. When you click on the building you get redirected to the bar. 

Later that day we had another meeting with Femke in which we, and the others, showed our prototypes so far and she gave us some feedback. She was very enthusiastic and gave us the thumbs up to continue. We of course have a long way to go and are definitely going to do a lot in the next sprint
![image](https://user-images.githubusercontent.com/99165909/172618865-9867d3db-079c-438a-a1be-eea2619939a9.png)

</details>

<details>
<summary>Sprint 3️⃣</summary>

### **Tuesday 07/06/2022**
We worked from home and I did some design stuff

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

### **Thursday 16/06/2022**

Implemented the new bar designs and finalized it togehter wth the stories, we finally got the hang of pushing and pulling and merging branches. 

</details>

<details>
<summary>Sprint 5️⃣</summary>
</details>


