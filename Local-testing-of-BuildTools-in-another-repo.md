To validate your build tools changes in another local repo, like CoreFx repo, you can create a props file like:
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