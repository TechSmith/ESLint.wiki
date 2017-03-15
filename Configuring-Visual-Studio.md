This document at time of writing documents Visual Studio 2015.

This is one set of options to tie in the tasks necessary to run the ESLint installation and run a check on desired files during build.

##SUMMARY AND PRE-REQUISITES##

There are 2 essential 'steps' that are outlined in the documents below:
1) Install ESLint (in these examples to the project directory)
2) Run ESLint during a build of a given project

Pre-requisites:
1) Install node.js/npm on the machine if it is not available**: https://nodejs.org/en/download/
2) Install this VisualStudio extension (either via link/extensions in VS or chocolatey)
  - https://marketplace.visualstudio.com/items?itemName=MadsKristensen.CommandTaskRunner 
  - cinst -y --allow-empty-checksums commandtaskrunner

**This requires node.js/npm to be installed and available on PATH on the dev machine (and teamcity agent).**  We do not install this during our setup scripts because the version of node that is installed can be sensitive for different developers environments.

##Add ESLint Installation and ESLint Runner .bat scripts##

###Add ESLint Installation to repository and solution###
Add this batch script that does ESLint installation somewhere in the repository and add it to solution.
```
set SOLUTIONDIR=%1

cd %SOLUTIONDIR%

call npm set loglevel error
call npm install eslint
call npm install eslint-config-techsmith
```

###Add ESLint Runner to repository and solution###
Note that this script is somewhat targeted at the Presentation directory structure design.  It assumes the location of the 'Scripts' directory relative to the project root and the .eslintrc file relative to the project root.  However, it should be apparent how to make those dynamic arguments to the script or how modify the script below to hardcode them for your solution.  (technically, using this recipe you do not have to add this file to the solution if you wish to keep it out of the .sln file for some reason, but you do need it in the GH repository)
```
set SOLUTIONDIR=%1
set PROJECTNAME=%2
set ESLINTCONFIGPATH=%PROJECTNAME%\Scripts\.eslintrc
set ESLINTSCRIPTFILTER=%PROJECTNAME%\Scripts\**\*.js
set OUTPUTMODE=%3
if %OUTPUTMODE% == teamcity (
   set OUTPUTFORMAT=node_modules/eslint-teamcity/index.js
) else (
   set OUTPUTFORMAT=visualstudio
)

cd %SOLUTIONDIR%

call node_modules\.bin\eslint --format %OUTPUTFORMAT% -c %ESLINTCONFIGPATH% %ESLINTSCRIPTFILTER%
```

Inside Visual Studio add at least the 'ESLint installation' script to your solution if
Add file named `commands.json` in at the 
```
{
   "commands": {
      "ESLintInstall": {
         "fileName": "cmd.exe",
         "workingDirectory": ".",
         "arguments": "/c ..\\BuildScripts\\ESLintInstall.bat $(SolutionDir)"
      }
   },
   "-vs-binding": { "ProjectOpened": [ "ESLintInstall" ] }
}
```

```xml
<!-- SolutionDir == '*Undefined*' when package-pusher is making the project, wed dont want to run this rule in that case -->
  <Target Name="BeforeBuild" Condition=" '$(SolutionDir)' != '' And '$(SolutionDir)' != '*Undefined*' ">
    <Exec Command="$(SolutionDir)..\BuildScripts\ESLintRunner.bat $(SolutionDir) $(ProjectName) visualstudio" IgnoreExitCode="false" />
  </Target>
```


