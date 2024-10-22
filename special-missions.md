special missions
a subset of a story mission that is triggered directly by the game either in the morning or at night 

python object structure:

Special_Mission(jumplabel, activationtag = "day", activationdate = None, IsActive = False,author =["None"],contributors= ["None"],tags= ["None"],chapter="one")

jumplabel is required to be filled in or else the game throws an error. 

activationtag defaults to 'day' if none is provided. 
activationdate defaults to None if no info is provided
author, contributors, tags default to ["None"] if no information is provided (note that this is different than 'None'. ["None"] is a list with a single string that says "None" while 'None' means no value)
chapter defaults to "one" if no information is provided


these variables are identical to story missions:
jumplabel
activationdate
IsActive
author
contributors
tags
chapter

this variable is unique to special missions:
activationtag
type: string
should be either "day" or "night" chooses what time of the day the mission spawns at
