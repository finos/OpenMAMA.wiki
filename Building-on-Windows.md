***Note***: These instructions are for compiling from the command line on Windows, for instructions around how to compile from within the MS Visual Studio IDE, see the [[Building with Visual Studio]] page.

Building OpenMAMA with SCons on Windows should be a relatively straight forward process, though you will first need to meet a few pre-requisites. Unfortunately meeting these isn't as straight forward as with those on Linux, but the following guide should act as a reasonable guide. 

I assume that if you're reading this guide, you've already checked out the source code from Git, and thus have git binaries installed. If not, go to the [git download page](http://git-scm.com/download) to begin.

# Prerequisites

To compile using scons on windows, you'll require:

* [Git](https://git-scm.com/download/win) is required if you're going to use source control to access proton or OpenMAMA's code rather than tarball releases. You're recommended to use the windows installer for this.
* [Visual Studio 2008+](https://www.visualstudio.com) to compile the code. Ensure that C# support is included during the install.
* [Python](http://www.python.org/getit/) as a prerequisite for SCons. 2.7 installer is recommended.
* [Scons](http://www.scons.org/download.php) as the build tool - using the installer is recommended.
* [Cmake](http://www.cmake.org/cmake/resources/software.html) as a build tool for qpid proton middleware. Latest stable installer is recommended.
* [Jave JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk) as a build tool / runtime for the Java flavours of OpenMAMA
* [Flex](http://gnuwin32.sourceforge.net/packages/flex.htm) is required to generate some of the OpenMAMA source files. Using the installer is recommended.
* [Libevent](http://libevent.org/) is required for the OpenMAMA Qpid Proton bridge (must be 1.4.x). No binary release available, so needs to be compiled, see the [[Libevent|building-on-windows#libevent]] section below.
* [Qpid Proton](https://qpid.apache.org/proton/) is required for the OpenMAMA Qpid Proton bridge (Versions 0.7+ only). No binary release available, so needs to be compiled, See [[Qpid Proton|building-on-windows#qpid-proton]] section below.

# Build Instructions

Once the dependencies have been resolved, the process for building OpenMAMA should be straight forward. You will initially need to ensure your environment is correctly initialised, with a number of environment variables needing to be set, followed by checking out the code, and issuing the appropriate build commands.

## Libevent
Libevent is an event management library used to provide IO events for the Qpid middleware bridge. It's available for download from the [Libevent](http://libevent.org/) homepage. You'll need to ensure you grab the 1.4.x Stable release.

* From there, extract the libevent source to the location of your choice. Make note of this location, as you will need it later.
* Open the Visual Studio Command Prompt (or execute the appropriate VCVARSALL.bat for your required environment in a terminal).
* Navigate to the location where you extracted the libevent source, then execute the following commands:
<pre>
$ nmake /F Makefile.nmake libevent_core.lib
</pre>

This will build the core Libevent library which is used in the later bridge build.

At this point there is an additional step which is required in order to work around a bug in the libevent libraries. Once the nmake command has completed, navigate to the ''include'' directory. Open the file ''event.h'', and add #include <winsock2.h> along with the other includes (yes - after compilation... don't ask). When complete, save the file and exit.

## Middlewares
### Qpid Proton
At present Proton does not have a Windows installer, and must be built from source. 

* To begin, download and extract Qpid Proton from [Proton Website](http://qpid.apache.org/proton/).
* Extract the libraries to the location of your choice. 

From here, you may open the INSTALL.md contained within the extracted directory. This will explain the process for building the Proton libraries on Windows.

## Environment Setup

To begin, open the Visual Studio Command Prompt (either x64 or x86 depending on your build type) - this will setup the build environment required by Visual Studio. You should then ensure your path includes the additional toolsets required by the build.

***Note:*** Due to some issues parsing paths, SCons may have trouble dealing with paths which contain special characters (include spaces). As such it is sometimes necessary to use the short "DOS" pathnames when setting the PATH and passing variables to SCons. Generally these are easy to determine (by taking the first 6 characters, adding a tilda ('~') and a number denoting if this is the first, second etc folder with the same initial set of characters. They can also be determined by using <code>dir /X <path></code> on the path you're interested in.

I will continue to use the short paths where applicable to help demonstrate the process. If SCons exits with a complaint about not being able to process a file type, or because it can't find a binary that should be on the path, this may be your issue.

* First, add the ''bin'' folder of the GnuWin32 tools to the PATH variable:

<code> 
set PATH=%PATH%;C:\PROGRA~2\GnuWin32\bin
</code>

* The add the Java JDK bin to the PATH, and set JAVA_HOME:

<code>
set JAVA_HOME=C:\PROGRA~1\Java\jdk1.7.0_45
set PATH=%PATH%;%JAVA_HOME%\bin
</code>

* You may also want to set the PATH to point to the location of the ''scons.bat'' file, rather than having to pass in the full path each execution:

<code>
set PATH=%PATH%;C:\Python27\Scripts
</code>

## Building OpenMAMA

As with the [[linux build|building-on-linux]], the most useful starting point is often to checkout the SCons help text, which describes the different command line parameters which are available throughout the build.

<pre>
$ scons -h
scons: Reading SConscript files ...
INFO::   Community build
...
buildtype: Windows Build type e.g dynamic
    (all|none|comma-separated list of names)
    allowed names: dynamic dynamic-debug static static-debug
 Default: all [ dynamic ]
...
java_home: JAVA Home folder ( /path/to/java_home )
 Default: "C:\Program Files\Java\jdk1.7.0_45\bin" [ C:\Program Files\Java\jdk1.7.0_45\ ]

libevent_home: Path to libevent Libraries ( /path/to/libevent_home )
 Default: c:\libevent [ C:\Libevent\libevent-1.4.14b-stable\ ]
...
middleware: Middleware(s) to be compiled in
    (all|none|comma-separated list of names)
    allowed names: avis qpid
 Default: avis [ qpid ]
...
product: Product to be built (mamdaall|mamda|mamajni|common|mamdajni|mama)
 Default: mamda [ mamdaall ]
qpid_home: Path to QPID Proton Libraries ( /path/to/qpid_home )
 Default: c:\proton [ C:\Proton\qpid-proton-0.5-install\qpid-proton-0.5-install\Release\x86 ]
verbose: Whether to print verbose output (yes|no)
 Default: True [ True ]
...
with_examples: Build with examples (yes|no)
 Default: True [ True ]
with_testtools: Build with test tools (yes|no)
 Default: False [ True ]
...

Use scons -H for help about command-line options.
</pre> 

For this example we're going to aim to create a dynamic MAMA build, with the testtools, and the Qpid Proton middleware bridge. As such, we need to specify the buildtype, product, middleware, qpid_home (and libevent_home), and with_testtools command line arguments:

<pre>
$ scons product=mama buildtype=dynamic middleware=qpid qpid_home=C:\Proton\proton-0.5\ libevent_home=C:\Libevent\libevent-1.14\ with_testtools=yes 
scons: Reading SConscript files ...
INFO::   Community build
ERROR::   shared_dir None does not exist
running with -j 4
CONFIG::   Prefix                        : #openmama_install_6.0.1rc2    
CONFIG::   Object Directory              : #objdir                       

INFO::   API Configuration
-----------------------------------------------------------------
CONFIG::   Version Info                  : 6.0.1rc2                      
CONFIG::   Entitled                      : False                         
CONFIG::   With Examples                 : True                          
CONFIG::   With UnitTests                : False                         
CONFIG::   With Test Tools               : True                           [OVERRIDE]
CONFIG::   With Documentation            : False                         
-----------------------------------------------------------------

Building: dynamic
scons: done reading SConscript files.
scons: Building targets ...


cl /Foobjdir\dynamic\mama\c_cpp\src\c\queue.obj /c mama\c_cpp\src\c\queue.c /nologo -EHsc /GR /FIwombat\targetsxs.h /Z7 /MP /MD /Ox /MD /Ox /DWIN32 /DXML_STATIC /DFD_SETSIZE=1024 /DNOWINMESSAGES /DHAVE_WOMBAT_MSG /DREFRESH_TRANSPORT /DVERSION=6.0.1rc2 /DMAMA_DLL /DMAMA /Iobjdir\dynamic\mama\c_cpp\src\c /Imama\c_cpp\src\c /Icommon\c_cpp\src\c /Icommon\c_cpp\src\c\windows /Icommon\c_cpp\src\c\wombat /Imama\c_cpp\src\c /Imama\c_cpp\src\enterprise\c /Z7 /Fdobjdir\dynamic\mama\c_cpp\src\c\queue.obj.pdb
</pre>
 
What you should then see is a large stream of compiler and linker command lines flowing up the screen. When it completes, SCons will move the build files into the openmama_install_<version> directory, By default SCons will attempt to use all the available cores of a system, which may be slightly inconvenient if you're using the system for other work at the same time. You can calm this behaviour down by explicitly passing the "-jX" command line argument, with X replaced by the number of cores you're happy for SCons to use.
From this point, SCons will remember the command line options you passed to it (storing them in omama.conf), so in order to rerun the same build a second time you simply execute:

<pre>
$ scons
scons: Reading SConscript files ...
INFO::   Community build
ERROR::   shared_dir None does not exist
running with -j 4
CONFIG::   Prefix                        : #openmama_install_6.0.1rc2    
CONFIG::   Object Directory              : #objdir                       

INFO::   API Configuration
-----------------------------------------------------------------
CONFIG::   Version Info                  : 6.0.1rc2                      
CONFIG::   Entitled                      : False                         
CONFIG::   With Examples                 : True                          
CONFIG::   With UnitTests                : False                         
CONFIG::   With Test Tools               : True                           [OVERRIDE]
CONFIG::   With Documentation            : False                         
-----------------------------------------------------------------

Building: dynamic
scons: done reading SConscript files.
scons: Building targets ...

scons: `.' is up to date.
scons: done building targets.
</pre> 

SCons also has very good dependency management, so when making changes it should only attemtp to rebuild the files that have been directly impacted, rather than the full tree.
If you see any issues with the build, be sure to check the dependencies mentioned previously, as these are often the source of problems.

## Cleaning the Build
Sometimes you will want to rebuild the entire source tree from scratch, or get rid of some of the other build artifacts. In order to do so, you simply pass SCons the '-c' command line argument, and it will perform all the required tasks.

<pre>
scons -c
</pre>

# Conclusion

At this stage you should have a complete OpenMAMA build, including with a version of the Qpid Proton middleware bridge. The next step will be to test the environment, before beginning development of your own applications and bridges. You may now want to check out the instructions for running OpenMAMA from the [[Quick Start Guide|Quick_start_guide#Running_OpenMAMA]].
