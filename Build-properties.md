Here is the list of properties build command supports.

To pass property simply use msbuild arguments to pass it:  
`build /p:NameOfTheProperty=value;NameOfOtherProperty=value2`

Tests related properties:
* IncludeTraits - [Xunit specific] run only tests marked with those traits
* ExcludeTraits - [Xunit specific] run all tests except marked with those traits  
  Examples of applying trait filter:  
  `build /p:IncludeTraits=TraitName=TraitValue`  
  `build /p:ExcludeTraits=TraitName=TraitValue`

