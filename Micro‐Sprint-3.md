# Brainstorming process

For this MS we reflected and concluded that we did not need another brainstorming session as the previous one was deemed sufficient for this next stage. During this previous session we went above and beyond the expected steps, which is why we also did the prototyping steps. We utilized the techniques taught in class to do this, specifically the “yes, and” method and the four categories. Moreover, as we had chosen to focus on foreign students for our problem, and its solution, having a foreign student within the group helped us by constantly having a potential user of our solution. That being said, while she was able to bring insight and challenge some of our assumptions we were also conscious during the entire process that as a classmate and software engineer she is not the most representative or best insight source, as Google’s Buzz taught us. This lets us establish a unique and distinguishable problem and display it in a concise and accurate way, through its pain points. Our evidence for this process can be seen in the picture in the section below.

At this point we have received feedback on the previous deliverable, which has confirmed that our aforementioned brainstorming is more than sufficient. Please [click here](https://github.com/Gabrielap000/Moviles-Seccion-3-Grupo-32/wiki/Micro%E2%80%90Sprint-2#brainstorming-process) for the MS2 play-by-play of the brainstorming.

Nonetheless, after discussing the feedback and the problem in class, we realized that we weren’t quite sure of the solution  that we agreed on and we realized that it would be better to only focus on one of the problems, to build a proper functional solution. At first we thought that we could focus on the gastronomic offer and add the safe paths as a premium option that we could develop if we had enough time. But we quickly dismissed the idea because thinking back on our problem, creating an app that gives both gastronomical recommendations and the safest path to get there involves a lot of data, and mixing those two problems was not a pain point that we found out. On the contrary most users are used to using different apps and would prefer it that way, therefore mixing them didn’t seem to bring a lot of added value. That’s why, we thought it was better to choose one particular pain point, and a solution that we could develop very well, and we started to focus on choosing one of our problems and discussing the solutions. 

Based on this, we thought it was prudent to ask the teacher what he thought; if it was better to do an app mixing the two problems, or if it was better to choose only one, and in case he did, which one he thought was better. He did not give us an outright answer, but instead he helped guide the conversation and gave his input on specific points. On one hand, regarding the gastronomic display, we thought that a lot of apps already existed on this topic. Such as Happy Cow, Rappi, TripAdvisor. Therefore, our added value would be to mix all of the interesting features in one app (filters regarding different types of food, price ranges, waiting time …) and to focus on the campus of Uniandes (the market target would be the Uniandes students). Nonetheless, we felt like this was not enough of an added value, and therefore desisted from this idea. 

On the other hand, we had trouble defining how exactly the safe navigation app would work and what it would do. We discussed the problem that most information available online only displays information about areas, not streets. However, most foreign students are incapable of knowing what streets are dangerous or not in a particular area, therefore we should focus on this matter. Then, we discussed the complexity of accessing this data. We considered using police reports as base material and then asking the users to report unsafe behaviors when they notice it, this way the app could be used by Colombians who already know their way to gather data and by foreigners to travel safely. We thought of using a deep-learning algorithm to do this (like waze), where as more people use it, the algorithm gets better at defining which streets are dangerous. We then discussed the difficulty of getting information regarding each area (some are more populated or used than others). We agreed on the fact that it would be an “us” problem and that we should build a model that takes in account the volume of data before doing its predictions. Then, we discussed moral dilemmas, such as the “broken window theory” that says that a place that looks unsafe only brings more violence and crime, therefore, by labeling some areas as “unsafe” thanks to our data while they might not be, may only ends up encouraging people to not go to these places and actually turn them into dangerous places. On the other hand, helping people navigate through Bogota is a very important safety issue and would bring a huge added value to both Bogota residents and foreigners if done correctly. 
Based on this, a new idea came to the table; making an app whose data is populated through citizen science, where residents and visitors can input what they see in a certain area into the app (if the street in dirty, if there are not enough trash cans, if somebody got mugged in a particular street, if there are a lot of dogs in a sector, etc) and that all this data recollected was displayed in a dashboard that can be used as both public knowledge, but also so that the city (and other third-party organizations) can make decisions based on this data (ex. Build a dog park, put more street lights, put more trash cans, etc). 

With that in mind, we considered the idea of making this app a state app, to help the mayor, the senate, congress, etc. In the end, after debating on both problems and potential solutions we chose one based on three criterias. The first one was : “Which one seems easier to do/in our capacities ?” and we agreed on the food app. The second one was  “What do we think would be the most useful/would have the most added value for users ?”  and we immediately agreed on the Navigation App. The last one was “Which one would you enjoy developing the most?” and even though it wasn’t unanimous we agreed on the Navigation App. With those three criterias in mind we voted and ended up deciding on focusing only on building the navigation app, which gives you the safest route based on police data and user input. After agreeing on the problem and solution, we started listing what changes needed to be made to the documents we already had written (are the targets the same personas? Can we reuse some of the empathy maps ?) and attributed the different tasks to the members of the team based on personal preferences and schedules (since the brainstorming process needed to be written first, it made more sense to attribute it to someone who could write it right after class, etc) in order to finish the reports on time. 


# Problem descriptions and the decision
Thanks to the process beforehand we landed on an idea for a specific problem to solve, with a target market, and a solution we wish to work on. This process was utilizing the four categories methodology. We based it on the four problems that we had originally selected, filling the four categories with any and all solution ideas we had for any and all of the problems. These four categories of ‘Rational Choice’, ‘The most likely to delight’, ‘The darling’ and ‘The Long Shot’, allowed us to write down all of our ideas without fear of being called out to realistic, or too idealist, as each one refers to a category where we are encouraged to do that. Throughout the process everyone internally converged the problems of getting good food options and safe zones, since these two problems go hand-in-hand. That being said we also often diverged, as we had differing approaches to ‘Most likely to delight’ as some wanted tickets for food while others thought map locations are a better idea, but we were able to talk and converge to an idea that mixes them, even if this idea wasn’t the one we chose at the end. Then, we verbally went through every category and created a summary and conclusion which combined what we thought was most important. 

![](https://drive.google.com/uc?export=view&id=1ENRtXa2Zvpie7r7FuB4dGXexJPhMkPq8)

In the end we realized that the problem we are going to tackle is finding quality gastronomic offers in safe areas and or safe paths. Now, what does this entail, it means that for a foreigner who wants to have food recommendations nearby will not only be able to access them by different filters but also follow a statistically safer path to reach said restaurant in a safe location. It is an unfortunate reality that in Bogotá foreigners, and even natives, can accidentally step into the wrong street where it is unsafe, even if the next street is in fact safe. So we realized this safety aspect is key for restaurant locating. Likewise, many foreigners have specific dietary restrictions, or simply want to make sure the place they go to has quality ingredients without having to go to a mainstream popular location. That means that finding a location nearby that fits their descriptions and won’t cause food poisoning is a tough challenge sometimes.

At least this was what we though before Friday's class, during which we had a chat with our professor, Mario, in regards to this problem and redefined our problem, solution, and generally just had an impromptu brainstorming session. We organically utilized the "yes, and" methodology to identify our problem and a solution which address it. This whole process is available in the previous section of this report, in which we defined our problem, our ideal solution and also our app solution, since at the end of the day that will be the solution we are doing.

First of all lets acknowledge the reality that Bogotá as a whole is not a safe city, but that doesn't mean that some areas aren't safer than others. With those different zones in mind, we could qualify some areas as "safe" while others in different scale from unsafe to dangerous, so in an ideal world everyone would walk in the safe areas exclusively and never even step a foot in the potentially dangerous ones. However we do not live in an ideal world, so the problem we are going to address is the difficulty in navigating Bogotá through the safest options, be it as a native who isn't sure about a certain place or a foreigner who never has been in the city before. In other words, and focusing on the Uniandes community as the class asked of us we can define the problem as, the safety concern of the uniandes community, particularly for those who are new to the city, when moving from one place to another in Bogota.

# XY empathy maps

![EM](https://drive.google.com/uc?export=view&id=1EzYEW-8LFTvJ29LnzEEHX5k0IQUs8VJ2)

![EM](https://drive.google.com/uc?export=view&id=1ng6JtAb5EyyxPghheEya57U4h7g_A0RQ)

![EM](https://drive.google.com/uc?export=view&id=1qsINY-j4uDTBF-GNKtsiaZw-HqJln0u5)

![EM](https://drive.google.com/uc?export=view&id=1ehud24xjefITbCr4zwqBIMAvLH6Gm43-)

![EM](https://drive.google.com/uc?export=view&id=1N4D7DaMPLa8MRzVYLbJlTAUD3ddCRn90)



![EM](https://drive.google.com/uc?export=view&id=1sMrWUNi7_mUG820k17It9psat82xDQGH)

![Lucas](https://drive.google.com/uc?export=view&id=1W9girm4Dy08kefo6Iuir2uUb1rTbfOwM)

![EM](https://github.com/Gabrielap000/Moviles-Seccion-3-Grupo-32/blob/main/Fotos%20e%20Imagenes/MS3/Empathy%20Maps/Worker%20-EM.png)


# YX persona
![CYGP](https://github.com/Gabrielap000/Moviles-Seccion-3-Grupo-32/blob/main/Fotos%20e%20Imagenes/MS3/Personas/New%20persona%20Gustavo%20Cesar.jpg)

![GWENP](https://github.com/Gabrielap000/Moviles-Seccion-3-Grupo-32/blob/main/Fotos%20e%20Imagenes/MS3/Personas/Vegetarian%20Persona.png)

![Gaby](https://github.com/Gabrielap000/Moviles-Seccion-3-Grupo-32/blob/main/Fotos%20e%20Imagenes/MS3/Personas/Persona%20-%20Lucas.png)

# Solution Description

We propose map-style mobile app that offers a comprehensive response to the safety worries of the uniandes community in Bogota. The general idea of the solution is based on:
* **Showing the users a heatmap:** Based on the data obtained, there will be zones based on a color code that will show the safety level of going through them.
> The idea of this is that users can easily visualize safety levels in different streets. The color coded map would make it easier for users to quickly identify streets where there has been a lot of crime, to be able to avoid them, or take the necessary safety precautions. 
* **Calculating the route:** Just taking the safest route based on a percentage would be impossible to navigate through the city, the route might be calculated based on the safest and the fastest routes.
> The idea of this is for the algorithm to always be learning. Therefore, it should be able to reroute if a lot of crime happens on a street that the user was going to take, and change it for a safer route. 

* **Update Rate:** Tha safe and unsafe routes might change due to criminality changes. Therefore, it is optimal to heatmap data based on a minimum timeline to be as accurate as possible and to ensure the greater safety of the user.
> Both government sources and user input should be updated regularly. In regards to government sources, this should be done by the developing team in order to ensure the veracity and quality of the sources periodically (based on when these reports come out). On the other hand, the app should encourage users to participate in inputing data, so that the app is better for everyone. 

Our aproach will provide users with the essential information required to make informed decisions when selecting a safe route. Inspired by the ideas of Tamara Munzer in her book "Visual Analysis and Design" we take scientifically proven visual elements that people better identify such as spatial regions and color hues. Additionally, we will use algorithmic solutions to ensure the best possible experience for the user and its safety. The idea is to make the end product as intuitive and user-friendly as possible. 

In regards to data, we thought of initially populating the map with data taken from government sources, such as police reports and statistics on crime rate. Nonetheless, we understand the limitations of this since this data is usually by zones, instead of streets. Therefore, the idea is that the next step is for the users to be able to input data in the app so that it can get data in real-time regarding crime. Therefore the two sources of data would be: user input and pre-made crime statistics of Bogota. 

Taking into account that safety can bee a sensitive topic, we are aware that we need to prioritize the privacy and security of user data, ensuring that all user-generated data is anonymous and protected, while the government and police generated data is cited and verified to come from official sources


# Corrections from last sprint
* Further explanation of problems
* Fix interview link 3
* Journey maps include improvement opportunity

# Important links

[Google Drive](https://drive.google.com/drive/folders/1xOTrNoD8eBAIm29f5cJ2lu7xPIYn8MNM?usp=sharing)