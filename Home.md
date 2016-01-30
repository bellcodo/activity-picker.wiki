### Building an activity planner
* Navigate to [codeskulptor](codeskulptor.org).
* Select all the inner welcome code and delete it.
* Template out the steps to a new `activity_picker.py` application.

### `activity_picker.py`
```python
# import the magic random picker

# list of things to pick from

# find a way to pick something

# a way to tell the user what to do
```

* Each of the stubbed out comments represents a logical aspect of the application.
* Now step through each section and implement the simplest possible example highlighting programming concepts along the way.

#### `activity_picker.py`
```python
# import the magic random picker

# list of things to pick from
activities_to_do = []

# find a way to pick something

# a way to tell the user what to do
```

> In programming the `=` is not treated as equality like we are trained for in math, instead `=` means *assignment*. The mantra when reading `something_on_the_left = 'a value'` is: *something_on_the_left* **gets** *'a value'*

* Start simple with an empty list.
* Run the program.
* Getting no output is the big 'it didn't fail' success!

#### `activity_picker.py`
```python
# import the magic random picker

# list of things to pick from
activities_to_do = ['a','b','c']

# find a way to pick something

# a way to tell the user what to do
```

* Add a few items to the list.
* Next print the list and enjoy some output.

#### `activity_picker.py`
```python
# import the magic random picker

# list of things to pick from
activities_to_do = ['a','b','c']

# find a way to pick something

# a way to tell the user what to do
print activities_to_do
```

* Plugging in the final piece of the equation.
* Assign `going_to_do` an element from the list.

#### `activity_picker.py`
```python
# import the magic random picker

# list of things to pick from
activities_to_do = ['a','b','c']

# find a way to pick something
going_to_do = activities_to_do[2]

# a way to tell the user what to do
print "The things we can do: " + str(activities_to_do)
print "The thing we are going to do:" + activities_to_do
```

* At this point the problem is multiple runs of the program yield activity `'c'`.
* To spice things up use `random` to pick any activity.

#### `activity_picker.py`
```python
# import the magic random picker
import random

# list of things to pick from
activities_to_do = ['a','b','c']

# find a way to pick something
going_to_do = random.choice(activities_to_do)

# a way to tell the user what to do
print "The things we can do: " + str(activities_to_do)
print "The thing we are going to do:" + activities_to_do
```
