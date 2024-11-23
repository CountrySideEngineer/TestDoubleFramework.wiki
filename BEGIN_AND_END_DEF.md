# Begin and End of Definition

This chapter explains the macros used to start and end the definition of test doubles.

## Begin of Definition

The start of a test double definition uses the following macro:  
```
BEGIN_DEF_TD(SampleFunctionName)
```
Set `TestDoubleFunctionName` to the name of the function you want to define as a test double.
At this point, information about the function's return type and arguments is not required.

## End of Definition

The end of a test double definition uses the following macro:
```
END_DEF_TD(SampleFunctionName)
```
Set `TestDoubleFunctionName` to the name of the function you want to define as a test double.  
Use the same function name as specified in the `BEGIN_DEF_TD()` macro.
