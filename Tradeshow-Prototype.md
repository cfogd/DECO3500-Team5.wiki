# Tradeshow
Our prototype was presented at the trade show as a two player version of _Fabricate_. This prototype iteration allowed two users to take turns interacting with the system, and kept score to see who correctly flagged the most news at the end. Two player functionality was introduced after our previous prototype, and allowed us to conduct user testing on the multiplayer aspects of the game. For this prototype, two users must both select an an article to edit, and flag various news articles as either 'fake' or 'real'.

Another new feature integrated into the current iteration of _Fabricate_ is 'Discussion Time'. This temporarily prevented interaction with the screen to give the two users time for discussion. This aimed to promote collaboration - something that we saw increased fake news detection rates in user testing. We also wanted to promote shared learning, and skill sharing between users which can be done through discussion.

Results of the user testing are available [here](https://github.com/cfogd/DECO3500-Team5/wiki/Tradeshow-User-Testing).

Figure 1 - Prototype homepage

<img src="https://github.com/cfogd/DECO3500-Team5/blob/main/wiki-images/prototype/homepage.png" width="500">


Figure 2 - Choose article page

<img src="https://github.com/cfogd/DECO3500-Team5/blob/main/wiki-images/prototype/choose-article.png" width="500">


Figure 3 - Flag articles page

<img src="https://github.com/cfogd/DECO3500-Team5/blob/main/wiki-images/prototype/flag-article.png" width="500">


Figure 4 - Results page

<img src="https://github.com/cfogd/DECO3500-Team5/blob/main/wiki-images/prototype/results.png" width="500">

## Tradeshow Stall

During the tradeshows, we observed that users were easily able to interact with the system with little prompting from the team. Many users also expressed their enjoyment after interacting with the prototype, and that they would play a completed version of _Fabricate_ if it was released.

Figure 5 - Tradeshow stall setup

![Stall](https://github.com/user-attachments/assets/b869c336-0301-433a-a88b-0932bf5727a0)


Figure 6 - Users interacting with stall

![Stall Interaction](https://github.com/user-attachments/assets/07b79d75-e870-496d-bfac-d8ed24eba80d)


Figure 7 - Stall contents: poster, interactive game, paper activity, and rules.

![Stall Contents](https://github.com/user-attachments/assets/6d68c96d-bae0-4bb8-a6fd-dab04bea359c)

# Implementation 

## New Features
Since the previous milestone, we have added:
- Two players being able to play simultaneously
- More news articles that are all Australian for location specificity
- Edited articles appearing in the pool of flaggable articles with edited headline and blurb
- Score for each player that is shown at the end of the round
- Random colour assigned to each player that stays conistent
- Player inputted nicknames appearing on each page

## Fully Implemented Features
Currently, we have fully implemented:
- Consistent nicknames and colours for each player
- Editable articles that appear when flagging
- Articles that can be flagged. If flagged correctly, users will recieve a point for each article
- Recently published Australian news articles to edit
- Timer for the choose and flag articles pages that progresses if it runs out

## Simulated Features
However, simulated aspects of the prototype include:
- Loading screens with simulated online players
- News articles are not pulled directly from the web
- Two player functionality on the same device to simulate an online game
- Results page awards are randomly assigned

## Code Overview
_Fabricate_ was coded with HTML, CSS and JavaScript. The news articles were added manually in an array with a boolean variable indicating whether it is real or fake; e.g. the 'paracetamol' article:

`{`
`title: "‘Be wary’: Aussie doctor exposes 'deadly' paracetamol contamination", `
`blurb: "Carcinogenic chemicals have been found in paracetamol in a Sydney pharmacy, which can catalyse deadly cancer cells.", `
`image: '/Fabricate/assets/pills.jpg',`
`real: false`
`},`

The consistent variables throughout the game, such as inputted nicknames, colours and edited article content, were implemented using JavaScript's `localStorage` variable type, which can be accessed from any JS file.

The timer feature works with the function `startTimer()`, that processes every second with a timeout, and progresses the progress bar:


`// Function to start the timer`
`function startTimer() {`
    `countdownInterval = setInterval(() => {`
        `if (timeRemaining > 0) {`
            `timeRemaining--;`
            `timerElement.textContent = timeRemaining;`

            `// Update progress bar`
            `const progressWidth = (timeRemaining / 180) * 100;`
            `progressElement.style.width = progressWidth + '%';`
        `} else {`
            `clearInterval(countdownInterval);`
            `alert('Time is up! An article will be automatically selected for you.');`
            `// Handle the case where the time runs out (auto-select or redirect)`
            `autoSelectArticle();`
        `}`
    `}, 1000);`
`}`


## Future Features
If another iteration of _Fabricate_ were to be created, key features to add would include:
- UI Overhaul with animations, music etc. to create a fun party game feel
- Multiplayer server with awards accurately given to players
- Option for local multiplayer with a shared screen