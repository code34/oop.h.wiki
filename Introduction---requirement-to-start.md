# Pre requirement

This page describe the minimun requirement to create your first class.

1. First at all, create a new editable mission in your mpmissions folder (for example test.altis)
2. Your folder must already contains a mission.sqm
3. Create a file `init.sqf`
4. Download the last version of oop.h on git, and copy it into the directory

Ok then, it's all you should have a ready to use environnement.

# Create the first class

Now we will create your first class "OO_HELLOWORLD"

1. Create a new file oo_helloworld.sqf that will contain the declaration of your class
2. Add this line top to reference the oop.h
`#include "oop.h"`
3. Declare after the minimun definition of your class, like this

`CLASS("OO_PLAYER")`

`PUBLIC FUNCTION("","constructor") {};`

`PUBLIC FUNCTION("","deconstructor") {};`

`ENDCLASS;`

4. Save the file `oo_helloworld.sqf`, and insert this line in your `init.sqf`
5. Add this line as first line
`call compile preprocessFileLineNumbers "oo_helloworld.sqf";`

# First Execution
At this time, your class is ready to use and can be instanciate. You can try it by adding this file at the end of your init.sqf

`_myobjectreference = "new" call OO_HELLOWORLD;`