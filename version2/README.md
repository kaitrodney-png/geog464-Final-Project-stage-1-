# GEOG 464 Final Project: Mammal Populations ans traffic distribution in Quebec 

Link: https://kaitrodney-png.github.io/geog464-Final-Project-stage-1-/version2/site/ 
repository link: https://github.com/kaitrodney-png/geog464-Final-Project-stage-1-/ 

## A1: Project desription 
    **Problem:** Identify potenital areeas of vulnerability amongst Caribou polulations in Quebec 
    **Audience:** Wildlife management
    **Core action:** Filter through Caribou habitats/populations to identify key ares of importance in terms of urban planning
    **Boundary:** Will not identify areas to implment new measures or wildlife control ony indentify areas of interst 
    **Data:** Disturbance data and wildlife habits of different Caribou species in Quebec

## A3 feature: Navigating the buffer and Natural disturbances 
For A3 I will add the individual selection of populations that then show the natural disturbances and the buffer to my map so that my reader can understand the greater extend of disturbances.
It has depth because it brings in a new layer of complexity to the view. 
I will know it works when both can be naivated easily.
My edge case is ________. 

Test 1. I click a population to see more information about it.
  Expected: A zoom in of the population with the options for more detailed information.
  Result: it zoomed in to the population I chose, but there was no way out 
Test 2. I use the filter to pick a population to get more information.
  Expected: It brings you to the zoom of the population to get more information. 
  result: 
Test 3. I click a random place on the map or type in a name that does not exist.
  Expected: A message telling the reader that this is an invalid option. 
  Result: It actually does nothing

Curently my actually feature is not working and I need to fix it as it doenst load anymore. But the actually feature happens in the app.js file where the data sets get called in and placed on the map. Then further down in my toggle, being able to turn the toggle on and off for both the natural distubances and the buffer ( that I currently removed as it was to big) so here:


## Pre-flight report (Lab 7)
| Check | Result | What I did |
| --- | --- | --- |
| 1. Cold start: There is a red line that shows the fire layer could not be loaded. this is a known problem still trying to fix | Fixed by making the fire layer smaller and seperating it into individual layers as the file was too big
| 2. Read every label| Everything works but some of the formatting needs to be cleaned up| no fix needed 
| 3. Ask twice | The feature works okay, it resets itself when going back to the main page and funtions well| no fix needed|
| 4. The edge | you get lost in the ocean or on the other side | added a recenter map button to try and make it more navigtable |
| 5. The data does not come | When blocking nothing loads and no error messege is shown, and when | we wrote error messege to include what the issue is|
| 6. On a phone (size view and my phone) | oh she is bad everything is overlapping and on top of each other, cant click anything in particular | too fix later|
| 7. Mouse in my pocket | moves from thing to thing | no fix needed|
| 8. Accessibility audit | gave me a good rating | no fixes needed but did highlight changes needed for speed| 


 ## A3 feature: Navigating the buffer and Natural disturbances 
For A3 I will add natural disturbances and the buffer to my map so that my reader can understand the greater extend of disturbances.
It has depth because it brings in a new layer of complexity to the view. 
I will know it works when both can be naivated easily.
Curently my actually feature is not working and I need to fix it as it doenst load anymore. But the actually feature happens in the app.js file where the data sets get called in and placed on the map. Then further down in my toggle, being able to turn the toggle on and off for both the natural distubances and the buffer ( that I currently removed as it was to big) so here:

L.control.layers({
  'Caribou Populations': L.layerGroup([
    forestierLayer,
    gaspesieLayer
  ])
}, {
  'Anthropogenic disturbances': allDisturbances,
    'Natural disturbances': FirePlaceholder
}, {
  collapsed: false
}).addTo(map); 

Currently I dont really understand why they dont load when they are being read, but I am hoping to be able to solve that moving foward. 

## Part 3: what I found, and one fix
Evidence: The tester found all the information on the main page distracting and stuggled to navigate to what was actually needed to navigate rather then what was just extra information. 
Severity: 2
My change: I will add pages that takes the main information off of the fist page and then puts it on the other pages to reduce the clutter as well as clean up some of the formating and kind of grammar. 
Recheck: [the same task, given to someone new, with no help.
 Fixed means: they do it without hesitating at that spot]

 Recheck result: 
    Who: A friend who has been playing around in my website all along. 
    what they did; They moved around the different tabs to navigate and looked at different things/ better /
    Before: screenshots/before.png   After: screenshots/after.png

## What my map remembers 

  What it remembers and why: My map remembers kind of observational data submited to the platform. A viewer is able to submit either a sighting of a caribou, a indicator that one has been in the area or if they notice any dead or hurt caribous. It remembers the date, a bit of notes if the viewer wants as well as the type of observation. This will be helpful for my reader as it allows for citizen science to take place and to help kind of wildlife management get real life data about the current caribou kind of behaviours. 

  Where it is kept: The data is shared so it is uploaded to Firebase in my chosen region of Montreal. I will delete the data at the end of the 2026 year. 

  How a reader clears it: A reader can clear it by deleting the point from the map, but they can only delete points that they have contributed on the same device. So if they contrivuted on their phone they can not delete it on their computer. 

  Which file does the work: The memory.js file is the one that does all the work basically as it controls the physical feature on the map, as well as makes sure the contribution kind of follows the set guidelines. Like within the map boundaries for example. But firebase is kind of a very important side player as it is storing the actual points so others can see them.
  
  One thig I understand is that what memory.js does is it controls the physical like contribution feature on the map, but befoer it sends it to firebase it goes through a series of checks to make sure the data is presented as it is needed to be. If it is not then it will tell the user what the problem is to allow them to correct it. Then once all of this is okay it will send it over the firebase to store so other users can see it.

## AI DISCOURSE A2:

    I had a bit of a funky AI process for my assignment I started off using the Git chat in VS code, it quickly went astray and would not connect for me for a while. During this time I reverted to Chat GPT (the free version) this was very difficult as it was not attached to my project so I had to be very descriptive and persise in terms of what I was asking it for. I was using it to help me figure out how it would be best to sort through my data with my initial data set. It was extremly large and Chat helped me write the code to shrink it down in a safe and lossless way. It was a lot of trial and error as well as corecting CHAT till I got to where I felt good. 
    Once I got my Copilot working again I switced back to there. I then used it to alter recipee 3 provided by the prof to be more project specific to what I was looking for.
    I had asked it to help me add the code in to alter the names of the columns in order for it to go through to the final project. It at first gave me the code that I read through and then like personalized to the names I wanted. I also used it to learn how to add my second base data set. I knew I could add both but I could not quite figure out how to go about it. Initially it told me to do them both simutaiusly, but i didnt really like this approach. In recent programming classes I took I found it was much easier to tackle one thing at a time and get it working before adding the other one.
    I then used Copilot again in my app.js to learn how to put in both data sets at the same time as well as have them toggle. I did this step-by-step as it initially wanted to redo everything so that way I can understand what was happening. I had it break down all the sequences that it was giving me and explain them and then through kind of back and forth changed it to where I wanted it to be. I tested it by going back and forth between the live site and the java script page to see where things where changing and what the results were. I think I did keep most of what it suggested I did get ride of some of the fancy feaures it was trying to add to my 2 data set layers as I felt they werent needed for the time being and as I have a very basic understanding of coding I didnt want to over complicate it. 
## AI DISCOURSE A3: 
    So my AI adventure for this section was fully with copilit the git chat in the application. I first used it to help me navigate the big data sets to simplify them to try and bring them into the map. They helped me see where to filter and what I can simplify. Then after this they were still too big so I used AI to show me how to create kind of a new data set that removed any overlapping points because my datasets built of each other. So i had disturbances and then disturbacnes plus buffer and then that plus fire. At first it was trying to remove a lot and I had to like go back and forth with it until i was able to get to basically remove the base zones from each. 
    I also used AI to help me create a legend that toggles. In the lab I added the legend there itself but then I had to use AI to help me learn how to do that. 
    Finally for my fix after the class where folks got to try my website, I used AI to help me fix my navigation problems. So i used it to learn how to add the other pages to my site to seperate the information that was actually way easier then I thought it was to do. I then used it to help me get the first page looking how I wanted it too, so I went back and forth being like but how do I overlay the story panel, how do I make my map take over the whole screen, how do I get my navigation bar at the top to stick when you scroll and then played around with things on my end to get where I wanted to be. 
    Something I have started doing lately which i have really enjoyed and found helpful. Is i take my code and the code co pilot is giving me to replace and then putting them both into chat gpt and asking it to explain to me the differences and the kind of reasoning behind things and this has really helped me understand what is actually happeing in the code. SO it gives me a more detailed comparasion then when I am just using copilot to explain it to me. I have also been using this breadkdown to kind of label and expalin key elements to myslef so that way when I want to fix it I can go back to it without the help of AI. 


## Final Project information  
  Purpose: The final purpose of the map is for kind of wildlife management to track the patterns, distributions and key impacts to the caribou populations in Quebec to be able to decide what dteps can be looked at moving foward.

  How it works: It works both with existing data of the distributions and key disturbances along with contributed data by the public to document new sightings and evidence. The user is able to explore each identified heard in Quebec and look at the varrying factors that are impacting there key areas of distribution. They can engage with the public to see where they have been seen as well as contribute themselves to what is being presented.  
  
  Design decisions: There were several design descisons in this that were made for user navigation to be easeir, one is the fact that everything can be turned on and off to really be able to look at everything individually. I thought this would be really helpful to be able to get the full extent of the information. 
  I also chose to keep the overview map as simple as posssible, this is for 2 reasons one the data was extremly large so loading it for the entire population in one go is not exactly realistic as well as I felt it created a lot of visual clutter on the map. 
  I also tried to design the interface to be both helpful for professionals in the field and the public who want to contribute and take part in conservation efforts. I did this by adding other pages such as the Citizen science section, that gives more information 

  Limitations: There were several limitations that I faced while creating this project, one was a lack of research to some of the Caribou subspecies. So for example gaspesie has no additional data. The other is I would of really liked the form to accept pictures but firebase needs a pay wall for that and I felt that a google form didnt present as clean. Lastly was because I was acesssing the data and the content revolving this data set so much, the Quebec government decided to update it for the first time in like 10 years. so for the past 2 weeks the data and all of its metadata on the website has not been acessiable. 

  Ai discourse: My ai adventure for this project has been pretty large I will be honest. I used both co-pilot and Chat GPT intechangebily. I found copilot worked well for solving issues and giving me suggestions and helping me figure out how to fix things, but I had a harder time understading when it broke it down for me. I would then use Chat to break down all of the elements and explain it to me, so I understood what line was doing what. I will be honest I can not explain all that is happening in my code as there is a lot of it. When using AI to help me I would promt it like we discussed in class and then work with it until I got things I wanted. At first I explain the broad idea I had if it wasnt something we learnt in class and then I worked downwards from there. Often I would use it to kind of confirm if what I had done was correct so for example in my CSS I would change something in the styling and I wanted to confirm it lookec okay before looking at in on my tester site. I often accepted what it would say, as when you ask with smaller and more process demands I found you got better results for what you wanted, but there were times that I completly ignored it. For example when trying to fix some of my layout for mobile it was sending me in circles and just doing nonsense. So I ended up rejecting it all going back to an older version and working foward again. I would check the results in the end first on the live sever and then going back and kind of like disscussing what didnt feel right or where it needed to be and then kind of moving foward this way. 

## Data information 

**DATA SET 1**
    **Title:** Aires de répartition des populations locales de caribous des bois, écotype forestier, au Québec
    **Publisher:** Ministry of the Environment, the Fight Against Climate Change, Wildlife and Parks
    **Link:** https://www.donneesquebec.ca/recherche/dataset/aires-de-repartition-des-populations-de-caribous-forestier
    **Licence:**  Attribution (CC-BY 4.0)
    **Date Accessed:** Sept 14th 2026
    **What was Changed:** Several columns were removed from the simplified data such as EO_ID, OTHER_NM, EOTYPE, METHOD as well as the column names that were kept were changed to make navigation eassier. NOM_POP = Local_Pop_Name, NOM_FRANCA = name_fr, NOM_ANGLA = name_eng, NOM_SCIEN = name_sci, Rang_S = Level_of_Stability, LEMV = status, Tempo = Years_of_Study, Sup_KM2 = area_km2, Sup_HA = area_ha, DATE_MAJ = date_updated
    **Before Count:** 15
    **After Count:** 15
    **The System Converted from:** The distribution area data are recorded according to the projected coordinate system Quebec Lambert (EPSG: 32198).


**DATA SET 2**
    **Title:** Aire de répartition de la population locale de caribous des bois, écotype montagnard, population de la Gaspésie
    **Publisher:** Ministry of the Environment, the Fight Against Climate Change, Wildlife and Parks
    **Link:** https://www.donneesquebec.ca/recherche/dataset/aire-de-repartition-caribous-montagnard-gaspesie 
    **Licence:**  Attribution (CC-BY 4.0)
    **Date Accessed:** Oct 18th 2026
    **What was Changed:** Several columns were removed from the simplified data such as EO_ID, OTHER_NM, EOTYPE, METHOD as well as the column names that were kept were changed to make navigation eassier. NOM_POP = Local_Pop_Name, NOM_FRANCA = name_fr, NOM_ANGLA = name_eng, NOM_SCIEN = name_sci, Rang_S = Level_of_Stability, LEMV = status, Tempo = Years_of_Study, Sup_KM2 = area_km2, Sup_HA = area_ha, DATE_MAJ = date_updated
    **Before Count:** 1
    **After Count:** 
    **The System Converted from:** The distribution area data are recorded according to the projected coordinate system Quebec Lambert (EPSG: 32198).
    **IMPORTANT INFORMATION** Information regarding this data and for all further inquires the main source is asked to be given with the data 
        Lesmerises, F. and M.-H. St-Laurent. 2018. Influence of habitat disturbance rate, regional coyote abundance and predator control on the demographic parameters of the Gaspé-Atlantic caribou population. Scientific report submitted to Environment Canada – Canadian Wildlife Service, Rimouski, Quebec. 22 p. + 8 appendices


 **DATA SET 3**
    **Title:** Anthropogenic disturbance footprint within boreal caribou ranges across Canada 
    **Publisher:** Government of Canada; Environment and Climate Change Canada
    **Link:**https://data-donnees.az.ec.gc.ca/data/species/developplans/anthropogenic-disturbance-footprint-within-boreal-caribou-ranges-across-canada-as-interpreted-from-2008-2010-Landsat-satellite-imagery-Updated-to-2012-range-boundaries)?lang=en  
    **Licence:**  Open Government Licence - Canada
    **Date Accessed:** NOV 3th 2026
    **What was Changed:** I downloaded only the quebec content, then I broke it down into seperate layers which were each treated individually. Within all of them the majority of collumns were removed, as well as the buffer layer was ignored to simplify the data and the complexity of the map: 

        For the Quebec2020 data set I removed overlapping areas and boundaries within the other data sets that were within the other data sets, I also seperated the cutblocks data into its own file to make it more managable. 
            Original Quebec features: 22783
            Remaining Quebec features: 22777
            Area removed: 229306.68899456185

        For the Fire layer that was created, I removed the overlapping areas and boundaries from the other data sets:
            Original Fire features: 6
            Remaining Fire features: 6
            Original area coverage 211667532266.19748
            Remaining area coverage 104683198515.56712
            

A good prompt pattern to use for your AI:

I am adapting a GEOG 464 MVP.

Goal: [one small behaviour]
File: [name the file if I know it]
Do not change: [boundary]

Before editing:
1. tell me where the current behaviour lives;
2. explain the smallest change;
3. show me the diff.

After I approve it, I will test: [specific observable test].


Explain this function line by line for a beginner. Then tell me:
what does it return when the list is empty, and when it has two items?
Do not change the code.
[paste the function]


Git code to save it:
#git status
#git add .
#git commit -m "what you changed, in a few words"
#git push

to go back to the last version that worked 
#git restore site/app.js 


# Things I wish to do if I have time
- find the population size information 
- a scale of least to most vulnerable 
- a percentance of how much of their habitat is affected and what the main causes are
-  submition of pictures  
