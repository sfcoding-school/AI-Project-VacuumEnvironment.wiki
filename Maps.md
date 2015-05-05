Maps are created in the file "envs_list.py", here we have, for each map, a Class, that inherits "VacuumEnvironment" Class, in which we can create our own custom map
Below we see an example
```python
class VacuumMap1(VacuumEnvironment):

    def __init__(self):
        super(VacuumMap1, self).__init__(8, 8)
        self.add_walls()
        self.dirty_all()
        self.start_from = (1, 2)
```

* `super(VacuumMap1, self).__init__(8, 8)` we use this line to initialize the map with a size (in this case, size=8)
* `self.add_walls()` this line puts walls all around the borders
* `self.dirty_all()` this line, instead, puts in the rest of the map "Dirty places"
* `self.start_from = (1, 2)` finally with this we decide where the robot starts

We have two ways to create a map, we can use a particular string or we can use a function that adds in a specific position a 'Wall' or a 'Dirty'

Example for the string
```python
self.init_env(str('WWWWWWWW\nWWWDDWWW\nWDDDDDDW\nWDCCDDDW\nWWWDDWWW\nWWWWWWWW\nWWWWWWWW\nWWWWWWWW'))
```
We call the method 'init_env' that takes a string as a parameter. the string represents the entire map, divided by lines of '\ n'.
In the string we can use 3 letters: 
* 'W', for Wall
* 'D', for Dirty
* 'C', for Clean

The other way is to use the method 'add_thing', that takes two parameters, as first we have to specify 'Wall ()', the second is a simple pair that specifies the location on the map
```python
self.add_thing(Wall(), (5, 5))
```

**RandomMap**
If you use RandomMap as current map, you can also save it by clicking on the map.
Then it will create a map in the "SavedMap" folder.
If you want to use immediatly the map you have to click the reset button and then you will find it in the spinner maps