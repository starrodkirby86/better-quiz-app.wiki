# Introduction
Existing quiz software are incredibly limited in what can be done. Normally, they are only a single type of question, flash cards, or, at worst, a PowerPoint presentation of Jeopardy. There is a lot of hassle behind this, and, as mentioned before, only has marginal benefits. Things can be done so much better! Enter our quiz app. Our project is a flexible quiz game software where players can compete against each other (or themselves) with a variety of question types. Aside from being a traditional competitive quiz game, the goal of the project is to create _smart_ quiz-taking, allowing custom question types, win conditions, and more.

# Game Flow
This section aims to explain what the typical front-user would do to set up, start, and finish a quiz game.
## Terminology
In order to understand some of the concepts later described in this section, we'll establish a few vocabulary terms. Jargon is always helpful.
* **Card**: An individual question. Cards contain the question text, potential answers, correct answers, and other miscellaneous metadata.
* **Deck**: This is a list of cards that is good for the duration of the game. Essentially, think of the deck as a playlist for your music player. The game ends when all the cards in the deck are discarded (just like when all the tracks have been played in a playlist). Before the game begins, a deck is generated that the game will realize as, "This is the _only_ set of cards that will be played for the duration of this game".
* **Binder**: A binder is a collection of cards that could be used by the game for deck generation. They are physically represented as .XML files, but the game then parses them into these abstract objects to help sort out what cards to pick for the deck used for the duration of the game.
* **Database**: The controller of all the cards in the game. This registers all the binders that are inside the game's binders folder and is responsible for picking certain cards in the binder to put into the deck for the game.

## Setup Phase
Before the game begins, the host is able to set up various preference options to tailor the final game deck the Database will generate. This may include the following:
* The ability to give binders certain weight so that the deck will likely contain more of that binder's cards.
* The amount of cards in the deck.
* The ability to weigh certain question types.

The user can also tailor different win conditions as well.

After the player has confirmed all of their preferences, the game's Database will generate the final deck based on the parameters given to it. From there, the game will now begin.

## Game Flow
During each new turn, the game will draw a new card from the deck. This card's question text will be displayed, and the player will be given a time limit to answer this question. After that round is complete, the game will draw the next card, and the process continues. The game ends once the deck is fully discarded.

## Results
Based on the win conditions, the player will see to their delight, or their chagrin, whether they were victorious over the given deck. They can also see detailed information about the game, such as which questions they got correct or incorrect.