This document at time of writing documents Visual Studio 2015.

This is one set of options to tie in the tasks necessary to run the ESLint installation and run a check on desired files during build.

**This requires node.js/npm to be installed and available on PATH on the dev machine (and teamcity agent).**  We do not install this during our setup scripts because the version of node that is installed can be sensitive for different developers environments.

There are 2 essential 'steps' that are outlined in the documents below:
1) Install ESLint (in these examples to the project directory)
2) Run ESLint during a build of a given project

Add this batch script that does ESLint installation.
```
set SOLUTIONDIR=%1

cd %SOLUTIONDIR%

call npm set loglevel error
call npm install eslint
call npm install eslint-config-techsmith
```

```xml
<!-- SolutionDir == '*Undefined*' when package-pusher is making the project, wed dont want to run this rule in that case -->
  <Target Name="BeforeBuild" Condition=" '$(SolutionDir)' != '' And '$(SolutionDir)' != '*Undefined*' ">
    <Exec Command="$(SolutionDir)..\BuildScripts\ESLintRunner.bat $(SolutionDir) $(ProjectName) visualstudio" IgnoreExitCode="false" />
  </Target>
```


