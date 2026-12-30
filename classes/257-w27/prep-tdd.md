---
layout: page
title: Test-Driven Development Prep
permalink: /classes/257-w27/tdd-prep
---

## Overview
Writing tests for your code is a vital part of any well-design software project, however there is a school of thought that writing tests *before* you even start your project is the best approach. This is 'test-driven development' and it takes a bit of practice to get the hang of, which will be the goal for today's class.

## Basic Learning Objectives
Before class, you should be able to:
* Define the terms 'unit test' and 'integration test'
* Exlain how test doubles can be used
* Use `unittest` to write basic tests in Python

## Advanced Learning Objectives
After class, you should be able to:
* Use the idea of coverage to measure a test suite
* Identify edge cases for a basic project
* Use basic patching in `unittest`

## Readings
To achieve the basic learning objectives, read the following:
* [A simple introduction to Test Driven Development with Python](https://www.freecodecamp.org/news/learning-to-test-with-python-997ace2d8abe/) - we'll be using `unittest` so this is great for both the concepts of TDD and the syntax you'll be using
* [Long Ch. 10](https://learning.oreilly.com/library/view/good-code-bad/9781617298936/OEBPS/Text/Ch-10.htm) - as you noticed previously, Long is a bit, well, long (ha), so feel free to skim some of the examples/subsections that expand on a point if the point is clear to you, but do make sure to get to the end since the opinions and philosophies are useful to think about!

## Checks
Submit answers to the following through Moodle:
* Give definitions for mocks, stubs, and fakes as well as a pro and con of each.
* Using Python's `unittest`, write at least three unit tests for a hypothetical function `reverse_word` to practice TDD. Remember, you know exactly what a reverse word function should do, so you can definitely write tests for it even though you don't have the function itself (hint: if I give it "hello", it should return "olleh"). Your tests should be in a class that inherits from `unittest.TestCase` and be named reasonably, as detailed in the Long reading.
* Finally, write a `reverse_word` function to verify your tests work (you should definitely start it off doing nothing and make sure your tests fail first!).