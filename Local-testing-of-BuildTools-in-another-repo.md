## Force another repo to pick-up locally built BuiltTools Packages
To validate your build tools changes in another local repo, like CoreFx repo:

1. Build buildtools with build.cmd (let's say it's in c:\git\buildtools)
1. Look in c:\git\buildtools\bin\packages file names for the version number, eg 2.0.0-prerelease-02116-0 ...   
Note there's one zero, not final two digits as in the official builds
1. `set BUILDTOOLS_SOURCE=C:\git\buildtools\bin\packages`
   Or on Unix (note leading underscores)
   `export __BUILDTOOLS_SOURCE=C:\git\buildtools\bin\packages`
1. Edit local CoreFX buildtoolsversion.txt (eg in c:\git\corefx\buildtoolsversion.txt) to have the new version number
1. Delete the Tools folder in CoreFX or run clean.cmd if you will want to test initialization -- or run "init_tools.cmd force"
1. Do your testing.


### *This is the older mechanism*

Alternatively you could use the configuration file similar to below to have the package build in BuildTools overright a package cache with every time it is built. You will still need to force it to be restored/installed via init-tools.cmd force in the other local repo. 
```
<Project ToolsVersion="12.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <ItemGroup>
    <LocalPackages Include="$(PackagesOutDir)">
      <PackageName>Microsoft.DotNet.BuildTools</PackageName>
      <PackageVersion>1.0.25-prerelease-00015</PackageVersion>
      <InstallLocation>d:\git\corefx\packages</InstallLocation>
    </LocalPackages>
  </ItemGroup>
</Project>
```
You need to replace the version number 00015 with the current verison and update the location d:\git\corefx with the correct location on your machine where you have the corefx repo. 

You need to save this file with the name localpublish.props into your [buildtools]\src\packages directory. Or if you like you can set the msbuild property `LocalPublishPropsFile` to the full location of the props file you want to use (tip: msbuild also respects environment variables by the same name).

With that in place each time you build the build tools repo it will also update the package with the same name and version in the InstallLocation so you can easily try out your changes in that other repo. 