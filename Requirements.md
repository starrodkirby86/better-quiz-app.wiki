# Functional Requirements

## Game Loading Agent

The application shall load all necessary game files (game core, cards) before loading the start screen. Having no game core shall result in a failure to launch the application. Having zero cards in the database shall also result in a failure to launch the application.

## Start Screen

The user shall be able to select **New Game** to launch the game options screen. 

The user shall be able to select **Options** to access and modify pre-game options.

## Game Options Screen

The user shall be able to select a username and specify the amount of questions to be played in the application. If the user specifies more questions than exists in the database, the application shall return an error, and the game will not launch.

## Questions Screen

The user shall be presented with questions (cards) randomly chosen from the database. 

The user shall be provided an input box to input their response to the question presented. 

The user shall be notified whether or not their input is the correct answer to the question.

## Results Screen

The user shall be provided the amount of questions they correctly answered out of total questions given in the form of a percentage score, and the questions they correctly and incorrectly answered shall be provided.
