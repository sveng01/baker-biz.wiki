1. There are now 2 modes to run.  Calculate Pies from Ingredients, or Calculate Ingredients from Pies.  We should ask the user what they need to do.
2. Should we ask about ALL the menu items at once, then calculate ALL the ingredients and sum to total, or ask about 1 item at a time.  This does not make a big different in terms of the calculator class.  Just determines where the loops are.
3. we need a new calculator service that can basically do the reverse math.  I think a separate service makes sense.  Maybe a factory that returns the ICalculator that is needed based on the mode.  (i.e. a mode Enum makes sense then too)
4. What to name the mode?  Calculate Menu Items Quantity vs Calculate Needed Ingredients.  Output vs Inventory... what to name these????

Not sure how to make 3 work, since the input data and output data are different in both cases.  It is almost like each 'mode' is its own application path, with just a few shared data structures.