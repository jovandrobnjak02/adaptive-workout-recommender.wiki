This page describes the core domain concepts used by the Adaptive Workout Recommender and explains how they relate to one another. The domain model represents the system’s understanding of users, training structure, and historical performance.

# User

A User represents a single individual using the system.

In the current MVP, users can register and log in. Each user has their own training history, profile, workouts, and learned model weights.

The user entity serves primarily as an ownership boundary for all other data, including profiles, workouts, logs, and model weights.

# Profile

A Profile defines how a user trains in general. It captures long-term configuration rather than day-to-day state.

A profile includes:

* Experience level (beginner, intermediate, advanced)

* Training frequency (days per week)

* Training split (e.g., full-body, upper/lower)

The profile influences exercise selection, difficulty limits, and volume prescription.

# Exercise

An Exercise represents a movement available in the training catalog.

Each exercise is defined by:

* Name

* Primary muscle group

* Optional secondary muscle group

* Difficulty level

Exercises are static reference data and are shared across all workouts. They are used by the generation logic to select appropriate movements for a given training day.

# Workout

A Workout represents a single generated training session.

It records:

* The training template used (e.g., upper body, lower body)

* The position in the training sequence

* The time of generation

A workout is generated once per session and serves as the container for prescribed exercises and logged performance.

# Workout Exercise (Prescription)

A Workout Exercise represents a prescribed exercise within a workout.

It includes:

* Exercise reference

* Number of sets

* Target repetitions

* Recommended load (if available)

* Rest time between sets

This entity captures the planned training, not what was actually performed.

# Readiness

Readiness represents the user’s short-term physiological and psychological state at the time a workout is generated.

It includes:

* Stress

* Fatigue

* Sleep

* Nutrition status

Readiness is collected at workout generation time and is used to adjust training difficulty and volume for that session.

# Log

A Log represents a single performed set during a workout.

Each log entry records:

* Exercise

* Set number

* Repetitions performed

* Load used

Logs represent the actual training performed and form the primary data source for adaptation and learning.

# Model Weights

Model Weights store per-exercise regression parameters used to recommend training loads.

Weights are associated with a specific user and exercise and are updated incrementally over time based on logged performance.

They enable the system to adapt load recommendations without requiring complex or opaque models.

# Database Schema

The domain model is reflected in the database schema:
![Database Schema](https://github.com/jovandrobnjak02/adaptive-workout-recommender/blob/042a819978e895a7e3c22cdeb9cdd62c34097df0/imgs/database_diagram.png?raw=true)