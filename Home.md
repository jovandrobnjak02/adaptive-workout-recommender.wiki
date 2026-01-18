# Welcome to the adaptive-workout-recommender wiki!

This wiki documents architecture, design and thinking behind the project, along with the challenges of developing this application.
For a quick start guide please read the README 

# About the Project

Adaptive-workout-recommender is designed to generate a workout at the moment you want to train.  
There are no long-term plans or fixed schedules. Instead, the system adapts each workout based on how you feel today and how you performed in the past.

Based on current readiness and historical training data, the system generates a workout that is both reasonable and challenging which will make the user progress in their fitness journey.

In its current state, the application is a terminal-based interactive CLI in which user can create their profile and log workouts to build history to which the system adapts.

## Core Idea

The core idea of this application is a system that continuously learns and adapts to its users.

By keeping track of past performance and readiness inputs, the system adapts exercise selection, volume, and load recommendations. The goal is to create workouts that are challenging, realistic, and sustainable over time.

# Current capabilities of the system:

* Loads a user account and training profile
* Loads the exercise catalog from the database
* Collects a short readiness check-in (fatigue, sleep, nutrition)
* Generates a workout based on:
  * Training split and sequence
  * Readiness parameters
  * Exercise difficulty
* Prescribes:
  * Exercises
  * Sets, reps, and rest times
  * Suggested loads when training history exists
* Logs performed reps and loads
* Uses logged data to influence future recommendations

All interaction happens through a terminal-based CLI, backed by a PostgreSQL database.

Many features commonly found in fitness applications (such as periodization, deloads, injury handling, and RIR tracking) are intentionally omitted. This keeps the system easier to understand, explain, and reason about.

# Links to other pages
1. [System Architecture](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/System-Architecture)
1. [Domain Model](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Domain-Model)
1. [Workout Generation and Adaptation Logic](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Workout-Generation-and-Adaptation-Logic)
1. [Future Improvements](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Future-Improvements)
1. [Technical Challenges and Learning Process](https://github.com/jovandrobnjak02/adaptive-workout-recommender/wiki/Technical-Challenges-and-Learning-Process)