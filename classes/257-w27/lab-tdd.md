---
layout: page
title: Test-Driven Development
permalink: /classes/257-w27/tdd-lab
---

## Goal
Engage in test-driven development with a simple example. For this lab, you are going to write some tests for a basic (and rather silly) command-line app for accessing data from the "Silly Dataset" (which you will come to know well this term). Through it, you will see how to use Python's `unittest` to do basic testing along with command-line testing and creating test doubles!

## First Though

1. If you haven't finished the Git setup from the [previous lab](lab-git), go do that. 

2. Remember to activate your [virtual environment](venv-guide) for this class:

```bash
source ~/.venvs/cs257_venv/bin/activate
```

## Step 1: First Failing Tests
a. Clone down the repository for Test-Driven Development from the class GitHub organization. Take a look at the documentation in `ProductionCode/basic_cl.py` to see what all you will be writing tests for. You can also see the silly dataset in `Data/dataset.csv`, but you won't need the real values right away!

b. In TDD, you always want to start with a failing test. You will be writing your tests in `Tests/test_cl.py`. Your first goal is to write a **unit test** for `get_cell`, however all the getters assume that `load_data` has already been called. Fortunately, that's exactly what mocking is for! Recall that your tests should be structured like this:

```python
class MyFirstTests(unittest.TestCase):

    def test_custom_num_list(self): #method name must start with test
            self.assertEqual(len([1,2,3]), 3) #you should probably test something more interesting than len
```

**Write a first test for `get_cell` that assumes the value "dog" is at cell 0,0**.

To run your tests:
```python
python -m unittest discover Tests
```

c. Verify that your tests fail because there isn't any data loaded. While this is a "red" stage test, it's actually failing because the test is faulty, so it's not really testing anything useful yet, but it's a good start!

d. While we know that opinions differ on the use of mocks, they are helpful and so we will use them frequently in this class (along with fakes and the real thing!). To patch in the data we are pretending is there, we use the following syntax:

```python
# within a Test class, immediately before the test being patched
@patch('ProductionCode.basic_cl.data', [["dog"]]) # first argument is the thing you are replacing, second argument is the value you want instead
def test_being_patched(self):
    # however you were already testing
```

Note that we are patching in `data` and so it needs to be a list of lists, hence the double brackets. Once you have put in that patch, run it again and verify that your test is now failing because `get_cell` isn't returning anything.

e. I promise I will give you the production code, but I want you to sit with the discomfort of writing tests first for a little bit longer. As we know, testing with the real thing is better than mocking when possible, though that is then more like an "integration" test than a unit test, so I am a big believer in doing both since they test different things! To that end, rename your original test class to something including "Unit" and make a new test class (in the same file) with a similar name but "Integration". 

f. To test with the real data, we need to use the built-in `setUp` function, which is called before each test in a class. At the top of your new class, add:
```python
def setUp(self):
    '''
    Load the data before each test
    '''
    load_data()
```

g. Now write another few tests for `get_cell` that are based on the real data in `Data/dataset.csv`. Again verify that your tests fail because there is no production code yet.

## Step 2: Passing those tests
I've tortured you long enough, here is the production code for `load_data` and `get_cell`. Paste this in and check to make sure your tests pass:
```python
def load_data():
    '''Arguments: None
    Return value: None
    Purpose: Loads the data from a file'''
    data.clear()
    with open('Data/dataset.csv', newline='') as f:
        reader = csv.reader(f)
        for row in reader:
            data.append(row)

def get_cell(row, column):
    '''Arguments: row (int), column (int)
    Return value: the value at that cell
    Purpose: get the value at a specified cell
    Raises: IndexError if row or column outside of bounds'''
    if row >= len(data):
        raise IndexError("Row argument invalid")
    if column >= len(data[0]):
        raise IndexError("Column argument invalid")
    return data[int(row)][int(column)]
```

Verify that your tests are now passing!

## Step 3: Coverage checking
When you are writing tests, you want to make sure that you have tests for all lines and scenarios of your code. You may have noticed when looking at the provided code that you aren't actually testing all of it. One tool for making sure you at least execute each line of code (the bare minimum check) is "coverage". Python has a module for automatically checking [coverage](https://coverage.readthedocs.io/en/7.7.1/), which you hopefully already have installed.

a. You run your tests with coverage, so first run this command:
```bash
python3 -m coverage run --source ProductionCode -m unittest discover Tests
```

This runs the tests while collecting coverage data, so it will just tell you that the tests passed as usual.

b. To see the coverage data:
```bash
python3 -m coverage report -m
```

This will tell you what percentage of lines of the file were called during the tests and which lines weren't called. You obviously are going to be missing all the functions you haven't tested yet, but you should check which of the lines are within `get_cell` and add some tests to cover those before moving on. You should aim for 100% coverage in this lab.

## Step 3: Checking for errors
You may have noticed that some of the lines you can't cover so far involve raising errors. Good news, you can actually write tests for those! And it's honestly pretty darn cool.

a. You use `self.assertRaises` to check that an error or exception is raised, here is the basic syntax:
```python
self.assertRaises(ErrorName, function_without_parens, arg1, arg2, etc)
```

A few things to note: 
1. `ErrorName` should be one of the actual names of the [Python classes that are created to hold error information](https://docs.python.org/3/builtins/exceptions.html#concrete-exceptions). You have seen these many times, they are things like `NameError`, `TypeError`, `IndexError`, etc. 
2. `function_without_parens` needs to be the function name **without parentheses**. I.e. `get_cell` NOT `get_cell()` (why do you think that is?)
3. You should have as many arguments, comma separated, as the function expects.

b. Implement a few more tests to check for the necessary errors and see where your coverage is at!

## Step 4: Repeat
a. Write tests (using both patching and real data) for `get_row_by_title`. 

b. The production code is at the end of the lab so you don't see it accidentally before you've finished writing your first tests.

c. Check your coverage and add any necessary edge cases!

## Step 5: Command-line testing
You'll also need to test command-line functionality for multiple deliverables.
Testing command-line functionality is a bit trickier than at the function level, though you basically can just treat `main` like a function. (Note that these snippets are outside of a function for brevity, you should put the code in a better location!)

Take a look at the documentation for `main` to see what it should do.

a. It turns out, you can change the value of `sys.argv` directly:

```python
import sys
sys.argv = ['basic_cl.py', 'this is a test'] #setting the command-line argument "this is a test"
```

b. Checking what is printed is a little bit more difficult, but not much. You just change where `sys.stdout` goes so that you can grab the results:

```python
sys.stdout = StringIO() #make a StringIO object and have sys.stdout point to it instead of the usual spot
#probably run your function here....
printed_output = sys.stdout.getvalue() #I can get what is printed as a normal string!
```

c. You then can compare `printed_output` to whatever you think should be printed. (Note you should call `main` first, which you can call like any other function.) 

d. The production code is way at the bottom of the page, past the filler whitespace. Remember to check coverage, test with both patched and real data, and add anything necessary.


## Step 6: Push to GitHub

You should now (if you hadn't already) push your code (and just your code!) to the remote repository. I have it set up to automatically run your tests, check style, and check coverage, just like it will for the deliverables. Make sure that you understand the results that you are getting and check out the [GitHub Tests](/classes/257-s25/test-guide) and [PR](/classes/257-s25/pr-guide) guides.

If you have finished the lab, remember to also submit the lab completion form (linked on right sidebar of Moodle) to get an extra engagement credit!

## Production Code
Here is `get_row_by_title`:
```python
def get_row_by_title(title):
    '''Arguments: title (string)
    Return value: list of values of a row based on the title, 
    i.e. the first cell in the row
    (yes, a row, not a column as you would expect :) );
    if row title isn't in table, returns empty list
    Purpose: to get a row based on the first value in that row
    '''
    for row in data:
        if row[0] == title:
            return row
    return []
```

This is some filler text to give room before the main production code is provided, since you should write your main tests before looking at it!
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
Here is main:
```python
def main():
    '''Arguments: None
    Return value: None
    Purpose: Maintains command line interface, loads data. 
    Usage statement: "Usage: python3 basic_cl.py row column". 
    Prints cell value specified.
    If invalid indices are given as command-line arguments, 
    main prints the usage statement above.
    '''
    load_data()
    if len(sys.argv) != 3:
        print("Usage: python3 basic_cl.py row column")
        return
    try:
        row = int(sys.argv[1])
        column = int(sys.argv[2])
    except:
        print("Usage: python3 basic_cl.py row column")
        return
    if -3 <= row < 3 and -3 <= column <= 3:
        print(get_cell(row, column))
    else:
        print("Usage: python3 basic_cl.py row column")
```