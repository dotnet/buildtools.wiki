## Force another repo to pick-up locally built BuiltTools Packages
To validate your build tools changes in another local repo, like CoreFx repo, override the BUILDTOOLS_SOURCE and then run init-tools.cmd force. This of course assumes the repo's init-tools.cmd supports the same extensibility as the one in corefx.

Make sure to set BuildToolsVersion.txt in the consuming repo to match the version of buildtools that was built.

Example:
```
set BUILDTOOLS_SOURCE=d:\git\buildtools\bin\packages
init-tools.cmd force
```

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