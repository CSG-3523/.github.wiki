## Architectural Approach

The game uses a **system-based architecture**, in which functionality is partitioned into modular systems that communicate via shared data and events. Each major gameplay system operates independently, allowing for flexible development and testing, **while still reacting to changes in other systems during gameplay**.

## System Relationships (High-Level)

_Camp Craft_ is built on a **network of interacting systems**:

-   The **Player Controller** enables exploration and interaction
-   The **Interaction System** translates player input into world actions
-   These actions feed into:
    -   The **Resource System** (gathering materials)
    -   The **Wildlife System** (triggering behaviors)
-   Gathered resources feed into the **Inventory System**
-   The **Crafting System** transforms resources into tools and upgrades
    -   Crafted items can be influenced by environmental conditions, e.g., a campfire may extinguish in the rain
-   Tools enhance future exploration and survival efficiency
-   The **Survival System** continuously pressures the player to make decisions
-   The **Environment System** modifies gameplay through time-of-day and weather, affecting both player and world systems

This design ensures that **systems remain modular for maintainability**, yet the gameplay world feels **dynamic and responsive**, with systems influencing one another in meaningful ways.