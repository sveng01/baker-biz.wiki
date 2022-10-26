1. There are now 2 modes to run.  Calculate Pies from Ingredients, or Calculate Ingredients from Pies.  We should ask the user what they need to do.
2. Should they choose a recipe first, then the mode, or choose the mode, then the recipe?  Either way we are just changing the service that does the calculation and the print out.
3. we need a new calculator service that can basically do the reverse math.  I think a separate service makes sense.  Maybe a factory that returns the ICalculator that is needed based on the mode.  (i.e. a mode Enum makes sense then too)
4. 