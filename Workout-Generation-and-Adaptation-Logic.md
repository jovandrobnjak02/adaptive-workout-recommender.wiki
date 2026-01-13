This page describes how the system generates workouts, recommends training loads, and adapts future recommendations based on logged performance.

The overall goal is to produce workouts that are appropriate for the user's current state while gradually adapting over time.

# Workout Generation Logic

Workout generation starts with three main inputs: the user's profile, their training history, and a short readiness check-in.

First, the system decides which type of workout comes next. This is based on the selected training split (for example, upper/lower) and the last completed workout. This keeps workouts in a consistent order instead of choosing them randomly.

Next, the system determines which muscle groups should be trained on that day. From the exercise catalog, it selects exercises that target those muscles. Exercise difficulty is limited based on the user's experience level and current readiness, so the workout stays appropriate.

After exercises are selected, the system decides how hard the workout should be. It assigns sets, repetitions, and rest time using simple rules. Readiness slightly adjusts overall volume, allowing easier days when the user is tired and harder days when they feel good.

The result is a complete workout plan with exercises, sets, reps, rest times, and initial load recommendations.

# Load Recommendation Algorithm

The system treats load recommendation as a simple prediction problem. Based on what the user has done before, it estimates a reasonable weight to use for each exercise.

For every exercise, the system stores a small set of regression weights for the user. These weights are used to calculate a target load from inputs such as previous load, target repetitions, readiness, and how long it has been since the exercise was last performed.

A basic linear model is used on purpose. It is easy to understand, easy to control, and avoids unpredictable behavior. When there is not enough history for an exercise, the system does not guess a load. Instead, it asks the user to choose a weight that feels challenging on their own.

All recommended loads are limited by safety rules. This prevents sudden jumps and helps ensure steady, gradual progression.

# Learning Loop and Adaptation

After training, the user logs what they actually did for each set, including repetitions and load. This information is stored as training history.

The system uses this logged data to update the regression weights for each exercise. Updates are small and conservative, so recommendations improve slowly rather than changing drastically.

Over time, this creates a feedback loop:

* The system generates a workout

* The user performs and logs it

* Logged data updates the model

* Future workouts reflect past performance

This allows the system to adapt while remaining predictable and easy to understand.