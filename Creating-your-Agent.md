
First, create a file in agent_dir folder, inside you'll have to write this code 

```python
from . agents import *

class yourAgentNameClass(Agent): # note that your agent name that must finish with "Class"

    def __init__(self):
        Agent.__init__(self)

        def program((status, bump)):

        	# this is the method that you need to implement

        	# this method should return a string (like "NoOp" or "Suck"), 
        	# in the case that you do not put a return, 
        	# the program return "None" as default, and this makes you 
            # lose points

        	# every time this method runs you have a pair (status, bump)
			# status is a string that can be "Clean" or "Dirty", depends on 
			# the state of your actual Agent position in the map
			# bump can be "Bump" or "None", is  "Bump" if your Agent in the 
			# previous action had slammed against a wall

        self.program = program
```

An example of an agent that can only go south and cleans, when the Agent sees a wall it stops (ie returns 'NoOp' for not lose points)

```python
from . agents import *

class SouthAgentClass(Agent):

    def __init__(self):
        Agent.__init__(self)

        def program((status, bump)):

            if bump != 'Bump': 
                if status == 'Dirty':
                    return 'Suck'
                return 'GoSouth'
            return 'NoOp'

        self.program = program
```