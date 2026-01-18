This page describes possible improvements to the Adaptive Workout Recommender beyond the currently developed features. These features were intentionally left out of the first version to keep the system simple, clear, and easy to understand.

The improvements are grouped into new features and technical improvements.

# New Features
## Collecting user data from outside sources

In the current system user enters readiness data on his own trough the CLI. In the future versions of the application, the app could get the data from health apps, smart watches and other external sources to deduce the readiness of the user on its own. That way we don't the app does not rely on the subjective inputs of the user but rather the deterministic measurements of the sensors.

## Learning Algorithm Enhanced by Expert Knowledge

The current approach to the learning algorithm is purely data driven and treats all exercises and users the same way. One of the possible improvements is to incorporate more expert domain knowledge. For example, some isolation exercises have a slower progression rate then compound exercises, some muscle groups respond better to higher repetition count some respond to heavier load and less repetitions. This could be achieved by bringing domain experts to help in the development like physicians and physiatrists.

## Advanced Training Concepts

Several training concepts were excluded from the system as to make the development simpler and the algorithm easier to implement. In the future, concepts such as RIR (reps in reserve), de-load weeks (weeks in which less volume is done on workouts, regardless of readiness, to avoid overloading the organism), or recovery focused sessions that help the user recover from an injury.

Two important concepts that were intentionally due to their complexity is missed workouts and equipment unavailability. The system does not account for equipment not being available to the user and just generates the best possible exercise. The system should in the future offer a substitution exercises to the user based on available equipment.

The system also generates the next workout in sequence regardless of the time of the last workout. If a user is doing a upper-lower split where upper and lower workouts alternate with each other, the system will generate a workout that is next in order regardless of how apart the user generated these two workouts. The application should in the future take this into account as an important factor when deciding what workout to give to the user, perhaps by giving a slightly easier repeated first workout in the sequence.

## User Training Journey Progression

Currently the only thing that updates as the user progresses is the users exercise load algorithm which learns about the user as the user logs more workouts. However at some point in the users training journey the algorithm should recognize the "level up" of the user's training profile from beginner to intermediate or from intermediate to advanced and start suggesting harder and more challenging workouts. This could perhaps be done by placing a threshold on each level of users experience (for example 250 beginner workouts)

# Technical Improvements
## User Interface

The MVP uses a terminal interface for simplicity. In the future, the system could be extended with a mobile app or a web interface.

## Error Handling and Reliability

The MVP focuses on core functionality and does not handle all error cases. Future improvement could be bringing error handling and reliability of the application to a higher level.

Better logging would also help with debugging and maintenance.

## System and Performance Improvements

As the system grows, performance improvements may be needed. This could include caching commonly used data, improving database queries, and updating learning models in the background.