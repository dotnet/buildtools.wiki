# Testing BuildTools changes in Product Repos

This covers the scenario where you would like to make changes to buildtools which is pulled down into the Tools directory in the first init-tools step of buildtools based repos (corefx, coreclr, core-setup, standard). 

## For changes to custom MSBuild tasks in dlls

**In BuildTools**
 1. After cloning the repo, run build.cmd once. (To restore dependencies)
 2. Open src\BuildTools.sln
 3. Make changes necessary in the csproj containing the task you would like to use.
    It's always worth a check to 
     - Ensure your code is intended to work cross plat (Windows and *nix)
     - Ensure your code is intended to work on Desktop MSBuild and Cross Plat MSBuild (dotnet msbuild). If you require your project to work on desktop, you need to introduce net45 csproj based on the templates in the src directory.
     - Ensure any new parameters exposed through the task are public.
     - Ensure if you are making changes that would affect any targets files (parameters, relative paths)
     - Check if you have made any changes to the nuspec files (this will affect the layout in the Tools directory)
     - Consider if the changes you are making will affect other repos besides your intended target
    If you are introducing new NuGet dependencies, to ensure...
        - that they support the intended framework you would like to run on (net46, netstandard)
        - that if they bring the same assemblies as the ones present in the cli, that they are same version or lower. (Otherwise this may cause loading issues on the cli side when using dotnet msbuild)
        - that if you would like the package the dependent assemblies with your package, you add CopyNugetImplementations to your csproj.
 4. Run build.cmd again, producing a new set of packages in your bin\packages folder.
    
    These are the packages containing your custom changes.

 **In Product Repo**
 
 If you would like to test the restore path...
 1. Change BuildToolsVersion.txt to the version of the package you just produced.
 2. Set the environment variable BUILDTOOLS_SOURCE to "<path of your BuildTools repo>\bin\packages"
 3. Run init-tools.cmd/.sh. You should see a Tools directory with your changes available for you locally.
 
 Otherwise you can usually copy the dlls from the bin dir of BuildTools directly into Tools or Tools/net46 and manually edit the targets.
    
## Debugging custom MSBuild tasks

 **Using Desktop MSBuild on Windows**
  1. Inside the project you would like to debug, add a call to Debugger.Launch(); (usually inside the Execute() call of the Task)
  2. Repeat the process from above to have the updated dll in your Tools directory. Ensure you copy the pdbs from bin\AnyOS.AnyCPU.Debug\<Project> into the Tools dir.
  3. Invoke the step you would like to debug and select Visual Studio Debugger.
  
  **Using CrossPlat MSBuild on \*nix**
  1. Add a call to Debugger.Launch()
  2. Attach to an instance of VSCode after setting up the appropriate launch.json
