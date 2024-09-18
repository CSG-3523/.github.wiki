## Project Scope

### Objective
- Create a series of interconnected levels for a prototype game where students apply common design patterns to implement core gameplay systems.
- Use Unity’s built-in third-person controller or similar as a starting point but extend it with additional features that demonstrate their understanding of design patterns.

### Key Design Patterns to Implement

- **Factory Pattern**
  - Use a factory to create various types of enemies or objects in the game. This allows for easy extension and customization of enemy types.
  - **Example Implementation:** An `EnemyFactory` that generates different enemy types based on parameters or level requirements.

- **Object Pool Pattern**
  - Implement an object pool for managing reusable game objects such as projectiles, enemies, or effects to improve performance.
  - **Example Implementation:** An `ObjectPool` class that holds a pool of reusable enemy instances.

- **Singleton Pattern**
  - Ensure only one instance of key game managers (e.g., `GameManager`, `AudioManager`) exists to handle global game state and resources.
  - **Example Implementation:** A `GameManager` class that manages game state and progression, implemented as a singleton.

- **Command Pattern**
  - Encapsulate player inputs and actions (e.g., movement, attacking) as command objects, allowing for features like undo/redo or action queuing.
  - **Example Implementation:** `MoveCommand` and `AttackCommand` classes that handle player inputs.

- **State Pattern**
  - Use a state machine to manage different states of game entities (e.g., player, enemies) and their behaviors (e.g., idle, attacking).
  - **Example Implementation:** A `StateMachine` class for managing enemy states such as `IdleState`, `PatrolState`, and `AttackState`.

- **Observer Pattern**
  - Implement a system where game components (e.g., UI elements) react to changes in game state (e.g., player health) without tight coupling.
  - **Example Implementation:** A `HealthComponent` that triggers an `OnHealthChanged` event, which UI elements subscribe to.
