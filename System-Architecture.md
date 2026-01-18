# Architectural Overview

At a high level, the application follows a layered architecture:

![Architecture Diagram](https://github.com/jovandrobnjak02/adaptive-workout-recommender/blob/6324d66bd92a9854c2a1a49ba1e6cdf2cb30b5ee/imgs/architecture_diagram.drawio.png?raw=true)

Each layer has a single responsibility and depends only on the layers below it.

# High-Level Data Flow

A typical workflow (generating and logging a workout) looks like this:

The CLI prompts the user for readiness input. The service layer loads required data from the database and then logic layer generates a workout using pure functions. The service layer then persists the generated workout which is displayed in the CLI to the user. When the workout is finished the user logs performed sets and the service layer persists logs. This logged data then influences any future workouts

# CLI Layer

The CLI layer is implemented in core.clj and serves as the entry point of the application.

This layer is responsible for displaying menus, prompting the user for input, validating basic input constraints, and formatting output in a human-readable way. It also handles user authentication flows such as login, registration, and profile configuration.

By isolating all input/output behavior in this layer, the rest of the system remains independent of how users interact with it. This makes it possible to replace the terminal interface with a web or mobile interface in the future without rewriting the core logic.

# Service Layer

The service layer acts as an orchestration layer between the CLI and the domain logic. Its purpose is to coordinate complete use cases rather than implement decision-making logic. This includes authentication-related use cases such as registering users, validating credentials, and loading or creating user profiles.

This layer loads all required data from the persistence layer, prepares inputs for the domain logic, invokes the appropriate logic functions, and persists the resulting outputs. 

# Domain Logic Layer

The domain logic layer contains the core intelligence of the system. It is responsible for deciding what workout should be generated given a specific user profile, readiness state, and training history.

This layer includes logic for training split sequencing, muscle group mapping, exercise selection, volume prescription, readiness-based modifiers, and load recommendation.

Separating decision-making logic from persistence also allows the algorithms to evolve independently of storage or interface concerns.

# Persistence Layer

The persistence layer encapsulates all interactions with the PostgreSQL database. It is responsible for executing SQL queries, mapping database rows to Clojure data structures, and hiding database details from higher layers.

Each persistence namespace typically corresponds to a domain concept such as exercises, workouts, logs, or model weights. The persistence layer does not contain business logic and it only handles data retrieval and storage.

# Database Layer

PostgreSQL serves as the single source of truth for application state. It stores user accounts and credentials, user profiles, exercise definitions, generated workouts, logged training data, readiness inputs, and regression model weights.

The database schema enforces data integrity through foreign keys, constraints, and indexes. JSONB is used for storing regression weights to allow flexible and incremental updates without requiring schema changes as the model evolves.

# Mapping Architecture to Code Structure

The namespace structure of the project mirrors the architectural layers:

```
adaptive_workout_recommender/
  core.clj                 ;; CLI and user interaction
  service/                 ;; Use-case orchestration
  logic/                   ;; Workout generation logic
  progression/             ;; Load progression and regression
  persistence/             ;; Database access
```