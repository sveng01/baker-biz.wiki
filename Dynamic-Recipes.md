# Dynamic Recipe Refactoring
* Step 1: Create a generic implementation of a recipe that is serializable as JSON or CSV for something.  Probably JSON.
* Step 2: Convert the existing recipes to this object and to json files on disk.
* Step 3: Create a separate service that will save and load these files.  It can use a standard JSON Serializer 
* Step 4: Initialization logic to read all the existing files and prompt the user.
* Step 5: Retest existing functionality and unit tests.

Question? How can the user add a recipe?  Interactive prompts seems like overkill.  CSV should work.  
          Is the recipe name the file name? Line 1 in the file?

* Step 5: Create a converter to translate CSVs into a recipe that can be saved as the object from step 1.

Question? How does the user specify they want to add a recipe, and how do they select the file?  Damn, I bet a UI is coming next!!  DAMN YOU REACT!!!!
          Is it fair to ask the user to put new recipe CSV files in a special folder called "New Recipes"?

