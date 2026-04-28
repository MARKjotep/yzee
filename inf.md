Directional Flow: Information should only flow downward.

`pages` can import from widgets, features, entities, and shared.

features can import from entities and shared.

entities can only import from shared.

NEVER: features/auth importing from features/search.

---

-- modules - WHAT
Modules are the building blocks. They represent the core concepts of your business. They don't "do" anything on their own; they just define how a concept works.

-- Features - HOW
Features are the "Functional Slices." They take the Modules and combine them to perform a specific task. This is where you combine your App logic and Types in one folder
