# FGDV5005: Games Platforms and Hardware 
## Mysticards Demo

[Repository Link](https://github.com/relunaclus/Mysticards)   
[Build Link](https://relunaclus.itch.io/mysticards-demo)

### Project Outline

The Mysticards Demo is a simple demo for a top-down 2.5D card game created in unreal. It takes inspiration both from other digital card games, such as Balatro and Slay The Spire, and from physical card games like Yu-Gi-Oh! and Magic The Gathering. This demo is playable on both Windows and Steam Deck and has support for Steam Deck features such as selection of 16:10 resolutions and controller and touchscreen support.

### Research

#### Methodology

I decided to create a card game to fit with the brief of a game that works on multiple platforms from my own experience playing card games (Balatro and Slay the Spire) on my own Steam Deck. The touch screen works well with the card movement, and I was hoping to recreate this feeling. The player has a grid of 9 spaces that they can place cards on. These cards will then automatically attack enemy cards and take damage from enemy cards on each turn. The player will lose the game if they end a turn with no cards in play, while the player will win if they end a turn with the enemy having no cards in play.

### Implementation

#### Process

To create cards I employed the use of data assets to allow for easy to change cards between a set of pre-made options. These card data assets had a few variables that could be applied to any card in the game. 

I M A G E H E R E

The saved variables are Card Name, Card Type, Creature Type, Starting Attack, Max Health, and Card Image.

Of these variables, Card Type and Creature Type actually have no effect, but in a more complete version of the game they would be used to denote whether a card was an instant-use effect instead of a placed card for example.

These data assets were extremely useful for creating a very simple way to create as many cards as I need, I just needed to create an image, and then insert all of the card's stats, name, and types.

To pick up cards, the game draws a line trace from the fixed camera to the position clicked with the mouse, then if a card is clicked on, saves the card and sets a boolean variable for it being picked up to true. When the player then clicks an open slot, the card is placed down, the picked up boolean is set to false, and a separate placed down boolean is set to true. This prevents the player from picking up a card that has already been placed down. 

I M A G E S H E R E

I handled the clicking to select cards by using an input action. This allows for the right trigger on a gamepad to be used instead of left clicking when selecting a card. During testing I was pleasantly surprised to notice that this already allowed for the touch screen of a Steam Deck to be used to select and place down cards. I added a sound effect to clicking on cards to add additional feedback to the player.

Once the user has taken as many actions as they wish, they may select the End Turn button on the UI, this button does a few things:
- It ends the game in a loss if the player has zero cards placed down.

I M A G E

- It ends the game in a win if the enemy has zero cards placed down.

I M A G E

- It causes all player cards that are placed down to draw a line trace for each enemy card placed down, using this to find the closest enemy card to it, and then damages that card for its attack value.

I M A G E

- This process is also repeated for enemy cards. The player is given priority, and deals damage before the enemy.

I M A G E

- The player draws as many cards as they can from their deck into their empty hand slots.

I M A G E

If an enemy or player card reaches 0 HP, it is destroyed. A big part of the game is strategy. The player is incentivised to place cards with higher HP closer to the enemy and lower HP further from the enemy to prevent the lower HP cards from being destroyed earlier.

The player can, at any point, press Escape or E on the Keyboard, (or Start on a gamepad), to enter the pause menu. In the pause menu the player is presented with 3 options: Save/Load Game, Options, and Exit Game.

I M A G E

The Save/Load Game is also how the player starts a new game (by clicking load to begin.) The player has 3 different slots to save or load in. 

The save system saves the locations of every card on the board, as well as their HP, attack, and type, by saving all of this information as a struct, then splitting the struct on a load. This system also saves the contents of the player's deck and the current turn counter. This should ensure that when loading the state of the game is exactly as it was when it was saved.

V A R I O U S I M A G E S

For the options, I was able to successfully implement very basic drop down boxes for changing the overall graphics quality and for changing whether the game was in fullscreen, windowed borderless, or windowed, however I had some issues with setting resolution due to how Unreal automatically formats strings and int points, as well as it using a separate block for applying settings than other user settings. Eventually I was able to create a working system for changing resolution with the assistance of one of my peers. This resolution system also works by taking all valid resolutions for the screen that the game is being played on, which is especially important for creating a game that is also optimised on Steam Deck, which uses an unconventional 16:10 ratio.

L O T S A I M A G E S

#### New Approaches

Though this is now far from my first project in Unreal, this was the first time I had made use of some certain features, most notably Data Assets. Additionally this was the first time that I had implemented a Save System in a more "major" project. Another new approach that I took during this project was focusing on making the project modular and having the basic systems down to make it much easier for me later on. This was a very effective approach and is best evidenced by the many functions that I made throughout it's creation. Additionally the genre of game, a card game, that I have created, is unique among my other projects being a genre that isn't as simple to make in Unreal due to not having a base template that greatly assists in its creation. I had to make heavy modifications to my initial template such as adding a fixed camera and entirely removing the default player character.

### User Testing

#### Early Build User Testing  

yap yap yap

#### Release Build User Testing

yap yap yap yap

### Outcome

#### Instructions to Run

[itch.io](https://relunaclus.itch.io/mysticards-demo)

Download the zip file from itch.io, unzip it, then run the exe file.

### Reflection

#### Positive Analysis

Something I definitely benefited from this project was keeping a sense of scale in mind. Knowing that I would be unable to create a full card game within the time given from the very start helped keep me on track and I was able to create a fully functional demo that effectively showcases the base gameplay loop of battles in the game. Additionally using a large amount of functions in my blueprints really helped with keeping my blueprints clean and easy to read, which helped reduce stress during development and increased the efficiency of my process. 

#### Negative Analysis

The double-edged sword of having this be only a demo is that while it very effectively showcases a simple battle, it neglects to showcase any more in-depth gameplay such as building a deck or making any other decisions that other card games have with mechanics like card shops or even card removal. The battles are also fairly lacking in depth and the player has very minimal control over battles, which may be frustrating or boring.

#### Next Time

One flaw with my method is that Unreal is far from an ideal engine for creating a 2D card game in. Unreal mainly focuses on 3D games and 2D games like this one aren't exactly suited for it. If I were to continue this project in the future I would consider making a different version of it in another engine more suited for a 2D game such as Unity or Godot. 

### References

Using a Static Camera in Unreal Engine | Unreal Engine 5.9 Documentation | Epic Developer Community (s.d.) At: https://dev.epicgames.com/documentation/unreal-engine/using-a-static-camera-in-unreal-engine  
Making settings for a game using ‘ComboBox(string)’ - Programming & Scripting / Blueprint (2023) At: https://forums.unrealengine.com/t/making-settings-for-a-game-using-combobox-string/784838  
Blueprint Struct Variables in Unreal Engine | Unreal Engine 5.9 Documentation | Epic Developer Community (s.d.) At: https://dev.epicgames.com/documentation/unreal-engine/blueprint-struct-variables-in-unreal-engine  
Complete Save & Load System in Unreal Engine 5.8 — 3 Save Slots and Main Menu (Blueprints) | Community tutorial (2026) At: https://dev.epicgames.com/community/learning/tutorials/PWq3m/complete-save-load-system-in-unreal-engine-5-8-3-save-slots-and-main-menu-blueprints  

Balatro on Steam (s.d.) At: https://store.steampowered.com/app/2379780/Balatro/  
Slay the Spire on Steam (s.d.) At: https://store.steampowered.com/app/646570/Slay_the_Spire/   
Slay the Spire 2 on Steam (s.d.) At: https://store.steampowered.com/app/2868840/Slay_the_Spire_2/  

 



### Declared Assets

Engine: Unreal Engine 5.8  
Version Control: Git / Github  
Majority of In-Game assets created by me with the exception of the following:  
Urtle Card Art - Conner Vian  
Sigeon Card Art - Creative Commons  
Sound Effects - Created by me using jsfxr (s.d.) At: https://sfxr.me/

