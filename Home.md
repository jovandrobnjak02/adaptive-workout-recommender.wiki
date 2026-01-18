# Welcome to the adaptive-workout-recommender wiki!

This Wiki documents the design decisions, algorithms, and architecture behind the project.
If you’re looking for how to run the application, start with the README instead.

# About the project

Adaptive-workout-recommender is designed to generate a workout for you in the moment you want to workout. No complicated plans or scheduling. Based on how you are feeling currently and your past performance, the app generates a best possible workout for your needs, while considering what is the most reasonable load to give to you.

In its current state the application is a terminal based interactive application that logs you in as a default user with no history of previous workouts. This is built as an MVP version of the project with great expansion possibilities in mind.

## Core Idea

The core idea of this project is a system that constantly learns about the user and their capabilities. It understands the users capabilities and adapts to them to create a challenging yet healthy workout for the user to progress their fitness journey.

# What the System Does Today
At a high level, the system:

* Loads a user profile and exercise catalog
* Collects a short readiness check-in
* Generates a workout based on:
  * Training split and sequence
  * Readiness signals
  * Exercise difficulty
* Prescribes:
  * Exercises
  * Sets, reps, rest
  * Suggested loads when history exists
* Logs performed reps and loads
* Uses logged data to influence future recommendations

All interaction happens through a terminal-based CLI, backed by a PostgreSQL database.

This project is an active learning exercise and not a finished product.

Many features commonly found in fitness applications (periodization, deloads, injury handling, RIR tracking) are intentionally omitted to keep the system focused and explainable.

These omissions are documented transparently in the Limitations & Roadmap section.

# Links to other pages
1. [System Architecture](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/System-Architecture)
1. [Domain Model](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Domain-Model)
1. [Workout Generation and Adaptation Logic](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Workout-Generation-and-Adaptation-Logic)
1. [Future Improvements](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Future-Improvements)
1. [Technical Challenges and Learning Process](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Technical-Challenges-and-Learning-Process)