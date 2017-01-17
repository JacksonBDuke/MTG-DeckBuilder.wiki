# Welcome to the MTG-DeckBuilder wiki!

Currently this is a simple pet-project which only outputs a 3320x3255 resolution PNG image file.

You MUST have Java installed for this application to work. Get the most recent version [here](https://java.com/en/download/).

# How to use this deck image with Tabletop Simulator

1. Upload the deck image to your online image-storage of choice
2. Copy the URL of your uploaded deck image
3. Open Tabletop Simulator
4. Open the Custom option under Objects>Chest>Cards>Custom
5. Paste the URL of your deck image in the "[Deck front]" area
6. Select the number of cards that were in your deck using the slider
7. Paste in a URL to an image you would like to use as a custom card-back in the "[Custom Back]" area (Optional)
8. Hit OK

# Future Features

  * Basic Features
* Custom card-border colors for deck
* Custom card-border colors for individual cards
* Custom resolution option for use with other card sizes and resolutions (currently hard-coded to use deck-image resolution of 3320x3255)
* Automatically resize card images
* Ability to edit decks before export

  * Advanced Features
* Add JSON export option for decks*
* Add online image-storage options
* Ability to load and edit JSON decks

 *Requires the "Add online image-storage options" feature.

Eventually I would like to make this create the JSON object itself for Tabletop Simulator instead of you having to import the uploaded image. This will require the application to have access to some online storage to host the deck images it produces. This would further automate the 

