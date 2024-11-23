# How to Use the TestDoubleFramework

The TestDoubleFramework is a framework designed for defining and declaring test doubles that can be used in unit testing for C programs.
By using this framework, you can easily define and declare test doubles, significantly reducing the effort required to implement them.

## Basics of TestDoubleFramework

The TestDoubleFramework consists of multiple macros, all of which are defined in `tdf.h`.
To use the TestDoubleFramework, you only need to include `tdf.h`—no library linking is required.

By defining and declaring test doubles using the TestDoubleFramework, you can focus entirely on creating test doubles efficiently and effectively.

## Test Double Definition Format
The definition of a test double follows the format below:
```
// Start defining the test double  
BEGIN_DEF_TD(TestDoubleFunctionName)  
// Register arguments (optional)  
REG_VAL_ARG(TestDoubleFunctionName, ArgumentType, ArgumentName)  
// Define the main body of the test double  
DEF_VOID_FUNC(SampleSubFunction, TestDoubleFunctionName, ArgumentType, ArgumentName)  
// End the test double definition  
END_DEF_TD(SampleSubFunction)  
```
Test doubles are implemented in the source file (`.c`). The TestDoubleFramework provides macros for each part of the definition process. Refer to the sections below for the specific macros to use:

[Begin and End of Definition](https://github.com/CountrySideEngineer/TestDoubleFramework/wiki/BEGIN_AND_END_DEF)

## Declaration of Test Doubles

The declaration of test doubles follows the format below.
```
// Start declaring the test double  
BEGIN_DEC_TD(TestDoubleFunctionName)  
// Declare arguments (optional)  
DEC_VAL_ARG(TestDoubleFunctionName, ArgumentType, ArgumentName)  
// Declare the main body of the test double  
DEC_VOID_FUNC(SampleSubFunction, TestDoubleFunctionName, ArgumentType, ArgumentName)  
// End the test double declaration  
END_DEC_TD(SampleSubFunction)  
```
The declaration of the test double is implemented in the header file (.h).
See below for the available macros to be used in each part, respectively.
