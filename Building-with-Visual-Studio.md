These are the instructions for building using the MS Visual Studio IDE GUI. To see the windows command line instructions, see [[Building on Windows]].

# Prerequisites
Please view the [[prerequisites|Building-on-Windows#prerequisites]] page for details on what needs to be done before continuing here.
# Building OpenMAMA

* ```git clone``` the source to the directory of your choice.
* Open up OpenMama.sln and convert the project if requested
* Note that this defaults to Release / x64 unlike proton so you will need to change each for these to match depending on what you want to run.
* Firstly we will compile commonc. Common depends on flex.exe being present in the PATH environment variable at run time. You can do this by changing your system settings to include a directory which contains flex.exe, or alternatively, right click on the commonc project, and prepend a directory containing flex.exe to the Executable Directories setting under Configuration Properties / VC++ Directories.
* Right click on commonc and click on build. This will create a build relative to the current source directory under Debug / Release depending on your build configuration.
* Next we need to compile mamac. The bridges will be compiled afterwards. To do this, right click on mamac and click on build. This will create a build relative to the current source directory under Debug / Release depending on your build configuration.
* Build example applications at well for testing.
