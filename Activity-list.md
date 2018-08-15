The activity list is stored in a file located in ``~/.bcount/actlist.txt``. 
This is what an example activity looks like:
```
ID1
name=Make a script!
desc=Make a cool script!
```
Let's take a look at each of those lines.
``IDX`` is the ID of an activity. That ID also shows the program what should it name the values for the names and descriptions (for example ID5name).

``name=`` specifies the name of the activity, while ``desc=`` is the description.

The program takes the total amount of IDs and picks a random number from 1 to the total of IDs. Then, it outputs the data of the activity it picked. Because of this, all activities have to be in order, have to begin from ID1 and cannot have missing IDs in between.