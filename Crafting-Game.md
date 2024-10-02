# Game Design Challenge: Crafting Adventure Game 🪄

In this assignment, you will design and develop a 3D, third-person crafting adventure game where players explore various locations to collect ingredients and craft powerful spells or recipes. Your game should feature two playable levels, a start scene, and an end scene, and it should take approximately 10 to 20 minutes to complete. Players will engage with crafting mechanics, light environmental interactions, and puzzles, providing them with a sense of achievement as they progress through the game.

## ASSIGNMENT CRITERIA
- **Crafting Mechanics:** The game should allow players to collect ingredients and craft spells or items. Ensure that crafting is integral to gameplay and enhances player engagement.
- **Game Structure:** The game must include
   - Two Playable Levels: Each level should present unique crafting challenges and puzzles.
   - Start Scene: Introduce the game concept and mechanics, setting the tone for the adventure.
   - End Scene: Provide a satisfying conclusion to the game, celebrating the player’s accomplishments.
- **Art Assets:** 
   - You may use art assets that were not created in Unity. Import these assets to enrich the visual experience of your game.


## REQUIRED GAME MECHANICS

Your game must incorporate the following key systems and design patterns from your prior learning:

-### 1. Crafting System
- **Purpose:** Handle the crafting process where ingredients are combined to create potions, spells, or other items.
- **Design Patterns:**
    - Factory Pattern: Responsible for creating the crafted item based on the recipe and ingredients provided.
    - Scriptable Objects: Define the crafting recipes, allowing easy updates and management of different crafting combinations.
    - Observer Pattern: Updates the UI or other systems (e.g., progress indicators) based on the completion of crafting actions.
- **Features:**
    - Players select a recipe from their available options.
    - The system checks if the required ingredients are available in the inventory.
    - The crafting process produces the desired item (e.g., potion, spell) and updates the player’s inventory accordingly.

### 2. Resource Management System
- **Purpose:** Manage the collection, storage, and usage of ingredients.
- **Design Patterns:**
    - Singleton Pattern: Ensures there’s a single instance managing the player’s inventory across different scenes or areas.
    - Object Pool Pattern: Reuses ingredient objects to optimize memory and performance, particularly for commonly gathered resources.
    - Scriptable Objects: Define ingredients and their attributes (e.g., rarity, type, and properties).
- **Features:**
    - Players collect ingredients from the environment.
    - The system tracks ingredient quantities in the player’s inventory.
    - Object pooling ensures efficient memory usage by reusing ingredient objects when they are collected or used.

### 3. Simple Puzzle System
   - **Purpose:** Implement basic puzzles that integrate with crafting and exploration.
   - **Design Patterns:**
     - **Command Pattern:** Handles puzzle interactions and actions as commands, enabling flexible puzzle mechanics.
     - **State Pattern:** Manages the different states of puzzles (e.g., solved, unsolved).
     - **Interface/Abstract Class:** Defines common behaviors for all puzzles, allowing for flexibility and extensibility.
   - **Features:** Basic puzzles that may provide resources, clues, or other benefits when solved, enhancing crafting progression and exploration. This system could include various types of puzzles that utilize the defined interface and abstract class for shared functionality.

### 4. Scene Management System
   - **Purpose:** Handle transitions between different locations or scenes within the game.
   - **Design Patterns:**
     - **Singleton Pattern:** Manages scene transitions and game state in a centralized manner to ensure smooth loading and saving.
     - **State Pattern:** Used to manage different states of the game world, such as active or paused scenes.
   - **Features:** Includes handling scene transitions, saving/loading game progress, and managing scene-specific settings. This is essential for managing the game world’s flow.

### 5. UI System
   - **Purpose:** Display relevant game information such as crafting progress, inventory, and puzzle status.
   - **Design Patterns:**
     - **Observer Pattern:** Updates UI elements based on changes in the game state, such as resource collection or crafting progress.
   - **Features:** The UI shows real-time updates on the player's inventory, potion crafting progress, and available puzzles, integrating with other systems to provide essential feedback to the player.

### 6. Audio System
   - **Purpose:** Manage sound effects and background music throughout the game.
   - **Design Patterns:**
     - **Singleton Pattern:** Ensures consistent audio management across scenes with a single audio manager instance.
   - **Features:** Includes background music, sound effects, volume control, and audio settings. This system enhances the immersive experience of the game.


## :bangbang: DELIVERABLES

This project will be completed in stages, each with its own required deliverable to ensure steady progress and iterative refinement. The deliverables include:
- Gameplay Loop
- Gameplay Flowchart
- Game Prototype

Details on each of the deliverables are outlined in the stages below; look for the :star: for specific details.

### 1. Concept Stage: Idea Generation 💡

The first step in the game production pipeline is brainstorming and refining your game concept.

#### A. Brainstorming Your Game

Begin by brainstorming ideas for your crafting game. Consider the following guiding questions to help define your game’s concept:

- What types of crafting interactions will engage players and provide a meaningful challenge?
- Who is the target audience for this game? What characteristics will appeal to them?
- What is the main objective of your game? What actions must players take to succeed?
- What are the win conditions? How does a player achieve success and complete the game?
- What is the theme of your game?

> **[!TIP]** Consider creating a player persona for your target audience. This optional step can help narrow the scope of your game by identifying who you're designing for, providing insight into preferences, motivations, and behaviors.

#### Focusing Your Game's Mechanics

To keep your design focused, narrow your game down to one primary mechanic (e.g., resource collection, crafting recipes, environmental interactions). Limiting your game to a single, core mechanic will help you create a more cohesive and manageable gameplay experience.

In the game production pipeline, a key deliverable of the Concept Stage is the **game design brief**. This document summarizes the overall game design, highlighting the essential elements that need to be created and developed. It is crucial for everyone involved in the production, to review and fully understand the details and objectives outlined in the brief. This understanding will provide a solid foundation for your work and ensure clarity on what needs to be developed for the prototype.

> [!IMPORTANT]
>Review the the [**Collection Game Design Brief**](d) thoroughly before moving on to the Pre-Production stage. **Skipping this step could lead to misunderstandings later in the development process**.
