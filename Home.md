# Welcome to the adaptive-workout-recommender wiki!

This Wiki documents the design decisions, algorithms, and architecture behind the project.  
If you’re looking for how to run the application, please start with the README instead.

# About the Project

Adaptive-workout-recommender is designed to generate a workout at the moment you want to train.  
There are no long-term plans or fixed schedules. Instead, the system adapts each workout based on how you feel today and how you performed in the past.

Based on current readiness signals and historical training data, the application generates a reasonable and challenging workout while keeping load progression safe.

In its current state, the application is a **terminal-based interactive CLI**.  
Users can **register, log in, and configure their own training profile**. The system then stores workout history and adapts recommendations over time.

This project is built as an **MVP (Minimum Viable Product)** with learning and future expansion in mind.

## Core Idea

The core idea of this project is a system that continuously learns about the user and their capabilities.

By tracking past performance and combining it with daily readiness inputs, the system adapts exercise selection, volume, and load recommendations. The goal is to create workouts that are challenging, realistic, and sustainable over time.

# What the System Does Today

At a high level, the system:

* Loads a user account and training profile
* Loads the exercise catalog
* Collects a short readiness check-in
* Generates a workout based on:
  * Training split and sequence
  * Readiness signals
  * Exercise difficulty
* Prescribes:
  * Exercises
  * Sets, reps, and rest times
  * Suggested loads when training history exists
* Logs performed reps and loads
* Uses logged data to influence future recommendations

All interaction happens through a terminal-based CLI, backed by a PostgreSQL database.

This project is an **active learning exercise** and not a finished product.

Many features commonly found in fitness applications (such as periodization, deloads, injury handling, and RIR tracking) are intentionally omitted. This keeps the system easier to understand, explain, and reason about.

# Links to other pages
1. [System Architecture](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/System-Architecture)
1. [Domain Model](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Domain-Model)
1. [Workout Generation and Adaptation Logic](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Workout-Generation-and-Adaptation-Logic)
1. [Future Improvements](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Future-Improvements)
1. [Technical Challenges and Learning Process](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Technical-Challenges-and-Learning-Process)