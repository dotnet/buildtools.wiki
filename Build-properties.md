Here is the list of properties the build command supports.

To pass property simply use msbuild arguments to pass it:  
`build /p:NameOfTheProperty=value;NameOfOtherProperty=value2`

Signing related properties:
* SkipSigning - [true] suppress OSS signing binaries during build

Tests related properties:
* SkipTests - [true] suppress running tests during build
* IncludeTraits - [Xunit specific] run only tests marked with those traits
* ExcludeTraits - [Xunit specific] run all tests except marked with those traits  
  Examples of applying trait filter:  
  `build /p:IncludeTraits=TraitName=TraitValue`  
  `build /p:ExcludeTraits=TraitName=TraitValue`
* TestWithLocalLibraries - [true] This replaces nuget references in test, with local built version of a library. This is useful because nuget references may not match the latest version checked in in the corefx repo.

