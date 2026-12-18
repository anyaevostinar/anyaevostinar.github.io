---
layout: page
title: Individual Deliverable 0 - Python Entrance Exam
permalink: /classes/257-w27/id-0-python
---

## Overview
This is an unusual deliverable in that you aren't being evaluated on if you get everything correct. 
Everyone is coming into this class with differing amounts of previous Python programming experience, and so it is important for both me and you to gauge where you are at to ensure your success in class.
I encourage you to engage authentically with the problems and limits, since it is only hurting yourself to "cheat" on these problems.

## Collaboration
You should work individually on this assignment at first so you can gauge your individual skills. After you have completed the first round, you can get help from anyone to improve your understanding of anything you get wrong.

In particular **do not** use AI of any kind on the first round of your answers. This means that if you are using VSCode, you **MUST disable CoPilot autocomplete**. The point of this is for you and I to see what you can write yourself with no reliance on AI.

## Due Date
This deliverable is due Wednesday January 13th at 10pm on the ID0 repository. 

As with all deliverables, there is a 1 hour grace period after the due date and you will be able to further revise based on feedback.

## Setup
To get the starter code for this assignment, you should go to our [git organization repositories](https://github.com/orgs/257-W27/repositories), find yours (which is hopefully the only one that you see), click on the green `< > Code` button, copy the HTTPS URL provided, open VSCodium's Terminal on your machine, and type `git clone URL` where URL is the URL you just copied. Reach out for help if you get stuck! We'll be learning more about Git on Monday in class.

## Your Task

**The first part** of your task is to write the required Python code in `functions_firstround.py` and `classes_firstround.py` **without consulting any outside references**. If you are totally blanking on a piece of Python syntax, you can look in the test files and [this lab](https://anyaevostinar.github.io/classes/111-w22/files). If you aren't sure what to do, that's okay! Just leave comments with whatever you didn't know about. **Remember, the point of these files is to give both of us an idea of where your recollection of Python is at.**

**The second part** of your task is to leave your (possibly imperfect or totally broken) first round solution exactly as it is and switch to `functions_revised.py` and `classes_revised.py`. You can now consult any outside resources that you want (including me, I'd love to chat!), though make sure to log every Google search, etc in your `Revision log` for that file. You should aim to have a functional version of the code, which you can test with the provided test files. 

## Assessment
This deliverable is focused on process over product, and therefore is assessed with the following:

### Core
The core requirement for the deliverable is:
* Attempted solutions in both `firstround` files

### Advanced
The advanced requirements for the deliverable are:
* Solutions in `revised` files pass the provided tests
* Solutions in `revised` files have reasonable style
* `functions_firstround.py` includes a complete docstring
* The revision logs in **both** `revised` files contain at least one entry

Yes, that last requirement means that even if you are a Python master and produce a perfect solution in the first round, you need to find some kind of small revision to make to improve your solutions. That could be improvement to a variable name or formatting of your docstring, etc, but there is always something to improve.

## Submission
You submit this deliverable by executing the following commands in your Terminal when you are in your ID0 repository (we'll talk about what these actually do on Monday of Week 2):
```
git add classes_firstround.py classes_revised.py functions_firstround.py functions_revised.py 
git commit -m "finished the assignment"
git push
```
Note that if you are prompted for a password in the Terminal, you should use your Personal Access Token that you should have created in the [Getting Started](getting-started) lab

