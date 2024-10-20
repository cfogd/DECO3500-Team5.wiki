# Aims

For the second stand-up milestone, in relation to our prototypes, we aimed to:

* Refine our design concept for it to be prototyped
* Create a high-fidelity prototype with functional elements
* Conduct user testing on functionality, design and conceptual elements of the prototype

# Considerations
Firstly, we had to consider what our prototype will be, and how it will achieve our goal of educating users about fake news. Firstly, we identified that:
* Players edit a real news article to make it false
* Need to fabricate an article to make their opponents believe that it is real, and need to identify whether articles are real or false when submitted by their opponents
* If the player manages to trick anyone they gain points, if they guess fake vs real correctly they also gain points
* The false article and real article are both shown at the end of the game in a random order? They have to identify which is false or correct without seeing the other one

## Prototype Forms / contextualising the solution
* Application on phone/computer
* Collaborative screen e.g. tv or project that shows communal aspects of the game, companion app on phones/computer for individual contributions (kahoot, jackbox)
* Built into a table - doesn’t provide much privacy for inputs but the collaborative screen could be there, and users do their individual work on a phone/laptop/other input device
* Light in the room could change colour depending on if the article was false or real to make it more location specific? Could be redundant though
* Physical game board/cards that can be updated in some way? Don't see how this wouldn’t include a screen of some form though, would need to constantly update the articles included in the game so it doesn’t get repetitive and easy to identify based on already knowing the answer
* Tactile tokens they place on the collaborative table/screen on whether they think the currently shown article is real/fake
* Users could scan articles in their real world environment for them to edit/use
* Furniture Integration: You could use projection to make articles appear on furniture, like coffee tables or bookshelves. Players would need to move around the room to find articles, making the space itself part of the game. - Chatgpt
* Physical Collaboration: Players could be prompted to physically pass an object, like a mock "news tablet," between themselves to modify or vote on articles, encouraging physical collaboration and movement.


We decided on a combination of these potential forms; Fabricate can be played on mobile phone online, and on mobile phone with a shared screen for local games where players are in the same room. We chose these forms as we wanted the game to be accessible for most users and able to be played online or locally. Thus, a personal device with a possible shared screen was the best option to achieve this. Additionally, research revealed fake news is most commonly seen on phones in places like social media and fake news sites, so the game being played on phone creates a sense of familiarity, encouraging users to fact check online news just like they do on their phone in Fabricate.


## Important Aspects of the Prototype
Players need to be able to hide what they are doing from their opponents so they do not know which article they are editing, or whether they are choosing true or false for the submitted articles. But then they need to be able to come together to view the results at the end (possibly big collaborative screen and smaller screens for individuals to put their inputs like jackbox games, kahoot)

## Features
Based on our concept and its requirements and form, our prototypes needed to represent a mobile application with the following features:
* Leaderboard
* Different rounds
* Game creation and joining
* News article editing
* Flagging articles
* Social features (e.g., text chat and voice chat for online games)

# Existing Solutions

## 1. [Bad News Game](https://www.getbadnews.com/en)

![Bad News 1](https://github.com/cfogd/DECO3500-Team5/blob/421a27ff8b6fb892038aebcc8221db2279cdda86/wiki-images/existing-solutions/badnews_1.png)
![Bad News 2](https://github.com/cfogd/DECO3500-Team5/blob/421a27ff8b6fb892038aebcc8221db2279cdda86/wiki-images/existing-solutions/badnews_2.png)
![Bad News 3](https://github.com/cfogd/DECO3500-Team5/blob/421a27ff8b6fb892038aebcc8221db2279cdda86/wiki-images/existing-solutions/badnews_3.png)

The bad news game is a tycoon that puts you in the role as a fake news creator, you try to gain followers and credibility by posting fake news and learning 6 misinformation tactics used in real life (e.g. impersonation, fearmongering)

**Pros**
* Teaches users about real techniques used to create and spread fake news to help teach them how to identify it
* Put into a funny context so that users enjoy the game while learning
* Game ‘converses’ with users about fake news and how to create it to help them learn
* Clean UI, easy to use and understand

**Cons**
* Not a social game - single player
* Not location or context specific
* Could be argued that the game helps people to spread fake news, however I think this is fine as it is already public knowledge and is used in a context to educate people
* Can only be played once

## 2. [Libertas Veritas](https://apps.deakin.edu.au/library/dlm/twine/MisinformationGame.html)

![Libertas Veritas 1](https://github.com/cfogd/DECO3500-Team5/blob/00c52298258e6a7a1cc555b22da4dcdbde622ae2/wiki-images/existing-solutions/libertas_veritas_1.png)
![Libertas Veritas 2](https://github.com/cfogd/DECO3500-Team5/blob/00c52298258e6a7a1cc555b22da4dcdbde622ae2/wiki-images/existing-solutions/libertas_veritas_2.png)

Libertas Veritas is an interactive narrative game, designed to get you thinking about misinformation and propaganda. Users are presented with many choices, the goal is not to win but to discover the different possible endings.

**Pros**
* Interactive game where you need to think about misinformation, how its spread and its real world consequence

**Cons**
* Text heavy game, can be easily distracted
* Single player, no social aspects
* Very fictional which can be good since it is a game, however it is hard to relate to or easily learn from it 

## 3. [Fakey](https://fakey.osome.iu.edu/gamescreen) 

![Fakey](https://github.com/cfogd/DECO3500-Team5/blob/ddd4e3013f63b069b0ba80ab3b56c02a66eaca66/wiki-images/existing-solutions/fakey.png)

Fakey is a game that tries to teach media literacy and study how people interact with misinformation. It gives them a simulated news feed with articles, some coming from legitimate news sources and some from sites that post false or misleading reports. In the game, users need to inspect each article in the feed, look at the image, headlines, and description to decide whether it's credible. If they think it's credible they can share or like it, and if they don't trust it they can fact-check it. 

**Pros**
* Users have to be critical of articles taken from the real world

**Cons**
* Single player game
* Navigation, scoring and instructions are confusing
* Large cognitive load 

# User Needs
We also identified key findings from user and academic research, and how our concept will address them:

| Key finding from research | How we will address it |
|---|---|
| Fake news can be dangerous and lead to discourse between communities | By educating people about fake news, they will hopefully be more critical and less likely to believe it, leading to less dangerous situations |
| When people's values align with fake news articles, they are more likely to share it and/or believe it | By getting people to compare articles and try to identify a fake one, they will need to be more critical of articles even if they align with what they believe. This solution aims to make people more wary of what they read even if they agree with it at face value |
| Not everyone wants to put in the time to fact check everything they share | Although people may not want to fact check everything, it is important for them to be able to identify if something looks fishy just by looking or reading over it. By teaching them tactics to review and create fake news, individuals will be more likely to learn how to identify fake news easier |
| Not much media literacy in identifying fake news is taught | This solution will provide and new and fun way to be more literate in identifying fake news |
| Negative news sells, it spreads quickly and people can profit off of it | By learning the consequences of contributing to the spread of negative news, users will be less likely to share it as frequently |
| The same news can have different ways of being interpreted depending on values and identity | The game will teach people that variations in wording and portrayal of a story can change greatly depending on who is writing it. They will be taught the importance of looking at various perspectives in order to gain the full story |
| A lot of fake news is spread between family and friends online | By creating a game that users can play with family and friends, they can all discuss and learn the importance of being more critical of the information you come across online |
| Many people relate fake news to politics or the media | Will teach people why they need to be critical of fake news related to these topics, but also that there is more fake news than just what relates to politics or fear mongering |
| Many people primarily use common sense to verify a news article and do not do further research | Although common sense is good and can be used to identify fake news, people can be gullible or have moments of vulnerability where they do not realise the information they are sharing is false. By providing them with tools to become more confident in identifying fake news, this can be prevented |
| Not all fake news is bad - e.g. satire can be funny, people enjoy sharing absurd fake news for a laugh | We play into this with our game, creating a fun way to share and create fake news that can be funny but also deceiving to both be entertaining and help them learn and be more critical |


# Initial Prototype

Based on our concept, we began creating an initial paper prototype to form the basis for functionality and design. This prototype aimed to be higher fidelity and more explicit than the prototype from our previous milestone. We wanted it to better represent the completed application based on our refined concept. The paper prototype was aimed to plan navigation and brainstorm the layout of the app prior to making a high fidelity version.

![Fabricate paper prototype 1](https://github.com/cfogd/DECO3500-Team5/blob/main/wiki-images/fabricate_p2.1.jpg)

![Fabricate paper prototype 2](https://github.com/cfogd/DECO3500-Team5/blob/main/wiki-images/fabricate_p2.2.jpg)

# Figma Prototype
A link to the Figma prototype can be found [here](https://www.figma.com/design/s3oy3hBtioP23VLVITMC6F/Fabricate?node-id=0-1&t=skMvBeADxMc8JOOU-1). The Figma prototype was made to plan out the high-fidelity look of the prototype to plan before coding. [Think-aloud tests](https://docs.google.com/document/d/1UXj-E_JmY81m2gBcPZwsRY8ZiyFlZWIbOQmell7SBCU/edit?usp=sharing) were also conducted using this prototype to get users thoughts on the navigation, aesthetic and premise of the game.
![Figma Prototype](https://github.com/cfogd/DECO3500-Team5/blob/5592b2da2a815e4d3e20d756bcf87c9f6e8d1ebf/wiki-images/figma.png)

# Web Prototype
After the think-aloud testing, we began coding our prototype using html, javascript and css. We got a functional version of the game, where one user can play along with simulated opponents. We wish to improve this to allow people to play co-operatively with friends by the exhibit.