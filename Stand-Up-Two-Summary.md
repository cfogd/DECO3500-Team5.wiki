# Aims
Last milestone, we identified the following aims for stand-up two:
* Refine our design idea based on user and academic research
* Work towards higher-fidelity prototypes
* Complete further user testing such as interviews and probes with these prototypes
* Conduct more research into the solution space

To achieve this aims, we planned to complete the following leading up to the second stand-up:
1. Conduct research into the solution space, and gain ideas for functionality and design
2. Refine our design concept based on this research
3. Create high-fidelity prototypes based on the design with functional elements
4. Complete user testing sessions with these prototypes
5. Outline and compile our work on the wiki

# Overview

Our current concept for a social and mobile project is _Fabricate_, a balderdash-style game with a focus on fake news. It is a mobile application that can facilitate 2 - 10 players, either in person or online. 

1. At the start of each round, each player is given two news stories to pick from, and they must edit one to make it fake. 
2. Players then must go through each article and flag it if they think it is fake or real news.
3. If players submitted an article that was flagged, they have 30 seconds to argue that it is real. Players then have the option to change their vote if they wish. 
5. The winner of each round is the person who scored the most points. Points are awarded as follows:
   * 1 point for correctly voting for each article
   * 1 point if anyone voted that your fake article was true
   * 1 point is given by each player to who they thought was the most convincing
6. The ranking is displayed after each round, and so is each players vote for each article.
8. After each round, players can read the original article that was edited.
9. Each game is 5 rounds, and the winner is the player with the most points. If there are multiple players winning with the same amount of points, there will be a tiebreaker round until a definite winner is decided.

# Requirements

Overall, our concept needs to:
1. Facilitate social and mobile experiences. This will be achieved through collaboration and competition in each round, and each player needing to be in the same country for news articles to be relevant to them, making each game location-specific.
2. Teach users how to identify and fact-check fake news while being fun, engaging and meaningful.
3. Be functional and well designed to create seamless interaction experiences.
4. Have an accessible form that is simple to use but achieves our functionality and design goals.

# Prototypes
We created [a variety of prototypes](https://github.com/cfogd/DECO3500-Team5/wiki/Stand-Up-Two-Prototypes) based on the Fabricate concept. 

# User Testing

## Sorting Activity
We conducted user testing to gain feedback on our prototypes and design concept. Firstly, we created a sorting activity with printed news articles, where users had to say aloud whether they thought each article was true or fake:

![Fake news sorting activity](https://github.com/cfogd/DECO3500-Team5/blob/main/wiki-images/news_sorting.png)

Below is a graph summarising the accuracy of users in detecting the authenticity of the articles:

![Fake news sorting activity accuracy graph](https://github.com/cfogd/DECO3500-Team5/blob/main/wiki-images/sorting_graph.png)

### Results
In summary, based on the results of this user test, we found that:
* Users needed to be provided with a structure that makes the articles look official. This will remove some of the impact of existing bias of the test users, and have the users focus more on the content of the article.
* Users place a lot of emphasis on images when determining the authenticity of an article’s contents. To increase the difficulty of the game, users could have the image removed. However, to keep the image aspect in the game, users need to be able to tailor the image the way they will edit the text of the article summary. Images that do not match the subject of the text immediately stand out to the users as suspicious, so it would make the game too easy if they do not have the ability to change the images.
* Users should be able to edit all text to make sure the text does not seem generated. Between the title and article summary there needs to be cohesion.

## Prototype Testing
We also conducted [think aloud user testing](https://docs.google.com/document/d/1UXj-E_JmY81m2gBcPZwsRY8ZiyFlZWIbOQmell7SBCU/edit?usp=sharing) with the aforementioned prototype on Figma. This involved asking users to go through each page of the prototype while voicing any thoughts, opinions and concerns along the way. 
![Figma Prototype](https://github.com/cfogd/DECO3500-Team5/blob/5592b2da2a815e4d3e20d756bcf87c9f6e8d1ebf/wiki-images/figma.png)
The main findings from this testing were:
* Users enjoyed the game concept, wanted to try it with friends
* It was easy to navigate through each page
* Some tweaks could be made to how the prototype looks (e.g. too much whitespace on some pages, colours and spacing could be different)
* Enjoyed how the results showed both the best and worst people

## Functional Prototype
After think aloud testing, we began work on the functional prototype using javascript, html and css. Coding for the games logic was mainly completed, however we still need to figure out how to allow multiple people to play the game from multiple devices, rather than simulate the additional players with one real player. An image of the prototype can be seen below.
![Functional Prototype 1](https://github.com/cfogd/DECO3500-Team5/blob/18cf91bec11dbe1cdf655663417690683fa609df/wiki-images/functional%20prototype%20version%201.png)

# Aims for Next Milestone
* User testing on the functional prototype
* Make articles in the game location specific
* Finalise our coding for our functional prototype
* Create our promotional material and A2 poster for the exhibit
* Continue work on the wiki



