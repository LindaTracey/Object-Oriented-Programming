# Object-Oriented Programming Assignment

This repository contains my submission for the PLP Academy Week 5 OOP assignment. It demonstrates key principles of Python's object-oriented programming, including class design, constructors, inheritance, encapsulation, and polymorphism.

## Assignment 1: Design Your Own Class

I created a custom class called `Superhero`, with attributes like `name`, `power`, and `origin`. It includes:

- A constructor (`__init__`) to initialize each object with unique values
- A subclass `FlyingHero` that inherits from `Superhero`
- Encapsulation using private attributes and getter methods

### Example:
```python
hero = FlyingHero("SkyBolt", "Flight", "Cloud City", 5000)
hero.fly()

## Activity 2: Polymorphism Challenge
This section includes a set of vehicle classes (Car, Plane, Boat) that all implement a move() method differently, demonstrating polymorphism.
