**Title:** Untitled

**Genre:** Crafting Adventure

**Platform:** PC/Web

**Target Audience:** E for Everyone

**Game Concept:** 
A 3D, third-person crafting adventure game where players take on the role of an aspiring crafter (e.g., wizard, chemist, inventor, or chef) on a quest to decipher the ultimate recipe or spell that will invoke a foretold hero. The goal is to collect various ingredients and craft potions to solve puzzles and unlock new areas. Players interact with NPCs, solve light environmental puzzles, and gather resources to craft different types of potions.

## Key Systems to Implement

### 1. Crafting System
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

## Level Requirements

> [!Note]
> The focus of this project is on developing and integrating the systems rather than detailed level design. Make use of free assets and simple level blackouts to develop the required systems. 

   - **Minimum of 2 Levels:** To showcase crafting mechanics, scene transitions, and the integration of the systems.
   - **Level Assets:** 
     - crafting materials

> [!IMPORTANT]
> Before starting this project read through the [**ASSIGNMENT GUIDELINES**](./ASSIGNMENT-GUIDELINES).

