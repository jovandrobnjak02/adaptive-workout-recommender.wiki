This section is a roadmap how the project was developed, but mostly talks about the problems I encountered during development.
The biggest challenge was learning clojure itself and building a CLI that connects all parts of the system.

# Learning clojure Basics
The first step was learning the basics of clojure.
I started with simple lists and maps to describe exercises, muscle groups, and difficulty levels.

For example, exercises are stored as maps, and collections of exercises are stored as lists or vectors. This helped me understand how data works and is stored in clojure.
Most of the learning in this part (and generally understanding clojure itself) came from:
[Clojure for the Brave and the True](https://www.braveclojure.com/clojure-for-the-brave-and-true/)

# Modeling Exercise Logic with Pure Functions

After understanding basic data structures, I started writing pure functions that work only on data.

Examples include:

* Selecting exercises by muscle group

* Filtering exercises by difficulty

* Mapping templates (full-body, upper-lower, etc.) to muscle groups

_these were the assignments from the first classes_

Functions like select-exercises helped me learn how to use filter and map

# Weight Prediction Using Regression (Design Problem)

This was not a technical problem at first, but a design problem.
I did not know what kind of algorithm to use for predicting training weights.

During classes, I saw how easy it is to build a neural network in clojure. This inspired me, but I decided that it was too complex for my project, and that I lacked data to train one.

Instead, I implemented a simple regression-based approach. I decided on this model while listening to [Andrew Ng's course on machine learning](https://www.youtube.com/watch?v=vStJoetOxJg&list=PLkDaE6sCZn6FNC6YRfRQc_FbeQrF8BwGI) since I have no prior experience in that area.
The model estimates the next weight based on past logged performance and applies limits so that the weight does not increase too fast.

## Choosing Model Features from Real Training Experience

When deciding which inputs the regression should use, I looked at how my personal trainer evaluates my training.

Factors like fatigue, sleep, stress, recent performance were already familiar to me. This helped me choose useful features instead of guessing.

# Database Access

Designing the database schema was not difficult for me, since I have a background in data engineering.

However, connecting clojure to PostgreSQL was new. I used next.jdbc for database access.
Here the [next.jdbc documentation](https://cljdoc.org/d/com.github.seancorfield/next.jdbc) was the most help

This also included login on how to forward database responses to clojure data structures.


# The CLI – The Most Difficult Part of the Project

The command-line interface (core.clj) was the hardest part of the entire project.
The CLI:
* Reads user input
* Validates input
* Controls program flow
* Calls services and database code

This made it the file with the most complex logic.
Example of this logic that classes helped me understand better:

## Learning loop and recur for Flow Control

One of the biggest clojure challenges was understanding how to replace while loops.

In clojure, this is done using loop and recur.
I used this pattern in menus, input validation, and program flow.

For example:
The menu runs inside a loop -> recur is used to return to the menu with updated values.
This helped me understand how state is passed explicitly, instead of being mutated.

What helped me here were mostly the classes to understand the loop and recur and again [Clojure for the Brave and the True](https://www.braveclojure.com/clojure-for-the-brave-and-true/)

# Understanding doseq for Side Effects

At first, I tried to use map for everything. This caused problems when I only wanted to print or insert data.
Then we started looking into functions with side effects during classes and that made me look into the doseq function and other similar examples 

# Overall
Overall I didn't have to use much of the web to come up with my solutions. The thinking I developed overtime is
1. Think of a technical problem I want to solve
1. Think - how can I solve this using vectors and/or maps
   1.  Is there a function that does that for me first
1. Implement that solution as simply as possible

The biggest hurdle as I mentioned was getting into this mindset itself and working with the clojure way of writing functions and stepping away from the .call() notation and into the (do ) notation that clojure uses.
However, trough trial and error, it became an enjoyable experience.