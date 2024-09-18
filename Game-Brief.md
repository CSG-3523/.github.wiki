**Title:** Untitled

**Genre:** Crafting Adventure

**Platform:** PC/Web

**Target Audience:** E for Everyone

**Game Concept:** A 3D, third-person crafting adventure game where players explore various locations to collect ingredients and craft powerful spells or recipes. The game blends crafting mechanics with light environmental interactions and puzzles, offering both accessibility and engaging gameplay.

**Premise:** Players take on the role of an aspiring crafter (e.g., wizard, chemist, inventor, or chef) on a quest to decipher the ultimate recipe or spell that will invoke a foretold hero. Players explore enchanted locations, gather magical ingredients, and create potent spells to uncover the mysteries of the land.

## Key Systems to Implement

### 1. Crafting System
   - **Purpose:** Manage the collection of resources and the crafting of items and spells.
   - **Design Patterns:**
     - **Factory Pattern:** Useful for creating different types of spells or crafted items based on the ingredients collected and the recipes used.
     - **Object Pool Pattern:** Can manage reusable crafting materials or components to improve performance.
   - **Features:** Includes resource collection, crafting recipes, item creation, and inventory integration. This system is central to the gameplay, enabling players to craft spells and items.

### 2. Resource Management System
   - **Purpose:** Track and manage resources collected by the player.
   - **Design Patterns:**
     - **Singleton Pattern:** Ensures a single instance of the resource manager to maintain consistent resource tracking across different game areas.
     - **Observer Pattern:** Updates the UI and other systems based on changes in resource quantities.
   - **Features:** Includes tracking collected resources, updating resource counts, and managing resource usage in crafting. This system supports the crafting mechanics by providing necessary data.

### 3. Simple Puzzle System
   - **Purpose:** Implement basic puzzles that integrate with crafting and exploration.
   - **Design Patterns:**
     - **Command Pattern:** Allows encapsulation of puzzle interactions as commands, facilitating flexibility and future expansions.
     - **State Pattern:** Can manage different states of puzzles and their solutions, providing a structured approach to puzzle interactions.
   - **Features:** Basic puzzles that may provide resources, clues, or other benefits when solved, enhancing the crafting progression and exploration.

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
     - **Command Pattern:** Can be used to handle UI interactions and user inputs flexibly.
   - **Features:** Includes crafting UI, resource display, and integration with other systems for real-time updates. This system is crucial for providing feedback and information to players.

### 6. Audio System
   - **Purpose:** Manage sound effects and background music throughout the game.
   - **Design Patterns:**
     - **Singleton Pattern:** Ensures consistent audio management across scenes with a single audio manager instance.
   - **Features:** Includes background music, sound effects, volume control, and audio settings. This system enhances the immersive experience of the game.

## Level Requirements

> [!IMPORTANT]
> The focus of this project is on developing and integrating the systems rather than detailed level design. Make use of free assets and simple level blackouts to develop the required systems. 

   - **Minimum of 2 Levels:** To showcase crafting mechanics, scene transitions, and the integration of the systems.
   - **Level Assets:** 
     - crafting materials

> [!Note]
> To earn a top grade (90% or higher), students must embrace a growth mindset, which involves **going above and beyond the requirements.**
Students can earn additional points by extending their projects beyond the required enhancements. This may include adding custom graphics, sound, additional levels, or other creative features. To be eligible for bonus points, **students must first meet up to 80% of the initial project requirements**. The primary focus should be on **ensuring the functionality and integration of the game systems** before adding any extra features.

