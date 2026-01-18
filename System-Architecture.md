At a high level, the application follows a layered architecture:

![Architecture Diagram](https://github.com/jovandrobnjak02/adapt
ive-workout-recommender/blob/6324d66bd92a9854c2a1a49ba1e6cdf2cb30b5ee/imgs/architecture_diagram.drawio.png?raw=true)

Each layer has a single responsibility and depends only on the layers below it.

# High-Level Data Flow

A typical workflow (generating and logging a workout) looks like this:

The CLI asks the user for readiness input. The service layer loads required data from the database and then logic layer generates a workout. The service layer then saves the generated workout which is shown in the CLI to the user. When the workout is finished the user logs performed sets and the service layer saves the logs. This logged data then influences any future workouts

# CLI Layer

The CLI layer is implemented in core.clj and serves as the first layer of the application.

This layer is responsible for displaying menus, asking the user for input, validating basic input constraints, and formatting output in a user friendly way. It also handles user authentication flows such as login, registration, and profile configuration.

Since this layer is isolated form the rest of the application logic (due to layer separation) it is possible to replace the terminal interface with a web or mobile interface in the future without rewriting the core logic.

# Service Layer

The service layer acts as an orchestrator in the application, coordinating use-cases rather than implementing decision making logic. It handles authentication and authentication related logic, as well as loading user profiles.

This layer gets all the data from the persistence layer, prepares all the data for the domain

# Domain Logic Layer

The domain logic layer contains the core functionalities of the system. It is responsible for deciding what workout should be generated given a specific user profile, readiness state, and training history.

This layer is responsible for training split sequencing, muscle group mapping, readiness modifiers, exercise selection, volume prescribing and load recommending  

# Persistence Layer

The persistence layer contains all the logic for interacting with the PostgreSQL database. It is responsible for executing SQL queries and mapping database rows to Clojure data structures

Each persistence namespace represents a domain concept such as exercises, workouts, logs, or model weights.

# Database Layer

PostgreSQL serves as the single source of truth for application state. It stores user accounts and credentials, user profiles, exercise definitions, generated workouts, logged training data, readiness inputs, and regression model weights.

JSONB is used for storing regression weights to allow flexible and incremental updates without requiring schema changes as the model evolves.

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